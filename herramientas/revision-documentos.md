# Revisión y cocreación de documentos

> **Ficha de herramienta · revisión 2 · 07-12-2026**  
> **Productos:** Web-Dialegu / Encuentros (`revisar_documento`), Web-Dialegu / Comunidades (`documentos`, en construcción desde el 07-12-2026), Cocrear (`revision_documento`), Sistematízame (`revision_documentos`, especificación aprobada el 30-11-2026). Leer y Bitácora no implementan esta herramienta general (tienen revisiones propias de libros y de transcripciones).  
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
| **Agente de IA** *(opcional)* | Piloto WebMCP (apagado por defecto) | MCP / API (apagado por defecto, solo invitadas) | Fuera de alcance (apagado) | Solo lee y prepara borradores con cuota; **nunca decide, nunca publica y nunca firma sin la persona**. |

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

*Verificada el 30-11-2026 sobre: Cocrear en `feature/integracion-2026-11` (`app/Servicios/RevisionDocumentoService.php`, `ImportarDocumentoService.php`, `ExportarDocumentoService.php`, `docs/specs/SPEC-COCREAR-R1..R6`) más R7 en Vialgusi/Cocrear#116 (abierto); Sistematízame sobre `docs/specs/SPEC-SISTEMATIZA-REVISION-DOCUMENTOS.md` (RD1 en construcción); Web-Dialegu en rama base (`RevisionDocumentoService.php`, `MatrizXlsx.php`, `desk-tool-revision.blade.php`, `ExportarRevisionController.php`, `WebMcpPilotService.php`).*

