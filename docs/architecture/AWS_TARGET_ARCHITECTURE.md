# Arquitectura AWS objetivo

La arquitectura canónica de producto, sitio público/privado, API para empresas, separación multiinstitución, contenedores y decisión ECS/EKS está en [`VIAGGIO_TARGET_ARCHITECTURE.md`](VIAGGIO_TARGET_ARCHITECTURE.md). Este archivo resume únicamente el dibujo de despliegue AWS y no describe infraestructura ya desplegada.

```text
Usuarios -> Route 53 -> CloudFront + WAF
                         |-> S3 privado (frontend Vite compilado)
                         |-> /api/* -> API Gateway -> ALB interno -> EKS
                                                          |-> viaggio-api / worker
                                                               |-> Aurora PostgreSQL
                                                               |-> ElastiCache Redis
                                                               |-> S3 documentos privados
                                                               |-> SQS / EventBridge / SES
                                                               |-> Secrets Manager / CloudWatch / X-Ray
```

El JSX se compila en CI y se publica como archivos estáticos en S3 privado mediante CloudFront Origin Access Control. El frontend no se ejecuta dentro de Kubernetes. Se recomienda separar bucket/distribution u origen para el sitio público y la aplicación privada.

API Gateway es el ingreso externo de API. La integración de red privada y runtime (ECS/Fargate o EKS) se decide antes de implementar IaC; el backend no queda publicado directamente en Internet. Terraform administrará infraestructura y el método de despliegue de workloads se aprobará por ambiente. EKS no es requisito decidido todavía.

Esta es una arquitectura objetivo. No se ha aprovisionado AWS ni se ha desplegado staging. No crear recursos hasta contar con cuenta, presupuesto, región, dominio y responsable aprobados.
