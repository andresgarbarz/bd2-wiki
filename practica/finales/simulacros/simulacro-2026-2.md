# Simulacro 2026 — 2

Simulacro **no oficial**, armado con el formato del [final 2026-1C](../README.md): 20 preguntas de opción múltiple (dificultad similar a la del final). Marque una única opción correcta en cada inciso.

Las respuestas están en un [archivo aparte](respuestas/simulacro-2026-2-respuestas.md).

---

**1.** `ALUMNO` y `MATERIA` tienen una relación N:N `CURSA`, con el atributo `nota`. Al derivar, ¿dónde queda `nota`?

- A. En la tabla `CURSA`, cuya PK combina las claves de ambas entidades.
- B. En la tabla `ALUMNO`, junto con una FK que apunta a `MATERIA`.
- C. En la tabla `MATERIA`, junto con una FK que apunta a `ALUMNO`.
- D. En una tabla `NOTA` con PK propia, sin FK a las otras dos.

**2.** `EMPLEADO.area` es una FK a `AREA`, admite NULL y está definida con `ON DELETE SET NULL`. Se borra un área con dos empleados. ¿Qué ocurre?

- A. Se borran el área y los dos empleados.
- B. Se borra el área y los dos empleados quedan con `area` en NULL.
- C. Se rechaza el borrado, porque el área está referenciada.
- D. Se borra el área y los empleados conservan el valor anterior.

**3.** ¿Qué consulta obtiene las instituciones con más de 10 voluntarios?

- A. `SELECT id_inst FROM voluntario HAVING id_inst > 10`
- B. `SELECT id_inst FROM voluntario WHERE COUNT(*) > 10 GROUP BY id_inst`
- C. `SELECT id_inst FROM voluntario GROUP BY id_inst WHERE COUNT(*) > 10`
- D. `SELECT id_inst FROM voluntario GROUP BY id_inst HAVING COUNT(*) > 10`

**4.** Suponga que se diseña una tabla en Cassandra con `PRIMARY KEY ((sucursal, fecha), nro_venta)`. Las consultas son:
- ventas de una sucursal en un día;
- todas las ventas de una sucursal, sin indicar el día.

¿Cuál afirmación es correcta?

- A. Ninguna funciona, porque falta `nro_venta` en el `WHERE`.
- B. La primera lee una sola partición; la segunda se rechaza, salvo con `ALLOW FILTERING`.
- C. Las dos leen una sola partición, porque `sucursal` es la primera columna de la clave.
- D. La segunda es eficiente, porque `fecha` es una clustering key y puede omitirse.

**5.** ¿Cuál es el costo de **materializar** una vista?

- A. Hay datos duplicados que se deben sincronizar
- B. Cada `SELECT` vuelve a ejecutar la consulta original
- C. La vista deja de admitir índices
- D. Las tablas base quedan como solo lectura

**6.** `SELECT * FROM clientes WHERE id NOT IN (SELECT id_cliente FROM pedidos)`. La subconsulta devuelve algún NULL. ¿Qué ocurre?

- A. Devuelve todos los clientes
- B. Devuelve los clientes sin pedidos
- C. Da error por comparar con NULL
- D. No devuelve ninguna fila

**7.** ¿Cómo se mide el tiempo real de un `DELETE` sin perder los datos?

- A. `BEGIN; EXPLAIN ANALYZE DELETE …; COMMIT;`
- B. `BEGIN; EXPLAIN ANALYZE DELETE …; ROLLBACK;`
- C. `EXPLAIN ANALYZE DELETE …;`
- D. `EXPLAIN DELETE …;`

**8.** Hay un único índice B-tree sobre `(apellido, nombre)`. ¿Qué probablemente haga Seq Scan?

- A. `WHERE apellido = 'Paz' AND nombre = 'Ana'`
- B. `WHERE apellido = 'Paz'`
- C. `WHERE nombre = 'Ana'`
- D. `ORDER BY apellido LIMIT 10`

**9.** *Isolation* significa:

