# Simulacro 2026 — 4

Simulacro **no oficial**, armado con el formato del [final 2026-1C](../README.md): 20 preguntas de opción múltiple (un poco más difícil). Marque una única opción correcta en cada inciso.

Las respuestas están en un [archivo aparte](respuestas/simulacro-2026-4-respuestas.md).

---

**1.** Cada `EMPLEADO` pertenece a exactamente un `DEPARTAMENTO`, y un departamento tiene de 0 a N empleados. ¿Cómo se deriva la relación?

- A. FK en `DEPARTAMENTO` hacia `EMPLEADO`, `NOT NULL`.
- B. FK en `EMPLEADO` hacia `DEPARTAMENTO`, `NOT NULL`.
- C. FK en `EMPLEADO` hacia `DEPARTAMENTO`, que admite NULL.
- D. Una tabla intermedia con las dos claves como PK.

**2.** "El sueldo de un empleado no puede disminuir". ¿Cómo se implementa en MySQL?

- A. Con un trigger `BEFORE UPDATE` que compare `OLD.sueldo` con `NEW.sueldo`
- B. Con `CHECK (sueldo >= 0)`, que impide los valores negativos
- C. Con `CHECK (NEW.sueldo >= OLD.sueldo)` en la definición de la tabla
- D. Con una FK de `sueldo` a la misma tabla

**3.** ¿Por qué no es válido `SELECT area FROM empleados WHERE COUNT(*) > 3 GROUP BY area`?

- A. `GROUP BY` debe escribirse antes que el `WHERE`
- B. El `WHERE` filtra filas antes de formar los grupos
- C. `area` debería estar dentro de una función de agregación
- D. `COUNT(*)` solo se puede usar en el `SELECT`

**4.** Un juego guarda puntajes en Cassandra con `PRIMARY KEY ((id_usuario), fecha)`. Solo interesa el **puntaje vigente** de cada usuario, y el equipo espera que cada `INSERT` pise al anterior. ¿Cuál afirmación es correcta?

- A. Ocurre solo si `fecha` está declarada en orden descendente.
- B. No ocurre: el segundo `INSERT` da error, porque `id_usuario` está repetido.
- C. No ocurre: cada `fecha` distinta crea otra fila; conviene `PRIMARY KEY (id_usuario)`.
- D. Ocurre, porque `id_usuario` es la partition key y define la fila.

**5.** `ENVIOS500` filtra `cantidad >= 500` y no tiene `WITH CHECK OPTION`. Sobre ella se define `ENVIOS500_999`, con `cantidad < 1000` y `WITH LOCAL CHECK OPTION`. ¿Qué ocurre con `UPDATE ENVIOS500_999 SET cantidad = 300`?

- A. Se rechaza, porque una vista sobre otra vista nunca es actualizable
- B. Se acepta, y `cantidad` queda en 500
- C. Se rechaza, porque 300 no cumple `cantidad >= 500`
- D. Se acepta, porque `LOCAL` solo controla `cantidad < 1000`

**6.** La columna `x` tiene los valores 5, 5, NULL y 8. ¿Qué devuelve `COUNT(DISTINCT x)`?

- A. 2
- B. 3
- C. 4
- D. NULL

**7.** `EXPLAIN ANALYZE` muestra 10 filas estimadas y 100.000 reales. ¿Qué indica?

- A. Que la consulta no se ejecutó
- B. Que la consulta devolvió un resultado incorrecto
- C. Que a la tabla le falta una clave primaria o un índice único
- D. Que las estadísticas de la tabla pueden estar desactualizadas

**8.** Al declarar una `PRIMARY KEY`, el motor:

- A. Exige crear el índice a mano
- B. Crea un índice automáticamente
- C. Ordena las consultas sin necesidad de `ORDER BY`
- D. Impide crear otros índices en la tabla

**9.** Según la regla del WAL, ¿cuándo se le confirma el `COMMIT` al cliente?

- A. Cuando el cambio está en el buffer pool
- B. Cuando todas las páginas modificadas están en disco
- C. Cuando termina el siguiente checkpoint
- D. Cuando el registro del log de esa transacción está en disco

**10.** Según la teoría, ¿cuál es el nivel de aislamiento **más bajo** que evita las *non-repeatable reads*?

- A. READ UNCOMMITTED
- B. READ COMMITTED
- C. REPEATABLE READ
- D. SERIALIZABLE

