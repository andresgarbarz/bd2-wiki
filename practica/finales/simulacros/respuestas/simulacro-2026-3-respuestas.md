# Simulacro 2026 — 3: respuestas

Enunciado: [simulacro-2026-3](../simulacro-2026-3.md). Resolución propia de la wiki, no oficial. Las citas `[ID, p. N]` remiten al [catálogo](../../../../material/catalogo.tsv).

**Clave:** 1C 2C 3D 4D 5A · 6B 7B 8A 9D 10A · 11B 12C 13D 14C 15A · 16B 17A 18B 19C 20D

| # | Respuesta | Por qué |
|---|---|---|
| 1 | **C** | La débil se identifica con la clave de la fuerte más su clave parcial. Con D no podría repetirse el renglón 1 en dos facturas; con A, cada factura tendría un solo renglón. [T02, p. 34; T03, p. 22] |
| 2 | **C** | En MySQL, el `CHECK` solo mira columnas de la fila y no admite subconsultas. Las otras tres necesitan leer otras filas: se hacen con triggers. [T09, pp. 20–22; T10, pp. 15–17] |
| 3 | **D** | El `LEFT JOIN` conserva al cliente sin pedidos con `p.id` en NULL, y `COUNT(p.id)` no lo cuenta: da 0. Con A daría 1, porque `COUNT(*)` cuenta la fila. C y B pierden a esos clientes. [T05A, p. 26; T05B, pp. 29, 31] |
| 4 | **D** | Primero va toda la partition key con `=` y después las clustering de izquierda a derecha, sin saltear. A saltea `fecha`; B y C no indican la partición. [T16, pp. 68–71] La regla de no saltear es complemento del agente. |
| 5 | **A** | Cada empleado aparece a lo sumo una vez en la vista; un departamento puede repetirse. La propiedad es estructural: no depende de los datos (D). [T06, p. 11; T07, pp. 4, 6] |
| 6 | **B** | UNKNOWN OR UNKNOWN = UNKNOWN, y el `WHERE` exige TRUE. Habría que agregar `OR edad IS NULL`. [T05A, p. 16; T05B, pp. 26–28] |
| 7 | **B** | El tiempo real es `actual time` y solo aparece con `EXPLAIN ANALYZE`; las filas estimadas son `rows`. [T08, pp. 2–3] Que las unidades sean abstractas es complemento del agente. |
| 8 | **A** | Si el patrón empieza con comodín, el orden del índice no ayuda a ubicar el valor. Las otras tres sí aprovechan el orden. [T08, p. 3; T11, p. 36] |
| 9 | **D** | La transacción quedó a medias, cuando debía hacerse completa o deshacerse. No hay otra transacción en juego (B) ni se perdió algo confirmado (C). [T11, p. 16] |
| 10 | **A** | D describe al bloqueo exclusivo. [T11, p. 25] |
| 11 | **B** | También permite una escritura atómica de todo el conjunto. A cambio puede duplicar datos (A) y tiene el límite de 16 MB (D). [T14, pp. 5–8] |
| 12 | **C** | No fija la partition key y filtra por un atributo que no es clave: hace falta un `scan` o un GSI sobre `temperatura`. [T20, pp. 15, 17–19] |
| 13 | **D** | Las SSTables son inmutables, así que el borrado es otra escritura. El tiempo de gracia permite que una réplica caída se entere. [T16, pp. 38–39] |
| 14 | **C** | Puede leer muchas filas para devolver pocas: es una autorización explícita, no una optimización. Si la consulta es frecuente, conviene otra tabla con la clave adecuada. [T16, pp. 16, 70–71] |
| 15 | **A** | El límite es de escala, no de modelo: las réplicas ayudan a leer, pero no a escribir ni a guardar un grafo más grande. B es falsa: pasar al vecino es siempre un paso. [T17, pp. 4, 39–40] |
| 16 | **B** | D describe a AOF, y C es AOF con `fsync` por segundo. [T18, pp. 17, 20–21] |
| 17 | **A** | Necesita ACID entre varias filas, integridad referencial y esquema estricto. [T13, pp. 11, 20, 28] Cassandra acepta consistencia eventual [T16, p. 11]. MongoDB tiene transacciones, pero no claves foráneas (complemento del agente). |
| 18 | **B** | Es una N:N con datos propios y actualizaciones frecuentes: referencias en una colección asociativa. Con C, cada nota se actualiza en dos lugares. [T14, p. 8] |
| 19 | **C** | La clave primaria completa identifica un ítem, así que no puede haber dos con los mismos valores. Con `fecha#idPedido` cada pedido es único y se mantiene el orden cronológico. [T20, pp. 13–16] El reemplazo y la sort key compuesta son complemento del agente. |
| 20 | **D** | Una tabla por patrón de consulta: duplicar es lo esperado. Con B habría que conocer siempre cliente **y** restaurante. Cassandra no tiene JOIN (A). [T16, pp. 13, 16–19] |
