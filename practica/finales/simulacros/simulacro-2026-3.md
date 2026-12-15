# Simulacro 2026 — 3

Simulacro **no oficial**, armado con el formato del [final 2026-1C](../README.md): 20 preguntas de opción múltiple (un poco más difícil). Marque una única opción correcta en cada inciso.

Las respuestas están en un [archivo aparte](respuestas/simulacro-2026-3-respuestas.md).

---

**1.** `RENGLON` es una entidad débil de `FACTURA` (clave `nro_factura`) y su clave parcial es `nro_renglon`. ¿Cómo queda la PK de `RENGLON`?

- A. `(nro_factura)`, con `nro_renglon` como atributo común.
- B. Un `id_renglon` nuevo, sin FK a `FACTURA`.
- C. `(nro_factura, nro_renglon)`, con `nro_factura` como FK.
- D. `(nro_renglon)`, con `nro_factura` como FK fuera de la PK.

**2.** ¿Cuál restricción **sí** puede implementarse únicamente con `CHECK` en MySQL?

- A. Ningún empleado gana más que su jefe
- B. Cada cliente tiene como máximo tres reservas
- C. `fecha_fin >= fecha_inicio`, en la misma fila
- D. El promedio de edad por área no supera los 50 años

**3.** Se quiere listar **todos** los clientes con su cantidad de pedidos, mostrando 0 en los que no tienen. ¿Qué consulta es correcta?

- A. `clientes c LEFT JOIN pedidos p ON p.id_cliente = c.id`, con `COUNT(*)` por cliente
- B. `clientes c JOIN pedidos p ON p.id_cliente = c.id`, con `COUNT(*)` por cliente
- C. `clientes c JOIN pedidos p ON p.id_cliente = c.id`, con `COUNT(p.id)` por cliente
- D. `clientes c LEFT JOIN pedidos p ON p.id_cliente = c.id`, con `COUNT(p.id)` por cliente

**4.** Una tabla de Cassandra tiene `PRIMARY KEY ((id_usuario), fecha, id_pelicula)`. ¿Cuál consulta funciona **sin** `ALLOW FILTERING` ni índices?

- A. `WHERE id_usuario = ? AND id_pelicula = ?`
- B. `WHERE fecha = ?`
- C. `WHERE id_pelicula = ?`
- D. `WHERE id_usuario = ? AND fecha >= ?`

**5.** Una vista une `EMPLEADO` (lado N, con FK `id_dpto`) y `DEPARTAMENTO` (lado 1). Según el criterio de preservación de clave, ¿qué tabla se puede actualizar a través de la vista?

- A. Solo `EMPLEADO`
- B. Solo `DEPARTAMENTO`
- C. Las dos
- D. Depende de los datos cargados

**6.** Un empleado tiene `edad` en NULL. ¿Aparece en `SELECT * FROM empleados WHERE edad > 30 OR edad <= 30`?

- A. Sí, porque la condición cubre todos los casos
- B. No, porque la condición da UNKNOWN
- C. La consulta da error
- D. Sí, porque NULL es menor que 30

**7.** En la salida de `EXPLAIN`, `cost` es:

- A. La cantidad de filas que devuelve la consulta
- B. Una estimación en unidades propias del planificador
- C. El espacio en disco que ocupa la tabla
- D. El tiempo real de ejecución, en milisegundos

**8.** Hay un índice B-tree sobre `email`. ¿Qué probablemente haga Seq Scan?

- A. `WHERE email LIKE '%@itba.edu.ar'`
- B. `WHERE email BETWEEN 'a' AND 'b'`
- C. `MIN(email)`
- D. `WHERE email = 'ana@itba.edu.ar'`

**9.** Una transferencia debita la cuenta A y el sistema cae antes de acreditar en B. Al volver, A quedó debitada. ¿Qué propiedad se violó?

- A. Ninguna, porque no hubo `COMMIT`
- B. Aislamiento
- C. Durabilidad
- D. Atomicidad

**10.** *Shared lock*:

- A. Varias transacciones leen el dato y ninguna lo modifica
- B. Varias transacciones leen y modifican el dato
- C. Ninguna transacción puede leer el dato
- D. Una sola transacción lee y modifica el dato

