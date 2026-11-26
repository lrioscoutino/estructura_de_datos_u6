# Unidad 6 — Métodos de búsqueda

**Materia:** Estructura de Datos (AED-1026)
**Unidad:** 6. Métodos de búsqueda
**Tema:** 6.1 Búsqueda secuencial, 6.2 Búsqueda binaria, 6.3 Búsqueda por funciones de HASH
**Lenguaje:** Python 3 — todo el código y las salidas de este documento se ejecutaron de verdad antes de publicarse

## Por qué buscar es un problema aparte de ordenar

En la Unidad 5 viste cómo ordenar una colección de datos. Buscar es la operación que más se beneficia de tenerla ya ordenada: la diferencia entre revisar **todos** los elementos uno por uno y descartar **la mitad** en cada paso es la diferencia entre O(n) y O(log n) — y esa ganancia solo existe si los datos ya están ordenados. El tercer método de esta unidad, búsqueda por hash, es distinto a los otros dos: no compara el objetivo contra los datos, calcula directamente dónde debería estar.

---

## 6.1 Búsqueda secuencial

**Idea:** revisar los elementos uno por uno, en el orden en que están, hasta encontrar el objetivo o llegar al final de la lista. No asume nada sobre el orden de los datos — funciona igual de bien (o igual de mal) estén ordenados o no.

```python
def busqueda_secuencial(lista, objetivo):
    comparaciones = 0
    for i, valor in enumerate(lista):  # recorre la lista en el orden en que está, sin asumir nada sobre su orden
        comparaciones += 1
        if valor == objetivo:
            return i, comparaciones  # se detiene en cuanto encuentra el objetivo
    return -1, comparaciones  # recorrió todo y no lo encontró

datos = [64, 25, 12, 22, 11, 90, 5, 33]
print("lista:", datos)
for objetivo in [22, 100]:
    pos, comp = busqueda_secuencial(datos, objetivo)
    print(f"buscar {objetivo}: posición={pos}, comparaciones={comp}")
```

**Salida real:**

```
lista: [64, 25, 12, 22, 11, 90, 5, 33]
buscar 22: posición=3, comparaciones=4
buscar 100: posición=-1, comparaciones=8
```

Buscar `22` tomó 4 comparaciones (se detuvo en cuanto lo encontró); buscar `100` (que no está) tomó las 8, porque tuvo que revisar toda la lista para confirmar que no estaba.

### Visualización paso a paso en texto

```python
def mostrar(lista, marcar=None, etiqueta=""):
    fila = " ".join(f"{v:>3}" for v in lista)
    print(f"[{fila}]  {etiqueta}")
    if marcar is not None:
        marcas = "".join(" ^^ " if i == marcar else "    " for i in range(len(lista)))
        print(" " + marcas)

def busqueda_secuencial_visual(lista, objetivo):
    for i, valor in enumerate(lista):
        cumple = valor == objetivo
        mostrar(lista, marcar=i, etiqueta=f"posición {i}: lista[{i}]={valor}. ¿{valor} == {objetivo}? {'Sí' if cumple else 'No'}")
        if cumple:
            return i
    return -1

datos = [64, 25, 12, 22, 11, 90, 5, 33]
print("buscando 22 en", datos, "\n")
pos = busqueda_secuencial_visual(datos, 22)
print(f"\nresultado: posición {pos}")
```

**Salida real:**

```
buscando 22 en [64, 25, 12, 22, 11, 90, 5, 33]

[ 64  25  12  22  11  90   5  33]  posición 0: lista[0]=64. ¿64 == 22? No
  ^^
[ 64  25  12  22  11  90   5  33]  posición 1: lista[1]=25. ¿25 == 22? No
      ^^
[ 64  25  12  22  11  90   5  33]  posición 2: lista[2]=12. ¿12 == 22? No
          ^^
[ 64  25  12  22  11  90   5  33]  posición 3: lista[3]=22. ¿22 == 22? Sí
              ^^

resultado: posición 3
```

**Complejidad:** O(n) en el peor caso y el promedio (el objetivo no está, o está al final); O(1) en el mejor caso (el objetivo es el primer elemento). **Espacio:** O(1) extra.

