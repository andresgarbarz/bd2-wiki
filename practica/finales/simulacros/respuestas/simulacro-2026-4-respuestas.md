# Simulacro 2026 — 4: respuestas

Enunciado: [simulacro-2026-4](../simulacro-2026-4.md). Resolución propia de la wiki, no oficial. Las citas `[ID, p. N]` remiten al [catálogo](../../../../material/catalogo.tsv).

**Clave:** 1B 2A 3B 4C 5D · 6A 7D 8B 9D 10C · 11D 12C 13A 14C 15A · 16B 17D 18B 19A 20C

| # | Respuesta | Por qué |
|---|---|---|
| 1 | **B** | La clave del lado 1 va como FK al lado N, y es obligatoria porque la cardinalidad mínima es 1. C sería (0,1). D permitiría varios departamentos por empleado. [T02, p. 33; T03, pp. 7, 11] |
| 2 | **A** | Es una restricción de transición: compara el estado anterior con el nuevo. Un `CHECK` solo ve la fila resultante, y `OLD`/`NEW` solo existen en los triggers. [T09, pp. 30, 34] |
| 3 | **B** | La condición sobre grupos va en `HAVING COUNT(*) > 3`. `area` está bien, porque aparece en el `GROUP BY`. [T05A, pp. 31, 33–35] |
| 4 | **C** | Lo que identifica a la fila es la clave primaria **completa**, no la partition key sola. La clave del enunciado sirve para guardar el **historial**. [T16, pp. 61, 63–69] Que el `INSERT` sea un *upsert* es complemento del agente. |
| 5 | **D** | Con `LOCAL` se controla la condición propia; las filas pasan a valer 300 y salen de las dos vistas. C es lo que pasaría con `CASCADED`, que es el valor por defecto. [T06, pp. 10, 15, 17] |
| 6 | **A** | Se descarta el NULL y quedan dos valores distintos: 5 y 8. `COUNT(x)` daría 3 y `COUNT(*)`, 4. [T05A, p. 26; T05B, p. 29] |
| 7 | **D** | El planificador elige el plan según estadísticas; si están viejas, puede elegir mal. Se recalculan con `ANALYZE`. Las filas reales aparecen justamente porque se ejecutó (A). [T08, pp. 1, 7–8] |
| 8 | **B** | Por eso buscar por la PK no suele necesitar un Seq Scan. Sin `ORDER BY`, el orden del resultado es indefinido. [P05, pp. 1–2; T05A, p. 20; T08, p. 3] |
| 9 | **D** | Con el log en disco alcanza para rehacer el cambio si hay una caída; las páginas se pueden bajar después. [T12, p. 4] |
| 10 | **C** | READ COMMITTED solo evita las *dirty reads*. SERIALIZABLE también las evita, pero es más alto: agrega las *phantom reads*. [T11, p. 28] |
| 11 | **D** | El sharding reparte partes de los datos según una *shard key*. El replica set copia **los mismos** datos: da disponibilidad, no capacidad. [C02, pp. 1–2] |
| 12 | **C** | El filtro achica la respuesta, pero no la lectura. B es el requisito de `query`. [T20, pp. 12–15] El detalle de `--filter-expression` es complemento del agente. |
| 13 | **A** | Admite falsos positivos, nunca falsos negativos. C corresponde a la respuesta "puede estar". [C04, p. 1] |
| 14 | **C** | QUORUM = 2 y 2 + 2 > 3: las réplicas leídas y escritas se superponen en al menos una. B y A suman 3, que no es mayor que 3. [T16, pp. 44–45] La regla R + W > RF es complemento del agente. |
| 15 | **A** | `*2..3` cuenta saltos. El guion sin flecha ignora el sentido; con `->` lo exigiría. [P14, p. 4] |
| 16 | **B** | `EXPIRE` le da tiempo de vida a la clave y Redis la borra sola. `DISCARD` cancela una transacción. [T18, pp. 6, 14; T19, p. 16] |
| 17 | **D** | Estructura variable con acceso a campos internos: documentos. Cadenas de relaciones: grafos. En clave-valor el valor es opaco, así que A no permite buscar por campos. [T13, pp. 22, 26; T17, p. 39; T18, pp. 3, 7] |
| 18 | **B** | Es una N:N enorme y cambiante. C y A son arreglos que crecen sin límite; los tres distractores chocan con los 16 MB por documento. [T14, pp. 6, 8, 18–20] |
| 19 | **A** | La clave resuelve la primera consulta y el GSI, la segunda. Un LSI comparte la partition key de la tabla, así que D no es posible. [T20, pp. 15–21] La sort key compuesta es complemento del agente. |
| 20 | **C** | `id_notif` al final evita que dos notificaciones simultáneas se pisen, que es lo que pasa con D. Con A habría que conocer el instante exacto. [T16, pp. 63–69] El orden se declara con `WITH CLUSTERING ORDER BY` (complemento del agente). |
