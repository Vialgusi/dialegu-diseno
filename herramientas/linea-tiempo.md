# Línea de tiempo

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame, Cocrear, Comunidades

## 1. Para qué sirve y cuándo

Al reconstruir una historia, cada persona ubica lo que recuerda y descubre qué falta por contar.

## 2. Quién hace qué

- **Quien participa** propone un hito, revisa la fecha y elige qué comparte.
- **Quien facilita** define el período, organiza los hitos y abre la conversación sobre los vacíos.
- **La proyección** recorre solo los hitos compartidos, con su fecha y su contexto.

## 3. Anatomía

Pregunta → período → carriles con nombre → hito y fuente → lista cronológica → volver al hito.

## 4. Comportamientos comunes propuestos

Aceptar el año sin inventar día ni mes. Distinguir «Mi línea» de «Nuestra línea» cuando se trabaje primero en privado. Mantener los mismos resultados al cambiar a lista. Anunciar el período y devolver el foco al año al editar.

## 5. Configuración

Años, carriles, cupo, fotos, apertura y quién puede comentar o priorizar.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Hasta diez hitos, inicio y fin, medio y crédito. En modo individual se comparte y se puede dejar de compartir. El lector anuncia el período. | CollaborativeTimelineService.php:135,216,252,480 · desk-tool-timeline.blade.php:21 · CollaborativeTimelineServiceTest.php:190 |
| S | Proyecto y territorio, comentarios, fotos y prioridad. Lista equivalente y vacíos de seis meses. Al retirar, guarda estado oculto y marca de retiro. | LineaTiempo.php:36,45,143,169 · EspacioLineaTiempo.php:204,288 · LineaTiempoTest.php:122,201 |
| C | De uno a tres carriles, hasta seis períodos. Vuelve al año después de editar o retirar. El cupo incluye borradores. | LineaTiempoSpec.php:48 · LineaTiempoTest.php:21,49 |
| U | Aprueba, oculta y retira eventos. Agrupa por décadas. No se comprobó un cupo individual. | TimelineEventService.php:47,78,140,159 |

## 7. Brechas y siguiente paso

Probar en E y S la vuelta al año de C después de editar en una página posterior. Conservar el período y el foco.

## 8. Decisiones que la afectan

R1, R9, R13, R18. Ver [priorización](votacion-priorizacion.md).
