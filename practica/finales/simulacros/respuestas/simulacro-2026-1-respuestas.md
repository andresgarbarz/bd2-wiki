# Simulacro 2026 — 1: respuestas

Enunciado: [simulacro-2026-1](../simulacro-2026-1.md). Resolución propia de la wiki, no oficial. Las citas `[ID, p. N]` remiten al [catálogo](../../../../material/catalogo.tsv).

**Clave:** 1A 2C 3D 4B 5D · 6A 7C 8B 9C 10B · 11D 12D 13A 14D 15B · 16A 17C 18B 19C 20A

| # | Respuesta | Por qué |
|---|---|---|
| 1 | **A** | La exclusiva agrega el discriminante al supertipo. La FK va al revés, del subtipo al supertipo (C), y la PK del subtipo es la misma que la del supertipo (D). [T03, p. 19] |
| 2 | **C** | Un `CHECK` acepta VERDADERO o DESCONOCIDO. Para impedir el NULL hay que agregar `NOT NULL`. Es al revés que en el `WHERE`, que solo deja pasar VERDADERO. [T09, pp. 17, 20; T05B, p. 28] |
| 3 | **D** | Las funciones de agregación ignoran los NULL. Para dividir por 10 habría que usar `AVG(COALESCE(comision, 0))`. Solo da NULL si **todos** los valores son nulos. [T05A, p. 27; T05B, p. 29] |
| 4 | **B** | La clave primaria completa `(id_sensor, dia)` identifica **una** fila, y en Cassandra `INSERT` es un *upsert*: con la misma clave sobrescribe sin error (complemento del agente; ver [apunte 15](../../../../wiki/apuntes/15-cassandra-modelo-y-cql.md)). Para guardar las tres hace falta el instante en la clave: `((id_sensor, dia), ts)`. [T16, pp. 61, 63–69] |
| 5 | **D** | Es la *migración de tuplas*. A es lo que pasaría con `WITH CHECK OPTION`. Una vista común no guarda datos propios (B). [T06, pp. 14–15] |
| 6 | **A** | La comparación da UNKNOWN para todas las filas, y el `WHERE` solo deja pasar TRUE. Para buscar nulos se usa `IS NULL`. [T05A, pp. 15–16; T05B, pp. 26–28] |
| 7 | **C** | `EXPLAIN` solo no ejecuta la sentencia. `EXPLAIN ANALYZE` sí la ejecuta, y borraría la fila. [T08, p. 1] |
| 8 | **B** | El hash solo sirve para igualdad con la clave completa. Las otras tres necesitan un índice ordenado (B-tree). [T11, pp. 36–37] |
| 9 | **C** | A es atomicidad, D es aislamiento y B es consistencia. [T11, pp. 16–17] |
| 10 | **B** | Leyó un dato no confirmado que después se deshizo. En la *non-repeatable read* el cambio sí se confirma. [T11, pp. 23–24] |
| 11 | **D** | Las otras tres son motivos para **embeber**. [T14, pp. 5, 8] |
| 12 | **D** | Con la clave completa, `get-item` trae un único ítem. `scan` recorre toda la tabla, un índice no hace falta y `put-item` escribe. [T20, pp. 12–16] |
| 13 | **A** | La arquitectura es peer-to-peer: no hay maestro y todos pueden ser coordinadores. [T16, pp. 12, 37] |
| 14 | **D** | La escritura es exitosa cuando está en el commit log (disco, durabilidad) y en la memtable. La SSTable se escribe después, en el *flush*. [T16, pp. 30–33, 37] |
| 15 | **B** | Los caminos son recorridos de relaciones, con algoritmos como `shortestPath`. D y C son de Redis; A, de Cassandra. [T17, pp. 35–36, 39; T19, pp. 6, 16] |
| 16 | **A** | Cada miembro tiene un *score* y se mantiene ordenado: `ZADD` actualiza y `ZREVRANGE` devuelve los mejores. [T19, p. 14] |
| 17 | **C** | Es persistencia políglota: ACID en el relacional, esquema flexible en documentos y acceso por clave en clave-valor. [C01, pp. 5–6; T13, pp. 26–28; T18, pp. 6–7] |
| 18 | **B** | Si el lado N crece sin límite, la referencia va en el lado N. D puede llegar al límite de 16 MB, C sigue siendo un arreglo que crece sin límite y A duplica el artículo. [T14, pp. 6, 18–20] |
| 19 | **C** | Un `query` con igualdad en `idConversacion` trae los mensajes ya ordenados por `fechaHora`. Con A solo entraría **un** mensaje por conversación, porque la clave sería única. [T20, pp. 14–16] |
| 20 | **A** | La partition key es lo que la consulta fija con `=`, y `fechaHora` como primera clustering permite rangos y orden. Con B habría que conocer también la canción. [T16, pp. 13, 16–19, 63–69] |
