# Unidad 6 — Métodos de búsqueda

**Materia:** Estructura de Datos (AED-1026)
**Grupo:** S3C — Aula ED12
**Lenguaje:** Python 3

Continuación directa de la [Unidad 5](../estructura_de_datos_u5/README.md): ahí viste cómo ordenar una colección de datos. Esta unidad cierra el curso con la operación que más se beneficia de ese orden: dado un valor, ¿cómo lo encuentras de la forma más eficiente posible?

## Contenido

- [01_metodos_busqueda.md](01_metodos_busqueda.md) — 6.1 Búsqueda secuencial, 6.2 Búsqueda binaria y 6.3 Búsqueda por funciones de HASH — implementación paso a paso, salidas reales, visualización explícita de cada paso (incluida la detección de colisiones en hash), análisis de complejidad, tabla comparativa e implementaciones reales (`dict`/`set` de Python, índices B-tree y hash de bases de datos, tablas de símbolos, cachés)
- [02_practica_bisect.md](02_practica_bisect.md) — Práctica guiada paso a paso de la librería estándar `bisect`: `bisect_left`/`bisect_right` (punto de inserción), implementación real de búsqueda binaria con `bisect_left`, `insort` para mantener una lista ordenada al insertar, y conteo de duplicados — comparado en tabla contra la implementación manual de `01_metodos_busqueda.md`
- [03_practica_diskcache.md](03_practica_diskcache.md) — Práctica guiada paso a paso de la librería `diskcache`: tabla hash real persistente en disco (SQLite), búsqueda y pertenencia (`in`), comparación de velocidad medida contra búsqueda secuencial a 20,000 elementos (8.5x más rápida) — comparado en tabla contra la `TablaHash` manual de `01_metodos_busqueda.md`

## Nota sobre el código

Todo el código de esta unidad es Python real, verificado ejecutándolo antes de publicarse — ninguna salida mostrada en el documento está inventada. La práctica de `02_practica_bisect.md` usa la librería estándar de Python (no requiere instalación); la de `03_practica_diskcache.md` se ejecutó con `diskcache==5.6.3` instalado.

## Unidad anterior

- [Unidad 5 — Métodos de ordenamiento](../estructura_de_datos_u5/README.md)

## Fuentes

- Programa sinóptico oficial AED-1026 — TecNM
- Cormen, T., Leiserson, C., Rivest, R., Stein, C. — *Introduction to Algorithms*
- Knuth, D. — *The Art of Computer Programming, Vol. 3: Sorting and Searching*
