# Apunte 13 — MongoDB: documentos, modelado, CRUD e índices

> **Al terminar vas a poder:** explicar qué es un documento BSON y el `_id`, decidir entre **embeber y referenciar** (pregunta de desarrollo fija en los parciales), escribir consultas `find` con filtros, proyecciones, operadores de comparación, `$or`, `$regex`, `$all`, `$nin`, `$elemMatch` y notación de punto, actualizar con `$set`, `$inc`, `$push`, `$mul` y upsert, borrar, y crear índices y leer `explain()`.
>
> **Fuentes:** T13 pp. 29–45, T14, T15 pp. 1–29; práctica P10A, P10B (TP 9), P14 pp. 4–6.

---

## 1. MongoDB en una página

- Base **orientada a documentos**: guarda documentos JSON; técnicamente en **BSON** (JSON binario). [T15, p. 6]
- Escalable, alto rendimiento y disponibilidad; índices; replicación y tolerancia a fallos; escalabilidad horizontal con **auto-sharding**. [T13, pp. 29–30]
- Componentes: **mongod** (el núcleo de la base), **mongos** (el enrutador del sharding), **GridFS** (archivos grandes). [T13, p. 31]
- CAP según la cátedra: **CP**. [T13, p. 18]

### Vocabulario SQL → MongoDB

| SQL | MongoDB |
|---|---|
| base de datos | base de datos |
| tabla | **colección** |
| fila | **documento** |
| columna | **campo** |
| PK | **`_id`** |
| join | **embeber** o **`$lookup`** |
| `GROUP BY` | **`$group`** en un pipeline |

[T13, p. 32]

### El documento y el `_id`

```javascript
{
  _id: ObjectId("5d712e759bec0f1238869a1a"),
  Legajo: "53213", Apellido: "Freddo", Nombre: "Ramiro",
  promedio_lineal: 6.68
}
```

[T15, p. 8]

- Todo documento tiene un **`_id` único**. Si no lo das, MongoDB genera un **ObjectId** (incluye un timestamp: `_id.getTimestamp()`). Podés poner el tuyo: `1`, `"2"`, lo que sea. [T15, pp. 8–9]
- Los documentos de una colección **no tienen que tener la misma estructura**. [T15, p. 23]
- Pueden tener **subdocumentos** (`proveedor: {nombre, provincia}`) y **arreglos** (`marcas: ['Lenovo', 'Intel']`, `exports: {foods: [{name, tasty}]}`).
- **Límites:** documento de **16 MB como máximo**; hasta **100 niveles** de anidamiento. [T14, p. 6]

## 2. Modelado: ¿embeber o referenciar?

"La consideración clave para la estructura de los documentos es la decisión de **embeber o usar referencias**." [T14, p. 2]

### Modelo embebido (desnormalizado)

Los datos relacionados van **dentro del mismo documento** (subdocumentos o arreglos). [T14, p. 3]

```javascript
{ _id: "joe", name: "Joe Bookreader",
  addresses: [ { street: "123 Fake St", city: "Faketon" },
               { street: "1 Some Other St", city: "Boston" } ] }
```

[T14, p. 15]

**Usarlo cuando** [T14, p. 5]:

- hay relaciones **"contiene"**;
- hay relaciones **uno a muchos** donde los "muchos" **siempre se ven en el contexto del "uno"**.

**Ventajas:** mejor rendimiento de **lectura**; se recupera todo en **una sola consulta**; se actualiza en **una sola escritura atómica** (la atomicidad en MongoDB es por documento). [T14, p. 5]

### Modelo normalizado (referencias)

Los documentos se vinculan guardando el `_id` del otro, como una FK. [T14, p. 7]

```javascript
// editor (una vez)
{ _id: "oreilly", name: "O'Reilly Media", founded: 1980 }
// cada libro guarda la referencia
{ _id: 123456789, title: "MongoDB: The Definitive Guide", publisher_id: "oreilly" }
```

[T14, p. 20]

**Usarlo cuando** [T14, p. 8]:

