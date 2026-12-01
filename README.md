# Referente Dialegu · `@dialegu/diseno`

**El Referente Dialegu es el lugar único donde cada herramienta compartida tiene su ficha (para qué sirve, cómo se recorre, roles, estados y paridad), junto al glosario común, la norma de diseño y los estilos base que usan todos los productos.**

Vale para los cinco productos: dialegu.com (Encuentros y la Mesa), Sistematízame, Leer Dialegu, Cocrear y Bitácora. Cada producto conserva su repositorio, su tema y su ritmo. Lo que comparten se decide aquí.

| Capa | Dónde | Para qué |
|---|---|---|
| 1. Norma de diseño y experiencia | [`norma/`](norma/) | Los principios, los tokens y el registro de decisiones (R y D), con sus motivos |
| 2. Glosario común | [`GLOSARIO.md`](GLOSARIO.md) | Los mismos nombres de roles, estados y reglas en todos los productos |
| 3. Fichas de herramientas | [`herramientas/`](herramientas/) | Una ficha por herramienta compartida, con su tabla de paridad verificada en el código |
| 4. Estilos y fuentes | `nucleo/`, `mesa/`, `fuentes/` | El paquete que instalan los productos (abajo) |

## La regla

> **Ninguna herramienta compartida, nueva o con un cambio de comportamiento, pasa a especificación sin citar su ficha y sin declarar qué diferencias adopta.**

En la práctica:
- **Especificación.** Toda especificación empieza con el bloque «Ficha del Referente»: qué ficha sigue (o la ficha nueva que adjunta) y qué diferencias deliberadas adopta. Si cambia el vocabulario del glosario, lo aprueba la persona dueña antes de programar.
- **Implementación.** Codex, Neon y cualquier agente leen la ficha citada como parte del encargo. No la cambian por su cuenta: si la realidad técnica choca con ella, lo dicen en el PR.
- **Revisión.** Un PR que toca una herramienta compartida no queda listo hasta que su producto se actualiza en la tabla de paridad, o hasta que la brecha queda anotada.
- **Quién lo cuida.** Claude es el custodio operativo: consulta la ficha al especificar y la actualiza al revisar. La persona dueña aprueba el vocabulario y las decisiones nuevas.

Cada repositorio de producto enlaza este Referente en su `AGENTS.md`.

## Qué no va aquí

El repositorio es **público**. No lleva datos de personas, de clientes ni de procesos, ni secretos. Las fichas nombran herramientas y archivos de código, no a quienes las usan.

---

## El paquete de estilos

La norma visual está en [`norma/SISTEMA-DISENO-DIALEGU.md`](norma/SISTEMA-DISENO-DIALEGU.md). Este paquete es su implementación. Toda decisión se justifica desde el viaje de la persona: llegar, entender, aportar, ver que llegó, leer a los demás y volver.

## Qué trae

| Archivo | Qué es |
|---|---|
| `fuentes/fuentes.css` + `*.woff2` | Fuentes autoalojadas, sin Google Fonts. Dos recortes por fuente: latino (siempre) y extendido (lenguas indígenas escritas en latín), que solo se descarga si la página lo usa |
| `nucleo/nucleo.css` | Tokens `--dlg-*`: papeles tipográficos, estados, foco, radios, área mínima; foco visible y movimiento reducido |
| `mesa/mesa.css` | Modo mesa: papel, cartulina Bristol de cuatro colores con su tinta, mesa de noche y los objetos para aportar (hoja, filtros, postit, aviso, muro tipo corcho, muro de aportes con `.muro` y `.nota`) |
| `catalogo/index.html` | El sistema funcionando, para revisar y decidir |
| `herramientas/` | Una ficha por herramienta compartida (muro de presentación, próximamente muro de aportes y galería), con su tabla de paridad entre productos. No se publica como código: orienta el diseño |

**Tipografía de diálogo:** en toda superficie donde se lee en común, se conversa o se cocrea, la interfaz usa **Dialegu Escolar** (la «a» escolar, cifras del mismo ancho) y lo que escribe una persona va en **Shantell Sans**, como una tarjeta de Metaplan. Una superficie de diálogo en español descarga unos 87 KB de fuentes.

## Cómo se instala

Como dependencia de Git con versión etiquetada. `npm` fija el commit exacto en `package-lock.json` y verifica su integridad.

```json
"dependencies": {
  "@dialegu/diseno": "github:Vialgusi/dialegu-diseno#semver:^0.7.0"
}
```

Para actualizar: `npm update @dialegu/diseno`.

## Cómo se usa

En el CSS de entrada (Vite resuelve y copia las fuentes):

```css
@import '@dialegu/diseno/fuentes.css';
@import '@dialegu/diseno/fuentes-leer.css'; /* solo Leer: EB Garamond */
@import '@dialegu/diseno/fuentes-sistematiza.css'; /* solo Sistematízame: Atkinson Hyperlegible */
@import '@dialegu/diseno/nucleo.css';
@import '@dialegu/diseno/mesa.css';   /* solo en rutas con superficie de diálogo */
@import './tema.css';                 /* los valores del tema del producto */
```

- La mesa se aplica con la clase `.mesa` en su contenedor, y `.mesa--noche` para proyectar en salas oscuras.
- Cada cartulina: `.cartulina--verde`, `--amarilla`, `--azul`, `--roja`. El significado de cada color lo decide el producto, y siempre va escrito.
- Tailwind v4: exponer los tokens en `@theme` apuntando a `var(--dlg-*)`. Tailwind v3: en `tailwind.config.js`, por ejemplo `colors: { dlg: { error: 'var(--dlg-error)' } }`.

**Símbolos que las fuentes no tienen:** «＋» ancho, ①, ❶, ℹ, ⟳. Se dibujan con otra fuente del sistema. Usar «+» común o íconos en SVG.

## Cómo se cambia

- Los archivos del paquete no se editan dentro de un producto. Lo propio va en el tema.
- `python scripts/verificar.py` comprueba contraste (día y noche) y peso. Corre en cada cambio en GitHub Actions.
- `python scripts/fuentes.py <carpeta con los TTF>` reconstruye las fuentes y sus recortes. `fuentes.css` se genera: no se edita a mano.
- Versiones: **mayor** si se renombra o retira un token o cambia un estado; **menor** si se agrega; **parche** si se corrige sin efecto. La etiqueta `vX.Y.Z` debe coincidir con `package.json`.

## Fuentes y licencias

Todas bajo SIL Open Font License 1.1 (`fuentes/licencias/`). **Dialegu Escolar** deriva de Andika (SIL International): la OFL reserva el nombre «Andika» para la fuente sin modificar y el recorte es una modificación, así que se renombró. Conserva el aviso de copyright y la licencia.
