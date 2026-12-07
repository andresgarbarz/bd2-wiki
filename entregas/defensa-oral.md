# Texto para leer en la defensa

Sigue el orden del informe. No está en el repositorio que se entrega. Las citas no se leen. Los números son los del informe, con la carga del 15/11/2026.

## Introducción

FarmaRed es una red de farmacias de Buenos Aires, Santa Fe y Córdoba, con una droguería propia. El backoffice pasa de planillas a una persistencia políglota. El sistema gestiona clientes, sucursales, farmacéuticos, proveedores, el catálogo, el stock por lote, las recetas y las ventas, y expone quince consultas, de la 1 a la 15.

El informe justifica los motores, describe el modelo en cada uno y la carga, presenta cada consulta con su enunciado y un resultado, y explica la consistencia de las escrituras. El entorno se levanta en GitHub Codespaces. Las instrucciones están en el README.

## 1. Arquitectura políglota

Usamos dos motores NoSQL de paradigmas distintos. MongoDB 8.3.11, de documentos, es la fuente de verdad: todas las entidades y todas las escrituras pasan primero por Mongo. Neo4j 5.26.32, de grafos, guarda una proyección de clientes, ventas, recetas, farmacéuticos, sucursales y productos, y resuelve los recorridos, que son las consultas 2, 3 y 10.

La venta y su detalle van a Mongo: una venta es un documento con ítems de longitud variable, se inserta en una operación y se lee entera. El stock por lote también: un documento por lote permite descontar con la condición de que las unidades alcancen, ordenar por vencimiento, y confirmar lotes, receta y venta en la misma transacción. Clientes, recetas y farmacéuticos se dan de alta y de baja en documentos, y los mismos datos se proyectan como nodos para recorrer el historial y las sucursales. El catálogo cambia poco y se referencia por id. Los reportes son agregaciones de Mongo. Los recorridos van a Neo4j porque cada relación ya es una arista, y la consulta se escribe como el camino que describe.

Las escrituras nunca empiezan en Neo4j. Si se escribiera en los dos motores como pares, una falla entre uno y otro dejaría dos versiones sin saber cuál es la correcta. Con una sola fuente de verdad, el grafo siempre se puede reconstruir.

## 2. Modelo de datos

### MongoDB

La base es `farmared`. El `_id` de cada documento es el id de negocio: `C001`, `V001`, `PRD001`. Las fechas son un `Date` a medianoche, porque Mongo no tiene un tipo de solo día.

Los ítems van embebidos en la venta. No existen sin ella, se leen y se escriben juntos, y el top 5 no necesita un join. El precio del ítem es el de ese momento, no el del catálogo. Cada lote es un documento propio, para que dos ventas de lotes distintos no compitan por el mismo documento. Cliente, farmacéutico, receta y producto se referencian por id, porque se modifican solos. `id_sucursal` queda guardado en la venta: si el farmacéutico cambia de sucursal, las ventas viejas no se mueven.

Clientes, recetas y ventas llevan `_version` y `grafo_pendiente`, que controlan la proyección. Hay tres estructuras de soporte: la colección `contadores`, con el último número de C, V y D; la vista `ingresos_mensuales_farmaceutico`, para la consulta 11; y un marcador del estado del grafo.

Hay dos índices únicos: `dni_unico` en clientes y `matricula_unica` en farmacéuticos. Y tres compuestos, que verificamos con `explain`. `ventas_farmaceutico_fecha`, sobre farmacéutico y fecha, lo usa la 5. `ventas_cliente_fecha`, sobre cliente y fecha, lo usa la 12. `lotes_fefo`, sobre producto, sucursal, vencimiento e id de lote, lo usan la 14 y la 15. Son pocos a propósito: las ventas son lo que más se inserta, y cada índice cuesta en cada alta.

### Neo4j

Proveedores y lotes no se proyectan, porque ninguna consulta de grafo los recorre. Cada label tiene un constraint de unicidad sobre el id, y las fechas usan el tipo `date`.

Con la carga completa hay 118 nodos y 163 relaciones: 18 clientes, 17 farmacéuticos, 23 productos, 19 recetas, 15 sucursales y 26 ventas. `TRABAJA_EN` es la sucursal actual del farmacéutico. `EN_SUCURSAL` es la sucursal de esa venta, y es la que recorren las consultas. `INCLUYE` tiene una arista por línea de detalle, así que dos líneas del mismo producto con precios distintos conservan cada precio.

### Sincronización e integridad

