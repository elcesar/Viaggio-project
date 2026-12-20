# Arquitectura objetivo de Viaggio

Estado: propuesta de arquitectura para revisión de César. Actualizada el 20 de diciembre de 2026. La arquitectura descrita aquí no está desplegada; Jenkins y los recursos AWS son objetivos futuros.

## 1. Hallazgo del estado actual

| Superficie | Existe hoy | Qué no representa |
| --- | --- | --- |
| Sitio público | `demo/index.html`: página comercial con journey, productos, tienda, cumplimiento, alianzas y formulario de empresas | No envía formularios a servidor; imágenes/CDN externos; sin CMS ni analítica de producción configurada. |
| Portal privado de demo | En el mismo HTML: selector de rol/contexto, mural, fotos, eventos, presupuestos, operaciones y documentos simulados | No existe login real, permisos reales, aislamiento entre colegios ni persistencia segura. `localStorage`/`sessionStorage` no son backend. |
| Portal React | `apps/web`: dashboard, organización, familias y finanzas; datos mock | No tiene identidad/API. Documentos JSX está en PR #6 separado; otras rutas siguen pendientes. |
| Infraestructura | Docker/Nginx para validar build; docs con arquitectura AWS | No hay backend operativo, Terraform de despliegue, ambientes AWS, base persistente, staging, monitoreo ni pipeline de release productivo. |

La demo pública y privada es una sola maqueta. Para el producto conviene separarlas como experiencias y permisos distintos sin perder continuidad visual ni enlaces.

## 2. Objetivo de producto y límites

Viaggio administra el ciclo de preparación y ejecución de una gira por colegio, curso/generación y proyecto de viaje. Cada gira tiene presupuesto, fondo, familias, actividades, documentos, proveedores, comunicación y cierre propios. El sitio público informa y capta solicitudes; el portal autenticado opera tareas según perfil; las empresas reciben solicitudes/ofertas por APIs y flujos autorizados.

V1 no custodia dinero ni decide por el colegio. Los pagos son procesados por un proveedor contratado/cuenta titular acordada; Viaggio registra estados y evidencia recibida. No se incorporan fichas médicas de menores al MVP.

## 3. Arquitectura lógica recomendada

```text
Navegadores
  |-- viaggio.cl (público): contenido, productos, registro de empresas y contacto
  |-- app.viaggio.cl (privado): familias, directiva, colegio y administración
  |
  +-- Route 53 + CloudFront + WAF + ACM/TLS
        |-- S3 privado/OAC: build estático del sitio público
        |-- S3 privado/OAC: build estático de la aplicación React
        +-- /api/v1/* -> API Gateway -> integración privada -> viaggio-api
                                              |-- Cognito/JWT validado por API
                                              |-- Aurora PostgreSQL privada
                                              |-- S3 privado de documentos
                                              |-- SQS/EventBridge -> viaggio-worker
                                              +-- SES/proveedores externos mediante adaptadores
```

El sitio público puede seguir siendo HTML durante la migración y más adelante convertirse a React sin acoplarlo al portal privado. Se recomienda subdominio y bundle separados para reducir el riesgo de exponer vistas privadas por error; autenticación compartida se define mediante Cognito y dominio de cookies/token apropiado, no con credenciales hardcodeadas.

### Ambientes y límites de confianza

```text
Internet -> CloudFront/WAF -> buckets web privados (sitio y app)
                         -> API Gateway (JWT, cuotas, rutas partner)
                              -> VPC Link / integración privada
                                   -> servicio API privado
                                        -> Aurora/RDS privada
                                        -> bucket privado documentos
                                        -> SQS/EventBridge -> worker privado
```

Público, privado, administración y portal partner son superficies con rutas y permisos diferentes. El bucket estático no es repositorio de documentos privados. Ninguna ruta de datos va directo del navegador al SQL. Para documentos, el backend autoriza primero cada operación y entrega URL prefirmada de corta duración.

## 4. Despliegue inicial pragmático

Arquitectura de aplicación: **monolito modular**, una base PostgreSQL gestionada y un worker separado. No microservicios por dominio.