**Cuándo se usa en la práctica:** cuando los datos no están ordenados y no vale la pena ordenarlos solo para hacer una búsqueda (por ejemplo, una sola búsqueda sobre una lista pequeña o que cambia constantemente), o cuando la colección es tan pequeña que la diferencia contra un método más rápido no importa.

---

## 6.2 Búsqueda binaria

**Idea:** si la lista **ya está ordenada**, no hace falta revisar elemento por elemento. Se compara el objetivo contra el elemento de en medio del rango actual: si es igual, ya se encontró; si el objetivo es mayor, se descarta toda la mitad izquierda (incluido el de en medio); si es menor, se descarta toda la mitad derecha. Se repite sobre la mitad que queda, hasta encontrarlo o hasta que el rango se quede vacío.

```python
def busqueda_binaria(lista_ordenada, objetivo):
    izq, der = 0, len(lista_ordenada) - 1  # rango de búsqueda: empieza siendo la lista completa
    comparaciones = 0
    while izq <= der:  # mientras el rango no se haya vaciado
        medio = (izq + der) // 2
        comparaciones += 1
        if lista_ordenada[medio] == objetivo:
            return medio, comparaciones
        elif lista_ordenada[medio] < objetivo:
            izq = medio + 1  # el objetivo está a la derecha -> descarta la mitad izquierda (incluido medio)
        else:
            der = medio - 1  # el objetivo está a la izquierda -> descarta la mitad derecha (incluido medio)
    return -1, comparaciones  # el rango se vació sin encontrarlo

datos = [5, 11, 12, 22, 25, 33, 64, 90]
print("lista ordenada:", datos)
for objetivo in [22, 100]:
    pos, comp = busqueda_binaria(datos, objetivo)
    print(f"buscar {objetivo}: posición={pos}, comparaciones={comp}")
```

**Salida real:**

```
lista ordenada: [5, 11, 12, 22, 25, 33, 64, 90]
buscar 22: posición=3, comparaciones=1
buscar 100: posición=-1, comparaciones=4
```

Con 8 elementos, buscar `22` (que resulta ser justo el de en medio) tomó **una sola comparación** — contra las 4 que hubiera tomado la búsqueda secuencial. Buscar `100` (que no está) tomó 4 comparaciones en vez de 8: cada comparación descarta la mitad de lo que quedaba, así que el máximo de comparaciones es `log₂(n)` redondeado hacia arriba, no `n`.

**Requisito que no se puede saltar:** la lista **tiene que estar ordenada** de antemano. Si no lo está, el algoritmo igual "encuentra algo" o dice que no existe, pero el resultado puede ser incorrecto — por eso la Unidad 5 (ordenamiento) es un requisito conceptual de esta.

### Visualización paso a paso en texto

Aquí lo que vale la pena marcar no es solo la posición comparada, sino todo el **rango activo** (`I` = izquierda, `D` = derecha, `M` = medio) para ver cómo se va reduciendo:

```python
def mostrar(lista, izq, der, medio=None, etiqueta=""):
    fila = " ".join(f"{v:>3}" for v in lista)
    print(f"[{fila}]  {etiqueta}")
    marcas = []
    for i in range(len(lista)):
        if i == medio:
            marcas.append(" M  ")
        elif i == izq:
            marcas.append(" I  ")
        elif i == der:
            marcas.append(" D  ")
        else:
            marcas.append("    ")
    print(" " + "".join(marcas))

def busqueda_binaria_visual(lista, objetivo):
    izq, der = 0, len(lista) - 1
    mostrar(lista, izq, der, etiqueta=f"rango inicial: [{izq}..{der}]")
    while izq <= der:
        medio = (izq + der) // 2
        cumple = lista[medio] == objetivo
        mostrar(lista, izq, der, medio, etiqueta=f"medio={medio}: lista[{medio}]={lista[medio]}. ¿{lista[medio]} == {objetivo}? {'Sí' if cumple else 'No'}")
        if cumple:
            return medio
        elif lista[medio] < objetivo:
            print(f"  {lista[medio]} < {objetivo} -> el objetivo está a la derecha, descarta [{izq}..{medio}]")
            izq = medio + 1
        else:
            print(f"  {lista[medio]} > {objetivo} -> el objetivo está a la izquierda, descarta [{medio}..{der}]")
            der = medio - 1
    return -1

datos = [5, 11, 12, 22, 25, 33, 64, 90]
print("buscando 90 en", datos, "\n")
pos = busqueda_binaria_visual(datos, 90)
print(f"\nresultado: posición {pos}")
```

