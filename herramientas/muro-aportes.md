# Muro de aportes

> **Ficha de herramienta · revisión 1 · 30-11-2026**  
> **Productos:** Web-Dialegu / Encuentros (`muro_aportes`), Sistematízame (`muro_aportes`), Cocrear (`muro_aportes`) y Leer Dialegu (Aportes y Observador en colecciones/libros). Bitácora no la tiene.  
> **Decisiones previas:** R1, R2, R5, R7, R11, R12, R13, R14 (`norma/SISTEMA-DISENO-DIALEGU.md`, registro de decisiones).

## 1. Para qué sirve
Recoge ideas, preguntas, aprendizajes o reacciones breves de un grupo en formato de tarjetas de cartulina (herencia del Metaplan) para que todas las voces queden visibles al mismo nivel y el conjunto se pueda leer, filtrar y proyectar.

**Momento del viaje:** *aportar sin fricción y leer a los demás*.

## 2. Quién hace qué
- **Quien participa:** escribe su aporte en un solo gesto (elegir pregunta/tipo si aplica, escribir, enviar), ve al instante que llegó, puede editar o retirar el suyo, y recorre el muro con búsqueda y filtros.
- **Quien facilita / equipo:** define las preguntas y sus colores de cartulina, configura si la autoría es visible u oculta, modera (oculta sin borrar), proyecta en sala y (en procesos de campo) puede registrar voces recogidas en papel con consentimiento.
- **Proyección:** muestra solo las cartulinas legibles a distancia, de día o de noche (`.mesa--noche`), excluyendo siempre todo lo oculto o retirado.

## 3. Anatomía y comportamientos comunes (norma)
1. **Superficie en modo mesa (`.mesa`):** papel `#F7F1E8`, tipografía de diálogo (`Dialegu Escolar`) para botones/filtros/contadores y letra manuscrita (`Shantell Sans`) para lo escrito por personas.
2. **Solo 4 cartulinas Bristol autorizadas:** verde, amarilla, azul y roja, cada una con su tinta AA verificada (`@dialegu/diseno/mesa.css:27-35`). **El significado siempre va escrito**, nunca solo por color.
3. **Lectura y recorrido:** «Leer completo» medido solo si el texto se corta, búsqueda sin tildes ni mayúsculas, filtro por pregunta/color y opción «Ordenar» (endereza el giro leve de las tarjetas para leer seguido).
4. **Retiro reversible (R13):** retirar el propio aporte lo oculta (no lo destruye), solo su autoría puede volver a publicarlo y nunca aparece en proyección ni en vistas públicas.
5. **Autoría configurable (R14):** visible u oculta al grupo según actividad; lo oculto a la sala sigue visible solo para moderación/facilitación.
6. **Privacidad en exportación:** las exportaciones de síntesis/análisis omiten datos personales cuando el muro es anónimo o de proceso abierto.
7. **Accesibilidad:** contraste AA en las 4 cartulinas, foco en tinta `#1F3A5F` (3 px con separación de 3 px), áreas táctiles ≥ 44 px, navegación por teclado y `prefers-reduced-motion`.

## 4. Tabla de paridad entre productos

*Verificada el 30-11-2026 en: Encuentros (`NotesDeskTool.php`, `PostitWallService.php`, `postit-tones.css`, `shared-workspace.css`), Sistematízame (`EspacioAportes.php`, `PreguntasMuroAportes.php`, `_muro-mesa.blade.php`, `ExportacionInterna.php`), Cocrear (`MuroAportesSpec.php`, `herramientas/base.blade.php`) y Leer (`CommerceController.php`, `aportes.css`, `observador.blade.php`).*

| Comportamiento | Encuentros (`muro_aportes`) | Sistematízame (`muro_aportes`) | Cocrear (`muro_aportes`) | Leer (`Aportes / Observador`) |
|---|---|---|---|---|
| **Usa `@dialegu/diseno/mesa.css`** | Parcial (solo en Proyección Viva; en la Mesa redefine hex locales) | ✓ (`v0.7.0`, `.muro` y `.nota`) | ✓ (`v0.7.0` copiado en `public/vendor/`) | ✗ (origen histórico en `aportes.css`, sin paquete instalado) |
| **Colores de cartulina** | **5** (añade `lilac` fuera de la norma) | ✓ 4 del núcleo | ✓ 4 del núcleo | 3 con significado fijo (*Funciona*, *Mejorar*, *Sugerencia*) |
| **Número de preguntas / tipos** | 1–5 preguntas (`intents`) | 1–5 en procesos; 1–3 en sueltas y módulos | 1–6 preguntas | 3 tipos fijos + ancla opcional en página del libro |
| **Límite de texto por aporte** | Configurable / nota breve (máx. 20 notas/persona) | Hasta 2.000 caracteres | 2–280 caracteres | Nota breve con recorte a 16 líneas en observador |
| **Aporte privado antes de compartir** | ✓ (`private_optional`) + modo «por revelar» | ✓ `solo_grupo` en procesos | ✗ (público al encuentro; borradores solo vía agente) | Aprobación previa en libros; visible inmediato en colecciones |
| **Retirar propio aporte (reversible)** | ✓ Retira aporte | ✓ Oculta y solo autoría republica (R13) | Moderación por facilitación | Moderación en `/admin/retroalimentacion` |
| **Autoría ocultable** | ✓ (`show_in_muro`) | ✓ Configurable (R14) | ✓ (`mostrar_autoria`) | Nombre opcional / seudónimo |
| **Búsqueda sin tildes y «Ordenar»** | En revisión / parcial | ✓ | ✓ (en vistas de herramientas) | Filtros por libro, colección y tipo (sin búsqueda textual) |
| **Proyección y modo noche** | ✓ Proyección Viva (con modo noche) | ✓ Día y noche | ✓ `.mesa--noche` | ✗ (no aplica a lectura individual) |
| **Registro asistido de voces de campo** | ✗ | ✓ (en procesos, con consentimiento) | ✗ | ✗ |
| **Exportación** | ✓ JSON, CSV, TXT (`ToolRegistry`) + Reporte | ✓ CSV interno anónimo (procesos) | ✗ | ✓ JSON por comando CLI en cocreación |

## 5. Brechas prioritarias y siguiente paso
1. **Retirar el 5.º color (`lilac`) en Encuentros** o documentarlo como legado en cierre; la Mesa de Encuentros debe importar `mesa.css` desde `@dialegu/diseno` en vez de duplicar variables en `postit-tones.css` y `shared-workspace.css`.
2. **Conectar Leer con `@dialegu/diseno`:** Leer fue la madre del modo mesa, pero hoy está desconectada del paquete. Adoptar `mesa.css` alinea ambos lados sin perder el redactor flotante ni la marca fantasma propios del lector.
3. **Añadir exportación CSV/JSON en Cocrear** cuando un piloto necesite llevarse los aportes del muro fuera de la plataforma, siguiendo el formato anónimo con protección Excel de Sistematízame y Encuentros.
4. **No crear más muros sueltos dentro de Web-Dialegu:** cualquier evolución en Comunidades o Espacios debe converger hacia `.muro` y `.nota` de esta ficha.
