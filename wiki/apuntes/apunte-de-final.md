# Apunte de final — Bases de Datos II

> **Para qué sirve:** leerlo de corrido **antes** de resolver los [finales anteriores](../../practica/finales/README.md) para tener a mano todo lo que el final pide. Condensa los [apuntes 01 a 19](README.md): reglas, tablas de decisión y trampas, sin explicaciones largas. Si algo no cierra, el apunte del tema (indicado en cada sección) lo desarrolla.
>
> **No trae las respuestas de los finales**: están en [la resolución](../../practica/finales/solucion.md), para que puedas practicar sin verlas.
>
> Las citas `[ID, p. N]` remiten al [catálogo](../../material/catalogo.tsv). Lo marcado como *complemento* no consta en el material de la cátedra.

---

## 0. Cómo es el final

- **2023–2025:** 5–7 ítems. V/F **justificando las falsas**, opción múltiple, sentencias (DynamoDB, HBase) y "elegí una base de datos para este caso y justificá".
- **2026-1C:** **20 preguntas de opción múltiple** que recorren toda la materia, con más peso en NoSQL (Cassandra, MongoDB, DynamoDB).
- **Temas que se repiten:** el **náufrago** (CAP), **Redis Sentinel**, "¿por qué las redes sociales no usan Neo4j?", el **XML** sin relaciones, el **videojuego** de puntajes, los **sensores**, y DynamoDB (`put-item`, `query`, GSI).

**Cómo responder:**

1. En "elegí una base", nombrá el motor **y** el criterio técnico (modelo de datos, patrón de acceso, CAP, escala, escrituras). Un motor sin motivo no suma.
2. En V/F, la justificación es la regla de la cátedra en una línea.
3. En opción múltiple, descartá las absurdas (JOIN en Cassandra, FK obligatorias en NoSQL, "siempre/nunca") y quedate con la que respeta el patrón de acceso.
4. Si el enunciado mezcla motores (PostgreSQL vs. MySQL), respondé el concepto y aclará el dialecto.

---

# Parte A — Relacional

## 1. SGBD, MER y derivación (apuntes [01](01-fundamentos-sgbd.md), [02](02-modelo-entidad-relacion.md), [03](03-derivacion-ddl-y-dml.md))

**SGBD** = datos interrelacionados + programas para acceder a ellos. Resuelve los problemas de los archivos: redundancia, acceso, integridad, **atomicidad**, **concurrencia** y **seguridad**. Tiene tres niveles: **físico** (cómo se guarda), **lógico** (qué datos y relaciones) y **de vistas** (qué ve cada usuario). [T01, pp. 3–10]

**MER:** entidad, relación y atributo; cardinalidad **(mín, máx)** leída *look-across* (se escribe del lado de la entidad destino). El identificador puede ser compuesto, pero **nunca multivaluado ni opcional**. [T02, pp. 18–19, 26–33]

**Entidad débil:** su existencia **y su identificación** dependen de la fuerte. Se relaciona (1,1) del lado de la fuerte. **Siempre necesita la clave de la fuerte para identificarse**; si algo la identifica sola, no es débil. [T02, pp. 12, 34]

**Jerarquías:** son dos preguntas independientes.

| | Opción A | Opción B |
|---|---|---|
| ¿Puede estar en varios subtipos? | **Exclusiva:** a lo sumo uno | **Compartida:** varios |
| ¿Todo supertipo está en algún subtipo? | **Total** | **Parcial** |

[T02, p. 35]

**Derivación a tablas:**

| Construcción | Resultado |
|---|---|
| Entidad | Tabla; identificador → PK; compuesto → se despliega; opcional → admite NULL |
| Multivaluado | Tabla aparte: (clave de la entidad, valor) |
| 1:N | PK del lado 1 como **FK en el lado N** (`NOT NULL` si el mínimo es 1) |
| N:N / ternaria | Tabla nueva; PK = yuxtaposición de las PK, cada una FK |
| Unaria 1:N | FK a la misma tabla, renombrada por el rol |
| **Débil** | PK = **PK de la fuerte (también FK) + clave parcial** |
| **Jerarquía** | Tabla del supertipo + una por subtipo con **PK = PK del supertipo (también FK)**. **Exclusiva → atributo discriminante (`tipo`) en el supertipo**: así se reconoce a simple vista. En la compartida no hay un único discriminante. |

[T03, pp. 7–22]

- `ALTER TABLE … ADD CONSTRAINT` / `SET NOT NULL` **valida los datos existentes**: si alguno no cumple, falla. [T04, p. 5]
- MySQL: `MODIFY COLUMN` (no `ALTER COLUMN … TYPE`), `DROP FOREIGN KEY`, `DROP PRIMARY KEY`.

## 2. Consultas SQL y NULL ([04](04-consultas-sql.md))