Para el primer staging, preferir servicio administrado de contenedores (por ejemplo, ECS/Fargate) si cubre capacidad y operación del equipo. EKS agrega planos de control, actualizaciones, red, seguridad y guardias; usarlo solo cuando exista necesidad demostrable, equipo y presupuesto. Si la decisión contractual ya exige Kubernetes, documentar el costo total y operación antes de crear cluster.

Frontend: S3 privado + CloudFront OAC, no Nginx ni EKS en producción. API: API Gateway como entrada pública; integración privada a servicio interno. Workers y migraciones son workloads separados. PostgreSQL no se expone a Internet.

Fases: `dev local` -> `AWS dev` -> `staging` -> `piloto controlado` -> `producción`. Cuenta/proyecto, datos, dominio, roles IAM, secretos, llaves y alarmas deben separarse por ambiente. Las ramas/PR no reciben acceso a producción. La aprobación para producción debe ser manual y quedar asociada al commit y artefacto promovidos.

## 5. Dominio multiinstitución

```text
Tenant (cliente/plataforma)
  └── School
       └── Course / Generation
            └── TripProject
                 ├── FamilyAccount -> Guardian(s) -> Student(s)
                 ├── FinanceLedger / Installments / Reconciliation
                 ├── Documents / Consents
                 ├── Events / Tasks / Polls / Decisions / Wall / Gallery
                 └── Agency / Offer / Quote / Contract
```

Cada fila de negocio debe poseer el alcance que aplique: `tenant_id`, `school_id`, `course_id`, `trip_project_id`, `family_account_id`, además de actor y marcas de auditoría. No aceptar esos valores como autoridad del payload: resolverlos desde JWT + membresía validada en servidor. Exigir FKs compuestas para impedir referencias cruzadas y pruebas negativas contra todas las combinaciones de alcance.

Roles sugeridos: plataforma Viaggio; administrador de colegio; directiva; tesorería; comisión (permisos acotados); apoderado; alumno (solo vistas expresamente aprobadas); proveedor/empresa (solo su ficha, ofertas y solicitudes asignadas). RLS complementa autorización de API; el rol de aplicación no será dueño de tablas ni tendrá `BYPASSRLS`. Administración global necesita un modelo explícito de soporte y auditoría, no un bypass implícito.

## 6. Dominios del frontend y backend

Frontend `apps/web/src/features/` en JSX:

- `public-site`: contenido, beneficios, journey y CTA.
- `authentication`: ingreso, invitación, recuperación y selección de contexto.
- `dashboard`, `schools`, `courses`, `trips`.
- `families`, `students`, `finance`.
- `documents`, `communications`, `calendar`, `polls`, `events`, `gallery`.
- `agencies`, `marketplace`, `quotations`, `messages`.
- `administration`, `audit`, `settings`.

Backend `apps/api/src/modules/`: mismos bounded contexts, encapsulados por contrato interno; no crear microservicios separados hasta tener motivos operativos. El worker (`apps/worker`) procesa notificaciones, antivirus, integraciones y tareas reintentables. `apps/migrations` o un paquete de migraciones se ejecuta como tarea temporal.

Cada página JSX compone componentes; los datos pasan por hook -> repository -> schema/contrato -> API. Mocks aislados por dominio se mantienen solo en entornos demo/test. Estados loading/empty/error/success y accesibilidad son parte del módulo, no trabajo posterior.

## 7. Datos y reglas críticas

- Identificadores UUID opacos; CLP como entero; fechas almacenadas en UTC y presentadas según zona del colegio.
- Libro financiero append-only: cuota, pago informado, conciliación, crédito, ajuste, egreso, reversa y devolución. No editar/eliminar movimiento conciliado; reversar con motivo, vínculo e idempotency key.
- Documento: metadatos en PostgreSQL y contenido en bucket privado SSE-KMS; autorización por objeto antes de firmar URL de vida breve, escaneo malware, versionamiento, retención y evidencia de acceso.
- Fotografías: consentimiento verificable por propósito/audiencia/periodo; moderación y revocación; URL privada y minimización de datos de menores.
- Auditoría append-only para cambios de roles/contexto, datos personales, finanzas, archivos y decisiones. Evitar incluir secretos o PII innecesaria en logs.
- Integraciones financieras de V1 son informativas; no retener fondos ni credenciales de pago.

## 8. API para empresas asociadas

