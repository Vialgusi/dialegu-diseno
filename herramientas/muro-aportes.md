# Muro de aportes

> **Ficha de herramienta · revisión 1 · 30-11-2026**  
> **Productos** · Encuentros, Sistematízame y Cocrear (`muro_aportes`), Comunidades (`CommunityWallService`) y Leer (referencia histórica).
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

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas. La columna de Leer conserva la referencia histórica del 30-11-2026 y queda **sin verificar** en este corte.

E · `AgendaBlock.php:397–412`, `PostitWallService.php:116,209,267–279`, `SharedWorkspace.php:333–370`, `ProyeccionVivaTest.php:155`. S · `EspacioAportes.php:114–177,248–285`, `PreguntasMuroAportes.php:17–24`, `HerramientasSueltasTest.php:151`, `MuroPreguntasTest.php:129–203`, `ExportacionInterna.php:159`. C · `MuroAportesSpec.php:57–76`, `CuidaAportesEncuentro.php:20–48`, `MuroAportesTest.php:86–181`, `MemoriaEncuentroService.php:284,492`.

| Comportamiento | Encuentros (`muro_aportes`) | Sistematízame (`muro_aportes`) | Cocrear (`muro_aportes`) | Leer (`Aportes / Observador`) |
|---|---|---|---|---|
| **Usa `@dialegu/diseno/mesa.css`** | Parcial (solo en Proyección Viva; en la Mesa redefine hex locales) | ✓ (`resources/css/app.css:10–11`) | ✓ (copia en `vendor`, `base.blade.php:7`) | ✗ (origen histórico en `aportes.css`, sin paquete instalado) |
| **Colores de cartulina** | **5** (añade `lilac` fuera de la norma) | ✓ 4 del núcleo | ✓ 4 del núcleo | 3 con significado fijo (*Funciona*, *Mejorar*, *Sugerencia*) |
| **Número de preguntas / tipos** | 0–5 preguntas (`intents`, `PostitWallServiceTest.php:205`) | 1–5 en procesos; 1–3 en sueltas y módulos | 1–6 preguntas | 3 tipos fijos + ancla opcional en página del libro |
| **Límite de texto por aporte** | 2–600 caracteres y 1–20 notas por persona (`AgendaBlock.php:466`) | 3–2.000 caracteres | 2–280 caracteres | Nota breve con recorte a 16 líneas en observador |
| **Aporte privado antes de compartir** | ✓ (`individual_then_share`, `PostitWallServiceTest.php:148`) + modo «por revelar» | `solo_grupo` restringe la audiencia. Borrador individual sin verificar | ✗ (público al encuentro; borradores solo vía agente) | Aprobación previa en libros; visible inmediato en colecciones |
| **Retirar propio aporte (reversible)** | No. Retirar llama a `delete()` | ✓ Oculta y solo autoría republica (R13) | Retiro propio con borrado. Solo la ocultación por moderación se restaura | Moderación en `/admin/retroalimentacion` |
| **Autoría ocultable** | Sí, `show_authors` por muro (`PostitWallServiceTest.php:132`) | ✓ Configurable (R14) | ✓ (`mostrar_autoria`) | Nombre opcional / seudónimo |
| **Búsqueda sin tildes y «Ordenar»** | Filtro por pregunta. Búsqueda y ordenación juntas sin verificar | ✓ | Ambas juntas sin verificar | Filtros por libro, colección y tipo (sin búsqueda textual) |
| **Proyección y modo noche** | Proyección Viva por carriles. Noche en la Mesa clásica sin verificar | ✓ Día y noche | ✓ `.mesa--noche` | ✗ (no aplica a lectura individual) |
| **Registro asistido de voces de campo** | Papel sin verificar | Sí, en procesos con consentimiento | Relatoría de sala. Papel sin verificar | ✗ |
| **Exportación** | Exportador genérico con autoría. Descarga desde la Mesa sin verificar | ✓ CSV interno sin columnas de identidad (procesos) | Memoria en Markdown. CSV directo sin verificar | ✓ JSON por comando CLI en cocreación |

**Comunidades** tiene preguntas, aprobación, ocultación, retiro con fecha, reacciones y síntesis. El recuento filtra aprobados sin retiro. Republicación por la propia persona sin verificar (`CommunityWallService.php:270,324–366,425`).

## 5. Brechas prioritarias y siguiente paso
1. **Recuperar el aporte propio en Encuentros y Cocrear.** Al volver a mostrar una nota moderada, respetar el retiro de quien la escribió. Ver `CancionProcesoTest.php:284–315` en S.
2. **Retirar el 5.º color (`lilac`) en Encuentros** o documentarlo como legado en cierre; la Mesa de Encuentros debe importar `mesa.css` desde `@dialegu/diseno` en vez de duplicar variables en `postit-tones.css` y `shared-workspace.css`.
3. **Verificar la conexión de Leer con `@dialegu/diseno`:** El estado actual de la integración queda sin verificar. Adoptar `mesa.css` alinea ambos lados sin perder el redactor flotante ni la marca fantasma propios del lector.
4. **Valorar la exportación CSV/JSON en Cocrear** cuando un piloto necesite llevarse los aportes del muro fuera de la plataforma, siguiendo el formato anónimo con protección Excel de Sistematízame y Encuentros.
5. **No crear más muros sueltos dentro de Web-Dialegu:** cualquier evolución en Comunidades o Espacios debe converger hacia `.muro` y `.nota` de esta ficha.