**Salida real:**

```
buscando 90 en [5, 11, 12, 22, 25, 33, 64, 90]

[  5  11  12  22  25  33  64  90]  rango inicial: [0..7]
  I                           D
[  5  11  12  22  25  33  64  90]  medio=3: lista[3]=22. ¿22 == 90? No
  I           M               D
  22 < 90 -> el objetivo está a la derecha, descarta [0..3]
[  5  11  12  22  25  33  64  90]  medio=5: lista[5]=33. ¿33 == 90? No
                  I   M       D
  33 < 90 -> el objetivo está a la derecha, descarta [4..5]
[  5  11  12  22  25  33  64  90]  medio=6: lista[6]=64. ¿64 == 90? No
                          M   D
  64 < 90 -> el objetivo está a la derecha, descarta [6..6]
[  5  11  12  22  25  33  64  90]  medio=7: lista[7]=90. ¿90 == 90? Sí
                              M

resultado: posición 7
```

Con cada "No" el rango `[I..D]` se reduce a la mitad — de 8 elementos a 4, a 2, a 1 — hasta encontrar el objetivo exactamente en el último elemento posible.

**Complejidad:** O(log n) en el peor caso y el promedio; O(1) en el mejor caso (el objetivo es el elemento de en medio de entrada). **Espacio:** O(1) extra con la versión iterativa (la versión recursiva usaría O(log n) por la pila de llamadas).

**Cuándo se usa en la práctica:** siempre que los datos ya están ordenados (o se pueden mantener ordenados) y se van a hacer **muchas** búsquedas sobre ellos — el costo de ordenar una sola vez se paga de sobra con cada búsqueda que pasa de O(n) a O(log n). Es la base de `bisect` en Python, de los índices de bases de datos (B-trees), y de buscar una palabra en un diccionario físico.

---

## 6.3 Búsqueda por funciones de HASH

**Idea:** en vez de comparar el objetivo contra los datos (como hacen secuencial y binaria), una **función hash** calcula directamente en qué posición debería estar guardado cada valor. Guardar y buscar se vuelven, en el caso típico, **O(1)**: no importa cuántos elementos haya, calcular el hash siempre toma el mismo tiempo.

El problema que hay que resolver es la **colisión**: dos claves distintas pueden producir el mismo resultado de hash. La solución más común es **encadenamiento** (*chaining*): cada posición de la tabla no guarda un solo valor, sino una lista de pares `(clave, valor)` — si hay colisión, el nuevo par simplemente se agrega a esa lista.

```python
class TablaHash:
    def __init__(self, tam=7):
        self.tam = tam
        self.cubetas = [[] for _ in range(tam)]  # cada cubeta es una lista -> así se resuelven las colisiones (encadenamiento)

    def funcion_hash(self, clave):
        return clave % self.tam  # función hash simple: el residuo de dividir entre el tamaño de la tabla

    def insertar(self, clave, valor):
        indice = self.funcion_hash(clave)
        for i, (k, v) in enumerate(self.cubetas[indice]):
            if k == clave:  # la clave ya existía -> se actualiza en vez de duplicarla
                self.cubetas[indice][i] = (clave, valor)
                return
        self.cubetas[indice].append((clave, valor))  # clave nueva -> se agrega a la cubeta (puede ya tener otros pares: colisión)

    def buscar(self, clave):
        indice = self.funcion_hash(clave)  # un solo cálculo lleva directo a la cubeta correcta
        comparaciones = 0
        for k, v in self.cubetas[indice]:  # dentro de la cubeta sí se compara, pero solo entre lo que colisionó ahí
            comparaciones += 1
            if k == clave:
                return v, comparaciones, indice
        return None, comparaciones, indice

tabla = TablaHash(tam=7)
claves = [10, 22, 31, 4, 15, 28, 17]
for c in claves:
    tabla.insertar(c, f"valor_{c}")

print("estado final de las cubetas:")
for i, cubeta in enumerate(tabla.cubetas):
    print(f"  cubeta {i}: {cubeta}")

print("\nbúsquedas:")
for objetivo in [31, 17, 99]:
    valor, comp, indice = tabla.buscar(objetivo)
    print(f"  buscar({objetivo}) -> hash={indice}, comparaciones={comp}, resultado={valor}")
```