| Comportamiento / Capacidad | Cocrear (`revision_documento`, construido) | Sistematízame (`revision_documentos`, spec RD1–RD3) | Web-Dialegu / Encuentros (`revisar_documento`, construido) |
|---|---|---|---|
| **Modalidad** | B · Asíncrona por bloques | B · Asíncrona por bloques | A · En vivo sobre árbol/matriz |
| **Estado real al 30-11-2026** | Construida (R1 a R6) en la rama de integración; R7 (salidas) en Vialgusi/Cocrear#116. Aún sin producción | Especificación aprobada (RD1–RD3 en construcción) | Construida y usada en encuentros reales (sin UI para editar posturas propias ni enmiendas REV-E) |
| **Cómo entra el documento** | Pegar texto (sintaxis Markdown básica) o **importar `.docx`** con comentarios y control de cambios | Vacío, pegar texto o **subir `.md`** (≤ 1 MB). Sin `.docx` | **Importar `.xlsx`** reconstruyendo jerarquía desde celdas combinadas |
| **Unidad de revisión** | 7 tipos de bloque (`titulo`, `parrafo`, `lista`, `cita`, `nota`; `tabla` e `imagen` solo comentables) | 6 tipos de bloque (`titulo`, `parrafo`, `lista`, `cita`, `nota`, `tabla`). Sin `imagen` | Nodos de árbol multinivel (ej. Eje › Programa › Proyecto) + campo `target_element` |
| **Edición directa de la responsable** | Sí (sus propuestas se aplican al instante y quedan en historial) | Sí (crea versión nueva e historial) | No edita el texto en vivo (solo corrección administrativa con marca de revisión) |
| **Propuestas con diff palabra a palabra** | ✓ (`editar`, `insertar`, `borrar`, `mover`; `DiferenciaTexto`) | ✓ (`editar`, `insertar`, `borrar`, `mover`, desde referencia de Cocrear) | ✗ (usa posturas: `acuerdo`, `ajustar`, `falta`, `pregunta` o 2–4 propias; enmiendas diferidas a REV-E) |
| **Propuestas desfasadas** | Condición calculada (`base_version < version_actual`); permite aceptar solo con confirmación explícita (`409` sin check) + recomposición de Word | Estado explícito `desfasada` («por revisar sobre el texto nuevo»); bloquea aceptación | No aplica (una postura por persona y parte, reemplazable) |
| **Comentarios en hilo y ancla a fragmento** | ✓ Hilos + ancla `{desde, hasta, cita, version}` | ✓ Hilos + ancla `{desde, hasta}` + selección de texto en lector | Comentario plano por postura/parte (sin hilos ni fragmentos) |
| **Estados del comentario** | `abierto` / `resuelto` (+ `borrador` si es de agente). **Brecha:** adoptar `incorporado` / `descartado` (ver glosario) | `abierto` / `incorporado` / `descartado` | Sin estado de resolución (solo moderación ocultar/mostrar) |
| **Rondas y versiones congeladas** | ✓ Una ronda abierta a la vez; cierre congela instantánea; ver y comparar versiones | ✓ Una ronda abierta a la vez; cierre congela JSON; ver y comparar; exigir cierre antes de `validado` | ✗ (sesión única en vivo; dos rondas previstas a futuro) |
| **Control de acceso e invitaciones** | Visibilidad `por_invitacion`, enlace firmado 14 días, solo Google; 404 sin acceso | `ProcesoPolicy` + lista de personas del documento (solo espacios de proceso); 404 sin acceso | Acceso del encuentro (alias/enlace/PIN/Google) |
| **Anonimato** | Activo por defecto («Evaluación 1, 2…»); responsable ve todo | Activo por defecto («Revisora 1, 2…»); responsable ve todo | Siempre anónimo para grupo, proyección y reporte («Una persona del grupo»); facilitación ve nombre si `show_in_muro` |
| **Anti-anclaje (ver grupo tras responder)** | ✗ (lectura abierta entre participantes del documento) | ✗ | ✓ Oculta resultado del grupo hasta que la persona responda esa parte |
| **Conducción en vivo y proyección** | ✗ | ✗ | ✓ «Clasificación» por cambios pedidos, «Llevar al grupo» y Proyección Viva |
| **Agentes de IA / MCP** | ✓ R6 completo (apagado por defecto, 3 herramientas MCP, cuotas 30/15 por ronda, firma en `/mis-borradores`) | ✗ Fuera de alcance explícito | ✓ Piloto WebMCP acotado (apagado por defecto, excluido de conteos humanos) |
| **Exportar `.docx` limpio** | ✓ `EscritorDocx` propio | ✓ Planificado en RD3 (`phpword` o `EscritorDocx`) | ✗ |
| **Exportar informe de trazabilidad** | ✓ HTML imprimible y `.docx` (por ronda, anónimo por defecto) | ✓ Planificado en RD3 (HTML imprimible y `.docx`, respeta anonimato) | Reporte interno en pantalla + **CSV anónimo** por parte (`revision.csv`) |
| **Exportar `.md` y PDF diagramado** | ✓ En R7 (Vialgusi/Cocrear#116): `.md` o `.zip` con imágenes y versión diagramada para imprimir a PDF, probada en Edge al 100 % | ✓ Planificados en RD3 (`.md` + versión diagramada para imprimir a PDF en Chrome/Edge) | ✗ |

### Comunidades de Web-Dialegu (revisión 2, 07-12-2026)

La persona pidió llevar la modalidad B a la Comunidad de Memoria para revisar, en comunidad, la guía «Hagamos memoria» y la estrategia «Sembrando cuidado». Es un **port** de Sistematízame (misma lógica de dominio), con estas diferencias deliberadas:

| Aspecto | Comunidades | Por qué |
|---|---|---|
| Encendido | Por comunidad, desde «Gestión» (`settings_json.documentos.enabled`), apagado por defecto | Cada comunidad decide si revisa documentos |
| Roles | Coordinación = responsable; facilitación = coautoría; miembros activos = revisión; observadores = solo lectura | Reusa los roles de `CommunityMember` |
| Alcance de la revisión | `comunidad` (todos los miembros activos, por defecto) o `lista` (invitadas una a una) | En una comunidad la revisión es colectiva; los documentos sensibles pueden acotarse |
| Seudónimo | «Persona 1, 2…» | Vocabulario de comunidad, no de evaluación |
| Ciclo visible | Línea «Leer · Comentar y proponer · Decidir · Nueva versión», fecha de cierre opcional por ronda y tarjeta en «Hoy» | La persona pidió que la revisión funcione como un ciclo |
| Salidas | `.md`, versión imprimible y trazabilidad; sin `.docx` | Primera entrega acotada |

## 6. Brechas prioritarias y siguiente paso
1. **Vocabulario común (decidido el 30-11-2026, ver [GLOSARIO](../GLOSARIO.md)):** comentarios `abierto / incorporado / descartado`; opción `coautoria_decide`; código de rol `revision`. Sistematízame lo usa desde RD1. **Cocrear lo adopta en su próxima entrega** de revisión (hoy `resuelto` y `coautoria_acepta`). Una propuesta desfasada nunca se acepta a ciegas: Sistematízame la bloquea y Cocrear exige confirmación mostrando el diff contra el texto actual; las dos cumplen la norma.
2. **Una sola forma de imprimir:** R7 de Cocrear (Vialgusi/Cocrear#116) es la referencia de la versión diagramada para Sistematízame RD3. Las lecciones de impresión en Chrome y Edge pasan a una hoja común `impresion.css` en este paquete (horizonte 2).
3. **Respetar la frontera con Encuentros:** no forzar que `revisar_documento` de Encuentros incorpore edición de párrafos ni que Cocrear/Sistematízame adopten el árbol de Excel. Si Encuentros algún día implementa enmiendas (`REV-E`), deberá reutilizar las marcas accesibles de diff (subrayado + tachado) y el vocabulario de decisión de esta ficha.