- embeber **duplicaría datos** sin una ganancia de lectura que lo justifique;
- hay relaciones **muchos a muchos** complejas;
- hay **grandes jerarquías** de datos.

**Desventaja:** la aplicación tiene que hacer **consultas adicionales** (o `$lookup`) para resolver las referencias → más viajes al servidor. [T14, p. 8]

### ¿Dónde guardar la referencia en un 1:N?

Depende del **crecimiento**: si cada editor tiene **pocos libros y acotados**, se puede guardar un arreglo de `_id` de libros en el editor; si **no tiene límite**, ese arreglo crecería sin fin (mutable y creciente) → guardar **`publisher_id` en cada libro**. [T14, pp. 18–20]

### Respuesta modelo para el parcial (2025-2Q 31, 2026-1Q 29)

| | Embebido | Referenciado |
|---|---|---|
| Qué es | Datos relacionados dentro del mismo documento | Documentos separados que se vinculan por `_id` |
| Ventajas | Lecturas rápidas sin `$lookup`; una sola consulta; **escritura atómica** | Sin duplicación; no arriesga el límite de 16 MB; modela bien N:N y conjuntos que crecen |
| Desventajas | Límite de 16 MB; **duplicación**; difícil para N:N; documentos que crecen | Lecturas más lentas (consultas extra o `$lookup`); la atomicidad no abarca varios documentos; la integridad referencial la mantiene la aplicación (no hay FK) |
| Cuándo | Se leen juntos y la cantidad es acotada ("contiene", 1:pocos) | Crecen sin límite, se comparten, o son N:N |

## 3. Shell y CRUD

```javascript
use tienda                         // usa (y crea al primer insert) la base
db                                 // base actual
show dbs; show collections         // también db.getCollectionNames()
db.createCollection("productos")
db.productos.drop()
db.dropDatabase()
```

[T13, pp. 35–37; T15, pp. 12–13]

| Operación | Método actual (`mongosh`) | Histórico (aparece en diapositivas) |
|---|---|---|
| Insertar | `insertOne(doc)`, `insertMany([docs])` | `insert` |
| Consultar | `find(filtro, proyección)`, `findOne()` | |
| Actualizar | `updateOne(filtro, cambios, opciones)`, `updateMany` | `update` |
| Borrar | `deleteOne(filtro)`, `deleteMany(filtro)` | `remove` |
| Contar | `countDocuments(filtro)` | `count` |
| Índice | `createIndex` | `ensureIndex` |

[T15, pp. 9, 12, 14, 25, 27, 29; P10A, pp. 2–6]

Importar: `mongoimport --headerline --db test --collection internos --type tsv < internos.tsv`. [T15, p. 14]

### find: filtro y proyección

```javascript
db.coleccion.find( { filtro }, { proyección } ).sort({ campo: 1 }).skip(n).limit(m)
```

- **Proyección:** `{ nombre: 1, precio: 1, _id: 0 }` → sólo esos campos; **`_id` sale siempre salvo que pongas `_id: 0`**.
- **Ordenar:** `1` ascendente, `-1` descendente: `.sort({name: 1, surname: -1})`. [T13, p. 45]
- `skip` y `limit` para paginar.

### Operadores de consulta

| Necesidad | Sintaxis | SQL equivalente |
|---|---|---|
| Igualdad | `{ ciudad: "Tandil" }` | `ciudad = 'Tandil'` |
| AND (implícito) | `{ a: 1, b: 2 }` | `a = 1 AND b = 2` |
| OR | `{ $or: [ {a: 1}, {b: 2} ] }` | `a = 1 OR b = 2` |
| Comparación | `$gt $gte $lt $lte $ne` | `> >= < <= <>` |
| Rango | `{ pop: { $gt: 10000, $lt: 1000000 } }` | `BETWEEN` (sin extremos) |
| Pertenencia | `$in: [..]`, `$nin: [..]` | `IN`, `NOT IN` |
| Patrón | `{ name: /^P/ }`, `{ nombre: /aiz.*/i }` | `LIKE 'P%'` (i = sin distinguir mayúsculas) |
| Existencia | `{ height: { $exists: false } }` | `IS NULL` (aprox.) |
| Campo anidado | `{ "proveedor.provincia": "Buenos Aires" }` | — |