**Orden lógico:** `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT`. Por eso no hay agregación en `WHERE` (va en `HAVING`), y toda columna del `SELECT` fuera de una agregación va en el `GROUP BY`. [T05A, pp. 31–35]

| Expresión | Resultado |
|---|---|
| `COUNT(*)` | filas |
| `COUNT(col)` | valores **no NULL** |
| `COUNT(DISTINCT col)` | distintos no NULL |
| `SUM/AVG/MIN/MAX` | **ignoran NULL**; si todos son NULL (o no hay filas) → **NULL**, no 0 |

[T05A, pp. 24–27; T05B, p. 29]

**NULL** no es un valor. Aritmética con NULL → NULL. **Cualquier comparación con NULL (incluso `NULL = NULL`) → UNKNOWN.** [T05B, pp. 26–28]

- `WHERE` sólo deja pasar **TRUE**; un `CHECK` acepta **TRUE o UNKNOWN** (un `CHECK` sobre NULL pasa). [T09, pp. 17, 20]
- `NOT UNKNOWN = UNKNOWN`. `F AND U = F`; `T OR U = T`; lo demás con U da U.
- `DISTINCT`/`GROUP BY` tratan los NULL como iguales.
- **Trampa de `NOT IN`:** si la subconsulta devuelve un NULL, el resultado queda **vacío**. Para "los que no tienen…" usá `NOT EXISTS` o `LEFT JOIN … IS NULL`. [T05B, p. 30]
- Preguntá por nulos con `IS [NOT] NULL`, nunca con `= NULL`.

**Joins:** el inner descarta las filas sin pareja; el `LEFT JOIN` las conserva con NULL. Una jerarquía se consulta con `LEFT JOIN` a cada subtipo + `COALESCE`/`CASE`. MySQL no tiene `FULL JOIN`. [T05B, pp. 6, 31]

**Patrones:** "al menos N distintos" → `HAVING COUNT(DISTINCT …) >= N`; "ninguno/todos" → `NOT EXISTS`; "aunque no tenga" → `LEFT JOIN`; "los 3 más" → `ORDER BY … LIMIT 3`.

## 3. Vistas ([05](05-vistas.md))

Una vista es una consulta con nombre: una tabla **virtual** que no guarda datos. [T06, p. 3]

**¿Es actualizable?** Debe **preservar la clave**: cada fila de la tabla base aparece a lo sumo una vez en la vista. La propiedad es **estructural, no depende de los datos actuales**. [T06, p. 11]

- Vista de una tabla (σ-π): conserva la PK y **no tiene** agregación, datos derivados, `DISTINCT` ni subconsultas en el `SELECT`. [T06, p. 12]
- **`GROUP BY`/`SUM` → no es automáticamente actualizable** (una fila resume muchas).
- Vista de un join: sólo se modifica **una** tabla, la que preserva la clave (la "más específica", la que tiene la FK: el subtipo, el lado N o la tabla de la relación N:N). [T07, pp. 4–8]
- Vistas sobre vistas: es actualizable sólo si la de abajo lo es. [T06, p. 10]

**`WITH CHECK OPTION`:** rechaza un `INSERT`/`UPDATE` **hecho a través de la vista** que dejaría la fila fuera del `WHERE` (evita la *migración de tuplas*). Sin WCO, la fila se escribe en la base y desaparece de la vista. No afecta al `DELETE`. [T06, pp. 14–15]

- **CASCADED** (default, el más estricto): chequea esta vista **y todas las de abajo**.
- **LOCAL:** sólo esta vista (y las de abajo que tengan WCO propio).

**Materializada:** **calcula y guarda físicamente** el resultado, se puede indexar y es **más rápida** que re-ejecutar el `SELECT`. Lee lo guardado, **no va a las tablas base** en cada consulta, y **puede quedar desactualizada** hasta un refresh (PostgreSQL: `REFRESH MATERIALIZED VIEW`, *complemento*). MySQL no la tiene. [T07, pp. 17–21]

**`INSTEAD OF`:** un trigger que hace actualizable una vista que no lo es; MySQL no lo soporta. [T07, pp. 11–12]

## 4. Planes de ejecución e índices ([06](06-planes-de-ejecucion-e-indices.md))

| | ¿Ejecuta? | Muestra |
|---|---|---|
| `EXPLAIN` | **No** | Plan **estimado** |
| `EXPLAIN ANALYZE` | **Sí** | Plan + tiempos y filas **reales**, planificación y ejecución |

[T08, pp. 1–2] Para medir un `UPDATE`/`DELETE` sin cambiar nada: `BEGIN; EXPLAIN ANALYZE …; ROLLBACK;`.

