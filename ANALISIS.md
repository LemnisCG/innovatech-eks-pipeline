# Análisis de Logs, Métricas y Tiempos del Pipeline CI/CD

Análisis realizado sobre la ejecución real del workflow `CI/CD Innovatech EKS` (`.github/workflows/deploy-eks.yml`), incluyendo el historial completo de intentos (exitosos y fallidos) durante el despliegue hacia Amazon EKS.

## 1. Tiempos de ejecución (corrida exitosa: commit `d1ec3f0`, run [#27898933501](https://github.com/LemnisCG/innovatech-eks-pipeline/actions/runs/27898933501))

### Job 1 — Build & Push to ECR (270s totales)

| Paso | Duración |
|---|---|
| Checkout | 1s |
| Configure AWS credentials | 0s |
| Login a Amazon ECR | 1s |
| Set up Docker Buildx | 7s |
| Build & push project-service | 57s |
| Build & push resource-service | 35s |
| Build & push analytics-service | 31s |
| Build & push api-gateway | 27s |
| **Build & push frontend** | **102s** |

### Job 2 — Deploy to EKS (118s totales)

| Paso | Duración |
|---|---|
| Conectar kubectl al clúster | 3s |
| Aplicar namespace y StorageClass | 10s |
| Crear/actualizar Secrets de la app | 3s |
| Aplicar manifiestos (DBs, Services, HPA) | 5s |
| Actualizar imagen de cada Deployment | 5s |
| **Esperar a que el rollout termine correctamente** | **85s** |
| Resumen del despliegue | 2s |

**Tiempo total pipeline (build + deploy): ~6 minutos 30 segundos.**

### Observaciones sobre los tiempos

- El build del **frontend (102s)** es el paso más lento de todo el pipeline — esperable, ya que `next build` compila y optimiza todas las rutas de la aplicación, a diferencia de los backends que solo empaquetan un JAR.
- El **rollout de Deploy (85s)** es el segundo cuello de botella — Kubernetes espera a que cada Deployment confirme que sus pods nuevos están `Ready` antes de continuar, lo cual es correcto (evita marcar el deploy como exitoso si la app realmente no levantó), pero es el costo de tener verificación real en vez de un "fire and forget".
- Los pasos de configuración (credenciales, kubectl, namespace) son consistentemente rápidos (0-10s) — no son el problema de performance del pipeline.

## 2. Historial de fallos detectados (incidentes reales)

El camino a la primera ejecución exitosa **no fue directo** — se registraron 3 fallos reales y distintos, cada uno diagnosticado y corregido:

| # | Run / intento | Paso que falló | Causa raíz | Corrección |
|---|---|---|---|---|
| 1 | [#27898130141](https://github.com/LemnisCG/innovatech-eks-pipeline/actions/runs/27898130141) | `Build & push project-service` | `relativePath` del `parent` POM apuntaba a `../../../pom.xml` (heredado de la estructura original `app/backend/X`), pero la nueva estructura del repo (`backend/X`) tiene un nivel menos de profundidad | Corregido a `../../pom.xml` en los 4 `pom.xml` de los microservicios |
| 2 | #27898933501, intento 1 | `Build & push project-service` (en el push a ECR) | `401 Unauthorized` — AWS Academy había revocado esas credenciales específicas (`voc-cancel-cred`) | Se generaron credenciales nuevas desde AWS Academy |
| 3 | #27898933501, intento 2 | `Configure AWS credentials` | `SignatureDoesNotMatch` — error de copia/pegado entre `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY` al actualizar los Secrets en GitHub | Se reingresaron los 3 secrets de credenciales juntos, en una sola pasada |
| — | #27898933501, intento 3 | — | — | ✅ **Pipeline completo exitoso** |

**Lección general:** ninguno de los 3 fallos fue un error de diseño de la arquitectura — los 3 fueron errores de configuración/credenciales, todos detectables leyendo el mensaje de error exacto del job fallido. Esto confirma que el pipeline tiene buena observabilidad: cada fallo señaló con precisión el paso y la causa.

## 3. Métricas observadas durante y después del despliegue

### Autoscaling (HPA)
```
NAME                  REFERENCE                    TARGETS       MINPODS   MAXPODS   REPLICAS
frontend-hpa          Deployment/frontend          cpu: 1%/50%   1         3         1
project-service-hpa   Deployment/project-service   cpu: 1%/50%   2         5         5
```
`project-service` se mantiene en 5 réplicas (su máximo) incluso con CPU baja — confirma el comportamiento ya documentado de la ventana de estabilización de Kubernetes (no reduce réplicas inmediatamente para evitar oscilaciones).

### Logs en CloudWatch
Log group `/aws/eks/innovatech-eks/cluster`: **624.292.687 bytes** (~595 MB) acumulados, con streams activos de `kube-apiserver`, `audit`, `authenticator` y `controller-manager` — confirma actividad continua y registro correcto del plano de control durante todo el período de pruebas.

### Hallazgo de desempeño — desbalance de nodos
```
NODE                  CPU%   MEMORY%
i-0969daa6b83df631f    83%      91%
i-0d3c4c9efd3b9e85e     3%      38%
```
Se observó (de forma repetida, no una sola vez) que **EKS Auto Mode concentra la mayoría de los pods en un solo nodo** mientras el otro queda casi sin uso. Esto ocurre porque ninguno de los Deployments define reglas de `podAntiAffinity` o `topologySpreadConstraints`, por lo que el scheduler no tiene un incentivo explícito para repartir las réplicas entre nodos distintos.

## 4. Problemas encontrados y propuestas de mejora

| Problema encontrado | Propuesta de mejora | Impacto esperado |
|---|---|---|
| Pods concentrados en un solo nodo (hasta 112% CPU observado en pruebas previas), mientras otros nodos quedan ociosos | Agregar `topologySpreadConstraints` a los Deployments de `project-service` y `frontend`, forzando al scheduler a distribuir réplicas entre nodos/zonas | Elimina cuellos de botella de CPU por mala distribución, sin necesitar más nodos — mejora la estabilidad bajo carga real |
| El build del frontend (102s) es el paso más lento del pipeline | Cachear la carpeta `.next/cache` entre builds usando `cache-from`/`cache-to` de Buildx específico para Next.js, o usar `actions/cache` sobre `node_modules` | Reduciría el tiempo de build incremental en builds donde no cambia el `package.json` |
| Credenciales de AWS Academy expiran/se revocan con frecuencia y rompen el pipeline sin aviso previo | Agregar un step inicial de verificación (`aws sts get-caller-identity`) que falle rápido y con un mensaje claro antes de gastar tiempo en el build, en vez de fallar más tarde en el push | Reduce el tiempo perdido por reintentos — el fallo se detecta en segundos en vez de minutos |

## 5. Conclusión técnica

El pipeline demostró ser **funcionalmente correcto y resiliente al diagnóstico**: los 3 fallos reales encontrados durante su construcción fueron de configuración (estructura de carpetas, credenciales), no de lógica del pipeline en sí, y todos quedaron resueltos con la corrida exitosa final en ~6m30s de extremo a extremo (build de 5 imágenes + deploy verificado con `rollout status`). El hallazgo más relevante para producción real es el **desbalance de carga entre nodos**, detectado con datos reales de `kubectl top nodes` en más de una ocasión — confirma que, si bien el autoscaling de pods (HPA) funciona correctamente, falta una política de distribución a nivel de nodo para aprovechar el clúster de forma pareja.

---