La carga completa vacía el grafo y lo reconstruye desde Mongo en una transacción de Neo4j. Cada escritura, después del commit, hace un upsert del nodo y rehace sus relaciones. Neo4j aplica una versión solo si no es anterior a la que tiene, así una proyección atrasada no pisa una nueva. Si Neo4j falla, la escritura en Mongo queda confirmada. Mientras haya pendientes, las consultas 2, 3 y 10 no devuelven datos viejos: piden reconstruir.

Ningún motor verifica claves foráneas. La carga valida las referencias de los CSV antes de borrar. Las escrituras validan cliente, farmacéutico, sucursal, producto y receta dentro de la transacción. Los índices únicos cubren dos altas simultáneas. La baja es lógica, así que ninguna referencia queda colgando.

## 3. Carga y registros adicionales

`scripts/cargar.py` lee los CSV de la cátedra y los de `datasets/extra`, con los mismos encabezados. Primero valida todo en memoria: encabezados, dominios, fechas, ids repetidos, referencias, DNI y matrícula, dispensas, que cada venta tenga ítems y que el total sea su suma. Si algo falla, la base anterior queda. Recién después borra, inserta, crea los índices, los contadores y la vista, y reconstruye el grafo.

Es idempotente: dos ejecuciones dejan el mismo estado. Si se corta en el medio, las consultas de grafo piden repetirla.

Quedaron, de cátedra y propios: 8 y 10 clientes, 5 y 10 sucursales, 7 y 10 farmacéuticos, 5 y 10 proveedores, 13 y 10 productos, 18 y 10 lotes, 9 y 10 recetas, y 16 ventas con 22 ítems más 10 ventas con 11 ítems. La próxima escritura genera `C019`, `V027` y `D034`.

Los propios ejercitan bordes. Ventas de este mes para la 5 y la 11. Pendientes y una anulada para la 2, la 9 y la 12. Un total de exactamente 5000. Stock bajo, en cero y en la droguería. Lotes por vencer, vencidos y con el mismo vencimiento. Recetas vencidas, una dispensa atrasada y una futura. Clientes con dos recetas, sin compras, o con una sola venta anulada. Un producto activo de un proveedor inactivo. Farmacéuticos inactivos, sin ventas, y uno de la droguería.

## 4. Consultas de lectura y agregación

Cada consulta está en su módulo. La 3 y la 10 reciben el parámetro como argumento. Las fechas relativas salen de `hoy()`, que es el día de calendario de Argentina, porque Codespaces corre en UTC.

De estas doce, solo Mongo son la 1, la 4, la 5, la 6, la 7, la 8, la 9, la 11 y la 12. Solo Neo4j, como lectura, son la 2, la 3 y la 10. Esas tres miran Mongo antes de responder, únicamente para saber si el grafo está al día.

En la demo ejecutamos una de cada caso. La 1 va solo a Mongo. La 2 va a Neo4j. La 14 usa las dos: confirma en Mongo y, si la venta entra, proyecta en Neo4j. Con 200 unidades se rechaza y la base queda igual. El resto se explica.

### Consulta 1

Productos activos con todos los datos de su proveedor. Va a Mongo. El producto guarda `id_proveedor` y un `$lookup` trae el proveedor completo, usando el `_id` de esa colección. No creamos un índice aparte. Solo filtramos el producto: la consigna no pide que el proveedor esté activo. Por eso entra `PRD022`, cuyo proveedor está inactivo. Quedan afuera los productos inactivos.

### Consulta 2

Ventas pendientes, con el farmacéutico, su matrícula, la sucursal y el total. Va a Neo4j. Recorre `ATENDIO`, del farmacéutico a la venta, y `EN_SUCURSAL`, de la venta a la sucursal. Esas dos aristas son la estructura de esta consulta. Con la carga del informe aparecen `V012`, `V011`, `V021` y `V025`.

### Consulta 3

Historial de un cliente, dado su id. Va a Neo4j y el id entra como parámetro. Las ventas se alcanzan por `REALIZO` y las recetas por `PRESCRIPTA_A`. Un `UNION ALL` las junta y se ordenan por fecha. Para `C006` se ven sus recetas y sus ventas en una sola línea de tiempo. Si el cliente no existe o no tiene eventos, la lista vuelve vacía.

### Consulta 4