- El plan se lee **de adentro hacia afuera**; `cost` está en unidades abstractas, no en ms. Si las filas estimadas y las reales difieren mucho, faltan estadísticas (`ANALYZE`).
- **PK/UNIQUE crean un índice automáticamente.** [P05, pp. 1–2]
- **Prefijo izquierdo:** un índice `(a, b)` sirve para `a` y para `a, b`, **no para `b` sola**. `LIKE '%x'` no usa el índice.
- **Seq Scan aunque haya índice:** cuando hay que leer casi todo (`COUNT(*)` de toda la tabla, condición poco selectiva). Con igualdad, `MIN`/`MAX` u `ORDER BY` sobre la columna indexada, el índice sí ayuda. [T08, pp. 3–5, 18–21]
- Los índices aceleran lecturas y **penalizan escrituras** (*complemento*).

| | B-tree | Hash |
|---|---|---|
| `=` | Sí | **Sí, muy rápido** |
| Rangos, `ORDER BY`, `LIKE 'x%'` | Sí | **No** |
| Parte de la clave | Sí (prefijo) | No |

[T11, pp. 32–38] **Login por `userID` (igualdad exacta) → índice hash** es la respuesta de cátedra (`CREATE INDEX … USING HASH`). Matices: si es PK ya tiene índice; en InnoDB `USING HASH` crea igual un B-tree (*complemento*).

## 5. Integridad ([07](07-integridad-y-restricciones.md)) y triggers ([08](08-triggers-y-sql-procedural.md))

**Por alcance:**

| Alcance | Involucra | Recurso |
|---|---|---|
| Dominio/atributo | 1 columna | `CHECK` de columna, `DOMAIN` |
| Registro/tupla | Varias columnas **de la misma fila** | `CHECK` sin subconsulta |
| Tabla | **Varias filas** ("máximo 5 por socio") | `CHECK` con subconsulta (**no en MySQL**) → trigger |
| Global | Varias tablas | `CREATE ASSERTION` (**nadie la implementa**) → triggers |

[T09, p. 15; T10, pp. 14–18] **En MySQL, `CHECK` sólo mira la fila actual y no admite subconsultas:** contar otras filas exige un trigger. "Si P entonces Q" = `NOT P OR Q`.

**FK y acciones referenciales** (se disparan al borrar o modificar en la tabla **referenciada**): [T09, pp. 8–11]

| Acción | Efecto |
|---|---|
| `NO ACTION` (default) / `RESTRICT` | Rechaza |
| `CASCADE` | Propaga el borrado o la modificación |
| `SET NULL` / `SET DEFAULT` | Pone NULL / el default en la FK |

Insertar en la referenciante una FK inexistente → **siempre se rechaza**. Seguí la cascada: si un eslabón rechaza, se rechaza todo.

**MATCH** (FK compuesta con algún NULL): **SIMPLE** acepta si hay algún NULL; **PARTIAL** exige que las columnas no nulas coincidan con alguna fila; **FULL** exige todo NULL o nada NULL. MySQL usa siempre SIMPLE. [T09, pp. 12–14]

**Triggers (ECA):** evento + tiempo (`BEFORE`/`AFTER`/`INSTEAD OF`) + granularidad (`FOR EACH ROW` / **`STATEMENT`, el default del estándar**). Un `INSERT` sólo tiene `NEW`; un `DELETE`, sólo `OLD`. La acción es atómica: si falla, se deshace también la sentencia que lo disparó. [T09, pp. 26–32]

- **Un trigger no es una RI:** no valida los datos ya cargados. Usalo sólo cuando lo declarativo no alcanza. [T09, p. 37]
- Las restricciones de **transición** ("el sueldo no baja") se hacen con trigger (`OLD` vs. `NEW`).
- MySQL: sólo `ROW`, un evento por trigger, sin `INSTEAD OF`; el error se lanza con `SIGNAL SQLSTATE '45000'`.

## 6. Seguridad ([09](09-seguridad.md))

**Autenticación** = quién sos; **autorización** = qué podés hacer. [T11, p. 5]

**Grafo de permisos:** sólo podés otorgar lo que tenés **con `WITH GRANT OPTION`**. Un usuario conserva un permiso mientras haya **un camino desde la raíz**. `REVOKE … CASCADE` borra todo lo que queda sin camino. *(Las reglas del grafo son complemento, consistente con P08A.)* MySQL no implementa el `REVOKE … CASCADE`.

## 7. Transacciones y concurrencia ([10](10-transacciones-y-concurrencia.md))

**ACID:** **Atomicidad** = todo o nada; **Consistencia** = de un estado válido a otro; **Aislamiento** = como si fueran en serie; **Durabilidad** = lo confirmado persiste. [T11, pp. 16–17]

- **Control de concurrencia:** controla la interacción entre transacciones concurrentes para no destruir la consistencia. **Secuencial:** una transacción no empieza hasta que termina la anterior; la concurrente las superpone (más productividad, menos espera). [T11, pp. 21–22]

