# Finales anteriores: resolución

Enunciados en el [README](README.md). Cada respuesta cita la regla de cátedra que la sostiene. Lo que no consta en el material cargado se marca como **complemento del agente**. Las respuestas de alumnos [X02, X03] no son oficiales: se revisaron una por una.

## Final 2026-1C — tema 1 [P19A, P19B]

| # | Respuesta | Por qué |
|---|---|---|
| 1 | **B** | La entidad débil no se identifica sola: su identificador es la clave de la fuerte más su clave parcial, y al derivarla esa clave queda como parte de la PK y como FK. Si tuviera un atributo que la identifica sola (A), no sería débil. [T02, p. 34; T03, p. 22] |
| 2 | **C** | "Máximo cinco préstamos activos por socio" exige contar **otras filas**: es una restricción entre filas, no de un registro. En MySQL un `CHECK` sólo mira columnas de la misma fila y no admite subconsultas: hace falta un trigger (o una `ASSERTION`, que los SGBD comerciales no implementan). A, B y D son `CHECK` de una columna. [T09, pp. 23–25; P06, pp. 4–5] |
| 3 | **B** | `COUNT(columna)` ignora los NULL; `COUNT(*)` cuenta filas. [T05A, pp. 23–27] |
| 4 | **A** (ver nota) | Sin paréntesis internos, la partition key es sólo `aeropuerto`, y `fecha, vuelo` son clustering keys. "Vuelos de un aeropuerto durante un día" se resuelve en una partición con `WHERE aeropuerto = ? AND fecha = ?`, y dentro de ese día las filas ya salen ordenadas por `vuelo`. C es falsa: Cassandra no crea índices secundarios sola. D también: no hay JOIN. [T16, pp. 13, 16–19, 63–69] |
| 5 | **C** | Una vista con agregación no tiene una correspondencia fila a fila con la tabla base, así que no es automáticamente actualizable. [T06, p. 12; T07, pp. 9–10, 13–16] |
| 6 | **C** | Cualquier comparación con NULL da UNKNOWN (en MySQL, `SELECT NULL = NULL` muestra `NULL`). [T05A, pp. 12, 16; T05B, pp. 26–28] |
| 7 | **B** | `EXPLAIN` muestra el plan estimado; `EXPLAIN ANALYZE` además ejecuta la consulta y reporta tiempos y filas reales. [T08, p. 1] |
| 8 | **C** | `COUNT(*)` necesita todas las filas, así que el índice no reduce el trabajo. `WHERE dni = 1` busca por igualdad. `MIN(dni)` toma el primer valor del índice y `ORDER BY dni` recorre el índice ya ordenado. [T08, pp. 3–5, 10] Matiz: PostgreSQL puede contar con un *Index Only Scan* si el índice es más chico que la tabla. Por eso la consigna dice "probablemente". |
| 9 | **B** | Atomicidad: todas las operaciones se completan o se deshacen como unidad. [T11, pp. 16–17] |
| 10 | **B** | Dos transacciones actualizan el mismo dato y la segunda pisa a la primera. T11 lo presenta como *race condition* (dos transacciones que actualizan el mismo saldo). [T11, p. 23] El nombre *lost update* es **complemento del agente**: no figura en las diapositivas. Deadlock es una espera circular, no una escritura perdida. |
| 11 | **A** | Se embebe cuando los datos se consultan juntos (relación "contiene"). Una N:N enorme (B) o datos que cambian por separado (C) se referencian. [T14, pp. 3–8, 18–24] |
| 12 | **C** | `idPedido` no es parte de la clave: sin GSI sólo queda un `scan`. A, B y D son `query` sobre la partition key `idCliente`, con condición o con orden por la sort key `fecha`. Un GSI se puede definir sobre otros atributos y agregar después de crear la tabla. [T20, pp. 15–22] |
| 13 | **B** | En Cassandra se identifican primero las consultas y se diseña una tabla para cada patrón. [T16, pp. 13, 16–19] |
| 14 | **B** | Escala horizontalmente agregando nodos, y para eso acepta duplicar datos entre tablas: sin JOIN, sin FK y sin normalización. [T16, pp. 11, 13, 16–19] |
| 15 | **B** | Grafos de relaciones (redes sociales) y recorridos o caminos; Neo4j trae algoritmos de caminos. [T17, pp. 3–4, 35–36, 40] |
| 16 | **B** | En clave-valor el valor es opaco: se accede sólo por clave, y la clase desaconseja este modelo para consultar por el contenido del valor. [T18, pp. 2–3, 6–7] |
| 17 | **D** | Persistencia políglota: cada patrón de acceso va al motor que lo resuelve mejor. Relaciones y conectividad en Neo4j; sesiones en Redis; el registro principal en un motor transaccional o masivo. [C01, pp. 5–6; T18, pp. 6–7; T19, p. 36] |
| 18 | **B** | Es una N:N con miles de películas por categoría, y el nombre de una categoría cambia: si estuviera embebida o duplicada (A, D), habría que reescribir miles de documentos. Se referencia desde la película (arreglo de ids de categorías) a una colección `categorias`. [T14, pp. 16–24] |
| 19 | **C** | `idCliente` + `fecha` resuelve "todos los pedidos de un cliente ordenados" con un `query`. La búsqueda por `idPedido` se cubre con un GSI (pregunta 12). Con A, el `query` por cliente necesitaría el índice; B no ordena por fecha; D reparte por fecha y no por cliente. [T20, pp. 15–22] |
| 20 | **A** | Partición por dispositivo y `timestamp` como clustering: "últimas 50" y "un día" son rangos dentro de una partición. Particionar por temperatura o humedad (C, D) no responde a ninguna consulta; por timestamp (B) dispersa un dispositivo en millones de particiones. [T16, pp. 13, 16–19, 63–69; P14, p. 6] |

