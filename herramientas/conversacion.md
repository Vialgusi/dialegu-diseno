# Conversación guiada

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Comunidades, Sistematízame

## 1. Para qué sirve y cuándo

Mientras se escucha al grupo, cada persona contesta una pregunta o responde a otra voz sin perder el hilo.

## 2. Quién hace qué

- **Quien participa** aporta, responde o reacciona según la modalidad.
- **Quien facilita** abre una pregunta, cuida el hilo y devuelve una conclusión.
- **La proyección** lee solo intervenciones visibles y la síntesis autorizada.

## 3. Anatomía

Pregunta → hilo → respuesta o reacción → estado → conclusión.

## 4. Comportamientos comunes propuestos

Mantener visible la pregunta al responder. Identificar el mensaje al que se responde. Expresar la reacción en palabras y cantidad. Al cerrar, conservar la lectura autorizada y avisar que terminó la recepción.

## 5. Configuración

Preguntas, plazo, reacciones, moderación y alcance de la devolución.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Herramienta anterior. Admite ideas y «Me gusta». El agregador prepara su visualización. No se elige como bloque nuevo. | AgendaBlock.php:67,218 · CollaborativeConversationService.php:94,154,180 · MuroAggregatorService.php:378 |
| U | Abre, responde y cierra conversaciones. La biblioteca recoge conclusiones. | CommunityConversationService.php:16,30,49 · CommunityLibraryService.php:250 |
| S | Comentarios de hitos, con apertura y cierre. Conversación independiente sin verificar. | LineaTiempo.php:143 · EspacioLineaTiempo.php:268,277 |
| C | Comentarios de revisión por bloque. Conversación general equivalente sin verificar. | RevisionDocumentoService.php:391 |

## 7. Brechas y siguiente paso

Si se reactiva en E, llevar la conclusión de U al cierre del hilo. Conservar «Mirada» para obras y fichas.

## 8. Decisiones que la afectan

R1, R9, R13, R18.