**Salida real:**

```
estado final de las cubetas:
  cubeta 0: [(28, 'valor_28')]
  cubeta 1: [(22, 'valor_22'), (15, 'valor_15')]
  cubeta 2: []
  cubeta 3: [(10, 'valor_10'), (31, 'valor_31'), (17, 'valor_17')]
  cubeta 4: [(4, 'valor_4')]
  cubeta 5: []
  cubeta 6: []

búsquedas:
  buscar(31) -> hash=3, comparaciones=2, resultado=valor_31
  buscar(17) -> hash=3, comparaciones=3, resultado=valor_17
  buscar(99) -> hash=1, comparaciones=2, resultado=None
```

### Visualización paso a paso en texto (las colisiones, una por una)

Lo que importa ver aquí no son índices que se mueven, sino **a qué cubeta cae cada clave** y cuándo esa cubeta ya tenía algo:

```python
def insertar_visual(tabla, clave):
    indice = clave % tabla.tam
    ya_habia = len(tabla.cubetas[indice]) > 0
    tabla.insertar(clave, f"valor_{clave}")
    nota = f"colisión con {[k for k,_ in tabla.cubetas[indice][:-1]]}" if ya_habia else "cubeta vacía, sin colisión"
    print(f"insertar({clave}): hash({clave}) = {clave} % {tabla.tam} = {indice}  ->  {nota}")
    print(f"  cubeta {indice} queda: {tabla.cubetas[indice]}")

tabla = TablaHash(tam=7)
for c in [10, 22, 31, 4, 15, 28, 17]:
    insertar_visual(tabla, c)
```

**Salida real:**

```
insertar(10): hash(10) = 10 % 7 = 3  ->  cubeta vacía, sin colisión
  cubeta 3 queda: [(10, 'valor_10')]
insertar(22): hash(22) = 22 % 7 = 1  ->  cubeta vacía, sin colisión
  cubeta 1 queda: [(22, 'valor_22')]
insertar(31): hash(31) = 31 % 7 = 3  ->  colisión con [10]
  cubeta 3 queda: [(10, 'valor_10'), (31, 'valor_31')]
insertar(4): hash(4) = 4 % 7 = 4  ->  cubeta vacía, sin colisión
  cubeta 4 queda: [(4, 'valor_4')]
insertar(15): hash(15) = 15 % 7 = 1  ->  colisión con [22]
  cubeta 1 queda: [(22, 'valor_22'), (15, 'valor_15')]
insertar(28): hash(28) = 28 % 7 = 0  ->  cubeta vacía, sin colisión
  cubeta 0 queda: [(28, 'valor_28')]
insertar(17): hash(17) = 17 % 7 = 3  ->  colisión con [10, 31]
  cubeta 3 queda: [(10, 'valor_10'), (31, 'valor_31'), (17, 'valor_17')]
```

Esto explica por qué `buscar(17)` arriba tomó 3 comparaciones y no 1: la cubeta 3 tiene tres elementos encadenados (10, 31 y 17 todos caen ahí porque `10 % 7 == 31 % 7 == 17 % 7 == 3`), así que hay que recorrerlos uno por uno **dentro de esa cubeta** hasta encontrar la clave exacta — el hash solo evitó revisar las otras 6 cubetas, no evitó por completo comparar.

