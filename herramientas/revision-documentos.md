# Revisión y cocreación de documentos

> **Ficha de herramienta · revisión 2 · 07-12-2026**  
> **Productos** · Encuentros en vivo, Comunidades, Sistematízame y Cocrear por bloques.
> **Principio clave:** existen **dos modalidades sanas** bajo esta familia. No se mezclan en una sola pantalla, pero comparten reglas de privacidad, trazabilidad y vocabulario cuando se tocan.

## 1. Para qué sirve y sus dos modalidades sanas

Permite que un grupo revise un documento sin multiplicar archivos de Word ni perder quién pidió qué y por qué se decidió cada cambio.

| Modalidad | Cuándo se usa | Qué hace la persona | Productos |
|---|---|---|---|
| **A · Revisión en vivo sobre árbol o matriz** | Encuentro sincrónico de 20–45 minutos, sobre todo desde el celular, ante un plan, matriz o reglamento ya estructurado. | Lee parte por parte y elige una postura breve con motivo; no reescribe párrafos. Quien facilita conduce hacia donde hay desacuerdo. | **Encuentros (Web-Dialegu)** |
| **B · Revisión y cocreación asíncrona por bloques** | Procesos de días o semanas sobre manuscritos, planes o informes en prosa (con rondas, historial y entregas en Word/PDF). | Lee el documento por secciones, comenta fragmentos y propone cambios de texto con diferencia palabra por palabra; la responsable decide cada propuesta y congela rondas. | **Cocrear**, **Sistematízame** y **Comunidades (Web-Dialegu)** |

**Momento del viaje:** *validar y mejorar juntos lo escrito* (en Encuentros, durante el encuentro; en Cocrear y Sistematízame, en la fase de revisión y validación).

## 2. Quién hace qué (mapa de roles)

| Rol canónico del Referente | Encuentros (Mod. A) | Cocrear (Mod. B) | Sistematízame (Mod. B) | Qué puede hacer |
|---|---|---|---|---|
| **Responsable / Facilitación** | Facilitador del encuentro | `facilita` (Responsable) | Responsable (`ProcesoPolicy::esResponsable` + designadas) | Prepara/importa, configura opciones, ve identidades reales, conduce o decide propuestas, abre/cierra rondas y exporta. |
| **Coautoría** *(solo Mod. B)* | — | `coautoria` | Coautoría (equipo del proceso o lista acotada) | Lee, comenta y propone cambios; decide solo si el documento activa la opción explícita (`coautoria_decide` / `coautoria_acepta`). |
| **Revisión / Participante** | Participante | `evaluacion` (comenta y propone) y `participa` (solo comenta) | Revisión (invitadas una a una al documento) | Lee y aporta según su modalidad; no decide ni exporta. En Mod. B con anonimato aparece con seudónimo estable. |
| **Agente de IA** *(opcional)* | Piloto WebMCP (apagado por defecto) | MCP / API (apagado por defecto, solo invitadas) | Agente de documento sin verificar | Solo lee y prepara borradores con cuota; **nunca decide, nunca publica y nunca firma sin la persona**. |

## 3. Viaje y anatomía mínima

- **Modalidad A (Encuentros):** Índice/mapa de secciones → Hoja guiada («Parte X de N», texto + contexto heredado de niveles superiores) → Selector de postura en radio accesible + motivo → «Guardar y seguir» → Revelado del grupo solo después de responder (anti-anclaje). En facilitación: vista «Clasificación» ordenada por cambios pedidos + «Llevar al grupo» / «Soltar parte».
- **Modalidad B (Cocrear y Sistematízame):** Lista de documentos (estado, ronda, pendientes) → Lector con índice lateral (desplegable en móvil) → Bloques ordenados (título, párrafo, lista, cita, nota, tabla, imagen) con contador de comentarios/propuestas → Panel de conversación y propuestas por bloque (diff palabra por palabra) → Tablero de la responsable (pendientes por sección, personas, opciones, rondas, comparación de versiones y exportaciones).

## 4. Comportamientos comunes, vocabulario y estados (norma)

| Aspecto | Regla común del Referente |
|---|---|
| **Privacidad estricta** | El documento nunca es público ni indexable (`Cache-Control: private, no-store`, `X-Robots-Tag: noindex`). Quien no tiene acceso recibe **404** (no 403), para no confirmar que el documento existe. |
| **Anonimato por defecto** | En Mod. A las respuestas son anónimas para el grupo, proyección y reporte («Una persona del grupo»). En Mod. B la revisión es anónima por defecto con seudónimo estable por documento; solo la responsable ve todos los nombres y nunca se muestran correos. |
| **Trazabilidad inmutable** | Ningún texto se sobreescribe en silencio. Toda aceptación crea una versión nueva del bloque con autoría, fecha y motivo; las rondas cerradas congelan una instantánea consultable y comparable. |
| **Propuestas desfasadas** | Ninguna propuesta creada sobre una versión vieja del bloque puede aplicarse a ciegas: el sistema detecta que el texto cambió y muestra el diff contra la versión actual. |
| **Vocabulario de la Mod. B (ver [GLOSARIO](../GLOSARIO.md))** | **Propuestas:** `borrador` (si hay agentes) · `pendiente` · `aceptada` · `rechazada` · `retirada` · marca visual `por revisar sobre el texto nuevo` (`desfasada`). **Comentarios:** unificar en **`abierto` · `incorporado` · `descartado`** (más explicativo que «resuelto» para quien participa, coherente con la Colectigencia). |
| **Accesibilidad** | El diff nunca depende solo del color: lo agregado va **subrayado** y lo quitado **tachado**, con marcas textuales en Word (`[+ …]` / `[− …]`). Foco de 3 px, áreas táctiles de 44 px, `<label>` asociados, avisos `aria-live`, sin `innerHTML` con datos de usuario, verificable en 375 y 1440 px. |

