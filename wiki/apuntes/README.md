# Apuntes para el final — Bases de Datos II

Apuntes para **aprender de cero** cada tema del programa, en orden de estudio. Las [páginas temáticas](../README.md) son síntesis para repasar y ubicar fuentes. Estos apuntes, en cambio, explican paso a paso, con ejemplos, los errores típicos y una autoevaluación con respuestas.

Todos siguen el mismo formato:

- **"Al terminar vas a poder…"**: lo que tenés que saber hacer.
- **Fuentes**: unidades y prácticas de la cátedra que cubre, con citas `[ID, p. N]` (ver el [catálogo](../../material/catalogo.tsv)).
- **Recuadros "Parcial"**: cómo se preguntó ese punto en tus exámenes, con la respuesta. Lo que corrige una respuesta tuya dice **"Corrección"**.
- **Complemento del agente**: lo que no está en el material de la cátedra y se agregó para que la explicación cierre.
- **Errores típicos**, **autoevaluación** (respuestas desplegables) y **para practicar**.

**Antes del final:** el [apunte de final](apunte-de-final.md) condensa los 19 apuntes en una sola lectura, orientada a los ejercicios de los finales: reglas, tablas de decisión ("¿qué base elijo?") y una lista de trampas.

## Índice

### Bloque relacional

| # | Apunte | Unidades | Práctica |
|---|---|---|---|
| 01 | [Fundamentos de los SGBD](01-fundamentos-sgbd.md) | T01 | — |
| 02 | [Modelo de entidades y relaciones (MER/DERE)](02-modelo-entidad-relacion.md) | T02 | TP 1 |
| 03 | [Del DER a las tablas: derivación, DDL y DML](03-derivacion-ddl-y-dml.md) | T03, T04, C01 | TP 2 |
| 04 | [Consultas SQL y valores nulos](04-consultas-sql.md) | T05A, T05B, T05C | TP 3 |
| 05 | [Vistas](05-vistas.md) | T06, T07 | TP 4 |
| 06 | [Planes de ejecución e índices](06-planes-de-ejecucion-e-indices.md) | T08, T11 | TP 5 |
| 07 | [Restricciones de integridad declarativas](07-integridad-y-restricciones.md) | T09 | TP 6, TP 7 |
| 08 | [Triggers, stored procedures, funciones y cursores](08-triggers-y-sql-procedural.md) | T09, T10 | TP 7, ejercicio de SP |
| 09 | [Seguridad: privilegios, roles y grafo de permisos](09-seguridad.md) | T11 | TP 8 |
| 10 | [Transacciones y concurrencia](10-transacciones-y-concurrencia.md) | T11 | — |
| 11 | [Recovery y Write-Ahead Logging](11-recovery-y-wal.md) | T12 | — |

### Bloque NoSQL

| # | Apunte | Unidades | Práctica |
|---|---|---|---|
| 12 | [NoSQL, CAP, BASE y persistencia políglota](12-nosql-cap-y-persistencia-poliglota.md) | T13, C01 | — |
| 13 | [MongoDB: documentos, modelado, CRUD e índices](13-mongodb-modelado-crud-indices.md) | T13, T14, T15 | TP 9, P14 adicionales |
| 14 | [MongoDB: agregación, MapReduce, replicación y sharding](14-mongodb-agregacion-replicacion-sharding.md) | T13, T14, T15, C02, C03 | TP 9, e-commerce |
| 15 | [Cassandra: modelo de datos y CQL](15-cassandra-modelo-y-cql.md) | T16 | TP 10 |
| 16 | [Cassandra: arquitectura, escritura, lectura y consistencia](16-cassandra-arquitectura.md) | T16, C04, C05 | TP 10 |
| 17 | [Neo4j: grafos, Cypher, MERGE y clustering](17-neo4j.md) | T17, C06 | TP 11 |
| 18 | [Bases clave-valor y Redis](18-redis-y-clave-valor.md) | T18, T19 | TP 12 |
| 19 | [Amazon DynamoDB](19-dynamodb.md) | T20 | TP 13 |

## Ruta de estudio sugerida

1. **Base relacional (01 → 04).** Sin modelado, derivación y SQL no se entiende el resto. Practicá consultas hasta que `GROUP BY`/`HAVING`, los joins externos y la trampa de `NOT IN` con NULL salgan sin pensar.
2. **Lo que más puntos da en el parcial (05, 07, 09).** Vistas actualizables y `CHECK OPTION`, "procede / no procede" con claves foráneas y grafo de permisos aparecen **en todos** los exámenes.
3. **Motor por dentro (06, 08, 10, 11).** Planes e índices, triggers, transacciones y recovery.
4. **Marco NoSQL (12).** CAP con la clasificación de la cátedra y persistencia políglota: preguntas cortas seguras.
5. **MongoDB (13 → 14).** Traducir SQL a `aggregate` es pregunta fija; ojo con la sintaxis del `$group`.
6. **Cassandra (15 → 16).** Partition/clustering key, `WHERE` válidos, commit log/memtable/SSTable y QUORUM aparecen siempre.
7. **Neo4j (17).** En tus parciales hubo entre 3 y 4 ítems de Neo4j, y los salteaste todos: prioridad alta.
8. **Redis y DynamoDB (18, 19).** No aparecieron en los parciales cargados, pero están en el programa del final.

Después de cada apunte: autoevaluación → TP correspondiente → ítems de [exámenes anteriores](../../practica/examenes-anteriores/README.md) de ese tema.

## Mapa de exámenes

Frecuencia en los parciales completos (2025-2Q y 2026-1Q) y en 2023-2Q / sin fecha. Detalle ítem por ítem en [exámenes anteriores](../../practica/examenes-anteriores/README.md).

| Tema | Apunte | 2025-2Q | 2026-1Q | 2023-2Q / sin fecha |
|---|---|---|---|---|
| Procede / no procede (FK, unicidad, MATCH) | 07 | 5 ítems | 6 ítems | 2 ejercicios |
| `CHECK` / `ASSERTION` | 07 | 2 | 1 | 1 |
| Vistas | 05 | 2 | 1 | 3 |
| Consultas SQL y NULL | 04 | 1 | — | 5 |
| Seguridad (grafo de permisos) | 09 | 1 | 1 | 1 |
| Planes / índices | 06 | 1 | — | 1 |
| Transacciones | 10 | — | 2 | — |
| CAP y persistencia políglota | 12 | 3 | 1 | — |
| MongoDB modelado e índices | 13 | 2 | 2 | — |
| MongoDB agregación / replicación | 14 | 3 | 2 | 2 |
| Cassandra modelo y CQL | 15 | 3 | 2 | 1 |
| Cassandra arquitectura y consistencia | 16 | 2 | 2 | 2 |
| Neo4j | 17 | 4 | 4 | — |
| Redis / DynamoDB | 18, 19 | — | — | — |

Los conteos excluyen los ítems V/F u opción múltiple cuyo enunciado no está disponible (4 en 2025-2Q y 11 en 2026-1Q).

## Vacíos conocidos

- No hay grabación ni apunte de la **Clase 19** en el material cargado.
- El libro *Seven Databases in Seven Weeks* (B01) es una copia local, no versionada, y no estaba presente en esta sesión: las referencias a sus capítulos salen de las guías y diapositivas.
- Los **TP 11, 12 y 13** tienen la consigna incorporada pero no tienen resolución en la wiki.
- De los parciales 2025-2Q y 2026-1Q sólo están tus respuestas, no los enunciados.

Conflictos entre fuentes: [dudas y conflictos](../dudas-y-conflictos.md).