[T13, pp. 41–44; T15, pp. 21–24; P10A, pp. 3–4]

```javascript
db.towns.find({ name: /^P/, population: { $lt: 10000 } }, { _id: 0, name: 1, population: 1 })
// AND y OR juntos: likes > 10 AND (by = 'tutorials point' OR title = 'MongoDB Overview')
db.mycol.find({ likes: { $gt: 10 }, $or: [ { by: "tutorials point" }, { title: "MongoDB Overview" } ] })
```

[T15, p. 21; T13, p. 44]

> **Trampa del AND implícito:** `{ _id: "mx", name: "United States" }` no devuelve nada: ningún documento cumple las dos. Para "uno u otro" hace falta `$or`. [T15, p. 24]

### Arreglos: `$all`, `$nin`, `$elemMatch` — preguntados en todos los parciales

| Consulta | Significa |
|---|---|
| `{ marcas: "Lenovo" }` | el arreglo **contiene** "Lenovo" |
| `{ marcas: ["Lenovo", "Intel"] }` | el arreglo es **exactamente** ese (mismo orden, sin más elementos) |
| `{ marcas: { $all: ["Lenovo", "Intel"] } }` | contiene **ambos**, en cualquier orden, aunque haya otros |
| `{ marcas: { $in: ["Apple", "Samsung"] } }` | contiene **alguno** |
| `{ marcas: { $nin: ["Apple", "Samsung"] } }` | **ninguno** de sus elementos está en la lista **o el campo no existe** |

[T15, p. 22]

> **`$nin` devuelve también los documentos sin el campo.** Por eso la diapositiva advierte: si escribís mal el nombre del campo (son *case sensitive*), `$nin` devuelve todo. [T15, p. 22]

**`$elemMatch`:** exige que **un mismo elemento** del arreglo cumpla **todas** las condiciones: [T15, pp. 23, 27]

```javascript
// Países que exportan bacon NO sabroso
db.countries.find({ "exports.foods": { $elemMatch: { name: "bacon", tasty: false } } })
// Sin $elemMatch: "algún alimento se llama bacon" Y "algún alimento (quizás otro) no es sabroso"
db.countries.find({ "exports.foods.name": "bacon", "exports.foods.tasty": false })
```

Con los datos de clase, ambas devuelven Canadá; pero si un país exporta bacon **sabroso** y otro alimento **no** sabroso, la segunda lo devuelve por error. Verificado en [tu resolución de P14](../../practica/parcial/solucion.md).

### Actualizar

```javascript
db.towns.updateOne({ name: "Portland" }, { $set: { state: "OR" } })       // asigna un campo
db.players.updateMany({ team: "X" }, { $inc: { goles: 1 } })              // incrementa
db.bandas.updateOne({ _id: 1 }, { $push: { integrantes: "Ana" } })        // agrega al arreglo
db.productos.updateOne({ _id: 101 }, { $mul: { precio: 1.1 } })           // multiplica (+10 %)
db.hits.updateOne({ page: "players" }, { $inc: { hits: 1 } }, { upsert: true })
```

[T15, p. 25; P10A, pp. 4–5; P14, p. 5]

- **Sin operador** (`updateOne(filtro, {campo: v})`) se intentaría **reemplazar** el documento: siempre usá `$set` para cambiar campos.
- **Upsert:** si no encuentra el documento, **lo inserta**. El tercer argumento es un **objeto de opciones** `{ upsert: true }`. [P10A, p. 5]

### Borrar

```javascript
db.countries.deleteOne(badBacon)   // borra el PRIMERO que cumple
db.productos.deleteMany({ stock: 0 })
db.coleccion.deleteMany({})        // ¡borra todos los documentos!
```

