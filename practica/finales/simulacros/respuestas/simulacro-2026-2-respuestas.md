# Simulacro 2026 — 2: respuestas

Enunciado: [simulacro-2026-2](../simulacro-2026-2.md). Resolución propia de la wiki, no oficial. Las citas `[ID, p. N]` remiten al [catálogo](../../../../material/catalogo.tsv).

**Clave:** 1A 2B 3D 4B 5A · 6D 7B 8C 9C 10A · 11D 12B 13C 14B 15D · 16A 17C 18A 19C 20D

| # | Respuesta | Por qué |
|---|---|---|
| 1 | **A** | La N:N genera una tabla nueva y los atributos de la relación van ahí. B y C servirían para una 1:N. [T03, pp. 13, 18] |
| 2 | **B** | C es `NO ACTION`/`RESTRICT` y A es `CASCADE`. D dejaría una referencia colgada: nunca se permite. [T09, p. 9] |
| 3 | **D** | El `WHERE` no admite funciones de grupo; las condiciones sobre grupos van en `HAVING`. [T05A, pp. 33–35] |
| 4 | **B** | Los paréntesis internos hacen que la partition key sea el **par** `(sucursal, fecha)`, y la segunda consulta no la da completa. C valdría para `PRIMARY KEY (sucursal, fecha, nro_venta)`. Las clustering sí se pueden omitir (A). [T16, pp. 63–71] |
| 5 | **A** | El SGBD precalcula y guarda el resultado, que puede quedar desactualizado. Sí se puede indexar (C) y no vuelve a ejecutar la consulta (B). [T07, p. 17] |
| 6 | **D** | `NOT IN` equivale a `id <> v1 AND id <> v2 AND id <> NULL`: el último término da UNKNOWN y la condición nunca llega a TRUE. Se evita con `NOT EXISTS`. [T05B, p. 30] |
| 7 | **B** | `EXPLAIN ANALYZE` ejecuta el borrado, así que hay que deshacerlo. D no borra, pero tampoco mide tiempos reales. [T08, p. 1] |
| 8 | **C** | Un índice compuesto sirve para su prefijo izquierdo: `apellido`, o `apellido` y `nombre`. `nombre` solo no lo aprovecha. [T08, pp. 19–20] |
| 9 | **C** | A es atomicidad y B es durabilidad. El aislamiento no impide la concurrencia: controla sus efectos. [T11, pp. 16–17] |
| 10 | **A** | Apareció una **fila nueva** en el conjunto. En la *non-repeatable read* cambia el valor de una fila ya leída, y en la *dirty read* el dato no está confirmado. [T11, pp. 23–24] |
| 11 | **D** | El límite BSON es de 16 MB por documento. Además, conviene evitar los arreglos mutables y crecientes. [T14, pp. 6, 18–20] |
| 12 | **B** | El GSI admite cualquier atributo y se agrega después. El LSI comparte la partition key de la tabla y se define al crearla. `query` exige igualdad en la partition key. [T20, pp. 17–19] |
| 13 | **C** | A es la memtable y B es el commit log. [T16, pp. 30, 33] |
| 14 | **B** | QUORUM = ⌊5 / 2⌋ + 1 = 3. [T16, p. 45] |
| 15 | **D** | B describe a `CREATE`. `MERGE` tampoco reemplaza a una restricción `UNIQUE` cuando hay concurrencia. [C06, pp. 2–5] |
| 16 | **A** | Los Sentinel monitorean maestro y réplicas, y acuerdan la caída y la promoción. Se recomiendan al menos 3, para un quórum de 2. [T18, pp. 26–27] |
| 17 | **C** | Escritura masiva por clave y tiempo, acceso por clave con `EXPIRE` y recorrido de relaciones: un motor para cada patrón. [C01, pp. 5–6; T16, pp. 11, 32; T17, p. 39; T18, p. 6; T19, p. 16] |
| 18 | **A** | Relación "contiene", acotada y leída en conjunto: se embebe. [T14, pp. 5, 13–15] Acá la copia del precio es a propósito, porque es un dato histórico: con B o C la factura cambiaría con el catálogo (complemento del agente). |
| 19 | **C** | Un `get-item` por `idUsuario` alcanza. A y D obligan a conocer otro dato. Con B, cada conexión crearía un ítem distinto y habría que conocer la fecha para leerlo. [T20, pp. 12–14] |
| 20 | **D** | El `dia` funciona como *bucket*. A responde la consulta, pero la partición del sensor crece para siempre. B concentra todo el día en una partición y C dispersa cada instante. [T16, pp. 16, 63–69] El *bucket* es complemento del agente. |
