# Práctica guiada paso a paso: búsqueda por hash con la librería `diskcache`

**Materia:** Estructura de Datos (AED-1026)
**Tema:** 6.3 Búsqueda por funciones de HASH
**Lenguaje:** Python 3 — todo el código y las salidas de este documento se ejecutaron de verdad, con `diskcache` instalado (`pip install diskcache`, versión 5.6.3), antes de publicarse

Continuación directa de [01_metodos_busqueda.md](01_metodos_busqueda.md): ahí construiste una `TablaHash` desde cero, con encadenamiento manual para resolver colisiones. Esta práctica usa una librería real, de producción, que resuelve el mismo problema — búsqueda por hash en O(1) — pero además lo hace **persistente en disco**, no solo en memoria RAM.

## Por qué esta librería y no solo `dict`

El `dict` de Python ya es una tabla hash (lo ves mencionado en la sección de implementaciones reales de `01_metodos_busqueda.md`), pero vive únicamente en memoria: si el programa termina, los datos desaparecen. `diskcache` implementa la misma idea de tabla hash, pero respaldada en un archivo SQLite en disco — los datos sobreviven a que el programa termine, igual que necesitarías en un sistema real (un caché de sesión, un catálogo de productos, etc.).

## 1. Crear la tabla hash y guardar pares clave-valor

```python
import diskcache, tempfile

tmp = tempfile.mkdtemp()  # carpeta temporal donde vivirá la tabla hash en disco
cache = diskcache.Cache(tmp)

claves = [10, 22, 31, 4, 15, 28, 17]  # las mismas 7 claves de la TablaHash manual
for c in claves:
    cache[c] = f"valor_{c}"

print("elementos guardados:", len(cache))
```

**Salida real:**

```
elementos guardados: 7
```

La sintaxis `cache[clave] = valor` es exactamente la misma que usarías con un `dict` — por dentro, `diskcache` calcula un hash de la clave para decidir en qué parte del archivo en disco guardar el par, igual que tu `TablaHash.funcion_hash()` decidía la cubeta.

## 2. Buscar: acceso directo y verificación de pertenencia

```python
for objetivo in [31, 17, 99]:
    print(f"buscar({objetivo}) -> {cache.get(objetivo, default='no encontrado')}")

print()
print("31 in cache:", 31 in cache)
print("99 in cache:", 99 in cache)
```

**Salida real:**

```
buscar(31) -> valor_31
buscar(17) -> valor_17
buscar(99) -> no encontrado

31 in cache: True
99 in cache: False
```

`cache.get(clave, default=...)` evita una excepción cuando la clave no existe (a diferencia de `cache[clave]`, que la lanzaría); `in` pregunta por pertenencia sin traer el valor — ambas operaciones son O(1) en promedio, igual que tu implementación manual.

## 3. La ventaja real: velocidad a escala, comparada contra búsqueda secuencial

Con 7 elementos la diferencia entre O(1) y O(n) es insignificante. Para que se note de verdad, hay que probar con muchos más datos:

```python
import time

n = 20000
for i in range(n):
    cache[i] = f"registro_{i}"

lista_grande = list(range(n))
objetivo = n - 1  # el peor caso posible para la búsqueda secuencial: el último elemento

def busqueda_secuencial(lista, objetivo):
    for i, v in enumerate(lista):
        if v == objetivo:
            return i
    return -1

t0 = time.perf_counter()
pos = busqueda_secuencial(lista_grande, objetivo)
t1 = time.perf_counter()
tiempo_secuencial = (t1 - t0) * 1000
print(f"búsqueda secuencial en lista de {n}: posición={pos}, {tiempo_secuencial:.3f} ms")

t0 = time.perf_counter()
valor = cache[objetivo]
t1 = time.perf_counter()
tiempo_hash = (t1 - t0) * 1000
print(f"búsqueda en diskcache (hash) de {n}: valor={valor}, {tiempo_hash:.3f} ms")

print(f"\nla búsqueda secuencial tardó {tiempo_secuencial/tiempo_hash:.1f}x más que la búsqueda por hash")
```

**Salida real:**

```
búsqueda secuencial en lista de 20000: posición=19999, 0.607 ms
búsqueda en diskcache (hash) de 20000: valor=registro_19999, 0.071 ms

la búsqueda secuencial tardó 8.5x más que la búsqueda por hash
```

La diferencia crece con `n`: duplica el tamaño de la lista y la búsqueda secuencial tarda el doble (es O(n)); la búsqueda por hash se mantiene prácticamente igual (es O(1)) — **y eso que la tabla hash aquí vive en disco**, que de por sí es mucho más lento que la RAM. Aun con esa desventaja de fondo, sigue ganando por el tipo de algoritmo, no por la velocidad del medio donde vive.

## 4. La persistencia real: qué queda guardado en disco

```python
import os
print("directorio en disco:", tmp)
print("archivos creados:", sorted(os.listdir(tmp)))
cache.close()
```

**Salida real:**

```
directorio en disco: /tmp/tmph8qvmhda
archivos creados: ['cache.db', 'cache.db-shm', 'cache.db-wal']
```

`cache.db` es una base de datos SQLite real — puedes cerrarla, abrir Python de nuevo apuntando a esa misma carpeta (`diskcache.Cache(tmp)`), y las 20,007 claves seguirían ahí. Un `dict` normal, en cambio, se pierde en cuanto el proceso de Python termina.

## Comparación: `TablaHash` manual vs. `diskcache`

| | `TablaHash` manual (01_metodos_busqueda.md) | `diskcache.Cache` |
|---|---|---|
| Función hash | `clave % tam`, escrita a mano | Hash interno de la librería, más robusto |
| Resolución de colisiones | Encadenamiento manual (lista por cubeta) | Resuelto internamente por SQLite |
| Dónde viven los datos | Solo en memoria (listas de Python) | Archivo SQLite en disco — sobrevive a que el programa termine |
| Operaciones | `insertar()`, `buscar()` propias | `cache[clave] = valor`, `cache[clave]`, `in`, `.get()` — misma sintaxis que `dict` |
| Expiración automática de datos | No soportado | Soportado (`cache.set(clave, valor, expire=segundos)`) |
| Uso típico | Enseñanza, entender el mecanismo por dentro | Cachés de aplicaciones reales, almacenamiento clave-valor local |

## Fuentes

- Documentación oficial de `diskcache`: [grantjenks.com/docs/diskcache](https://grantjenks.com/docs/diskcache/)
- Programa sinóptico oficial AED-1026 — TecNM (6.3 Búsqueda por funciones de HASH)