| Anomalía | Qué pasa |
|---|---|
| **Race condition / actualización perdida** (*lost update* es complemento) | Dos `UPDATE` sobre el mismo dato; uno pisa al otro |
| **Dirty read** | Se lee un dato **no confirmado** de otra transacción |
| **Non-repeatable read** | Releés **una fila** y su valor cambió (`UPDATE` confirmado en el medio) |
| **Phantom read** | Repetís la consulta y **aparecen o desaparecen filas** (`INSERT`/`DELETE`) |
| *Deadlock* | Espera circular entre bloqueos (no es una escritura perdida) |

[T11, pp. 23–24]

| Nivel | Evita |
|---|---|
| READ UNCOMMITTED | nada |
| READ COMMITTED | dirty |
| REPEATABLE READ | + non-repeatable |
| SERIALIZABLE | + phantom |

[T11, p. 28]

- **Bloqueo compartido (S):** varios **leen**, nadie escribe. **Exclusivo (X):** **uno** lee y escribe, nadie más hace nada. [T11, p. 25]
- **Optimista:** no bloquea; verifica antes de confirmar y reintenta si hubo conflicto. [T11, p. 26]
- **Timestamp ordering:** las operaciones conflictivas se ejecutan **en el orden de los sellos**: gana la de **timestamp más bajo** (no es orden inverso). [T11, p. 27]

## 8. Recovery y WAL ([11](11-recovery-y-wal.md))

- **Regla WAL:** el log record va a disco **antes** que la página, y el `COMMIT` espera el `fsync` **del log** (no de las páginas). [T12, p. 4]
- **ARIES:** analysis (desde el checkpoint) → **redo de todo** (también de las abortadas) → **undo** de las no confirmadas. Redo da durabilidad; undo, atomicidad. [T12, p. 6]
- PostgreSQL: un único WAL (recovery, replicación y PITR); sin undo log, gracias a MVCC. InnoDB: **redo log ≠ binlog** (el binlog es lógico, para replicación y PITR), más undo log y doublewrite. [T12, pp. 8–12]

---

# Parte B — NoSQL

## 9. Marco NoSQL ([12](12-nosql-cap-y-persistencia-poliglota.md))

**Escalabilidad:** **vertical** = mejorar **un** equipo (más CPU, RAM, disco). **Horizontal** = **agregar nodos** baratos. Para escalar horizontalmente: **sharding** (cada nodo tiene una parte; escala capacidad) y **replicación** (copias; disponibilidad). [T13, pp. 9–10]

**SQL vs. NoSQL:** el relacional impone **esquema** (tablas, tipos, restricciones) y ACID. NoSQL **no impone estructura**, escala horizontalmente y prioriza disponibilidad. Para decidir, mirá la estructura de los datos, la necesidad de transacciones, el volumen y el patrón de consultas. [T13, pp. 3–4, 28]

### CAP

| | Definición de cátedra |
|---|---|
| **C** | Una vez escrito, **todos** ven el dato **actualizado** |
| **A** | El servicio **responde siempre**, sin degradación |
| **P** | La operación se completa **aunque falle una parte de la red** |

[T13, pp. 12–17] **CP** = consistente, puede dejar de responder; **AP** = responde, puede dar datos viejos; **CA** = sin particiones (no distribuido).

| Motor | CAP según la fuente |
|---|---|
| MongoDB | **CP** [T13, p. 18] |
| Cassandra | **AP** [T13, p. 18] |
| MySQL / PostgreSQL | **CA** [T13, p. 18] |
| Neo4j HA (master–slave) | **AP** [T17, p. 40] |
| Redis / Neo4j en una instancia | **CA** [T19, p. 36] |
| Redis (guía visual) | **CP** [T20, p. 31] |
| Paper Dynamo | **AP** [T20, p. 31]; DynamoDB: AP por diseño (*argumento*, T20 no lo etiqueta) |

Si la fuente no es única, **decí de qué arquitectura hablás**.

**Cómo leer el náufrago** (aislado en una isla, le preguntan quién es el presidente):

- No se comunica con el resto → **partición (P)**.
- Contesta con un dato viejo → **no es consistente (C)**, pero **sí disponible (A)**: elige responder → **AP**.
- La botella con una nota que llegó tarde = **actualización asíncrona** → el modelo de **consistencia eventual** (BASE). Al justificar, aclarala como propiedad del sistema ("las réplicas convergen si dejan de llegar cambios").
- La botella no cambia que siga respondiendo: sigue disponible.

**BASE** = Basically Available, Soft state, **Eventual consistency**: acepta inconsistencias transitorias a cambio de disponibilidad. [T13, pp. 19–20]

**Familias:**

| Familia | Motores | Bueno para |
|---|---|---|
| Clave-valor | Redis, DynamoDB, Riak | Caché, sesiones, perfiles por id, contadores, rankings |
| Documentos | MongoDB | Estructura variable, objetos autocontenidos, acceso a campos internos |
| Familias de columnas | Cassandra, HBase | Escrituras masivas, series de tiempo, IoT, eventos |
| Grafos | Neo4j | Relaciones, caminos, recomendaciones, redes |