Clientes con más de una receta. Va a Mongo. Agrupa las recetas por cliente, se queda con los grupos de más de una y recién ahí hace el `$lookup` del cliente, así el join es chico. Cuenta todas las recetas, sin filtrar estado. No tiene un índice propio: el lookup pega contra el `_id` del cliente. El resultado es `C001`, `C002`, `C006`, `C011` y `C018`, cada uno con dos.

### Consulta 5

Farmacéuticos activos y cuántas ventas tuvieron en los últimos 60 días, sin contar las anuladas. También tienen que aparecer los que tienen cero. Va a Mongo. Por eso partimos de los farmacéuticos y no de las ventas. El `$lookup` filtra por farmacéutico y por fecha, y ese filtro usa el índice `ventas_farmaceutico_fecha`. La ventana incluye hoy: desde hace 59 días hasta mañana, exclusive. Las pendientes cuentan. `F008` tiene 6, y `F004` y `F010` no aparecen porque están inactivos.

### Consulta 6

Recetas de tratamiento prolongado, vigentes, cuya próxima dispensa es anterior a hoy, con los datos del cliente. Va a Mongo. El filtro está sobre la receta y un `$lookup` trae el cliente por `_id`. No creamos un índice para esta consulta. “Anterior a hoy” es estricto: una dispensa de hoy no está atrasada. Aparecen `RC002`, `RC003`, `RC004` y `RC013`. `RC014` no, porque su próxima es el 1 de diciembre.

### Consulta 7

Top 5 de productos por unidades, solo ventas completadas. Va a Mongo. La estructura que la hace simple es el arreglo `items` dentro de la venta: un `$unwind` despliega las líneas sin join. El nombre del producto se busca después del límite, sobre cinco documentos, otra vez por `_id`. El empate se corta por id de producto. El orden es `PRD011` con 7, `PRD005` con 6, `PRD001` y `PRD004` con 5, y `PRD009` con 2.

### Consulta 8

Lotes con menos de 50 unidades, con producto, sucursal y proveedor. Va a Mongo. El lote referencia producto y sucursal, y el proveedor se alcanza desde el producto. Son tres `$lookup` contra `_id`. No tiene índice propio. Entran vencidos, lotes en cero, la droguería y productos inactivos, porque siguen siendo stock. `L019` tiene 80 y no entra.

### Consulta 9

Ventas de venta libre con total menor a 5000, sin las anuladas. Va a Mongo. Los tres filtros son campos de la misma venta, así que es un `find`. No le creamos un índice: la colección es chica y los índices que sí agregamos son los de los accesos por fecha. Una pendiente sí entra. `V022` queda afuera porque el total es exactamente 5000, y `V020` porque está anulada.

### Consulta 10

Clientes atendidos en una sucursal, a través del farmacéutico que registró la venta, esté activo o no. Va a Neo4j y la sucursal entra como parámetro. Recorre `REALIZO` y `EN_SUCURSAL`, y después `ATENDIO` para el farmacéutico. Usa `EN_SUCURSAL` y no `TRABAJA_EN`: la primera es la sucursal de esa venta, guardada en el documento; la segunda es donde el farmacéutico trabaja ahora. Si lo trasladan, los clientes no se mudan de sucursal. En `S006` hay siete clientes. En `S002` aparece también una compra hecha por un farmacéutico que hoy está inactivo. En la droguería, `S005`, no hay nadie.

### Consulta 11

Ingresos por farmacéutico en el mes actual, solo ventas completadas. Va a Mongo. Para esta consulta creamos la vista `ingresos_mensuales_farmaceutico`. Agrupa por farmacéutico, año y mes, y no guarda un mes fijo: la consulta filtra el mes de hoy. Así no hay que recrearla cuando cambia el mes. Suma `fecha`, que es el día en que la venta computa ingresos. Una reserva de octubre completada en noviembre entra en noviembre. En noviembre de 2026 el resultado es `F008`, Nahuel Molina, con 22000 pesos.

### Consulta 12

Clientes sin ventas en el último año. Va a Mongo. Parte de los clientes y busca como máximo una venta en los últimos 365 días, hoy incluido. Ese lookup usa el índice `ventas_cliente_fecha`. El límite de una venta evita traer el historial entero. Cuenta cualquier estado, incluso anuladas, porque la consigna no las excluye. Por eso `C016` no aparece: su única venta está anulada, pero está registrada. Sí aparecen los que nunca compraron y los que compraron hace más de un año.

## 5. Servicios de escritura

Las tres reciben los datos como argumento. Usan las dos bases: confirman en Mongo y, después del commit, proyectan en Neo4j. Un rechazo no deja cambios.

