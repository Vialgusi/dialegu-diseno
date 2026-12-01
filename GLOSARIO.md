# Glosario común de Dialegu

Son las palabras que usan todos los productos para nombrar los mismos roles, estados y reglas. Si una especificación necesita otra palabra, lo dice en su bloque «Ficha del Referente» y lo aprueba la persona dueña antes de programar.

Cada término tiene un **código**, el que va en el programa, y una **etiqueta**, la que lee la persona. Las etiquetas se escriben en español sencillo. El significado de un color o de un ícono siempre va también escrito.

## 1. Roles de las personas

| Código | Etiqueta | Quién es | Dónde se usa |
|---|---|---|---|
| `responsable` | Responsable | Prepara la actividad o el documento, decide y exporta. Ve todas las identidades | Revisión de documentos, procesos |
| `facilita` | Quien facilita | Conduce un encuentro o un espacio en vivo: abre, cierra, proyecta y modera | Encuentros, Cocrear, herramientas en sala |
| `equipo` | Equipo | Las personas que acompañan un proceso junto a la responsable | Procesos de Sistematízame |
| `coautoria` | Coautoría | Escribe con la responsable: comenta y propone cambios. Decide solo si el documento lo permite (`coautoria_decide`) | Revisión de documentos |
| `revision` | Revisión | Persona invitada a leer y retroalimentar un documento: comenta y propone, no decide. Con anonimato se muestra como «Revisora 1, 2…» | Revisión de documentos |
| `participa` | Participante | Aporta en un encuentro, un proceso o una herramienta | Todos |
| `agente` | Agente | Un programa de IA que prepara borradores para una persona. Nunca decide ni publica | Cocrear y donde se active |

**Diferencias declaradas:**
- En manuscritos académicos, Cocrear puede mostrar el rol `revision` con la etiqueta «Evaluación», porque así se llama en la revisión por pares. El código y las reglas son los mismos.
- Encuentros conserva sus roles de serie y de encuentro (`encounter_facilitator`, `series_facilitator`) en el código, pero en pantalla dice «Quien facilita».

## 2. Estados

| Objeto | Estados (código) | Qué significa cada uno |
|---|---|---|
| **Comentario** | `abierto` · `incorporado` · `descartado` | Abierto: espera respuesta. Incorporado: se tuvo en cuenta en el texto. Descartado: no se incorporó, y siempre dice por qué |
| **Propuesta de cambio** | `borrador` · `pendiente` · `aceptada` · `rechazada` · `retirada` · `desfasada` | Un `borrador` es de un agente y espera la firma de su persona. Una propuesta `desfasada` se hizo sobre un texto que ya cambió: se muestra como «por revisar sobre el texto nuevo» |
| **Documento** | `borrador` · `en_revision` · `validado` · `archivado` | `en_revision` mientras hay una ronda abierta. `validado` exige que no haya ronda abierta |
| **Aporte** (muro, galería, línea) | `publicado` · `retirado` · `oculto` | `retirado`: la persona autora lo quitó y puede volver a publicarlo. `oculto`: lo quitó quien modera. Nada se borra en silencio |
| **Permiso de una imagen o pieza** | `solo_grupo` · `publicable` | Lo declara quien la sube. Sin `publicable`, nunca sale del grupo |

Decisión del 30-11-2026: los comentarios usan `abierto · incorporado · descartado` en todo el ecosistema, como el plan de Sistematízame. Cocrear, que hoy usa `resuelto`, lo adopta en su próxima entrega de revisión.

## 3. Palabras de la Colectigencia

| Palabra | Qué es |
|---|---|
| **Aporte** | Lo que una persona deja en una herramienta: una tarjeta, un hito, una ficha |
| **Mirada** | Un comentario breve sobre una obra o una ficha de otra persona, con ancla opcional en la imagen |
| **Cartulina** | El color de una tarjeta en el modo mesa: verde, amarilla, azul o roja. Solo esas cuatro |
| **Ronda** | Un tiempo de revisión con nombre que, al cerrarse, congela una versión del documento |
| **Versión** | Una foto del documento o de un bloque que ya no cambia |
| **Ficha** | La descripción común de una herramienta en `herramientas/`, con su tabla de paridad |
| **Paridad** | Qué tiene hoy cada producto de una misma herramienta, verificado en el código |

## 4. Reglas que valen en todos los productos

1. **Quien no tiene acceso recibe 404**, no 403, para no confirmar que algo existe. Quien tiene acceso pero no el permiso para una acción recibe 403.
2. **Lo privado no se guarda en caché ni se indexa:** `Cache-Control: private, no-store` y `X-Robots-Tag: noindex` en todo lo que muestre texto o datos de un grupo.
3. **Seudónimo estable:** con anonimato, cada persona conserva el mismo seudónimo dentro de un documento o actividad. Nunca se muestran correos.
4. **Las diferencias de texto no dependen del color:** lo agregado va subrayado, lo quitado tachado, y en Word se marca con `[+ …]` y `[− …]`.
5. **El agente propone, la persona firma.** Lo que prepara un agente queda como `borrador`, con una marca visible, hasta que su persona lo firma. Queda registrado quién firmó.
6. **Exportar protege a las personas.** Los CSV anónimos omiten nombres y se protegen contra fórmulas de Excel (un valor que empieza por `=`, `+`, `-` o `@` se antepone con `'`). Los archivos llevan `nosniff` y nombres saneados.
7. **Nada se borra en silencio.** Retirar, ocultar y descartar dejan registro y se pueden revertir. Borrar de verdad es una acción aparte y explícita.
