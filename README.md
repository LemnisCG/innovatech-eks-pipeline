# Innovatech EKS Pipeline

Pipeline CI/CD (GitHub Actions) que construye, publica en Amazon ECR y despliega en Amazon EKS la aplicación de Innovatech Chile.

## Estructura

```
backend/
  project-service/    (Spring Boot, puerto 8081)
  resource-service/   (Spring Boot, puerto 8082)
  analytics-service/  (Spring Boot, puerto 8083)
  api-gateway/         (Spring Boot, puerto 9000)
frontend/              (Next.js, puerto 3000)
k8s/                    (manifiestos del clúster: namespace, StorageClass, Deployments, Services, HPA)
.github/workflows/deploy-eks.yml   (pipeline CI/CD)
```

## Pipeline

Se activa con cada `push` a `main` o manualmente (`workflow_dispatch`):

1. **Build & Push**: construye las 5 imágenes Docker y las publica en Amazon ECR, etiquetadas con el SHA del commit (`eks-latest` como tag flotante adicional).
2. **Deploy**: conecta `kubectl` al clúster EKS, aplica los manifiestos base, genera los Secrets de Kubernetes a partir de los GitHub Secrets (nunca en texto plano en el repo), actualiza cada Deployment a la imagen recién construida y espera a que el rollout termine correctamente.

## GitHub Secrets requeridos

| Secret | Descripción |
|---|---|
| `AWS_ACCESS_KEY_ID` | Credencial temporal de AWS Academy |
| `AWS_SECRET_ACCESS_KEY` | Credencial temporal de AWS Academy |
| `AWS_SESSION_TOKEN` | Token de sesión (cambia cada vez que AWS Academy renueva credenciales) |
| `AWS_REGION` | `us-east-1` |
| `AWS_ACCOUNT_ID` | ID de cuenta de AWS (para construir la URL del registro ECR) |
| `EKS_CLUSTER_NAME` | `innovatech-eks` |
| `EKS_NAMESPACE` | `innovatech` |
| `DB_PASSWORD` | Password de PostgreSQL usado por los 3 microservicios con base de datos |
| `JWT_SECRET` | Clave compartida de firma/verificación JWT (resource-service y api-gateway) |