**11.** MongoDB. Los datos ya no entran en un solo servidor. ¿Qué mecanismo lo resuelve?

- A. `$lookup`
- B. Replica set
- C. Índice sobre `_id`
- D. Sharding

**12.** En DynamoDB, un `scan` con `--filter-expression`:

- A. Crea un GSI sobre el atributo filtrado
- B. Exige igualdad en la partition key
- C. Lee toda la tabla y filtra después
- D. Lee solo los ítems que cumplen el filtro

**13.** Cassandra. El Bloom filter de una SSTable responde "no está":

- A. La clave seguro no está en esa SSTable
- B. La clave no existe en ningún nodo
- C. La clave puede estar; hay que revisar la SSTable
- D. La clave fue borrada con un tombstone

**14.** En Cassandra, con factor de replicación 3, ¿qué combinación garantiza leer siempre lo último que se confirmó?

- A. Escribir con `ONE` y leer con `QUORUM`
- B. Escribir con `QUORUM` y leer con `ONE`
- C. Escribir con `QUORUM` y leer con `QUORUM`
- D. Escribir con `ONE` y leer con `ONE`

**15.** En Cypher, `(a)-[:AMIGO*2..3]-(b)` encuentra los `b` que están:

- A. A 2 o 3 relaciones de distancia de `a`, en cualquier sentido
- B. Entre los primeros 2 o 3 amigos de `a`
- C. Relacionados con `a` por 2 o 3 tipos distintos de relación
- D. A 2 o 3 nodos de distancia, solo en el sentido de `a` hacia `b`

**16.** Redis. ¿Cómo se guarda una sesión que debe vencer sola a los 30 minutos?

- A. Con `ZADD` y la hora como puntaje
- B. Con `SET` y `EXPIRE` de 1800 segundos
- C. Con `MULTI` y `DISCARD`
- D. Con `SET` y un `DEL` manual al cerrar la sesión

**17.** Un hospital guarda historias clínicas cuya estructura varía según la especialidad, y necesita buscar y modificar campos puntuales. Además, estudia cadenas de contagio entre pacientes. Mejor solución:

- A. Redis para las historias clínicas y Neo4j para los contagios
- B. Neo4j para las historias clínicas y Cassandra para los contagios
- C. MongoDB para las historias clínicas y Redis para los contagios
- D. MongoDB para las historias clínicas y Neo4j para los contagios

**18.** En una red social, un usuario puede tener millones de seguidores, que se agregan y se quitan todo el tiempo. ¿Cuál es el diseño más apropiado en MongoDB para "quién sigue a quién"?

- A. Un arreglo con los perfiles completos de los seguidores dentro de cada usuario.
- B. Una colección `seguimientos`, con un documento por par seguidor–seguido.
- C. Un arreglo `seguidores` con los `_id` dentro de cada usuario.
- D. Un documento único con todos los pares de la red.

**19.** Un e-commerce usa DynamoDB. Las consultas más frecuentes son:
- pedidos de un cliente por fecha;
- pedidos en un estado dado (por ejemplo, `PENDIENTE`) por fecha.

¿Qué diseño resulta más apropiado?

- A. Partition key `idCliente`, sort key `fecha#idPedido`, y un GSI con partition key `estado` y sort key `fecha`
- B. Partition key `fecha`, sort key `estado`
- C. Partition key `idPedido`, y un `scan` con filtro para cada consulta
- D. Partition key `idCliente`, sort key `fecha#idPedido`, y un LSI con partition key `estado`

**20.** Una app guarda notificaciones en Cassandra: `id_usuario`, `fecha_hora`, `id_notif`, `texto`. La consulta es obtener las 10 más recientes de un usuario, y dos notificaciones pueden llegar en el mismo instante. ¿Qué diseño resulta más apropiado?

- A. `PRIMARY KEY ((id_usuario, fecha_hora), id_notif)` y `LIMIT 10`
- B. `PRIMARY KEY ((id_notif), fecha_hora)`, con `fecha_hora` en orden descendente y `LIMIT 10`
- C. `PRIMARY KEY ((id_usuario), fecha_hora, id_notif)`, con `fecha_hora` en orden descendente y `LIMIT 10`
- D. `PRIMARY KEY ((id_usuario), fecha_hora)`, con `fecha_hora` en orden descendente y `LIMIT 10`
