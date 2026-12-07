# Apunte 14 — MongoDB: agregación, `$lookup`, vistas, MapReduce, replicación y sharding

> **Al terminar vas a poder:** traducir un `SELECT … GROUP BY … ORDER BY` a un pipeline de agregación (pregunta fija de parcial), usar `$match`, `$group`, `$sort`, `$project`, `$unwind`, `$lookup` y `$limit`, escribir el mismo cálculo con MapReduce, crear una vista, y explicar la diferencia entre replicación y sharding con sus componentes.
>
> **Fuentes:** T13 pp. 46–52, T14 pp. 21–24, T15 pp. 31–44, C02, C03; práctica P11, P11A, P10A.

---

## 1. El pipeline de agregación

Una agregación es una **secuencia de etapas**: los documentos entran a la primera, cada etapa los transforma y pasa el resultado a la siguiente. [T15, p. 31]

```javascript
db.coleccion.aggregate([ { etapa1 }, { etapa2 }, … ])
```

| Etapa | Equivale en SQL a | Qué hace |
|---|---|---|
| `$match` | `WHERE` (o `HAVING` si va después de `$group`) | Filtra documentos. |
| `$group` | `GROUP BY` + funciones de agregación | Agrupa por `_id` y calcula acumuladores. |
| `$sort` | `ORDER BY` | Ordena (`1` asc., `-1` desc.). |
| `$project` | lista del `SELECT` | Elige, renombra o calcula campos. |
| `$limit` / `$skip` | `LIMIT` / `OFFSET` | Corta. |
| `$unwind` | — | "Despliega" un arreglo: un documento por cada elemento. |
| `$lookup` | `LEFT OUTER JOIN` | Trae documentos de otra colección como arreglo. |

[T14, p. 21; T15, pp. 31–34; P11A, pp. 2–4]

### `$group`: la sintaxis que se equivoca todo el mundo

```javascript
{ $group: { _id: "$campo_de_agrupación",       // ← _id SIN $, el VALOR con $ y entre comillas
            cantidad: { $sum: 1 },             // COUNT(*)
            total:    { $sum: "$monto" },      // SUM(monto)
            promedio: { $avg: "$precio" },     // AVG(precio)
            maximo:   { $max: "$precio" } } }  // MAX(precio)
```

- La clave de agrupación **siempre se llama `_id`**. **`"$campo"` (con `$` y comillas) significa "el valor del campo"**. `_id: null` (o una constante) agrupa **todo** en un único grupo. [T15, p. 34]
- `$sum: 1` cuenta documentos; `$sum: "$campo"` suma valores.
- Agrupar por varios campos: `_id: { tipo: "$tipo", anio: "$anio" }`.

> **Corrección de tus parciales (2025-2Q 6 y 2026-1Q 8):** escribiste `{ $group: { $_id: "product", … } }` y `{ $group: { $_id: $Investigador, … } }`. Lo correcto es **`_id: "$product"`** y **`_id: "$Investigador"`**: el nombre de la clave es `_id` (sin `$`) y el campo se referencia como `"$campo"`. En 2026-1Q además ordenaste por `cant` cuando el acumulador se llamaba `cantProy`: el `$sort` tiene que usar el nombre que le diste en el `$group`.

### Traducción SQL → pipeline (pregunta de parcial)

```sql
SELECT tipo, COUNT(*) FROM hospitales GROUP BY tipo ORDER BY COUNT(*) DESC;
```

```javascript
db.hospitales.aggregate([
  { $group: { _id: "$properties.TIPO", count: { $sum: 1 } } },
  { $sort:  { count: -1 } }
])
// { "_id": "Hospital especializado", "count": 20 } …
```

[T15, p. 33; T13, p. 47; P14, p. 4] Para que la salida diga `tipo` en vez de `_id`: `{ $project: { _id: 0, tipo: "$_id", count: 1 } }`.

**Receta de traducción:** `WHERE` → `$match` **antes** del `$group`; `GROUP BY` → `_id` del `$group`; agregaciones → acumuladores; `HAVING` → `$match` **después** del `$group` (sobre el nombre del acumulador); `ORDER BY` → `$sort`; columnas del `SELECT` → `$project`; `LIMIT` → `$limit`.

Más ejemplos de clase: [T15, p. 34]

