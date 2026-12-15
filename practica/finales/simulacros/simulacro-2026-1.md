# Simulacro 2026 — 1

Simulacro **no oficial**, armado con el formato del [final 2026-1C](../README.md): 20 preguntas de opción múltiple (dificultad similar a la del final). Marque una única opción correcta en cada inciso.

Las respuestas están en un [archivo aparte](respuestas/simulacro-2026-1-respuestas.md).

---

**1.** En un DER hay una jerarquía **exclusiva**. Al derivarla, ¿qué la delata a simple vista en el esquema lógico?

- A. Un atributo discriminante (`tipo`) en la tabla del supertipo.
- B. Una tabla intermedia N:N entre el supertipo y los subtipos.
- C. Una FK en el supertipo hacia cada uno de los subtipos.
- D. Una PK distinta e independiente en cada subtipo.

**2.** Una columna `edad` admite NULL y tiene `CHECK (edad >= 18)`. ¿Qué ocurre al insertar una fila con `edad` en NULL?

- A. Se acepta, porque NULL se convierte en 0.
- B. Se rechaza, porque la condición da FALSE.
- C. Se acepta, porque la condición da UNKNOWN.
- D. Se rechaza, porque `CHECK` implica `NOT NULL`.

**3.** Una tabla tiene 10 filas y en 4 de ellas `comision` es NULL. ¿Qué calcula `AVG(comision)`?

- A. NULL, porque hay al menos un valor nulo.
- B. La suma de los valores no nulos dividida por 10.
- C. Un error, porque la columna tiene nulos.
- D. La suma de los valores no nulos dividida por 6.

**4.** En Cassandra se crea una tabla de mediciones con `PRIMARY KEY ((id_sensor), dia)`. Un mismo sensor inserta tres mediciones el mismo día, con temperaturas distintas. ¿Qué queda guardado?

- A. Tres filas, ordenadas por hora de llegada.
- B. Una sola fila: cada `INSERT` pisa al anterior.
- C. La primera fila; los otros dos `INSERT` dan error por clave duplicada.
- D. Tres filas, cada una en un nodo distinto.

**5.** La vista `PROV_ROSARIO` selecciona los proveedores con `ciudad = 'Rosario'` y **no** tiene `WITH CHECK OPTION`. Se ejecuta `UPDATE PROV_ROSARIO SET ciudad = 'Salta' WHERE id = 5`. ¿Qué ocurre?

- A. Se rechaza, porque la fila dejaría de cumplir el `WHERE`.
- B. Se actualiza solo la vista; la tabla base queda igual.
- C. Se elimina la fila de la tabla base.
- D. Se actualiza la tabla base y la fila deja de verse en la vista.

**6.** ¿Qué devuelve `SELECT * FROM productos WHERE descuento = NULL`?

- A. Ninguna fila.
- B. Las filas con `descuento` nulo.
- C. Las filas con `descuento` igual a 0.
- D. Todas las filas.

**7.** `EXPLAIN DELETE FROM pedidos WHERE id = 3` (sin `ANALYZE`):

- A. Da error, porque solo admite `SELECT`.
- B. Borra la fila y muestra el tiempo real.
- C. Muestra el plan estimado y no borra la fila.
- D. Borra la fila y después hace `ROLLBACK`.

**8.** Hay un índice **hash** sobre `email`. ¿Cuál consulta lo aprovecha?

- A. `WHERE email LIKE 'ana%'`
- B. `WHERE email = 'ana@x.com'`
- C. `ORDER BY email`
- D. `WHERE email > 'm'`

**9.** *Durability* significa:

- A. Todo o nada.
- B. Se pasa de un estado válido a otro válido.
- C. Lo confirmado persiste aunque falle el sistema.
- D. Las transacciones no se interfieren entre sí.

**10.** T1 lee un saldo que T2 modificó pero todavía no confirmó. Después, T2 hace `ROLLBACK`. T1 sufrió:

- A. Non-repeatable read
- B. Dirty read
- C. Deadlock
- D. Phantom read

**11.** MongoDB. ¿Cuándo referenciar en lugar de embeber?

- A. Datos que se escriben en una sola operación atómica
- B. Datos que siempre se leen juntos
- C. Relaciones "contiene" y acotadas
- D. Relaciones muchos a muchos complejas

**12.** Una tabla de DynamoDB tiene partition key `idCliente` y sort key `fecha`. Se conocen los dos valores y se quiere ese ítem. ¿Cuál es la operación más directa?

- A. `scan`
- B. `put-item`
- C. `query` sobre un GSI
- D. `get-item`

**13.** Cassandra. ¿Qué nodo puede coordinar una petición?

- A. Cualquier nodo del clúster
- B. Solo el nodo con menor token
- C. Solo el nodo maestro
- D. Solo el nodo con la réplica primaria

**14.** ¿Por qué en Cassandra las escrituras son "baratas"?

- A. Se guardan solo en memoria, sin pasar por disco
- B. Se escriben primero en la SSTable ya ordenada
- C. Se confirman recién después de la compactación
- D. Se agregan al commit log y van a la memtable, en memoria

**15.** Caso ideal para Neo4j:

- A. Registro masivo de eventos ordenados por fecha
- B. Camino más corto entre dos estaciones de una red
- C. Sesiones de usuario con vencimiento automático
- D. Contador de visitas de cada página de un sitio

**16.** ¿Qué estructura de Redis conviene para una tabla de posiciones por puntaje?

- A. Sorted set
- B. List
- C. String
- D. Hash

**17.** Una tienda online tiene pedidos con pago y stock transaccionales, un catálogo donde cada tipo de producto tiene atributos distintos, y carritos de sesión. Mejor solución:

- A. Neo4j para pedidos, Cassandra para el catálogo y MySQL para los carritos
- B. MongoDB para todo, porque no impone esquema
- C. MySQL para pedidos, MongoDB para el catálogo y Redis para los carritos
- D. Redis para todo, porque es el más rápido

**18.** Un blog guarda artículos y comentarios en MongoDB. Un artículo popular puede acumular cientos de miles de comentarios, que se muestran de a 20. ¿Cuál es el diseño más apropiado?

- A. Una copia del artículo completo dentro de cada comentario.
- B. Una colección `comentarios`, donde cada documento guarda el `_id` de su artículo.
- C. Un arreglo en el artículo con los `_id` de todos sus comentarios.
- D. Un arreglo con todos los comentarios dentro del documento del artículo.

**19.** Una app de mensajería usa DynamoDB. Cada mensaje tiene `idMensaje`, `idConversacion`, `fechaHora` (única dentro de cada conversación) y `texto`. La consulta más frecuente es obtener los mensajes de una conversación en orden cronológico. ¿Qué clave primaria resulta más apropiada?

- A. Partition key `idConversacion`
- B. Partition key `fechaHora`, sort key `idConversacion`
- C. Partition key `idConversacion`, sort key `fechaHora`
- D. Partition key `idMensaje`

**20.** Un servicio de música guarda en Cassandra cada reproducción: `idUsuario`, `fechaHora`, `idCancion`. Las consultas son:
- últimas 20 reproducciones de un usuario;
- reproducciones de un usuario durante un mes;
- nunca se consulta por canción.

¿Qué clave primaria resulta más apropiada?

- A. `PRIMARY KEY ((idUsuario), fechaHora, idCancion)`
- B. `PRIMARY KEY ((idUsuario, idCancion), fechaHora)`
- C. `PRIMARY KEY ((fechaHora), idUsuario, idCancion)`
- D. `PRIMARY KEY ((idCancion), fechaHora, idUsuario)`
