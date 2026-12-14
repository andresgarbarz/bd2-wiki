# Exámenes anteriores y ejercicios resueltos por vos

Los **finales** (2023–2026) están aparte, en [finales anteriores](../finales/README.md).

Copia sin cambios de tus resoluciones del repositorio personal `BDD-II-ITBA/Parcial/`. Los archivos conservan tus respuestas tal como las escribiste. Las correcciones y aclaraciones están **sólo en este README**.

**Qué hay y qué falta:**

- De los parciales **2025-2Q** y **2026-1Q** hay **sólo tus respuestas numeradas**: los enunciados no están en ninguno de los dos repositorios. Algunos ítems V/F o de opción múltiple quedan sin tema identificable.
- Las preguntas de **Neo4j** de esos parciales están marcadas `SKIP`: las salteaste. Estudialas con el [apunte 17](../../wiki/apuntes/17-neo4j.md).
- De **2023-2Q** y **sin fecha**, algunos archivos incluyen el enunciado y otros sólo la respuesta.
- `p14-tus-resoluciones/` es tu resolución de la guía de ejercicios tipo parcial [P14](../../material/catedra/practica/p14-ejercicios-tipo-parcial.pdf). La resolución de referencia de la wiki está en [parcial/solucion.md](../parcial/solucion.md).

## Patrón del examen

Los dos parciales completos (33 y 35 ítems) repiten casi la misma estructura. Estos temas aparecen **en todos**:

| Tema que siempre aparece | Forma típica | Apunte |
|---|---|---|
| ¿Procede o no la operación? (FK, `ON DELETE`/`UPDATE`, unicidad, `MATCH SIMPLE/FULL`) | Varios ítems "procede / no procede por…" | [07](../../wiki/apuntes/07-integridad-y-restricciones.md) |
| `CHECK` de sueldo/comisión: qué hace, tipo de restricción, si valida datos existentes | I, II, III | [07](../../wiki/apuntes/07-integridad-y-restricciones.md) |
| Vista `ConstructorVIP` con `GROUP BY`/`HAVING` y si es actualizable | Escribir la vista y justificar | [05](../../wiki/apuntes/05-vistas.md) |
| Grafo de permisos (U0…U3, `WITH GRANT OPTION`) | Qué privilegios tiene cada usuario al final | [09](../../wiki/apuntes/09-seguridad.md) |
| Persistencia vs. programación políglota | I y II | [12](../../wiki/apuntes/12-nosql-cap-y-persistencia-poliglota.md) |
| CAP de un motor (Cassandra AP, MySQL CA) | Respuesta corta | [12](../../wiki/apuntes/12-nosql-cap-y-persistencia-poliglota.md) |
| Leer un pipeline de agregación / escribir uno | Lenguaje natural ↔ `aggregate` | [14](../../wiki/apuntes/14-mongodb-agregacion-replicacion-sharding.md) |
| Índice por defecto de MongoDB | "B-Tree – Sí – `_id`" | [13](../../wiki/apuntes/13-mongodb-modelado-crud-indices.md) |
| Embebido vs. referenciado en MongoDB | Ventajas y desventajas | [13](../../wiki/apuntes/13-mongodb-modelado-crud-indices.md) |
| Partition key vs. clustering key; qué `WHERE` acepta Cassandra | Explicar / elegir opciones | [15](../../wiki/apuntes/15-cassandra-modelo-y-cql.md) |
| Commit log / Memtable / SSTable | Identificar componentes | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| `QUORUM` y `R + W > RF` | Cálculo y justificación | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| Neo4j (Cypher) | 3–4 ítems por parcial | [17](../../wiki/apuntes/17-neo4j.md) |

En 2026-1Q además aparecen **transacciones** (anomalía *phantom read*, nivel `SERIALIZABLE`, locks S/X; [apunte 10](../../wiki/apuntes/10-transacciones-y-concurrencia.md)).

**No aparecen** en los parciales cargados: Redis y DynamoDB (sí son temas del programa; ver [apuntes 18](../../wiki/apuntes/18-redis-y-clave-valor.md) y [19](../../wiki/apuntes/19-dynamodb.md)), recovery/WAL ([apunte 11](../../wiki/apuntes/11-recovery-y-wal.md)), triggers de forma directa. Redis (Sentinel) y DynamoDB **sí aparecen en los finales**: ver [finales anteriores](../finales/README.md).

## Correcciones a tus respuestas