**11.** MongoDB. ¿Qué ventaja da embeber?

- A. Evitar cualquier duplicación de los datos
- B. Leer los datos relacionados con una sola consulta
- C. Garantizar la integridad referencial entre colecciones
- D. Permitir documentos sin límite de tamaño máximo

**12.** Una tabla de DynamoDB tiene partition key `idSensor` y sort key `ts`. ¿Cuál consulta **no** se resuelve con un `query` sobre la clave primaria?

- A. La última medición de un sensor, conociendo su `idSensor`
- B. Todas las mediciones de un sensor
- C. Mediciones de todos los sensores con `temperatura` igual a 40
- D. Mediciones de un sensor entre dos instantes dados

**13.** Cassandra. Al borrar una fila:

- A. Se borra solo en el nodo coordinador de la petición
- B. Se mueve al commit log
- C. Se elimina de inmediato de las SSTables que la contienen
- D. Se marca con un tombstone y se elimina en la compactación

**14.** En Cassandra, `ALLOW FILTERING`:

- A. Elimina las filas que no cumplen la condición
- B. Crea un índice secundario temporal
- C. Autoriza una consulta que puede ser ineficiente
- D. Hace eficiente cualquier consulta

**15.** ¿Por qué las redes sociales gigantes no usan Neo4j como base principal?

- A. Replica el grafo completo y no lo particiona entre servidores
- B. Los recorridos se vuelven más lentos cuanto más grande es el grafo
- C. No puede representar relaciones entre usuarios
- D. No permite propiedades en las relaciones

**16.** Redis persiste **solo** con RDB y el servidor se corta. ¿Qué se pierde?

- A. Todo, porque los datos están en memoria
- B. Lo escrito después del último snapshot
- C. A lo sumo un segundo de escrituras
- D. Nada, porque RDB registra cada escritura

**17.** Un banco procesa transferencias entre cuentas, con esquema fijo, claves foráneas y reglas de integridad estrictas. ¿Qué opción encaja mejor?

- A. Una base relacional
- B. MongoDB con documentos embebidos
- C. Cassandra
- D. Redis sin persistencia

**18.** Una universidad tiene alumnos y cursos. Cada alumno cursa varios cursos, cada curso tiene cientos de alumnos y la inscripción guarda `nota` y `fecha`. Las notas se actualizan seguido y se consulta tanto por alumno como por curso. ¿Cuál es el diseño más apropiado en MongoDB?

- A. Embeber todos los alumnos, con sus notas, dentro de cada curso.
- B. Una colección `inscripciones` con referencias al alumno y al curso, más `nota` y `fecha`.
- C. Embeber los cursos completos en cada alumno y los alumnos completos en cada curso.
- D. Un único documento con todos los alumnos y todos los cursos.

**19.** Una tabla de DynamoDB tiene partition key `idCliente` y sort key `fecha` (`AAAA-MM-DD`). Un cliente hace dos pedidos el mismo día. ¿Qué ocurre y qué conviene?

- A. El segundo `put-item` da error; conviene usar `fecha` como partition key e `idCliente` como sort key
- B. Se guardan los dos dentro del mismo ítem; conviene agregar un GSI con partition key `idPedido`
- C. El segundo `put-item` reemplaza al primero; conviene una sort key que incluya el pedido, como `fecha#idPedido`
- D. Se guardan los dos como ítems separados; no hace falta cambiar la clave primaria

**20.** Una app de pedidos usa Cassandra. Las consultas más frecuentes son:
- pedidos de un cliente ordenados por fecha;
- pedidos de un restaurante ordenados por fecha.

¿Qué diseño resulta más apropiado?

- A. Tres tablas normalizadas, `pedidos`, `clientes` y `restaurantes`, y un JOIN entre ellas en cada consulta
- B. Una sola tabla, sin duplicar datos: `((id_cliente, id_restaurante), fecha, id_pedido)`
- C. Una sola tabla, particionada por día: `((fecha), id_cliente, id_restaurante, id_pedido)`
- D. Dos tablas con los datos duplicados: `((id_cliente), fecha, id_pedido)` y `((id_restaurante), fecha, id_pedido)`
