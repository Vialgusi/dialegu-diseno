# Agentes de IA y síntesis asistida

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame, Cocrear

## 1. Para qué sirve y cuándo

Al preparar una propuesta o resumir una conversación, la persona revisa qué se le atribuye antes de compartirlo.

## 2. Quién hace qué

- **Quien participa** lee, corrige, firma o descarta su borrador.
- **Quien facilita** autoriza la ayuda, limita usos y valida la síntesis.
- **La proyección** muestra solo lo aprobado y distingue la síntesis de las voces originales.

## 3. Anatomía

Alcance → permiso → borrador marcado → comparación → firma o descarte → registro.

## 4. Comportamientos comunes propuestos

Distinguir asistencia individual, relatoría y síntesis. El agente no decide ni publica por una persona. Verificar el acceso de nuevo al firmar. Indicar el origen en texto y anunciar el resultado. Excluir simulaciones de resultados humanos.

## 5. Configuración

Activación, lectura, herramientas, cupo por ronda, firma y destino.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| C | El muro exige borrador editable y firma. En revisión hay cuotas, firma y descarte. La relatoría directa de sala tiene una ruta distinta que requiere revisión. | MuroAportesTest.php:115 · RevisionDocumentoService.php:494,522,575,616 · RelatorService.php:87,134 |
| E | WebMCP escribe respuestas de piloto en revisión con límites de seis por actor y ronda y 36 por ejecución. La consolidación tiene acciones de compartir, descartar y validar. Firma individual equivalente sin verificar. | WebMcpPilotService.php:27,170,185 · FacilitatorControl.php:169–229 |
| S | El equipo puede generar, editar, usar o descartar una síntesis. Agente personal de documento sin verificar. | EspacioConsolidacion.php:34–70 · ConsolidacionIAService.php:24–84 |
| U | Se guarda una síntesis en el muro. Intervención de IA sin verificar. | CommunityWallService.php:366 |

## 7. Brechas y siguiente paso

Antes de abrir el piloto a personas reales, probar la firma editable de C. En C revisar si la relatoría directa admite publicación automática y bajo qué autorización.

## 8. Decisiones que la afectan

R1, R9, R18 y glosario §4.5.