[T13, pp. 21–27]

**Persistencia políglota** = usar **distintas bases** en una misma aplicación, cada una para lo que mejor resuelve. **Programación políglota** = usar distintos **lenguajes**. [C01, pp. 4–6]

## 10. MongoDB ([13](13-mongodb-modelado-crud-indices.md), [14](14-mongodb-agregacion-replicacion-sharding.md))

Documentos **BSON**, `_id` único (ObjectId por defecto), sin esquema fijo, **16 MB por documento**. CP. Atomicidad **por documento**. [T13, pp. 29–31; T14, p. 6]

### Embeber vs. referenciar (pregunta fija)

| Embeber | Referenciar |
|---|---|
| Relación **"contiene"** o 1:pocos | **N:N grandes**, jerarquías grandes |
| Los datos **se consultan juntos** | Los datos **se actualizan por separado** |
| Cantidad **acotada** | Conjuntos que **crecen sin límite** |
| Una lectura y una escritura atómica | Sin duplicación; integridad a cargo de la aplicación |
| Contra: duplicación, 16 MB | Contra: consultas extra o `$lookup` |

[T14, pp. 3–8, 18–20] **Regla:** si un dato compartido **cambia** (el nombre de una categoría) y está copiado en miles de documentos, referencialo. En un 1:N que crece, la referencia va **en el lado N** (`publisher_id` en cada libro).

### Consultas

```javascript
db.c.find({ filtro }, { campo: 1, _id: 0 }).sort({ campo: -1 }).limit(n)
{ a: 1, b: 2 }                         // AND implícito
{ $or: [ {a: 1}, {b: 2} ] }
{ x: { $gt: 1, $lte: 9 } }             // $gt $gte $lt $lte $ne $in $nin
{ "sub.campo": "v" }                   // campo anidado (no { sub: { campo: "v" } })
{ arr: { $all: ["a", "b"] } }          // contiene ambos, en cualquier orden
{ arr: { $elemMatch: { n: "x", ok: false } } }  // UN mismo elemento cumple todo
db.c.updateOne({ _id: 1 }, { $set: { "campo.sub": v } })   // $inc $push $mul; { upsert: true }
```

[T15, pp. 21–27; P10A, pp. 3–5]

- `$nin` **también devuelve los documentos sin el campo**.
- `updateOne` sin `$set` **reemplaza** el documento.
- Índices: **B-tree**; el de **`_id` existe siempre**, es único y no se borra. `explain()`: `COLLSCAN` vs. `IXSCAN`. [T15, pp. 28–29]

### Agregación

`$match` (`WHERE`; si va después del `$group`, `HAVING`) → `$group` → `$sort` → `$project` → `$limit`; `$unwind` despliega un arreglo; `$lookup` es un *left outer join*. [T15, pp. 31–34; T13, pp. 48–49]

```javascript
{ $group: { _id: "$campo", n: { $sum: 1 }, total: { $sum: "$monto" } } }
```

**La clave es `_id` (sin `$`) y el valor es `"$campo"` (con `$` y comillas).** `$sort` usa el nombre del acumulador.

**Replicación ≠ sharding:** el **replica set** (primario + secundarios, failover automático) da **disponibilidad**; el **sharding** (shards + `mongos` + config servers + shard key) da **escala horizontal**. Se combinan: cada shard es un replica set. [C02, pp. 1–2]

## 11. Cassandra ([15](15-cassandra-modelo-y-cql.md), [16](16-cassandra-arquitectura.md))

Familia de columnas, **peer-to-peer sin maestro**, escala **lineal** y horizontal, **AP**, consistencia **configurable por operación**. Keyspace ≈ base (define la replicación); tabla ≈ tabla. **No hay JOIN, ni FK, ni normalización.** [T16, pp. 11–14, 22, 29]

### Modelado (lo más preguntado)

1. **Se diseña desde las consultas:** una tabla por patrón de consulta.
2. **Duplicar datos es lo esperado** (desnormalización), para responder cada consulta sin JOIN.
3. Cada consulta debe leer **una partición** (o pocas).

[T16, pp. 13, 16–19]

`PRIMARY KEY ((partition key), clustering1, clustering2)`:

- **Partition key:** su hash decide **en qué nodo** está la fila; las filas con la misma partition key están **juntas**.
- **Clustering columns:** **ordenan** dentro de la partición y hacen única la fila.
- **Los paréntesis cambian todo:** `(a, b, c)` particiona por `a`; `((a, b), c)`, por el par.

[T16, pp. 63–69]