## 5. Tabla de paridad entre Cocrear, Sistematízame y Web-Dialegu

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Comportamiento | Cocrear | Sistematízame | Encuentros |
|---|---|---|---|
| Modalidad y unidad | B · Bloques, propuesta y ancla. Importa Word. | B · Bloques, edición directa, propuesta e hilo con ancla. Lector de Markdown. | A · Árbol y matriz. Posturas configurables, parte y elemento de destino. |
| Si cambia el original | Compara la versión base. Si no puede recomponer Word, exige confirmación. | Marca la propuesta desfasada y exige estado pendiente para decidir. | Se responde sobre una parte del árbol. No corresponde aceptar un cambio de prosa. |
| Comentarios | `abierto` o `resuelto`. | `abierto`, `incorporado` o `descartado`. Exige motivo al resolver. | Motivo junto a la postura. |
| Rondas y versiones | Abre, cierra y compara. | Cierre, comparación y validación sin ronda abierta. | La sala enfoca una parte y presenta recuentos. |
| Autoridad | `evaluacion` propone. Coautoría usa `coautoria_acepta`. | Anonimato inicial y `coautoria_decide` desactivada al crear. Solo la responsable exporta. | Permiso del encuentro y reporte anónimo por parte. |
| Agentes | Cuotas, borradores, firma y descarte. | Agente de revisión sin verificar. | Piloto WebMCP con escritura limitada. Firma equivalente sin verificar. |
| Entrega | Word, Markdown, versión diagramada e informe en pantalla y Word. | Word, Markdown, versión diagramada y trazabilidad en pantalla y Word. Descarga por ronda comprobada en código de prueba. | Reporte y CSV por parte protegido frente a fórmulas. |
| Código | `RevisionDocumentoService.php:38,205,261–285,391,440–480,522–616,672`, `ImportarDocumentoService.php`, `ExportarDocumentoService.php:27–56,514,645` | `DocumentosProceso.php:36,70–139,189–257,351`, `LectorMarkdown.php`, `ExportarDocumentoProceso.php:24`, `DocumentosExportarTest.php:90,216,275` | `RevisionDocumentoService.php:45,202,360,476,563–629`, `ProyeccionVivaService.php:114`, `WebMcpPilotService.php:170–185`, `ExportarRevisionController.php:32–43` |

### Comunidades de Web-Dialegu

Modalidad B. Ver `AccesoDocumentoComunidad.php:43–44,90–133`, `CommunityDocumentService.php:37,220–259,273,334,481,631` y `CommunityDocumentExportController.php:17–45`. Al resolver también distingue incorporación y descarte.

| Aspecto | Comunidades | Por qué |
|---|---|---|
| Encendido | Por comunidad, desde «Gestión» (`settings_json.documentos.enabled`), apagado por defecto | Cada comunidad decide si revisa documentos |
| Roles | Coordinación = responsable; facilitación = coautoría; miembros activos = revisión; observadores = solo lectura | Reusa los roles de `CommunityMember` |
| Alcance de la revisión | `comunidad` (todos los miembros activos, por defecto) o `lista` (invitadas una a una) | En una comunidad la revisión es colectiva; los documentos sensibles pueden acotarse |
| Seudónimo | «Persona 1, 2…» | Vocabulario de comunidad, no de evaluación |
| Ciclo visible | Línea «Leer · Comentar y proponer · Decidir · Nueva versión», fecha de cierre opcional por ronda y tarjeta en «Hoy» | El grupo puede retomar la ronda en curso |
| Salidas | `.md`, versión imprimible y trazabilidad; sin `.docx` | Primera entrega acotada |

## 6. Brechas prioritarias y siguiente paso
1. **Vocabulario común (decidido el 30-11-2026, ver [GLOSARIO](../GLOSARIO.md)):** comentarios `abierto / incorporado / descartado`; opción `coautoria_decide`; código de rol `revision`. Sistematízame lo usa desde RD1. Queda pendiente en Cocrear de revisión (hoy `resuelto` y `coautoria_acepta`). Una propuesta desfasada nunca se acepta a ciegas: Sistematízame la bloquea y Cocrear pide confirmación cuando no puede recomponer los cambios de Word; las dos cumplen la norma.
2. **Comparar las dos salidas diagramadas.** Ya existen en S y C. Revisar saltos, marcas de edición y anonimato con la misma ronda antes de compartir estilos.
3. **Respetar la frontera con Encuentros:** no forzar que `revisar_documento` de Encuentros incorpore edición de párrafos ni que Cocrear/Sistematízame adopten el árbol de Excel. Si Encuentros algún día implementa enmiendas (`REV-E`), deberá reutilizar las marcas accesibles de diff (subrayado + tachado) y el vocabulario de decisión de esta ficha.
