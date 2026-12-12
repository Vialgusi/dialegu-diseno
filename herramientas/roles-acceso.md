# Roles y acceso

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame, Cocrear, Comunidades

## 1. Para qué sirve y cuándo

Desde la invitación hasta el regreso, la persona sabe a qué entra y qué puede hacer allí.

## 2. Quién hace qué

- **Quien participa** entra, recupera su acceso y reconoce si puede aportar o solo leer.
- **Quien facilita** invita, limita el alcance y retira permisos. La responsable decide quién exporta.
- **La proyección** orienta para entrar sin exhibir cuentas, enlaces personales ni permisos de gestión.

## 3. Anatomía

Invitación → identidad → alcance → acción permitida → salida y regreso.

## 4. Comportamientos comunes propuestos

Comprobar el permiso en cada acción. Sin acceso al objeto, responder 404. Con lectura y sin permiso para actuar, 403. Proteger lo privado con `private, no-store` y `noindex`. Nombrar el rol en texto y devolver el foco al aviso de acceso.

## 5. Configuración

Alcance por ciclo, encuentro, proceso, comunidad o documento. Separar lectura, aporte, decisión, moderación y descarga.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Separa gestión y lectura por ciclo y encuentro. Hay lectura de reportes, acceso por enlace y recuperación. Se puede proyectar una recuperación personal hasta su uso o vencimiento. | EncounterAccessCatalog.php:18–50 · EncounterAccessService.php:58,81 · ParticipantAccessLinkService.php:47,85,124–145 |
| S | Distingue ver, aportar, comentar y configurar. En documentos solo la responsable exporta. | ProcesoPolicy.php:56,89,113,161 · DocumentosExportarTest.php:216 |
| C | Invitación y archivo de solo lectura. En revisión, «evaluacion» propone y «participa» no propone. Coautoría decide según opción. | ProtegerEncuentroPorInvitacion.php:51,88,119 · RevisionDocumentoService.php:38,476 |
| U | Puede revocar invitaciones. En documentos coordinación es responsable, facilitación es coautoría y observación solo lee. Distingue 404 y 403. | CommunityInvitationService.php:193,254 · AccesoDocumentoComunidad.php:90–133 |

## 7. Brechas y siguiente paso

Alinear las etiquetas visibles de E y C con «Quien facilita». Probar con acceso revocado, lectura y gestión sobre la misma dirección.

## 8. Decisiones que la afectan

R1, R9, R18 y glosario §§1 y 4.