**`WHERE` válidos:** toda la partition key con `=`/`IN`; después las clustering **de izquierda a derecha sin saltear**, con un rango sólo en la última; `ORDER BY` sólo sobre clustering. Cualquier otra cosa → error, salvo **`ALLOW FILTERING`** (recorre todo, no optimiza) o un **índice secundario** (no recomendado con alta cardinalidad). Si la consulta es frecuente, **otra tabla** particionada por esa columna. Cassandra **no crea índices sola**. [T16, pp. 61–62, 67–71]

**Elegir la partition key:**

- Debe ser lo que la consulta fija con `=` (el dispositivo, el usuario, el aeropuerto).
- **Nunca** una columna que no se consulta (temperatura) ni algo que disperse una entidad en millones de particiones (el timestamp solo).
- Si la partición crece sin límite, agregá un **bucket** temporal: `((id_sensor, dia), ts)`.
- "Últimas N" → `WITH CLUSTERING ORDER BY (ts DESC)` + `LIMIT N`.

`INSERT` es un **upsert** (si la clave se repite, pisa sin error). `SimpleStrategy` o `NetworkTopologyStrategy` con su RF.

### Arquitectura

- **Anillo de tokens**; **coordinador** = el nodo que recibe el pedido (cualquiera); **gossip** para el estado del cluster. [T16, pp. 12, 24–28]
- **Escritura:** **commit log (disco, durabilidad)** → **memtable (memoria)** → ya es exitosa → flush a **SSTable (disco, inmutable)** → **compactación**. **Escribir es barato** (secuencial, no lee antes); leer es caro (memtable + varias SSTables). [T16, pp. 30–34]
- **Borrar** = escribir un **tombstone**; se elimina en la compactación después del **período de gracia** (si no, una réplica caída "resucita" el dato). [T16, pp. 38–39]
- **Bloom filter:** "no está" es seguro; "puede estar" admite **falsos positivos**, nunca falsos negativos. Evita abrir SSTables. [C04]

### Consistencia

- **RF** = cuántas copias hay; **CL** = cuántas réplicas deben responder (la escritura va a todas igual).
- **QUORUM = ⌊RF/2⌋ + 1** (RF 3 → 2; RF 5 → 3).
- **Consistencia fuerte si R + W > RF** (*complemento*); `QUORUM` + `QUORUM` la da.
- Lectura: *direct read* a una réplica + *digest* (hash) a las otras → si difieren, gana el **timestamp más nuevo** y se hace **read repair**. [T16, pp. 41–46; C05]

**Por qué gana en escritura masiva** (juego, sensores, logística): escrituras baratas, escala lineal sin master que sea cuello de botella, AP y modelo por clave + tiempo. Limitaciones: no ordena globalmente entre particiones, y las agregaciones (`avg`) conviene precalcularlas en tablas de resumen o hacerlas en la aplicación. [T16, pp. 5–6, 9, 11, 32–33, 73]

## 12. Neo4j ([17](17-neo4j.md))

Grafo **de propiedad** nativo (nodos, relaciones dirigidas con tipo, propiedades, labels), **ACID**, sin esquema rígido. Ir al vecino es un paso, sin importar el tamaño del grafo. **Ideal para:** redes sociales, recomendaciones, **caminos** (`shortestPath`), fraude, rutas y distancias entre nodos conectados. [T17, pp. 3–6, 14, 18, 39]

```cypher
MATCH (a:Person {name: "Ana"})-[:FRIEND*2..3]-(b:Person) RETURN DISTINCT b.name   // *2..3 = saltos
MATCH path = shortestPath( (a)-[:RUTA*..10]-(b) ) RETURN path
MERGE (p:Persona {id: 1})            // busca el patrón completo; si no existe, lo crea
MATCH (n) DETACH DELETE n            // DELETE de un nodo con relaciones falla
```

- `CREATE` siempre crea; `MATCH` busca; `MERGE` busca o crea. `MERGE` **no reemplaza** una restricción `UNIQUE` ante concurrencia. [C06, pp. 2–5]
- `-->` exige el sentido; `--` lo ignora.

**¿Por qué Instagram, Twitter o Facebook no usan Neo4j?** No es por el modelo (el grafo es el natural para una red social), es por la **escala**:

- **No hace sharding de subgrafos**: HA replica el **grafo completo** en cada servidor. [T17, p. 40]
- "No distribuye datos". [T19, p. 36]
- En Causal Clustering las escrituras pasan por **un líder Raft**. [C06, pp. 6–11]

Con miles de millones de usuarios y escrituras, necesitan particionar horizontalmente (Cassandra/HBase), en una arquitectura políglota.

**Clustering:** HA master–slave (AP, para cargas de mayormente lectura) o Causal Clustering con Raft (escritura por **mayoría**; **N ≥ 2F + 1**; secundarios de sólo lectura; *bookmarks* para leer lo propio). [T17, pp. 36, 40; C06]

## 13. Redis y clave-valor ([18](18-redis-y-clave-valor.md))

