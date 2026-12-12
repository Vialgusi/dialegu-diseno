# Mapa colaborativo

> **Borrador para revisión · 12-12-2026**
>
> **Productos** · Encuentros, Sistematízame, Cocrear, Comunidades

## 1. Para qué sirve y cuándo

Durante la exploración del territorio, la persona cuenta qué ocurre en un lugar sin tener que revelar una dirección exacta.

## 2. Quién hace qué

- **Quien participa** busca un lugar, añade el relato y revisa la ubicación que se verá.
- **Quien facilita** define categorías y revisa los lugares sensibles.
- **La proyección** muestra lugares autorizados y su lista, sin datos de contacto.

## 3. Anatomía

Consigna → búsqueda o lista → ubicación → categoría con texto → ficha → volver a la lista.

## 4. Comportamientos comunes propuestos

La lista debe funcionar sin mapa de fondo. Anunciar cuántos lugares se ven. Mantener el filtro al ir y volver. Distinguir municipio y sitio preciso. Si basta el municipio, no pedir coordenadas exactas.

## 5. Configuración

Alcance territorial, tipos, cupo, precisión visible y permiso para mostrar.

## 6. Tabla de paridad entre productos

Corte del 12-12-2026 por lectura de código. E = Encuentros y U = Comunidades en Web-Dialegu `origin/develop` (`374468289`). S = Sistematízame `origin/main` (`63133ac`). C = Cocrear `origin/espejo/develop` (`6b701e8`). Las referencias indican archivo y línea inicial. Una función similar no implica que se compartan permisos ni pantallas.

| Producto | Qué hace hoy | Código |
|---|---|---|
| E | Municipio y lugar separados, datos de contacto opcionales, publicación y lista paginada con estado y navegación anterior/siguiente. | CollaborativeMapService.php:91,168,193,215 · desk-tool-map.blade.php:16–36 |
| S | Guarda coordenadas opcionales, permite editar, ocultar, pasar a lista y buscar dirección. | EspacioMapa.php:63,110,135,155,166 |
| C | De uno a cinco tipos con color, nombre e icono. Aporte por lugar. Si falla el fondo queda la lista. | MapaColaborativoSpec.php:50,63 · mapa-colaborativo.blade.php:38,62 |
| U | Redondea las coordenadas en pasos de 0,05°. Separa marcadores y acceso al detalle exacto. Revisa lugares y arma circuitos. | CommunityPlaceService.php:83,150,317,385,413 |

## 7. Brechas y siguiente paso

En E y S separar el lugar guardado del publicado. Comprobar el resultado también en la lista y la descarga. En C verificar la precisión antes de cambiarla.

## 8. Decisiones que la afectan

R1, R7 (D3), R9, R18. Aplican los permisos del glosario.
