# Sala y conducción

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Cocrear

## 1. Para qué sirve y cuándo

Durante la sesión, quien llega tarde reconoce en qué momento está el grupo y cómo sumarse.

## 2. Quién hace qué

- **Quien participa** sigue la actividad actual y, si hay turnos, pide o cede la palabra.
- **Quien facilita** prepara los pasos, cambia el foco, pausa y cierra.
- **La proyección** orienta sobre el paso actual sin copiar la consola de gestión.

## 3. Anatomía

Nombre del encuentro → paso y fase → consigna → acción disponible → próximo paso o cierre.

## 4. Comportamientos comunes propuestos

Mantener el foco común al reconectar. Anunciar el cambio sin interrumpir la escritura. Mostrar el tiempo también en texto. Pedir consentimiento antes de recoger audio. Separar proyección, participación y gestión.

## 5. Configuración

Orden, ritmo, actividades paralelas, permiso para recoger voz y cierre.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Pasos y acciones paralelas, pausa del reloj, cambio de foco y escena según herramienta. Se puede ensayar antes de abrir. | ConductionStepsService.php:22,35,102 · SharedWorkspaceService.php:78,168 · ProyeccionVivaService.php:88 · SimulacroEncuentroService.php:25,194 |
| C | Apertura, recepción, consentimiento, fila y turno. La pantalla separa controles y cuentas. El teléfono sigue el bloque actual. | SalaEnVivoService.php:71,162,174,190,234,264 · SalaEnVivoTest.php:698,933 |
| S y U | Documentos de sala en S e invitación y devolución de encuentros en U. Conducción sincronizada equivalente sin verificar. | DocumentosSala.php:21 (S) · CommunityEncounterService.php:36,60 (U) |

## 7. Brechas y siguiente paso

Si E incorpora turnos de voz, adoptar la confirmación de C antes del primer turno y comprobar la salida al terminar.

## 8. Decisiones que la afectan

R1, R9, R16, R18.