**Clave-valor:** tabla hash; **GET/PUT/DEL por clave**; el **valor es opaco**. Conviene para **sesiones, perfiles por `userId`, carritos, caché**. **No** conviene para relaciones, transacciones de varias operaciones ni **consultas por el contenido del valor** (atributos internos, `GROUP BY`). [T18, pp. 2–7]

**Redis:** estructuras **en memoria** con persistencia opcional; puerto 6379; más de 100.000 `SET`/s. [T18, p. 9; T19, pp. 1–5]

| Necesito | Estructura |
|---|---|
| Valor, contador (`INCR`) | String |
| Objeto con campos | Hash (`HSET`/`HGETALL`) |
| Cola / pila / últimos N | Lista (`LPUSH`/`RPOP`) |
| Pertenencia, intersecciones | Set |
| **Ranking por puntaje** | **Sorted set** (`ZADD`, `ZREVRANGE … WITHSCORES`) |

[T19, pp. 6–16] `EXPIRE`/`TTL` lo convierten en caché.

- **Transacciones:** `MULTI` encola, `EXEC` ejecuta sin intercalar a otros clientes, `DISCARD` **cancela sin ejecutar** (no es `ROLLBACK`). **No hay rollback** si un comando falla en el `EXEC`. `WATCH` = bloqueo optimista. [T18, pp. 12–14; T19, p. 7]
- **Persistencia:** **RDB** (snapshots; se pierde lo escrito desde el último) vs. **AOF** (log de cada escritura; con `fsync` cada segundo se pierde hasta ~1 s). Recomendado: AOF + RDB. [T18, pp. 17–24]
- **Replicación** maestro–réplica. **Sentinel:** **vigila** maestro y réplicas y, si el maestro cae, **inicia él mismo el failover** (no un administrador) cuando hay **quórum**; se recomiendan **al menos 3 Sentinel** para un quórum de 2. [T18, pp. 15–16, 25–27] Que el cliente le pregunte al Sentinel dónde está el master (*proveedor de configuración*) es complemento: no está en las diapositivas.
- **Límite:** la RAM de una máquina y la persistencia opcional; según T19, "no distribuye datos". [T19, pp. 34–36]

## 14. DynamoDB ([19](19-dynamodb.md))

Servicio **administrado** de AWS, clave-valor + documentos, replicado en varias zonas, **400 KB por ítem**. **No es** el sistema del paper *Dynamo*. Tabla / **ítem** / **atributo**; al crear la tabla sólo se declaran los atributos de la clave. **JSON tipado** (`"S"`, `"N"`; los números van como string). [T20, pp. 4–17]

- **Partition key (HASH)** decide la partición; **sort key (RANGE)** ordena dentro y permite rangos. Es la misma idea que Cassandra.

| Operación | Cuándo |
|---|---|
| `get-item` | **Clave completa** → un ítem |
| `query` | **Igualdad en la partition key** (+ condición sobre la sort key) |
| `scan` | Recorre **toda** la tabla (caro); `--filter-expression` filtra después de leer |

[T20, pp. 12–16, 22]

```bash
aws dynamodb put-item --table-name T --item '{"Email": {"S": "a@x.com"}, "Edad": {"N": "35"}}'
aws dynamodb query --table-name T \
  --key-condition-expression 'Email = :e AND Fecha > :f' \
  --expression-attribute-values '{":e": {"S": "a@x.com"}, ":f": {"S": "2025-01-01"}}'
# con DynamoDB Local, agregar --endpoint-url http://localhost:8000
```

**Índices:** **LSI** = misma partition key, otra sort key, **sólo al crear la tabla**. **GSI** = **cualquier atributo como clave**, **se puede agregar después**. [T20, pp. 17–21]

**Diseño desde la consulta:**

- "Todos los X de un cliente ordenados por fecha" → PK `idCliente`, SK `fecha` (un `query`).
- Buscar por un atributo que **no es parte de la clave** (`idPedido`, `categoria`) → sin índice sólo queda `scan`; lo correcto es un **GSI** sobre ese atributo.
- "Último pedido de un cliente" o "entre dos fechas" → `query` sobre la SK; no hace falta índice.

**Capacidad:** RCU = 4 KB/s; WCU = 1 KB/s. Lectura fuerte = el doble que la eventual. **Consistencia por ítem**, sin atomicidad entre ítems. [T20, pp. 6, 22–23]

## 15. Lo que aparece en finales pero no en el material (*complemento*)

- **HBase:** familias de columnas; **versiona** cada celda por timestamp (la familia fija cuántas versiones guardar). Al crear la tabla se declaran **sólo las familias**: `create 'tabla', 'familia1', 'familia2'`. La row key es implícita y las columnas se crean al escribir (`put 'tabla', '1', 'familia1:c1', 'valor'`). Cassandra guarda un timestamp por columna, pero lo usa para resolver conflictos, no para consultar versiones.
- **PostGIS:** `ST_X(geom)` / `ST_Y(geom)`. `ST_Distance` con **`geometry`** devuelve la distancia en las unidades del SRID (**grados** en 4326); con **`geography`**, en **metros**. WKT: `POINT(lon lat)`, separados por espacio.