Las empresas no reciben acceso directo a tablas ni endpoints internos. API Gateway publica una superficie versionada `/api/v1/partners/*` con OAuth 2.0 Client Credentials, scopes por proveedor/capacidad, cuotas/rate limit, validación de firma/identidad, idempotencia para mutaciones y auditoría. Proveedor accede solo a sus ofertas, perfil y solicitudes expresamente asignadas; datos de alumno/familia no se exponen.

Webhooks salientes: firma HMAC rotatoria, timestamp y nonce anti-replay, reintentos con backoff, dead-letter/estado consultable, `event_id` idempotente y secreto separado por entorno. Webhook entrante requiere allowlist lógica por cliente, verificación de firma, esquema estricto y límite de tamaño. Ofrecer sandbox con datos sintéticos, documentación OpenAPI, credenciales no productivas y revocación rápida.

## 9. Contenedores y Kubernetes

Imágenes previstas:

| Imagen/tarea | Responsabilidad | Dónde corre |
| --- | --- | --- |
| `viaggio-web` | Build estático Vite | S3 privado/CloudFront; opcional contenedor solo para desarrollo |
| `viaggio-api` | API modular stateless | ECS/Fargate staging inicial o EKS cuando esté justificado |
| `viaggio-worker` | Jobs asíncronos, sin entrada pública | ECS/Fargate o EKS, con cola y DLQ |
| `viaggio-migrations` | Tarea temporal de esquema | Ejecución controlada en pipeline/Job, credencial de migración acotada |

Si se aprueba Kubernetes: namespaces por ambiente (no por colegio), NetworkPolicies, Pod Identity, límites/requests, no-root, filesystem read-only, probes, HPA, PDB, políticas de admisión, escaneo ECR, rotación, rollout/rollback y GitOps. La separación por tenant permanece en aplicación/DB; no se crea un cluster por colegio.

## 10. Ambientes y CI/CD

### Jenkins como CI/CD

Jenkins se propone como motor de pipeline, no como lugar para alojar Viaggio. `Jenkinsfile` versionado en Git describe stages y reglas; Jenkins debe notificar estado/checks a GitHub para que César revise código y evidencia en el PR.

| Stage Jenkins | En PR | En merge a rama protegida | Gate |
| --- | --- | --- | --- |
| Checkout/validación | Sí | Sí | Checkout commit exacto; no ejecutar jobs confiables con credenciales en PR externo. |
| Lint y pruebas JSX | Sí | Sí | pnpm con lockfile congelado, unitarias/componentes y Playwright desktop/móvil. |
| Seguridad de código/dependencias | Sí | Sí | Secret scan, audit, SAST/SBOM según herramientas aprobadas; fallos altos bloquean. |
| Build reproducible | Sí | Sí | Web build; API/worker solo cuando esos artefactos existan. Guardar hash del artefacto. |
| Imagen de contenedor | API/worker cuando existan | Sí | Build y escaneo; firmar/publicar por digest en ECR desde job de confianza. El frontend no exige imagen productiva. |
| Terraform plan | No para código no confiable; solo rama segura autorizada | Sí, por PR infra | Plan adjunto al PR; `apply` separado, con environment approval y presupuesto. |
| Staging deploy | No | Bajo demanda/automático con gate | Solo cuenta staging, pruebas smoke/E2E y rollback comprobable. |
| Promoción producción | No | No automática | Aprobación manual de César/operaciones; promover el mismo digest/artefacto probado en staging, nunca recompilarlo. |

Jenkins controller queda en red administrativa privada con SSO/MFA, RBAC mínimo, parcheo, backups protegidos y plugins mínimos/versionados. Ejecutores efímeros y aislados; separar pool de PR no confiables de pipelines de release. No permitir Docker socket abierto a workloads arbitrarios. Limitar credenciales al job/folder y exponerlas solo durante el stage requerido; nunca imprimirlas ni almacenarlas en logs/artifacts. Jenkins puede guardar IDs/secretos operativos, pero para AWS preferir credenciales temporales mediante rol/federación cuando la integración permita validarlo; no guardar access keys duraderas en Jenkins. Credenciales de Jenkins no se copian al repositorio.