| Examen | Ítem | Tu respuesta | Corrección |
|---|---|---|---|
| 2025-2Q | 6 | `{ $group: {$_id: "product", …} }` | `{ $group: { _id: "$product", … } }`: la clave se llama `_id` (sin `$`) y el campo va como `"$product"`. |
| 2026-1Q | 8 | `{$group: {$_id: $Investigador, cantProy: …}}, {$sort: {cant: -1}}` | `{ $group: { _id: "$Investigador", cantProy: { $sum: 1 } } }, { $sort: { cantProy: -1 } }`: `_id` sin `$`, el campo entre comillas, y el `$sort` usa el **mismo nombre** que el acumulador. |
| 2025-2Q | 26 | `QUORUM = (RF/2) + 1` | `QUORUM = floor(RF/2) + 1` (división entera: RF = 3 → 2). En 2026-1Q 30 ya lo escribiste bien. |

Explicación en el [apunte 14](../../wiki/apuntes/14-mongodb-agregacion-replicacion-sharding.md) (agregación) y en el [apunte 16](../../wiki/apuntes/16-cassandra-arquitectura.md) (QUORUM). El resto de las respuestas que se pudieron verificar contra el material coinciden con la cátedra. Las que dependen de un enunciado ausente no se juzgaron.

## Parcial 2025-2Q — [respuestas](2025-2Q/parcial.txt)

| Ítems | Tema | Apunte |
|---|---|---|
| 1, 17, 18, 19, 30 | Procede / no procede (FK, unicidad, `MATCH SIMPLE`, regla de integridad referencial) | [07](../../wiki/apuntes/07-integridad-y-restricciones.md) |
| 24, 25 | `CHECK`/`ASSERTION`/trigger; restricción de registro | [07](../../wiki/apuntes/07-integridad-y-restricciones.md), [08](../../wiki/apuntes/08-triggers-y-sql-procedural.md) |
| 12 | PK con índice `UNIQUE` | [06](../../wiki/apuntes/06-planes-de-ejecucion-e-indices.md), [07](../../wiki/apuntes/07-integridad-y-restricciones.md) |
| 11, 27 | Vista materializada; vista `ConstructorVIP` no actualizable | [05](../../wiki/apuntes/05-vistas.md) |
| 16 | `LEFT JOIN` + `COALESCE` | [04](../../wiki/apuntes/04-consultas-sql.md) |
| 32 | Grafo de permisos | [09](../../wiki/apuntes/09-seguridad.md) |
| 3, 5, 13 | CAP (Cassandra AP, MySQL CA), persistencia políglota | [12](../../wiki/apuntes/12-nosql-cap-y-persistencia-poliglota.md) |
| 9, 31 | Índice `_id` (B-Tree); embebido vs. referenciado | [13](../../wiki/apuntes/13-mongodb-modelado-crud-indices.md) |
| 6, 15, 21 | MapReduce vs. `aggregate` (**corregido**); leer un pipeline; replicación vs. sharding | [14](../../wiki/apuntes/14-mongodb-agregacion-replicacion-sharding.md) |
| 7, 23, 29 | Equivalencias Cassandra–relacional; `WHERE` válidos; PRIMARY KEY | [15](../../wiki/apuntes/15-cassandra-modelo-y-cql.md) |
| 8, 26 | Componentes de escritura; QUORUM (**corregido**) | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| 4, 20, 22, 33 | Neo4j (salteadas) | [17](../../wiki/apuntes/17-neo4j.md) |
| 2, 10, 14, 28 | V/F sin enunciado | — |

## Parcial 2026-1Q — [respuestas](2026-1Q/parcial.txt)

