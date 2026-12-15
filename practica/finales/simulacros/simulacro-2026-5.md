# Simulacro 2026 — 5

Simulacro **no oficial**, armado con el formato del [final 2026-1C](../README.md): 20 preguntas de opción múltiple (el más exigente). Marque una única opción correcta en cada inciso.

Las respuestas están en un [archivo aparte](respuestas/simulacro-2026-5-respuestas.md).

---

**1.** Una `PERSONA` puede ser `CLIENTE`, `PROVEEDOR` o las dos cosas a la vez. ¿Cuál es la derivación correcta?

- A. Tres tablas, donde cada subtipo tiene su propia PK y no referencia a `PERSONA`.
- B. Dos tablas, `CLIENTE` y `PROVEEDOR`, con `PERSONA` como atributo.
- C. Tres tablas; la PK de cada subtipo es la de `PERSONA` y también es FK. Sin discriminante único.
- D. Tres tablas, con un discriminante `tipo` en `PERSONA` que admite un solo valor.

**2.** `PEDIDO` referencia a `CLIENTE` con `ON DELETE CASCADE`, y `RENGLON` referencia a `PEDIDO` con `ON DELETE RESTRICT`. Se borra un cliente que tiene un pedido con renglones. ¿Qué ocurre?

- A. Se borran el cliente y el pedido; los renglones quedan sin pedido
- B. Se borra solo el cliente
- C. Se borran el cliente, el pedido y los renglones
- D. Se rechaza todo; no se borra nada

**3.** `pedidos.id_cliente` puede ser NULL. ¿Qué consulta obtiene correctamente los clientes **sin** pedidos?

- A. `… FROM clientes c JOIN pedidos p ON p.id_cliente = c.id WHERE p.id IS NULL`
- B. `… FROM clientes c WHERE NOT EXISTS (SELECT 1 FROM pedidos p WHERE p.id_cliente = c.id)`
- C. `… FROM clientes c LEFT JOIN pedidos p ON p.id_cliente = c.id WHERE p.id_cliente = NULL`
- D. `… FROM clientes c WHERE c.id NOT IN (SELECT id_cliente FROM pedidos)`

**4.** Una tabla de Cassandra tiene `PRIMARY KEY ((ciudad), fecha, id_viaje)`. Las consultas más frecuentes son:
- viajes de una ciudad entre dos fechas;
- viajes de un conductor.

¿Cuál afirmación es correcta?

- A. La primera lee un rango de una partición; para la segunda conviene otra tabla.
- B. La primera requiere `ALLOW FILTERING`, porque `fecha` no es partition key.
- C. La segunda se resuelve con un JOIN entre viajes y conductores.
- D. Las dos son eficientes, porque Cassandra crea un índice sobre `id_conductor`.

**5.** `EMPLEADO(id, nombre, sueldo, ciudad)` tiene PK `id`. Según el estándar SQL, ¿cuál vista es automáticamente actualizable?

- A. `SELECT id, nombre, ciudad FROM EMPLEADO WHERE ciudad = 'Tandil'`
- B. `SELECT ciudad, AVG(sueldo) FROM EMPLEADO GROUP BY ciudad`
- C. `SELECT DISTINCT ciudad FROM EMPLEADO`
- D. `SELECT nombre, sueldo * 12 AS anual FROM EMPLEADO`

**6.** Un empleado tiene `sueldo = 200` y `bono` en NULL. ¿Aparece en `WHERE sueldo > 100 OR bono > 50`?

- A. No, porque una comparación con NULL anula toda la condición
- B. Sí, porque TRUE OR UNKNOWN da TRUE
- C. Sí, porque NULL cuenta como mayor que 50
- D. No, porque TRUE OR UNKNOWN da UNKNOWN

**7.** Se ejecuta `EXPLAIN ANALYZE UPDATE productos SET precio = 0`, sin abrir una transacción. ¿Qué ocurre?

- A. Da error, porque solo admite `SELECT`
- B. Se ejecuta y se deshace sola al terminar
- C. Los precios quedan en 0
- D. Solo se muestra el plan estimado

**8.** La tabla `usuarios` tiene índices en `id`, `email` y `activo`. El 98 % de los usuarios está activo. ¿Qué probablemente haga Seq Scan?

- A. `MIN(id)`
- B. `WHERE activo = TRUE`
- C. `WHERE id BETWEEN 10 AND 20`
- D. `WHERE email = 'ana@x.com'`

**9.** Tras una caída, la fase *undo* de ARIES:

