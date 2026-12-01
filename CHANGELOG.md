# Cambios

## Sin publicar · Referente Dialegu (30-11-2026)

Sin cambios en el CSS ni en las fuentes: no exige actualizar el paquete en los productos.

- El repositorio pasa a ser el **Referente Dialegu**, con cuatro capas: norma, glosario, fichas de herramientas y estilos.
- **`norma/`**: `SISTEMA-DISENO-DIALEGU.md` y `MANUAL-EXPERIENCIA-INTERFAZ-DIALEGU.md` se trasladan desde Web-Dialegu, que deja un enlace.
- **`GLOSARIO.md`**: roles, estados y reglas comunes. Los comentarios usan `abierto · incorporado · descartado` en todo el ecosistema.
- **Fichas nuevas**: revisión y cocreación de documentos, muro de aportes y galería, con su tabla de paridad verificada el 30-11-2026.
- **La regla**: ninguna herramienta compartida pasa a especificación sin citar su ficha.

## 0.7.0 · 25-09-2026

- **`fuentes-sistematiza.css`** (opcional): Atkinson Hyperlegible 400 y 700, redonda y cursiva, para la interfaz de Sistematízame (decisión D14). Con ella Sistematízame sale de Google Fonts.
- **Muro de aportes en el modo mesa**: `.muro` (la superficie) y `.nota` con `.nota-rotulo`, `.nota-texto`, `.nota-firma` y `.nota-accion`. Viene del muro de la mesa de trabajo de Encuentros. Color por cartulina con `.nota--verde|amarilla|azul|roja` y `.nota--oculta` para lo que solo ve quien facilita. Variantes `.muro--ordenado` (sin giro) y `.muro--proyeccion` (letra para leer a distancia).
- Nuevo par verificado: tinta suave sobre hoja (nota oculta).
- Corrige la mesa de noche: los títulos de la mesa toman su tinta (antes podía ganar el color de título del producto, oscuro sobre oscuro) y el filtro activo ya no usa fondo blanco fijo.

## 0.6.0 · 25-09-2026

- **Fraunces variable** (tamaño óptico 9–144 y peso 100–900), fiel a como la servía Google Fonts: SOFT y WONK en 0, mismos anchos verificados en tres puntos del diseño. La 0.5.0 servía la versión fija para texto pequeño en todos los tamaños, lo que engrosaba los títulos grandes. Una sola cara cubre del 100 al 900, incluidos el 800 y el 900 que usa Leer.
- **`fuentes-leer.css`** (opcional): EB Garamond variable, redonda y cursiva, peso 400–800, para la lectura larga del tema de Leer.
- Presupuesto propio para fuentes variables en `scripts/verificar.py`.

## 0.5.0 · 25-09-2026

- Pesos y estilos que usa la mesa de Encuentros: Instrument Sans 500, Fraunces 700, Shantell Sans 500 y cursiva 400. Declarar un peso no cuesta: el navegador solo lo descarga si alguna letra lo usa.
- `fuentes.css` se genera desde `scripts/fuentes.py`, con familia, peso y estilo de cada cara.

## 0.4.0 · 25-09-2026

- **Dialegu Escolar adoptada** como fuente de diálogo en todas las superficies de diálogo (decisión D12).
- **Cartulina de cuatro colores adoptada** con su tinta (decisión D3).
- Fuentes en dos recortes con `unicode-range`: latino (siempre) y extendido (lenguas indígenas escritas en latín: ẽ ĩ ũ ỹ, ā ō, ɨ), que solo se descarga cuando la página lo usa. Agrega signos matemáticos (≥ ≤ ≠ ∞ √).
- La mano cae en Dialegu Escolar cuando a Shantell le falta un glifo (por ejemplo la ɨ), así se conserva la «a» escolar.
- Mesa de noche (`.mesa--noche`) para proyectar en salas oscuras, con foco claro. Las cartulinas conservan su color y su tinta.
- Token `--mesa-foco`, separado de la tinta.
- Integración continua: contraste y peso en cada cambio, y comprobación de que la etiqueta coincide con la versión.

## 0.3.0 · 25-09-2026 · propuesta

- Primera versión del paquete: fuentes autoalojadas, núcleo, modo mesa y catálogo vivo.