### Consulta 13

ABM de clientes. El alta, la modificación y la baja se confirman en Mongo, y después se proyecta el nodo del cliente. El alta toma el próximo id del contador, que arranca en `C019`. El índice único `dni_unico` rechaza un DNI repetido aunque el cliente anterior esté de baja. La cobertura tiene que ser una de la lista, y el número de afiliado es obligatorio salvo Sin cobertura. Modificar solo toca contacto y cobertura. La baja pone `activo` en false y no borra el documento, así que las ventas viejas siguen apuntando a alguien.

### Consulta 14

Registra una venta nueva, ya completada. En Mongo valida cliente activo, farmacéutico activo de una farmacia, productos activos y, si hace falta, receta vigente del mismo cliente. No recibe el precio: lo copia del catálogo al ítem, y el total es la suma. El descuento es FEFO y usa el índice `lotes_fefo`: filtra por producto y sucursal, y recorre los lotes ya ordenados por vencimiento. Un lote se vende el día que vence. Lotes, receta, contadores y venta entran en una sola transacción. Si el stock no alcanza, no queda ni la venta ni la receta modificadas. Después del commit se proyectan la venta y la receta. Con 200 unidades de amoxicilina en Palermo el servicio rechaza, porque vigentes hay 140. Con 50, toma 40 del lote que vence antes y 10 del siguiente.

### Consulta 15

Completa una venta que estaba pendiente. Comparte con la 14 el descuento FEFO, el índice `lotes_fefo` y la transacción. Lee la venta adentro de la transacción y solo la actualiza si sigue pendiente, así no se descuenta dos veces. Descuenta en la sucursal actual del farmacéutico. `fecha` pasa al día de la entrega, que es cuando computa ingresos, y el día de la reserva queda en `fecha_registro`. Los precios no se recalculan. `V003`, que ya está completada, se rechaza. `V012` se rechaza porque en su sucursal no hay stock, y sigue pendiente. `V011` se completa: el lote baja de 45 a 44 y la receta queda completada.

## 6. Consistencia de las consultas 14 y 15

Una venta toca varios documentos: los lotes, la receta, los contadores y la propia venta. Sin una transacción, Mongo solo garantiza atomicidad dentro de cada documento. Por eso Mongo levanta como un replica set de un nodo. Ese nodo no agrega réplicas ni alta disponibilidad: solo habilita la transacción. Todo se confirma con `with_transaction`. Un rechazo o un error aborta todo. Un conflicto transitorio reintenta la función entera, que vuelve a leer.

El descuento exige `unidades` mayores o iguales a lo que se toma. La receta solo se actualiza si las dispensas no cambiaron desde que se leyó. El plan FEFO se arma completo antes de escribir. Neo4j queda afuera, porque no hay una transacción entre los dos motores. Se proyecta después del commit. Si falla, la venta sigue confirmada y las consultas de grafo avisan hasta reconstruir.

## 7. Entorno y pruebas

Codespaces levanta sin pasos manuales. El devcontainer instala las dependencias, levanta los dos motores y verifica los CSV. Los datos no quedan cargados: después se corre `scripts/cargar.py`. `--wait` espera a que Mongo sea primario. El compose fija `GLIBC_TUNABLES`, sin lo cual Mongo 8.3.11 no arranca en Docker Desktop para Mac. Hay 48 pruebas sobre bases temporales. Cubren los bordes de cada lectura, la carga repetible, el aborto de la transacción, la concurrencia y la proyección cuando Neo4j está caído.

## 8. Limitaciones, alternativas y conclusiones

Entre el commit y la proyección el grafo está atrasado, y las consultas 2, 3 y 10 no responden hasta proyectar. Reconstruir rehace todo el grafo. El replica set de un nodo no da alta disponibilidad. La carga reemplaza toda la base. Los motores corren sin autenticación.

Descartamos compensar a mano, porque un corte deja la receta con una dispensa consumida. Descartamos usar solo Mongo, porque no son dos paradigmas. Descartamos Redis para el stock, porque el descuento no podría confirmarse junto con la venta y la receta. Descartamos Cassandra, porque no hay transacción entre tablas. Y descartamos escribir en los dos motores sin una fuente de verdad.

Cada motor hace lo suyo. Mongo guarda el documento, el stock y los reportes. Neo4j recorre las relaciones. La carga es repetible. Los registros propios ejercitan los bordes. Ante cualquier rechazo, no queda ni una venta ni una receta modificadas.