**Por qué una tabla pequeña hace esto más visible:** con `tam=7` y 7 claves, era casi inevitable que hubiera colisiones (es el mismo fenómeno que la "paradoja del cumpleaños"). En una tabla real de producción, el tamaño se elige mucho más grande que el número de elementos esperado, y se usa una función hash que reparte los valores de forma más uniforme que un simple `% tam` — eso reduce las colisiones, pero no las elimina nunca por completo.

**Complejidad:** O(1) en el caso promedio (pocas o ninguna colisión); **O(n) en el peor caso** — si la función hash es mala o la tabla está muy llena, todas las claves podrían caer en la misma cubeta, degradando la búsqueda a una búsqueda secuencial dentro de esa cubeta. **Espacio:** O(n) para guardar todas las claves, más el espacio de las cubetas vacías.

**Cuándo se usa en la práctica:** cuando se necesitan búsquedas, inserciones y eliminaciones muy rápidas y no importa el orden de los datos — es la base de `dict` y `set` en Python, de `HashMap` en Java, y de los índices hash en bases de datos para búsquedas de igualdad exacta (a diferencia de un índice B-tree, que sirve también para rangos).

---

## Comparación de los tres métodos

| | Búsqueda secuencial | Búsqueda binaria | Búsqueda por hash |
|---|---|---|---|
| Requiere datos ordenados | No | **Sí** | No |
| Peor caso | O(n) | O(log n) | O(n) (colisiones severas) |
| Caso promedio | O(n) | O(log n) | O(1) |
| Espacio extra | O(1) | O(1) | O(n) |
| Sirve para búsquedas por rango (ej. "todo entre 10 y 20") | Sí (recorriendo) | Sí (eficientemente) | No |
| Costo de preparación | Ninguno | Ordenar la lista: O(n log n) | Construir la tabla: O(n) |
| Cuándo conviene | Datos sin ordenar, pocas búsquedas | Datos ordenados, muchas búsquedas | Igualdad exacta, sin necesidad de orden ni rangos |

---

## Implementaciones reales en tecnología actual

- **`dict` y `set` de Python, `HashMap`/`HashSet` de Java** — son tablas hash con encadenamiento (o variantes de direccionamiento abierto): por eso buscar una clave en un diccionario de Python es O(1) en promedio, sin importar si tiene 10 o 10 millones de elementos.
- **`bisect` de Python y los índices B-tree de bases de datos (PostgreSQL, MySQL)** — ambos son búsqueda binaria generalizada: `bisect` busca en una lista ya ordenada en memoria, y un índice B-tree es, en esencia, una búsqueda binaria organizada en páginas de disco para que una consulta `WHERE id = X` no tenga que leer la tabla completa.
- **Índices hash en bases de datos (`USING HASH` en PostgreSQL, hash index de MySQL)** — se usan específicamente para igualdades exactas (`WHERE clave = valor`), nunca para rangos (`WHERE valor > X`), porque un hash no preserva ningún orden entre las claves.
- **Tablas de símbolos de un compilador o intérprete** — buscar si una variable ya fue declarada, y en qué ámbito, se resuelve con una tabla hash por la misma razón: necesitas la respuesta en tiempo constante sin importar cuántas variables tenga el programa.
- **Búsqueda de contraseñas / caché de contenido (CDNs)** — un sistema de caché web (como el de Redis o Memcached) es, en el fondo, una tabla hash gigante: la clave de búsqueda (una URL o un identificador) se hashea para decidir en qué servidor/posición vive el contenido cacheado.
- **Autocompletado y corrección ortográfica** — cuando el diccionario de palabras válidas está ordenado, buscar si una palabra existe (o encontrar el rango de palabras que empiezan con cierto prefijo) usa búsqueda binaria sobre la lista ordenada de palabras.

## Fuentes

- Programa sinóptico oficial AED-1026 — TecNM (6.1-6.3 Métodos de búsqueda)
- Cormen, T., Leiserson, C., Rivest, R., Stein, C. — *Introduction to Algorithms* (capítulos de tablas hash y búsqueda)
- Knuth, D. — *The Art of Computer Programming, Vol. 3: Sorting and Searching*