| Ítems | Tema | Apunte |
|---|---|---|
| 3, 4, 7, 9, 15, 28 | Procede / no procede | [07](../../wiki/apuntes/07-integridad-y-restricciones.md) |
| 13 | `CHECK` sueldo/comisión (I, II, III) | [07](../../wiki/apuntes/07-integridad-y-restricciones.md) |
| 18 | Vista `ConstructorVip`, no actualizable por agregación | [05](../../wiki/apuntes/05-vistas.md) |
| 16 | Grafo de permisos (incluye `UPDATE` sobre columnas) | [09](../../wiki/apuntes/09-seguridad.md) |
| 17, 31 | *Phantom read* → `SERIALIZABLE`; locks S/X | [10](../../wiki/apuntes/10-transacciones-y-concurrencia.md) |
| 14 | Persistencia / programación políglota | [12](../../wiki/apuntes/12-nosql-cap-y-persistencia-poliglota.md) |
| 19, 29 | Índice `_id`; modelo embebido | [13](../../wiki/apuntes/13-mongodb-modelado-crud-indices.md) |
| 1, 8 | Leer un pipeline; escribir un `$group` (**corregido**) | [14](../../wiki/apuntes/14-mongodb-agregacion-replicacion-sharding.md) |
| 5, 22 | Partition vs. clustering key; `CREATE KEYSPACE` | [15](../../wiki/apuntes/15-cassandra-modelo-y-cql.md) |
| 11, 30 | Componentes de escritura; RF = 5 con QUORUM | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| 6, 20, 32, 34 | Neo4j (salteadas) | [17](../../wiki/apuntes/17-neo4j.md) |
| 2, 10, 12, 21, 23, 24, 25, 26, 27, 33, 35 | V/F u opción múltiple sin enunciado | — |

## Parcial 2023-2Q — [carpeta](2023-2Q/)

| Ejercicio | Tema | Apunte |
|---|---|---|
| [1](2023-2Q/ej1.txt) | Consultas con joins (constructores y obras) | [04](../../wiki/apuntes/04-consultas-sql.md) |
| [2](2023-2Q/ej2.txt) | Resultado de `GROUP BY … HAVING` (esquema Películas) | [04](../../wiki/apuntes/04-consultas-sql.md) |
| [3](2023-2Q/ej3.txt) | Consulta con subconsultas, `ORDER BY … LIMIT` (Voluntarios) | [04](../../wiki/apuntes/04-consultas-sql.md) |
| [4](2023-2Q/ej4.txt) | `ASSERTION` global (máx. 4 obras); vista `ConstructorVIP` | [07](../../wiki/apuntes/07-integridad-y-restricciones.md), [05](../../wiki/apuntes/05-vistas.md) |
| [5](2023-2Q/ej5.txt) | `WITH CHECK OPTION` | [05](../../wiki/apuntes/05-vistas.md) |
| [6](2023-2Q/ej6.txt) | Secuencia de `GRANT`/`REVOKE` | [09](../../wiki/apuntes/09-seguridad.md) |
| [7](2023-2Q/ej7.txt) | `EXPLAIN ANALYZE` (V/F) | [06](../../wiki/apuntes/06-planes-de-ejecucion-e-indices.md) |
| [8](2023-2Q/ej8.txt) | `ON DELETE RESTRICT`, PK duplicada, `MATCH SIMPLE` | [07](../../wiki/apuntes/07-integridad-y-restricciones.md) |
| [9](2023-2Q/ej9.txt) | Elegir la consulta correcta: trampa de `NOT IN` con NULL | [04](../../wiki/apuntes/04-consultas-sql.md) |
| [10](2023-2Q/ej10.txt) | `NOT IN` con NULL en la subconsulta → 0 filas (respuesta a) | [04](../../wiki/apuntes/04-consultas-sql.md) |

En el ej. 6 el enunciado original no está; en el [apunte 09](../../wiki/apuntes/09-seguridad.md) la secuencia se reconstruyó a partir de tu respuesta.

## Parcial sin fecha — [carpeta](sin-fecha/)

