# Práctica guiada paso a paso: búsqueda binaria con la librería estándar `bisect`

**Materia:** Estructura de Datos (AED-1026)
**Tema:** 6.2 Búsqueda binaria
**Lenguaje:** Python 3 — todo el código y las salidas de este documento se ejecutaron de verdad antes de publicarse

Continuación directa de [01_metodos_busqueda.md](01_metodos_busqueda.md): ahí implementaste `busqueda_binaria()` a mano. Esta práctica muestra cómo Python ya trae esa misma idea en su librería estándar — el módulo `bisect` — y qué más puede hacer además de solo buscar.

## Por qué usar `bisect` en vez de reimplementar la búsqueda binaria

`bisect` no busca un valor directamente: calcula **dónde debería insertarse** ese valor para mantener la lista ordenada. Esa es la pieza fundamental, y con ella se construyen tanto la búsqueda binaria como la inserción ordenada — las dos caras del mismo algoritmo.

## 1. `bisect_left` y `bisect_right`: el punto de inserción

```python
import bisect

datos = [5, 11, 12, 22, 25, 33, 64, 90]
print("lista ordenada:", datos)

for objetivo in [22, 23]:
    izq = bisect.bisect_left(datos, objetivo)
    der = bisect.bisect_right(datos, objetivo)
    print(f"bisect_left({objetivo})={izq}, bisect_right({objetivo})={der}")
```

**Salida real:**

```
lista ordenada: [5, 11, 12, 22, 25, 33, 64, 90]
bisect_left(22)=3, bisect_right(22)=4
bisect_left(23)=4, bisect_right(23)=4
```

Con `22` (que sí está en la lista, en la posición 3), `bisect_left` devuelve 3 (justo donde está) y `bisect_right` devuelve 4 (justo después). Con `23` (que no está), ambos devuelven 4: ese es el punto donde habría que insertarlo para que la lista siguiera ordenada — entre el `22` y el `25`.

## 2. Implementar la búsqueda binaria real con `bisect_left`

El punto de inserción es casi toda la respuesta: si el valor que está justo ahí es igual al objetivo, lo encontraste.

```python
def buscar_con_bisect(lista, objetivo):
    i = bisect.bisect_left(lista, objetivo)  # punto de inserción
    if i < len(lista) and lista[i] == objetivo:  # ¿justo ahí está el valor que buscamos?
        return i
    return -1  # el punto de inserción existe, pero ahí no está el objetivo -> no está en la lista

for objetivo in [22, 100]:
    print(f"buscar_con_bisect({objetivo}) -> {buscar_con_bisect(datos, objetivo)}")
```

**Salida real:**

```
buscar_con_bisect(22) -> 3
buscar_con_bisect(100) -> -1
```

Mismo resultado que la `busqueda_binaria()` escrita a mano en `01_metodos_busqueda.md`, pero con el ciclo `while`/`izq`/`der`/`medio` ya resuelto dentro de `bisect_left` (está implementado en C dentro del intérprete de Python, así que además es más rápido que una versión escrita en Python puro).

## 3. `insort`: insertar manteniendo el orden

Si vas a insertar valores uno por uno y necesitas que la lista **siga ordenada** en todo momento (para seguir pudiendo usar búsqueda binaria sobre ella), `bisect.insort` inserta directamente en la posición correcta — sin tener que volver a ordenar toda la lista cada vez.

```python
lista_dinamica = datos.copy()
bisect.insort(lista_dinamica, 30)
print("insort(30):", lista_dinamica)

bisect.insort(lista_dinamica, 5)
print("insort(5) (duplicado):", lista_dinamica)
```

**Salida real:**

```
insort(30): [5, 11, 12, 22, 25, 30, 33, 64, 90]
insort(5) (duplicado): [5, 5, 11, 12, 22, 25, 30, 33, 64, 90]
```

`30` se insertó exactamente entre `25` y `33`, donde debía quedar; `5` (que ya estaba) se volvió a insertar sin problema — `insort` no evita duplicados, simplemente los coloca en su lugar según el orden.

**Costo de `insort`:** encontrar la posición es O(log n) (es `bisect_left` por dentro), pero insertar en medio de una lista de Python es O(n) porque hay que recorrer y mover todos los elementos posteriores. Si vas a insertar muchas veces, una estructura como `sortedcontainers.SortedList` (que balancea mejor ese costo) es preferible a una lista de Python con `insort` repetido.

## 4. Por qué `bisect_left` y `bisect_right` dan resultados distintos con duplicados

```python
con_dups = [10, 20, 20, 20, 30, 40]
print("lista con duplicados:", con_dups)
print("bisect_left(20)=", bisect.bisect_left(con_dups, 20), " bisect_right(20)=", bisect.bisect_right(con_dups, 20))
```

**Salida real:**

```
lista con duplicados: [10, 20, 20, 20, 30, 40]
bisect_left(20)= 1  bisect_right(20)= 4
```

`bisect_left` encuentra la **primera** posición donde cabría un `20` (antes de todos los `20` existentes); `bisect_right`, la posición **después** del último `20`. Esto es exactamente lo que necesitas si quieres contar cuántas veces aparece un valor: `bisect_right(x) - bisect_left(x)` da el total de ocurrencias sin tener que recorrer la lista.

## Comparación: implementación manual vs. `bisect`

| Operación | `busqueda_binaria()` manual (01_metodos_busqueda.md) | `bisect` |
|---|---|---|
| Buscar un valor | `while izq <= der` con `medio` calculado a mano | `bisect_left` + una comparación |
| Encontrar el punto de inserción | No lo calcula directamente | Es literalmente lo que hace |
| Insertar manteniendo el orden | Habría que escribirlo aparte | `bisect.insort` |
| Contar ocurrencias de un valor repetido | Habría que escribirlo aparte | `bisect_right(x) - bisect_left(x)` |
| Velocidad | Python puro | Implementado en C, más rápido en listas grandes |

## Fuentes

- Documentación oficial de Python: [`bisect` — Array bisection algorithm](https://docs.python.org/3/library/bisect.html)
- Programa sinóptico oficial AED-1026 — TecNM (6.2 Búsqueda binaria)