- A. Cada transacción se ejecuta completa o no se ejecuta
- B. Los cambios confirmados sobreviven a una caída
- C. El resultado equivale a una ejecución en serie
- D. Solo un usuario puede conectarse a la vez

**10.** T1 cuenta los pedidos pendientes y obtiene 40. T2 inserta otro pedido pendiente y confirma. T1 repite la cuenta y obtiene 41:

- A. Phantom read
- B. Lost update
- C. Dirty read
- D. Non-repeatable read

**11.** MongoDB. ¿Qué riesgo tiene embeber un arreglo que crece sin límite?

- A. Que el documento deje de ser atómico
- B. Perder el índice de `_id`
- C. Que el arreglo se separe solo en otra colección
- D. Alcanzar el tamaño máximo de 16 MB por documento

**12.** Una tabla de DynamoDB ya está en producción y aparece una consulta frecuente por `categoria`, que no forma parte de la clave. ¿Qué conviene?

- A. Usar `get-item` con `categoria`
- B. Agregar un GSI con `categoria` como partition key
- C. Usar `query` con `categoria` sobre la tabla base
- D. Agregar un LSI con `categoria` como partition key

**13.** Cassandra. Una SSTable es:

- A. Una estructura en memoria, modificable
- B. Un registro de recuperación ante fallas
- C. Un archivo en disco, inmutable
- D. Un índice secundario oculto

**14.** En Cassandra, con factor de replicación 5, ¿cuántas réplicas deben responder con nivel `QUORUM`?

- A. 2
- B. 3
- C. 4
- D. 5

**15.** En Neo4j, `MERGE (p:Persona {id: 1})`:

- A. Busca el patrón y da error si no existe
- B. Crea siempre un nodo nuevo
- C. Une dos grafos en uno
- D. Busca el patrón y lo crea si no existe

**16.** Cae el maestro de Redis. ¿Quién inicia el failover?

- A. Los procesos Sentinel, si hay quórum
- B. El administrador, a mano
- C. La réplica con más memoria, por su cuenta
- D. El cliente que detectó la caída

**17.** App de delivery: historial masivo de posiciones GPS de los repartidores, sesiones con vencimiento y recomendaciones según lo que piden los amigos de cada usuario. Mejor solución:

- A. Solo MySQL, con un índice por consulta
- B. Neo4j para posiciones, Cassandra para sesiones y Redis para recomendaciones
- C. Cassandra para posiciones, Redis para sesiones y Neo4j para recomendaciones
- D. Solo Redis, porque todo debe ser rápido

**18.** Una factura tiene entre 1 y 20 renglones, que siempre se leen con ella. El precio de cada renglón debe quedar como era al momento de la compra, aunque después cambie en el catálogo. ¿Cuál es el diseño más apropiado en MongoDB?

- A. Embeber los renglones en la factura, con el precio copiado en cada uno.
- B. Embeber los renglones con una referencia al producto y leer el precio del catálogo.
- C. Una colección de renglones con una referencia a la factura y otra al producto, sin precio.
- D. Embeber todas las facturas dentro de cada producto.

**19.** Una aplicación guarda perfiles de usuario en DynamoDB: `idUsuario`, `pais`, `fechaAlta`, `ultimaConexion` y `preferencias`. La única consulta es obtener un perfil por su `idUsuario`. ¿Qué clave primaria resulta más apropiada?

- A. Partition key `pais`, sort key `idUsuario`
- B. Partition key `idUsuario`, sort key `ultimaConexion`
- C. Partition key `idUsuario`
- D. Partition key `fechaAlta`, sort key `idUsuario`

**20.** Cada sensor envía una medición por segundo durante años. Consulta: mediciones de un sensor en un día. Se quiere evitar que una partición crezca sin límite y que todas las escrituras de un día caigan en la misma. ¿Qué clave primaria resulta más apropiada en Cassandra?

- A. `PRIMARY KEY ((idSensor), ts)`
- B. `PRIMARY KEY ((dia), idSensor, ts)`
- C. `PRIMARY KEY ((ts), idSensor)`
- D. `PRIMARY KEY ((idSensor, dia), ts)`
