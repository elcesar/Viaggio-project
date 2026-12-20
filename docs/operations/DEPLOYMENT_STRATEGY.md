# Estrategia de despliegue

Arquitectura productiva y pipeline Jenkins: [`../architecture/VIAGGIO_TARGET_ARCHITECTURE.md`](../architecture/VIAGGIO_TARGET_ARCHITECTURE.md). Jenkins se integra como pipeline-as-code desde un `Jenkinsfile`, pero no está instalado/configurado todavía.

El build Vite genera `apps/web/dist/`, apto para publicar luego en S3 privado y distribuir con CloudFront OAC. `index.html` debe tener caché corto; los assets con hash, caché larga. Sitio público y portal privado deben usar artefactos/orígenes separados. Los documentos privados viven en un bucket distinto y no se sirven como sitio.

El contenedor Nginx existe solo para validación local/entornos internos. Producción no ejecuta la SPA en Kubernetes. API/worker podrían ejecutarse en contenedores separados; staging empezará con runtime administrado salvo decisión aprobada de EKS. Producción tendrá desarrollo, staging y producción separados. No se incluyen claves AWS, secretos ni datos reales en el repositorio.

Jenkins no obtiene credenciales AWS permanentes. Los agentes de release usan rol IAM temporal, acceso por ambiente y permiso mínimo. Jobs de PR no confiables no pueden acceder a secretos ni a staging/prod. Staging puede publicarse tras checks verdes; producción requiere aprobación manual y promueve exactamente el artefacto probado en staging. Cada publicación guarda commit, digest, logs de deploy y plan de rollback.

Estado actual: no existe Jenkins configurado ni AWS provisionado; este documento es el diseño, no una evidencia de despliegue.