```javascript
// Promedio de población de Europe/London (un solo grupo, clave constante)
db.cities.aggregate([
  { $match: { timezone: { $eq: "Europe/London" } } },
  { $group: { _id: "averagePopulation", avgPop: { $avg: "$population" } } }
])
// Ciudades de Europe/London ordenadas por población, sólo nombre y población
db.cities.aggregate([
  { $match: { timezone: { $eq: "Europe/London" } } },
  { $sort: { population: -1 } },
  { $project: { _id: 0, name: 1, population: 1 } }
])
```

> **Parcial (2026-1Q, 1; 2025-2Q 15; sin fecha 10a):** "¿Qué devuelve este pipeline?" → leelo etapa por etapa. Ej.: `$match` (tamaño mediano y estado completado) → `$group` por tipo con `$sum: 1` → "la cantidad de órdenes por tipo, de tamaño mediano y estado completado". Otro: `$match` pago en efectivo → `$group` por día con `$sum` del total → "la suma total de las órdenes abonadas en efectivo de cada día".

### `$unwind`

Un documento `{ _id: 1, items: [a, b, c] }` se convierte en tres: `{ _id: 1, items: a }`, `{ _id: 1, items: b }`, `{ _id: 1, items: c }`. Se usa para agrupar o sumar por elemento de un arreglo (p. ej. renglones de una orden). [P11A, pp. 2–4]

```javascript
// Ingresos por producto (ítems embebidos en las órdenes)
db.ordenes.aggregate([
  { $unwind: "$items" },
  { $group: { _id: "$items.producto_id",
              ingresos: { $sum: { $multiply: ["$items.cantidad", "$items.precio_unitario"] } } } },
  { $sort: { ingresos: -1 } }
])
```

(Inspirado en la solución de cátedra de e-commerce. [P11A, pp. 2–3])

### `$lookup` (left outer join)

```javascript
db.posts.aggregate([
  { $lookup: { from: "comments",          // colección a unir
               localField: "title",       // campo de posts
               foreignField: "postTitle", // campo de comments
               as: "comments" } }         // nombre del arreglo resultado
])
```

[T13, pp. 48–49] Cada documento de `posts` recibe un **arreglo** `comments` con las coincidencias (vacío si no hay: por eso es *left outer*). Otro ejemplo: `orders.item` con `inventory.sku` → `inventory_docs`. [T14, pp. 22–24; [figura](../../material/figuras/T14-p23-lookup-orders-inventory.png)]

Patrón frecuente: `$lookup` + `$unwind` para "aplanar" y poder usar los campos del otro lado (ojo: `$unwind` descarta los que quedaron con arreglo vacío, salvo `preserveNullAndEmptyArrays: true` — complemento del agente).

## 2. Vistas en MongoDB

Una vista se define con un **pipeline** sobre una colección: [T13, pp. 50–52]

```javascript
db.createView("managementFeedback", "survey",
  [ { $project: { management: "$feedback.management", department: 1 } } ])
db.managementFeedback.find()
```

Son **de sólo lectura** y se calculan al consultarlas (complemento del agente). En el TP 9 se pide la vista `bandas_resumen`. [P10A, p. 7]

## 3. MapReduce

Modelo de procesamiento (paper de 2004): [T15, p. 35]

- **map:** se ejecuta por documento y llama a **`emit(clave, valor)`** (puede emitir varias veces).
- **reduce(clave, valores):** recibe una clave y la lista de valores emitidos para ella, y los combina.
- **finalize** (opcional): un cálculo final por clave, después del reduce.

Ejemplo de la cátedra — total vendido por producto: [C03, pp. 1–2]

```javascript
db.orders.mapReduce(
  function () { emit(this.product, this.quantity * this.price); },   // map
  function (key, values) { return Array.sum(values); },             // reduce
  { out: "total_ventas_por_producto" }                               // o { out: { inline: 1 } }
)
// { _id: "laptop", value: 3000 }, { _id: "mouse", value: 250 }, { _id: "keyboard", value: 240 }
```

**El mismo cálculo con agregación** (pregunta del parcial 2025-2Q, 6):

```javascript
db.orders.aggregate([
  { $group: { _id: "$product", total: { $sum: { $multiply: ["$quantity", "$price"] } } } }
])
```

MapReduce está **deprecado** desde MongoDB 5.0 en favor del pipeline (complemento del agente).

## 4. Replicación vs. sharding