- A. Deshace los cambios posteriores al último checkpoint
- B. Reconstruye qué transacciones estaban activas
- C. Rehace los cambios de las transacciones confirmadas
- D. Deshace los cambios de las transacciones sin confirmar

**10.** Control de concurrencia **optimista**:

- A. Bloquea los datos desde la primera lectura
- B. Ejecuta las transacciones de a una
- C. Da prioridad a la transacción con el sello de tiempo más alto
- D. No bloquea y verifica antes de confirmar si los datos cambiaron

**11.** MongoDB. Cae el nodo primario de un replica set:

- A. Los `mongos` reemplazan al primario
- B. Se pierden los datos del primario
- C. Se promueve automáticamente un secundario
- D. Cada secundario pasa a aceptar escrituras

**12.** Una tabla de DynamoDB tiene partition key `idCliente` y sort key `fecha`. ¿Cómo se obtiene el **último** pedido de un cliente?

- A. `query` sobre un GSI con partition key `fecha`
- B. `get-item` con `idCliente`, que devuelve el ítem más nuevo
- C. `scan` de la tabla completa y ordenar en la aplicación
- D. `query` por `idCliente`, en orden descendente y con límite 1

**13.** Cassandra. ¿Por qué leer es más caro que escribir?

- A. El coordinador siempre consulta a todos los nodos del clúster
- B. Una partición puede estar repartida en varias SSTables
- C. Cada lectura recorre el commit log
- D. Cada lectura bloquea la partición completa

**14.** En Cassandra, dos réplicas responden valores distintos para la misma fila. ¿Qué valor recibe el cliente?

- A. El de timestamp más reciente; después se reparan las réplicas viejas
- B. El de la réplica que respondió primero
- C. Ninguno: la lectura da error hasta que un administrador las repare
- D. El que tenga la mayoría de las réplicas del clúster

**15.** Un clúster de Neo4j con Raft tiene 5 primarios. ¿Cuántas fallas de primarios tolera sin dejar de confirmar escrituras?

- A. 1
- B. 2
- C. 3
- D. 4

**16.** Redis. Después de `MULTI`, se encolan dos `SET` y se ejecuta `DISCARD`. ¿Qué ocurre?

- A. Los `SET` se ejecutan y después se deshacen
- B. Los `SET` quedan en espera del próximo `EXEC`
- C. Se ejecuta solo el primer `SET`
- D. Los `SET` nunca se ejecutan

**17.** Un juego mundial recibe un millón de puntajes por segundo que no se pueden perder, muestra un ranking global en tiempo real y vende ítems con pagos transaccionales. Mejor solución:

- A. Cassandra para los puntajes, Redis para el ranking y una base relacional para los pagos
- B. Una base relacional para los puntajes y los pagos, y Neo4j para el ranking
- C. Redis para los puntajes, Cassandra para el ranking y una base relacional para los pagos
- D. Cassandra para los puntajes, el ranking y los pagos

**18.** Un catálogo tiene notebooks, heladeras y zapatillas, cada una con especificaciones distintas. La ficha siempre se lee completa, y se filtra por especificaciones (por ejemplo, RAM de 16 GB). ¿Cuál es el diseño más apropiado en MongoDB?

- A. Una colección `productos` con todos los atributos posibles, en NULL cuando no aplican.
- B. Una colección `productos` con las especificaciones como un único texto.
- C. Una colección `productos`, con un subdocumento `especificaciones` propio de cada producto.
- D. Una colección `productos` y otra `especificaciones`, con un documento por cada atributo.

**19.** Se va a **crear** en DynamoDB una tabla con partition key `idSensor` y sort key `ts`. También será frecuente esta consulta: mediciones **de un sensor** con `temperatura` mayor que 30. ¿Qué conviene?

- A. Ningún índice: alcanza con `get-item`
- B. Cambiar la partition key de la tabla a `temperatura`
- C. Un LSI con partition key `idSensor` y sort key `temperatura`
- D. Un GSI con partition key `temperatura` y sort key `idSensor`

**20.** Una empresa guarda en Cassandra millones de mediciones por sensor y consulta seguido el **promedio semanal exacto** de temperatura de un sensor. Los días pueden tener distinta cantidad de mediciones. ¿Qué tabla lo resuelve leyendo pocas filas de una sola partición?

- A. `PRIMARY KEY ((id_sensor), dia)`, con `suma` y `cantidad` por día
- B. `PRIMARY KEY ((dia), id_sensor)`, con `suma` y `cantidad` por día
- C. `PRIMARY KEY ((id_sensor, dia), ts)`, con cada medición
- D. `PRIMARY KEY ((id_sensor), dia)`, con el `promedio` de cada día