| Ejercicio | Tema | Apunte |
|---|---|---|
| [1](sin-fecha/ej1.txt) | Vistas anidadas con `LOCAL`/`CASCADED CHECK OPTION` | [05](../../wiki/apuntes/05-vistas.md) |
| [2](sin-fecha/ej2.txt) | Procede / no procede (igual al 2023-2Q ej. 8 con otros datos) | [07](../../wiki/apuntes/07-integridad-y-restricciones.md) |
| [7](sin-fecha/ej7.txt) | Dibujo de un nodo Cassandra: memtable, commit log, SSTable | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| [8](sin-fecha/ej8.txt) | V/F de Cassandra (CQL, consistencia por query, RF, gossip) | [15](../../wiki/apuntes/15-cassandra-modelo-y-cql.md), [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| [9](sin-fecha/ej9.txt) | Replicación vs. sharding (opción b) | [14](../../wiki/apuntes/14-mongodb-agregacion-replicacion-sharding.md) |
| [10](sin-fecha/ej10.txt) | Leer un pipeline; SQL → `aggregate` (hospitales) | [14](../../wiki/apuntes/14-mongodb-agregacion-replicacion-sharding.md) |

## Preguntas teóricas — [archivo](preguntas-teoricas.md)

SGBD, modelo conceptual y elementos del DER, jerarquía exclusiva vs. compartida, entidad débil y su derivación. Apuntes [01](../../wiki/apuntes/01-fundamentos-sgbd.md), [02](../../wiki/apuntes/02-modelo-entidad-relacion.md) y [03](../../wiki/apuntes/03-derivacion-ddl-y-dml.md). Son las preguntas teóricas de [P14](../../material/catedra/practica/p14-ejercicios-tipo-parcial.pdf).

## Tus resoluciones de P14 — [carpeta](p14-tus-resoluciones/)

| Archivo | Ejercicio de P14 | Apunte |
|---|---|---|
| [investigadores.sql](p14-tus-resoluciones/ejercicios/investigadores.sql) | Vistas sobre Investigadores | [05](../../wiki/apuntes/05-vistas.md) |
| [mensajes.sql](p14-tus-resoluciones/ejercicios/mensajes.sql), [peliculas.sql](p14-tus-resoluciones/ejercicios/peliculas.sql), [voluntarios.sql](p14-tus-resoluciones/ejercicios/voluntarios.sql) | Consultas SQL | [04](../../wiki/apuntes/04-consultas-sql.md) |
| [roles_y_privilegios.sql](p14-tus-resoluciones/ejercicios/roles_y_privilegios.sql) | Roles y privilegios | [09](../../wiki/apuntes/09-seguridad.md) |
| [mongo.js](p14-tus-resoluciones/ejercicios/mongo.js) | Hospitales: SQL → `aggregate` | [14](../../wiki/apuntes/14-mongodb-agregacion-replicacion-sharding.md) |
| [cassandra.cql](p14-tus-resoluciones/ejercicios/cassandra.cql) | `CREATE KEYSPACE` | [15](../../wiki/apuntes/15-cassandra-modelo-y-cql.md) |
| [lenovo.js](p14-tus-resoluciones/adicionales/lenovo.js), [marcas.js](p14-tus-resoluciones/adicionales/marcas.js), [paises.js](p14-tus-resoluciones/adicionales/paises.js) | Adicionales MongoDB (`find`, `$all`, `$nin`, `$elemMatch`, índice, `aggregate`) | [13](../../wiki/apuntes/13-mongodb-modelado-crud-indices.md), [14](../../wiki/apuntes/14-mongodb-agregacion-replicacion-sharding.md) |
| [sensores.cql](p14-tus-resoluciones/adicionales/sensores.cql) | Adicional Cassandra: tabla por consulta | [15](../../wiki/apuntes/15-cassandra-modelo-y-cql.md) |
| [config_cassandra.txt](p14-tus-resoluciones/adicionales/config_cassandra.txt) | Keyspace, RF y consistencia | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| [arqui_cassandra.txt](p14-tus-resoluciones/adicionales/arqui_cassandra.txt) | Arquitectura P2P, coordinador, gossip | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| [escritura_cassandra.txt](p14-tus-resoluciones/adicionales/escritura_cassandra.txt), [borrado_cassandra.txt](p14-tus-resoluciones/adicionales/borrado_cassandra.txt) | Escritura, compactación, tombstones | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |
| [filtros_bloom_cassandra.txt](p14-tus-resoluciones/adicionales/filtros_bloom_cassandra.txt) | Bloom filters (V/F) | [16](../../wiki/apuntes/16-cassandra-arquitectura.md) |

`cassandra.cql` está vacío en tu repositorio original; la sentencia está en tu parcial 2026-1Q, ítem 22.

En los adicionales de Cassandra, tus respuestas coinciden con la cátedra. Un detalle: `gc_grace_seconds` (10 días) no figura en las diapositivas, que sólo hablan de un "tiempo de gracia". Además, `R + W > RF` es un complemento: está bien usarlo, sabiendo que no sale de las diapositivas [T16, pp. 38–39, 45].

## Cómo usar esta carpeta

1. Leé el apunte del tema.
2. Tapá tu respuesta y resolvé de nuevo el ítem.
3. Compará con tu archivo y con la tabla de correcciones de arriba.
4. Para los ítems de Neo4j que salteaste, usá la autoevaluación del [apunte 17](../../wiki/apuntes/17-neo4j.md) y el ejercicio Cypher de P14.
