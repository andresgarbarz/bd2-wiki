# Simulacro 2026 — 5: respuestas

Enunciado: [simulacro-2026-5](../simulacro-2026-5.md). Resolución propia de la wiki, no oficial. Las citas `[ID, p. N]` remiten al [catálogo](../../../../material/catalogo.tsv).

**Clave:** 1C 2D 3B 4A 5A · 6B 7C 8B 9D 10D · 11C 12D 13B 14A 15B · 16D 17A 18C 19C 20A

| # | Respuesta | Por qué |
|---|---|---|
| 1 | **C** | La jerarquía es compartida. D corresponde a una exclusiva: no podría representar a quien es las dos cosas. [T02, p. 35; T03, p. 19] |
| 2 | **D** | La cascada intenta borrar el pedido, pero sus renglones lo impiden. Si un eslabón rechaza, se rechaza la operación completa. [T09, p. 9] |
| 3 | **B** | Si la subconsulta trae un NULL, D queda vacía. El inner join de A ya descartó a los clientes buscados. C estaría bien con `IS NULL` en lugar de `= NULL`. [T05B, pp. 26–31] |
| 4 | **A** | Un rango sobre la primera clustering, con la partición fija, es el acceso para el que se diseñó la clave (B es falsa). La otra tabla iría particionada por conductor. Cassandra no crea índices sola ni tiene JOIN. [T16, pp. 13, 16–19, 62–71] |
| 5 | **A** | Conserva la PK y no tiene agregación, `DISTINCT` ni datos derivados. D pierde la clave y además calcula un dato. [T06, pp. 12–13] |
| 6 | **B** | Con `OR` alcanza un TRUE. Con `AND`, en cambio, daría UNKNOWN y la fila no aparecería. [T05A, p. 17; T05B, pp. 27–28] |
| 7 | **C** | `EXPLAIN ANALYZE` ejecuta la sentencia y, sin `BEGIN`, cada sentencia se confirma sola (*autocommit*). [T08, p. 1] |
| 8 | **B** | La condición es poco selectiva: si hay que leer casi toda la tabla, pasar por el índice agrega trabajo. [T08, pp. 2–4] La regla de selectividad es complemento del agente. |
| 9 | **D** | C es parte del *redo*, que rehace **todo** lo registrado, y B es *analysis*. El *undo* sostiene la atomicidad. [T12, p. 6] |
| 10 | **D** | Si hubo cambios, hay conflicto y la transacción debe manejarlo. En *timestamp ordering* la prioridad es del sello más **bajo**. [T11, pp. 21, 25–27] |
| 11 | **C** | Es el failover automático, que da alta disponibilidad. Hay un solo primario por replica set, y los `mongos` son los enrutadores del sharding. [C02, p. 1] |
| 12 | **D** | La sort key ya mantiene el orden dentro de la partición, así que no hace falta índice. `get-item` exige la clave completa. [T20, pp. 13–16] En la CLI se usa `--no-scan-index-forward --limit 1` (complemento del agente). |
| 13 | **B** | Hay que combinar la memtable con varias SSTables. La compactación reduce la cantidad de archivos, y los Bloom filters evitan abrir algunos. [T16, pp. 33–34, 40; C04, p. 2] |
| 14 | **A** | Los *digest* detectan la diferencia, gana el timestamp más nuevo y el *read repair* sobrescribe las versiones viejas. [T16, pp. 28, 42–43] |
| 15 | **B** | N ≥ 2F + 1: con 5 primarios el quórum es 3 y se toleran 2 fallas. [C06, p. 9] |
| 16 | **D** | `DISCARD` vacía la cola. No es un `ROLLBACK`, porque no hay nada que deshacer. [T18, p. 14; T19, p. 7] |
| 17 | **A** | Cassandra escala las escrituras y las hace durables; un sorted set resuelve el ranking; los pagos necesitan ACID. Con C, los puntajes quedarían limitados por la RAM de un servidor, y Cassandra no ordena entre particiones. [T16, pp. 11, 32; T19, pp. 14, 35–36; C01, pp. 5–6] |
| 18 | **C** | Los documentos de una colección pueden tener campos distintos, y lo que se lee junto se embebe. Con B no se puede filtrar por un campo; D obliga a varias consultas por ficha. [T13, p. 26; T14, p. 5; T15, pp. 23, 27] |
| 19 | **C** | Es la misma partición con otro orden, y la tabla todavía no existe: el caso del LSI. Con D o B haría falta igualdad en `temperatura`, no un rango. [T20, pp. 15, 17–18, 20–22] |
| 20 | **A** | Se leen 7 filas y se calcula total de sumas / total de cantidades. Con D, promediar promedios da mal si los días tienen distinta cantidad de mediciones. C lee todas las mediciones, y B reparte la semana en 7 particiones. [T16, pp. 6, 16, 63–69] La tabla de resumen es complemento del agente. |