**Nota sobre el 4.** B dice algo cierto, pero de **otro** diseño: `fecha` no está en la clave de partición declarada. Si la consigna original tenía `PRIMARY KEY ((aeropuerto, fecha), vuelo)`, la foto no lo muestra. Con lo que muestra, la respuesta es A. Registrado en [dudas y conflictos](../../wiki/dudas-y-conflictos.md#finales-anteriores).

**Complemento del agente para el 20:** agregar `WITH CLUSTERING ORDER BY (timestamp DESC)` para que "últimas 50" sea `LIMIT 50`. Con millones de eventos, la partición por dispositivo crece sin límite; la práctica habitual es `PRIMARY KEY ((idDispositivo, dia), timestamp)`, que además resuelve exactamente "un día".

## Final 2026-1C — otro tema, hoja 2 [P19C]

| # | Respuesta | Por qué |
|---|---|---|
| 10 | **C** si el enunciado es el del tema 1 ("dos UPDATE se pisan") | La hoja 1 no vino. Estas son las cuatro anomalías que T11 enumera, más el deadlock. [T11, pp. 23–25] |
| 11 | **A** | Se embeben datos que se consultan siempre juntos y con crecimiento acotado; uno que crece sin límite se referencia. [T14, pp. 3–8, 16–24] |
| 12 | **B** | N:N complejas → referencias; si la relación tiene datos propios, una colección asociativa. [T14, pp. 16–24] |
| 13 | **B** | Una tabla por consulta, sin JOIN: se desnormaliza a propósito. [T16, pp. 13, 16–19; P12, pp. 1–2] |
| 14 | **C** | Filtrar por una columna que no es clave obliga a recorrer particiones (o a `ALLOW FILTERING`). A, B y D son los accesos para los que se diseña la clave. [T16, pp. 13, 16–19, 63–69] |
| 15 | **B** | Ver tema 1, pregunta 15. [T17, pp. 3–4, 35–36, 40] |
| 16 | **B** | PUT, GET y DEL por clave son las operaciones del modelo. [T18, pp. 2–3] |
| 17 | **A** | El perfil de un usuario recuperado por `userId` es uno de los casos de uso que la clase da para clave-valor. [T18, pp. 6–7] |
| 18 | **C** | Persistencia políglota (ver tema 1, pregunta 17). [C01, pp. 5–6; T17; T18, pp. 6–7] |
| 19 | **B** | Ver tema 1, pregunta 12. [T20, pp. 15–22] |
| 20 | **B** | `WITH CHECK OPTION` rechaza un `INSERT` o un `UPDATE` cuya fila no cumpliría la condición de la vista. [T06, pp. 14–15] |

## Final 2025-2C, 2.ª fecha (dic. 2025) [X04]

El alumno no dejó respuestas: la resolución es de la wiki.

**1. XML con acceso a un campo → documentos (MongoDB).** Cada XML pasa a ser un documento. Una colección admite documentos con campos distintos [T13, pp. 4, 21–27], y un campo puntual se modifica sin reescribir el documento: `updateOne({ _id: … }, { $set: { "campo.subcampo": valor } })` [P10A, pp. 4–5]. Clave-valor no sirve: el valor es opaco y no se puede consultar ni modificar por su interior [T18, pp. 2–3, 6–7]. Es la misma pregunta del final 2025-1C (pregunta 2), con un agregado, "modificar un campo", que refuerza la elección. **Complemento del agente:** MongoDB guarda BSON, no XML; hay que convertir cada XML a documento al cargarlo. Si se guardara como texto, no se podría acceder al campo.

**2. V/F.**

| | V/F | Justificación |
|---|---|---|
| a | **F** | Mejorar el hardware de un equipo existente es escalamiento **vertical**. El horizontal agrega servidores o nodos. [T13, pp. 9–10; T16, p. 11] |
| b | **V** | El modelo relacional impone un esquema (entidad-relación, tipos, restricciones) y transacciones ACID; NoSQL "no impone una estructura de datos". [T13, pp. 3–4; T11, pp. 16–17] Que las usen las empresas comerciales es un dato general, no una regla de cátedra. |

**3. Juego con 1.000.000 de escrituras por segundo → Cassandra** (con Redis como opción para el ranking).

- **Escrituras baratas:** cada escritura va al commit log (secuencial) y a la memtable en memoria, y después se vuelca a SSTable. No lee antes de escribir. [T16, pp. 32–33]
- **Escala lineal y horizontal:** la clase da el ejemplo de 2 nodos con 100.000 operaciones por segundo y 4 nodos con 200.000. A ese ritmo ilustrativo, un millón pide unos 20 nodos. Al ser P2P, no hay un master que sea cuello de botella. [T16, pp. 9, 11]
- **AP:** prioriza responder siempre, aceptando consistencia eventual. Para puntajes es razonable. [T16, p. 11]
- **Modelo:** `PRIMARY KEY (user_id)` con `score`. Si además se pide el ranking global, Cassandra no ordena entre particiones: un sorted set de Redis (`ZADD`/`ZREVRANGE`) lo resuelve en memoria. [T19, pp. 5–16]
- **Por qué no Redis solo:** una instancia anda por más de 100.000 `SET` por segundo [T18, p. 9], así que un millón exige repartir los datos, y la clase dice que Redis no distribuye datos [T19, p. 36]. Además, la persistencia es opcional [T18, p. 9]: si se cae, se pierden puntajes.

Compará con el final 2025-1C (mil millones de escrituras por segundo): ahí el argumento de escala pesa todavía más.

**4. Sensores conectados, distancias y caminos más cortos → grafos (Neo4j).** Cada sensor es un nodo con propiedades (id, ubicación) y etiquetas; cada conexión es una relación con la distancia como propiedad, como `hay_ruta` en el TP 11 [P15, pp. 1–2]. Los vínculos se consultan con patrones de Cypher, y el camino más corto con `shortestPath` (o `dijkstra` si se pondera la distancia). [T17, pp. 25–26, 35–36] Documentos, clave-valor o familias de columnas no recorren relaciones de forma nativa.

**5. PostGIS. No está en el material cargado:** todo el ítem es **complemento del agente**, según la [documentación de PostGIS](https://postgis.net/docs/).

- a. **No se puede resolver tal como se recuerda.** "WTC" no es un sistema de referencia conocido; quizás era WGS 84 (SRID 4326). Un punto está en un sistema de referencia sólo si se lo declara con su SRID (`ST_SetSRID(ST_MakePoint(-53.27, -35.12), 4326)`); además, en WKT las coordenadas van separadas por espacio, `POINT(-53.27 -35.12)`. Leído en WGS 84, x = longitud y y = latitud: el punto cae en el Atlántico, frente a la costa de Uruguay.
- b. **`ST_X(geom)`.**
- c. **Grados**, si las geometrías están en SRID 4326: con `geometry`, `ST_Distance` devuelve la distancia en las unidades del sistema de referencia. Es una distancia plana sobre coordenadas, no en metros.
- d. **Metros:** con `geography`, `ST_Distance` calcula sobre el esferoide y devuelve metros.

**6. Jerarquía excluyente en el esquema lógico.** En la tabla del **supertipo** aparece el **atributo discriminante** (`tipo`), que indica a qué único subtipo pertenece cada fila. Las tablas de los subtipos usan como clave la clave del supertipo, que es a la vez FK. En una jerarquía compartida no hay un único discriminante, porque una instancia puede pertenecer a varios subtipos. [T03, p. 19; T02, p. 35]

**7. DynamoDB, tabla `Clientes`.** El enunciado no da la clave: se supone partition key `idCliente` y un atributo `categoria`. [T20, pp. 11–19]

```bash
# a) Insertar un cliente
aws dynamodb put-item --table-name Clientes \
  --item '{
    "idCliente": {"S": "C001"},
    "nombre":    {"S": "Ana Gómez"},
    "email":     {"S": "ana@example.com"},
    "categoria": {"S": "gold"}
  }' --endpoint-url http://localhost:8000

# b) Clientes gold: categoria no es clave → scan con filtro
aws dynamodb scan --table-name Clientes \
  --filter-expression 'categoria = :cat' \
  --expression-attribute-values '{":cat": {"S": "gold"}}' \
  --endpoint-url http://localhost:8000
```

En b, `query` sólo filtra por la clave de la tabla o de un índice. `scan` recorre toda la tabla y filtra después, así que consume capacidad por cada ítem leído. Si la consulta es frecuente, lo correcto es un **GSI** con partition key `categoria` y un `query --index-name` sobre él; un GSI se puede agregar después de crear la tabla. [T20, pp. 12, 17–22] `--filter-expression` no aparece en las diapositivas (complemento).

## Final 2025-2C, 1.ª fecha (dic. 2025) [X01]

Nash no dejó respuestas: la resolución es de la wiki.

**1. El náufrago.** CAP de cátedra: consistencia (todos ven el último dato), disponibilidad (el servicio responde) y tolerancia a particiones. AP responde aunque el dato pueda estar desactualizado; BASE acepta consistencia eventual. [T13, pp. 12–20]

| | V/F | Justificación |
|---|---|---|
| A | **V** | No puede comunicarse con el resto del sistema: es una partición de red. |
| B | **F** | Responde con un dato viejo, no con el último escrito. No es consistente. |
| C | **V** | Responde aunque el dato esté desactualizado: elige disponibilidad sobre consistencia (AP). |
| D | **V** | La botella es una actualización que llega tarde y de forma asíncrona. Las réplicas terminan convergiendo, aunque mientras tanto respondan con datos viejos. |
| E | **V** | Sigue respondiendo; la botella no cambia eso. |

Esta es la lectura que dan Nash y la clase sobre CAP. D es la más discutible: la consistencia eventual es una propiedad del sistema ("si dejan de llegar cambios, todas las copias convergen"), no algo que el náufrago "pasa a ser" al recibir una botella. Si hubo otra elección después, la nota también está vieja. Conviene escribir esa justificación aunque marques V.

**2. DynamoDB** (sintaxis de AWS CLI de la clase). [T20, pp. 11–16]

```bash
# A) Insertar: los números van como string con tipo N
aws dynamodb put-item --table-name Usuarios \
  --item '{
    "Email":  {"S": "juan@example.com"},
    "Fecha":  {"S": "2025-01-01"},
    "Nombre": {"S": "Juan Pérez"},
    "Edad":   {"N": "35"}
  }' --endpoint-url http://localhost:8000

# B) Todos los ítems de ese Email: query por partition key
aws dynamodb query --table-name Usuarios \
  --key-condition-expression 'Email = :email' \
  --expression-attribute-values '{":email": {"S": "juan@example.com"}}' \
  --endpoint-url http://localhost:8000
```

En B no sirve `get-item`: pide la clave completa (`Email` **y** `Fecha`) y devuelve un solo ítem. `scan` con filtro funcionaría, pero recorre toda la tabla. El `--endpoint-url` sólo hace falta con DynamoDB Local.

**3. Concurrencia.**

| | V/F | Justificación |
|---|---|---|
| A | **V** | Es la definición textual de la clase. [T11, p. 21] |
| B | **F** | En el enfoque secuencial, para comenzar una transacción hay que terminar la anterior. Sólo el concurrente las superpone. [T11, p. 21] |
| C | **V** | Definición de dirty read. [T11, p. 23] |
| D | **F** | El shared lock deja leer a varias transacciones, pero ninguna puede modificar el dato hasta que se libere. Leer **y** escribir es el exclusive lock, y es para una sola transacción. [T11, p. 25] |
| E | **F** | Se ejecutan **en** el orden de sus sellos: ante un conflicto, tiene prioridad el sello más bajo. [T11, p. 27] |

**4. ¿Por qué Instagram o Twitter no usan Neo4j?** El grafo es el modelo natural de una red social (T17 usa Facebook y Twitter como ejemplos) [T17, pp. 3–4]. El problema es la escala: Neo4j replica el grafo **completo** en cada servidor y **no parte subgrafos** (sharding), lo que limita el tamaño del grafo y la capacidad de escritura [T17, p. 40]. T19 lo dice así: Neo4j "no distribuye datos" [T19, p. 36]. Con Causal Clustering, las escrituras pasan por el líder Raft y los secundarios sólo leen [C06, pp. 6–11]. Con miles de millones de usuarios y un volumen enorme de escrituras (posteos, likes, seguidores), esas redes necesitan particionar horizontalmente: usan motores masivos como Cassandra o HBase, en una arquitectura políglota. Pueden usar un motor de grafos para problemas acotados, como las recomendaciones.

**5. Sensores de logística → Cassandra.**

- **Tolerante a particiones y disponible:** es AP, con consistencia eventual configurable incluso por consulta. MongoDB es CP en el gráfico de cátedra, y MySQL y PostgreSQL son CA, así que no cumplen el requisito. [T13, p. 18; T16, p. 11]
- **Escala horizontal y lineal:** se agregan nodos de bajo costo, en P2P y sin un master que sea cuello de botella. [T16, pp. 9, 11]
- **Muchas escrituras** (2.000 datos por segundo **por vehículo**): las escrituras son baratas (commit log + memtable, y después SSTable). [T16, pp. 32–33]
- **Datos de eventos y estadísticas:** la clase la recomienda para registrar eventos y calcular análisis estadísticos. [T16, p. 5]
- **Modelo desde la consulta:** `PRIMARY KEY ((sensor_id, dia), ts)` con `CLUSTERING ORDER BY (ts DESC)`. "Temperatura promedio de cada sensor en la última semana" es, por sensor, leer siete particiones y promediar.

Matiz: T16 dice que las agregaciones `sum`/`avg` deben hacerse del lado del cliente, pero en otra lámina muestra `SUM` en CQL. [T16, pp. 6, 73] Para el final conviene nombrarlo como limitación y proponer **tablas de resumen precalculadas** (por ejemplo, promedio por sensor y día, actualizado al escribir) o agregar en la aplicación. DynamoDB también sería defendible: administrado, clave `sensor` + `timestamp`, escala sola. Pero T20 no le pone etiqueta CAP y no está pensada para consultas analíticas. [T20, pp. 5, 31–33]

## Final 2025-1C, 1.ª fecha (jul. 2025) [X02] — revisión de las respuestas de Nash

Otro alumno [X06] recuerda los mismos seis ejercicios, sin respuestas: no cambia nada de la revisión.

| # | Nash | Revisión |
|---|---|---|
| 1 | Índice hash: login = igualdad exacta | **Coincide con la cátedra**: hash sirve sólo para igualdad, es muy rápido, y la clase da el ejemplo MySQL `CREATE INDEX … USING HASH`. [T11, pp. 37–38] Agregá dos matices. Si `userID` es la PK, ya tiene índice. En InnoDB, `USING HASH` se ignora y se crea un B-tree, que también resuelve la igualdad muy bien (complemento; ver [dialectos](../../wiki/temas/08-dialectos-sql.md)). El "O(1)" es promedio. |
| 2 | C, documentos | **Correcta.** Cada XML es un documento autocontenido con estructura variable, y la colección documental admite campos distintos por documento. [T13, pp. 21–27] |
| 3 | No puede fragmentar subgrafos; Cassandra o HBase escalan mejor | **Correcta** y alineada con [T17, p. 40; T19, p. 36]. Ver arriba, final 2025-2C 1.ª fecha, pregunta 4. |
| 4 | Redis | **Defendible, pero discutible.** A favor: acceso por clave, en memoria, más de 100.000 `SET` por segundo, y el sorted set (`ZADD`/`ZREVRANGE`) es el patrón de ranking de puntajes. [T18, pp. 6–7, 9; T19, pp. 5–16] En contra: mil millones de escrituras por segundo no entran en una instancia, y la clase dice que Redis no reparte datos [T19, p. 36]; además, la persistencia es opcional [T18, p. 9]. Cassandra (escrituras baratas, escala lineal, AP) es igual o más defendible si importa no perder puntajes. [T16, pp. 11, 32] En el final, justificá la elección con estos criterios. Una opción fuerte: Cassandra como registro y Redis como ranking en memoria. |
| 5 | A V, B F, C V, D V, E V | **Coincide** con la resolución de arriba. Su justificación de D ("se convierte en eventualmente consistente") es imprecisa: ver la nota del final 2025-2C 1.ª fecha. Las capturas X05A y X05B, rotuladas 2025-1C, confirman que este final repitió el náufrago y Sentinel de 2023. |
| 6 | A V, B V, C F | **Correcta.** Los procesos Sentinel monitorean maestras y réplicas, e **inician ellos** la conmutación de una réplica a maestra cuando hay quórum (mínimo 3 Sentinels para un quórum de 2): no la inicia un administrador. [T18, pp. 25–27] La función de proveedor de configuración (A: el cliente le pregunta al Sentinel la dirección del master) no figura así en las diapositivas: es **complemento del agente** ([documentación de Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)). |

## Final 2023-2C, 1.ª fecha (dic. 2023) [X02, X03] — revisión de las dos versiones

X03 tiene los mismos enunciados que Nash, con la misma redacción (incluso los comentarios "no importa lo que había adentro"). Nash parece haber copiado de ahí, pero **las respuestas no coinciden** en tres ítems.

| # | Nash [X02] | Alumno [X03] | Revisión |
|---|---|---|---|
| 1 | A V, B F, C V, D V, E V | A V, B F, C V, D V, **E F** | **E es V**, como dice Nash. La propia justificación de X03 ("es disponible si contesta quién es el presidente") lleva a V: el náufrago sigue contestando. El resto coincide con la resolución del final 2025-2C 1.ª fecha. |
| 2 | C, HBase | Sin marcar | **C es correcta**, pero **HBase no está en el material cargado**: sólo aparece nombrada en la taxonomía de familias de columnas. [T13, pp. 21–27; T19, p. 2] **Complemento del agente:** HBase guarda varias versiones de cada celda, identificadas por timestamp, y la familia de columnas fija cuántas conservar (`VERSIONS`). Cassandra también guarda un timestamp por columna [T16, p. 52], pero lo usa para resolver conflictos (gana la última escritura), no para consultar versiones anteriores. |
| 3 | A V, B F, **C V**, D F | A V, B F, **C F**, **D V** | **A V, B F, D F.** La vista materializada pre-calcula su contenido y lo almacena físicamente, como una tabla [T07, p. 17]: no va a las tablas base en cada `SELECT`. X03 marca D como V, y su propia justificación de C lo contradice ("los datos están precalculados y se usan directamente desde la vista"). **C depende de cómo se lea "los busca":** si significa que lee sus datos guardados, es V (Nash); si significa que los recalcula, es F (X03). En el final, justificá con el mecanismo: guarda el resultado en disco, lo lee de ahí y queda desactualizado hasta sincronizarlo [T07, pp. 17, 19], en PostgreSQL con `REFRESH MATERIALIZED VIEW` (complemento; la clase muestra `CREATE MATERIALIZED VIEW … WITH [NO] DATA` [T07, p. 21]). MySQL no tiene vistas materializadas (complemento). X03 agrega un pasaje del libro de cátedra sobre `REFRESH` e índices en vistas materializadas [B01]; la copia local del libro no estaba disponible para verificar la página. |
| 4 | A | Sin marcar | **A** (complemento: shell de HBase). `create 'tabla', 'familia1', 'familia2'`: se declaran sólo las familias. La row key es implícita y las columnas dentro de cada familia se crean al escribir (`put 'formas', '1', 'colores:c1', 'Verde'`). |
| 5 | A V, B V, **C F** | A V, B V, **C V** | **C es F**, como dice Nash: los procesos Sentinel inician solos la conmutación de una réplica a maestra, con quórum; no la inicia un administrador. [T18, pp. 26–27] X03 agrega que los Sentinels hacen el failover reescribiendo los archivos de configuración de las instancias: es cierto según la [documentación de Redis](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) (complemento), pero no figura en las diapositivas. |