| | **Replicación** | **Sharding** |
|---|---|---|
| Objetivo | **Alta disponibilidad** y tolerancia a fallos | **Escalabilidad horizontal** |
| Cómo | **Copias** de los mismos datos en varios nodos | **División** de los datos: cada shard tiene una parte |
| Componentes | **Replica set:** un **primario** y uno o más **secundarios** | **Shards**, **`mongos`** (router de consultas), **config servers**, **shard key** |
| Lecturas/escrituras | Por defecto al **primario** (lecturas a secundarios si se configura) | Distribuidas entre shards según la shard key |
| Fallas | **Failover automático:** si cae el primario, se promueve un secundario | Requiere diseño cuidadoso |

[C02, pp. 1–2]

**Se combinan:** en sistemas grandes, **cada shard es un replica set** → escala y disponibilidad a la vez. [C02, p. 2]

### Replica set y elecciones

Los nodos se vigilan con *heartbeats*; si el primario deja de responder, los secundarios **eligen un nuevo primario** y la replicación continúa. [T15, p. 43; [figura](../../material/figuras/T15-p43-eleccion-replica-set.png)]

```bash
mongod --replSet book --dbpath ./mongo1 --port 27011    # (y 27012, 27013)
```

```javascript
rs.initiate({ _id: "book", members: [
  { _id: 1, host: "localhost:27011" },
  { _id: 2, host: "localhost:27012" },
  { _id: 3, host: "localhost:27013" } ] })
rs.status().ok
```

[T15, p. 41]

### Sharding

Particionado horizontal **por rangos de valores** de la **shard key**; disponible desde la versión 1.6. `mongos` recibe la consulta y la envía al shard (o shards) que corresponda; los config servers guardan qué rango vive en cada shard. [T15, p. 44; C02, p. 1]

> **Parcial (sin fecha, ej. 9; 2025-2Q 21):** "¿Diferencia entre replicación y sharding?" → **La replicación busca garantizar que siempre haya copias de los datos disponibles, mientras que el sharding permite escalar horizontalmente una base distribuida** (opción b).

---

## Errores típicos

- `$_id` o `_id: "campo"` (sin `$`) en el `$group`.
- Ordenar por un nombre distinto del que se dio al acumulador.
- Poner el filtro de grupos (`HAVING`) antes del `$group`.
- Olvidar `$unwind` antes de agrupar por elementos de un arreglo.
- Creer que la replicación reparte los datos o que el sharding hace copias.
- Decir que las escrituras pueden ir a cualquier nodo de un replica set (van al primario).

## Autoevaluación

1. Traducí: `SELECT categoria, COUNT(*), AVG(precio) FROM productos WHERE stock > 0 GROUP BY categoria HAVING COUNT(*) > 2 ORDER BY 2 DESC;`
2. ¿Qué hace `$unwind` y cuándo lo necesitás?
3. ¿Qué componente de un cluster con sharding recibe las consultas del cliente?
4. ¿Cómo combinás replicación y sharding?

<details><summary>Respuestas</summary>

1.
```javascript
db.productos.aggregate([
  { $match: { stock: { $gt: 0 } } },
  { $group: { _id: "$categoria", cantidad: { $sum: 1 }, promedio: { $avg: "$precio" } } },
  { $match: { cantidad: { $gt: 2 } } },
  { $sort: { cantidad: -1 } }
])
```
2. Genera un documento por cada elemento de un arreglo; para agrupar, contar o sumar por elemento.
3. `mongos`.
4. Haciendo que cada shard sea un replica set.
</details>

## Para practicar

- Ejercicio e-commerce: [consigna](../../material/catedra/practica/p11-mongodb-ecommerce.pdf), [solución de cátedra](../../material/catedra/practica/recursos/p11-solucion-mongodb-ecommerce.pdf), [espacio](../../practica/mongodb-ecommerce/README.md).
- TP 9 (vista `bandas_resumen`, agregaciones): [resolución](../../practica/tp-09/solucion.md).
- [Parciales anteriores](../../practica/examenes-anteriores/README.md): 2025-2Q 6, 15, 21; 2026-1Q 1, 8; sin fecha 9 y 10.
- Páginas resumen: [agregaciones](../temas/18-mongodb-agregaciones-y-vistas.md), [replicación y sharding](../temas/19-mongodb-replicacion-y-sharding.md).
- Siguiente: [Apunte 15 — Cassandra: modelo de datos y CQL](15-cassandra-modelo-y-cql.md).