[T15, p. 27; P10A, p. 5]

## 4. Índices

- **Índice por defecto en `_id`:** se crea al crear la colección, es **único** (impide dos documentos con el mismo `_id`) y **no se puede borrar**. [T15, p. 28]
- **De un campo:** `db.phones.createIndex({ display: 1 }, { unique: true })` — en el ejemplo, la búsqueda pasa de 61 ms a 0 ms. [T15, p. 29]
- **Sobre campos anidados:** `db.phones.createIndex({ "components.area": 1 })`. [T15, p. 29]
- **Compuesto:** `createIndex({ a: 1, b: -1 })` (aplica la regla del prefijo, como en SQL, [apunte 06](06-planes-de-ejecucion-e-indices.md)).
- `getIndexes()` los lista; `dropIndex(...)` borra uno. [T15, p. 28; P10A, p. 6]
- **`explain("executionStats")`** muestra el plan: `COLLSCAN` (recorre toda la colección) vs. `IXSCAN` (usa un índice), documentos examinados y tiempo. [T14, p. 28; P10A, p. 6]

> **Parcial (2025-2Q 9, 2026-1Q 19):** "¿Qué estructura usan los índices de MongoDB? ¿Hay un índice por defecto? ¿Sobre qué campo?" → **B-tree — Sí — `_id`**.

---

## Errores típicos

- Escribir `{ $_id: ... }` o `{ _id: "campo" }` en lugar de `{ _id: "$campo" }` en un `$group` (ver [apunte 14](14-mongodb-agregacion-replicacion-sharding.md)).
- Usar igualdad de arreglo cuando se pedía "contiene ambos" (`$all`).
- Olvidar que `$nin` trae los documentos sin el campo.
- Consultar un subdocumento con `{ proveedor: { provincia: "BA" } }` (compara el subdocumento **entero**): usar `"proveedor.provincia"`.
- `updateOne` sin `$set`.
- Olvidar `_id: 0` en la proyección cuando se pide "sin el id".
- Embeber algo que crece sin límite.

## Autoevaluación

1. Una tienda guarda pedidos con sus renglones (máximo 50) y clientes con miles de pedidos. ¿Qué embebés y qué referenciás?
2. Escribí: nombre y precio de los productos de categoría "Informática" con precio < 1.000.000, sin `_id`.
3. ¿Qué devuelve `db.p.find({ tags: { $nin: ["a"] } })` para los documentos `{tags: ["a","b"]}`, `{tags: ["b"]}` y `{}`?
4. ¿Por qué hace falta `$elemMatch` para "un alimento que sea bacon y no sea sabroso"?
5. ¿Qué índice existe siempre y qué propiedades tiene?

<details><summary>Respuestas</summary>

1. Embebés los renglones en el pedido (se leen juntos y están acotados); el cliente va en otra colección y cada pedido guarda `cliente_id` (los pedidos crecen sin límite).
2. `db.productos.find({ categoria: "Informática", precio: { $lt: 1000000 } }, { _id: 0, nombre: 1, precio: 1 })`
3. El segundo y el tercero (`$nin` incluye los que no tienen el campo).
4. Porque sin él cada condición puede cumplirla un elemento distinto del arreglo.
5. El de `_id`: único, creado con la colección, no se puede borrar.
</details>

## Para practicar

- TP 9: [parte I](../../material/catedra/practica/tp-09-mongodb-parte-1.pdf), [parte II](../../material/catedra/practica/tp-09-mongodb-parte-2.pdf), [resolución](../../practica/tp-09/solucion.md).
- Adicionales MongoDB de P14 (`productos`, `$nin`, `$elemMatch`): [resolución](../../practica/parcial/solucion.md).
- Páginas resumen: [modelado](../temas/16-mongodb-modelado.md), [consultas y CRUD](../temas/17-mongodb-consultas-y-crud.md).
- Siguiente: [Apunte 14 — MongoDB: agregación, MapReduce, replicación y sharding](14-mongodb-agregacion-replicacion-sharding.md).