El pipeline existente de GitHub Actions no es Jenkins y solo cubre CI actual. La migración se hace en un PR independiente: primero ejecutar ambos en paralelo, comparar los resultados, después cambiar required checks y recién entonces retirar Actions. No desactivar el único CI verde antes de verificar Jenkins.

AWS: cuentas/roles separados para dev/staging/prod si el tamaño lo permite; federación de identidad hacia roles IAM temporales desde agentes Jenkins aprobados (OIDC/web identity cuando esté configurado y probado, o rol de instancia/task para agentes dentro de AWS). Reglas de trust limitadas al job/environment/repositorio/branch esperados. Terraform plan como artefacto revisable; apply solo manual autorizado. Secretos de runtime en Secrets Manager/SSM, nunca `VITE_*`; no exportar secretos a artefactos. Migración expand/contract y backup antes de cambio incompatible.

Release: preview no sensible -> dev -> staging con datos sintéticos -> piloto restringido -> producción manual. Feature flags para activación progresiva; rollback de aplicación independiente de restauración de datos.

## 11. Seguridad, continuidad y operación

Amenazas principales: lectura horizontal entre colegios/familias; takeover de cuentas; exposición de archivos/fotos de menores; manipulación de cuotas; webhook duplicado/falsificado; scraping/abuso de API; secretos de CI; pérdida/corrupción de base; acceso interno excesivo.

Controles: Cognito OAuth/PKCE para usuarios, MFA en roles sensibles, verificación issuer/audience/JWKS en API, autorización por objeto, CSRF según mecanismo de sesión, CSP, WAF/rate limits, validación Zod, KMS/TLS, cifrado/backups/PITR, CloudTrail, métricas/alertas, plan de incidentes y least privilege. Definir objetivos RPO/RTO con negocio; no inventar valores. Ensayar restauración antes de piloto.

## 12. Gaps priorizados y puerta de entrada

1. Revisar PR #1–#7 y confirmar su base/CI; separar PRs de guía y docs de PRs funcionales, no considerarlos características de producto.
2. Confirmar arquitectura y decisiones de costos: ECS inicial versus EKS, cuentas/región, dominio, proveedor de identidad y presupuesto.
3. Terminar módulos JSX de la demo pública y portal privado con contratos/mocks separados, comenzando por comunicaciones/calendario, eventos, giras y cotizaciones.
4. Implementar identidad más API/autorización antes de conectar datos reales; priorizar pruebas de acceso cruzado.
5. Diseñar e implementar esquema PostgreSQL/RLS/auditoría y vertical slices end-to-end.
6. Añadir S3 privado, worker e integraciones de partner con sandbox.
7. Aprovisionar dev/staging mediante IaC, desplegar y medir costos/operación.
8. Hardening, legal/privacidad, restauración, carga, piloto; después decidir promoción productiva.

### Decisiones que César debe resolver

- ¿Separar `viaggio.cl` y `app.viaggio.cl` desde la primera publicación o mantener una SPA con origins separados?
- ¿ECS/Fargate primero o compromiso explícito con EKS desde el inicio?
- ¿Qué entidad recibe/paga a proveedores y es titular de los fondos? (V1 recomendado: Viaggio no los custodia.)
- ¿Qué datos de estudiantes son estrictamente necesarios y quién define retención/consentimiento?
- ¿Cuáles proveedores empresariales requieren API y cuáles comienzan por portal/manual?
- ¿Quién operará incidentes, soporte y alertas fuera del horario laboral?

## Criterio de aceptación de esta arquitectura

- César aprueba límites de servicio, modelo de tenants, estrategia de hosting y orden de fases.
- Se acepta explícitamente que documentación de arquitectura no equivale a infraestructura creada.
- Ningún PR posterior integra datos reales hasta superar autenticación/autorización/RLS y pruebas de aislamiento.
- Infraestructura AWS solo se provisiona después de aprobar cuenta, región, dominio, presupuesto y responsables.

## Fuentes técnicas

- Jenkins Pipeline-as-code: [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/).
- Controles de credenciales y limitar su alcance: [Jenkins Credentials Security](https://www.jenkins.io/doc/book/security/credentials/) y [Using a Jenkinsfile](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/).
- Acceso de CloudFront a S3 privado: [AWS CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html).
- Credenciales AWS temporales/federadas: [AWS temporary credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html).