---

# Parte C — Elegir una base: tabla de decisión

| Si el caso dice… | Elegí | Porque |
|---|---|---|
| Archivos **XML/JSON sin relación**, estructura distinta, **acceder o modificar un campo** | **Documentos (MongoDB)** | Esquema flexible; consulta y `$set` sobre campos internos. Clave-valor no sirve: el valor es opaco |
| **Relaciones, caminos más cortos**, vínculos, distancias entre nodos conectados, recomendaciones | **Grafos (Neo4j)** | Recorridos nativos, `shortestPath`, relaciones con propiedades |
| **Escrituras masivas** (millones por segundo), eventos, sensores, series de tiempo, AP, escala horizontal | **Familias de columnas (Cassandra)** | Escritura barata, escala lineal, peer-to-peer, AP; clave por entidad + tiempo |
| **Ranking** de puntajes en tiempo real | **Redis sorted set** (complemento de Cassandra si hay que persistir a escala) | `ZADD`/`ZREVRANGE` en memoria; Redis solo no reparte datos y su persistencia es opcional |
| **Sesiones, caché, perfiles por `userId`**, latencia mínima, sin consultar campos internos | **Clave-valor (Redis)** | GET/PUT por clave, en memoria, `EXPIRE` |
| Acceso por clave a gran escala **sin operar servidores** | **DynamoDB** | Administrado; diseño PK/SK + GSI |
| **Versionado** de datos | **HBase** (complemento) | Versiones por celda |
| Esquema estricto, **transacciones ACID**, joins, integridad | **Relacional (MySQL/PostgreSQL)** | Esquema, restricciones, ACID; CA |
| Varios patrones a la vez (registro + relaciones + caché) | **Persistencia políglota** | Cada patrón al motor que mejor lo resuelve |

**Plantilla de justificación (3–4 líneas):** *modelo de datos* que encaja → *patrón de acceso* (por clave, por relación, por rango de tiempo) → *requisito no funcional* (escrituras, CAP, escala) → por qué **no** sirve la alternativa obvia.

---

## Checklist de trampas (repasala al final)

- [ ] `COUNT(col)` ignora NULL; `NULL = NULL` → UNKNOWN; `NOT IN` con NULL → vacío.
- [ ] `EXPLAIN` no ejecuta; `EXPLAIN ANALYZE` sí.
- [ ] Hash: sólo igualdad. Índice compuesto: prefijo izquierdo.
- [ ] Vista con agregación o `DISTINCT` → no actualizable. WCO **CASCADED** es el default y el más estricto.
- [ ] Materializada: datos guardados, rápida, puede quedar desactualizada; no va a la tabla base en cada `SELECT`.
- [ ] Débil: siempre necesita la clave de la fuerte. Exclusiva → discriminante en el supertipo.
- [ ] `CHECK` de MySQL: sólo la fila actual; contar filas → trigger.
- [ ] Compartido = varios leen; exclusivo = uno lee y escribe. Timestamp: gana el más bajo.
- [ ] Phantom = filas nuevas (SERIALIZABLE); non-repeatable = valor cambiado (REPEATABLE READ).
- [ ] Vertical = mejorar un equipo; horizontal = agregar nodos.
- [ ] MongoDB CP, Cassandra AP, relacionales CA; Neo4j y Redis: depende de la fuente y la arquitectura.
- [ ] `_id: "$campo"` en `$group`; `$nin` trae los documentos sin el campo; `$elemMatch` = un mismo elemento.
- [ ] Cassandra: desde las consultas, duplicar está bien, sin JOIN, sin índices automáticos; partition key = lo que se fija con `=`.
- [ ] QUORUM = ⌊RF/2⌋ + 1; fuerte si R + W > RF. Commit log en disco, memtable en memoria, SSTable inmutable.
- [ ] Bloom: falsos positivos sí, falsos negativos no.
- [ ] Neo4j no particiona subgrafos → no escala a redes sociales gigantes.
- [ ] Clave-valor: no consulta por atributos internos. `DISCARD` ≠ `ROLLBACK`. Sentinel inicia solo el failover, con quórum (al menos 3).
- [ ] DynamoDB: `query` requiere igualdad en la partition key; un atributo fuera de la clave → `scan` o GSI. LSI sólo al crear la tabla; GSI después.

---

**Después de leerlo:** resolvé los [finales anteriores](../../practica/finales/README.md) y comparalos con [la resolución](../../practica/finales/solucion.md). Para profundizar un tema, volvé al [índice de apuntes](README.md).
