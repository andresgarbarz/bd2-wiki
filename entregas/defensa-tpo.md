# Defensa — TPO FarmaRed

Guía para hablar el trabajo. No está en el repositorio que se entrega.

La consigna no describe la defensa. El anuncio de la cátedra sí fija el mínimo de la instancia elegida: presentar las bases elegidas y su justificación, la arquitectura, los modelos de datos lógico y físico, y una demo de un subconjunto de las consultas y los servicios. El anuncio no está en el material cargado. Esta guía sigue ese orden.

La nota del trabajo, que es otra cosa, se reparte así. [P18, p. 7]

| Aspecto | Peso |
|---|---|
| Arquitectura políglota y justificación de los motores | 25 % |
| Modelado de datos y estrategia de carga | 20 % |
| Consultas de lectura y agregación (1 a 12) | 25 % |
| Servicios de escritura (13 a 15): validaciones y consistencia | 20 % |
| Calidad del repositorio, la documentación y el informe | 10 % |

Los números de esta página son los del informe, medidos el 15/11/2026 con la carga completa. Las consultas 5, 6, 11 y 12 dependen de `hoy()`. El subconjunto de la demo no las usa.

## Orden

1. Bases y justificación.
2. Arquitectura de persistencia.
3. Modelo lógico y, después, modelo físico. En la materia el diseño va del conceptual al lógico y de ahí al físico. El lógico dice qué datos hay y cómo se relacionan. El físico dice cómo se almacenan y cómo se acceden. [T01, p. 6; T02, pp. 4–7]
4. Demo: la 1 en Mongo, la 2 en Neo4j y la 14, que usa las dos. La de 200 unidades se rechaza y no modifica la base.

El texto para leer, con el motor de cada consulta y el índice o la estructura que la sostiene, está en [defensa-oral.md](defensa-oral.md).

## 1. Bases y justificación

MongoDB 8.3.11, documentos, es la fuente de verdad. Neo4j 5.26.32, grafos, es una proyección. Son dos paradigmas NoSQL. [P18, p. 5]

Mostrar la tabla de la sección 1 del informe: cada fila de la consigna tiene un motor.

- La venta es una cabecera con ítems de longitud variable y se inserta mucho. En Mongo es un documento, y la cabecera con sus ítems se escribe en una operación.
- El stock se actualiza seguido, no puede quedar negativo y sale por FEFO. También está en Mongo, al lado de la venta y de la receta.
- Clientes, recetas y farmacéuticos se modifican en documentos y se recorren en el grafo.
- El catálogo cambia poco y se lee mucho. Queda referenciado en Mongo y se arma con `$lookup`.
- Los reportes son agregaciones de Mongo. La 11 usa una vista.
- Las consultas 2, 3 y 10 son caminos. En Neo4j cada relación ya es una arista.

Por qué el stock no fue a otro motor: las consultas 14 y 15 piden que, si el descuento falla, no queden ni la venta ni la receta modificadas. Venta, receta y lotes comparten el fracaso, así que comparten motor. [P18, pp. 6–7]

Alternativas, en una frase cada una:

- Solo Mongo, con `$lookup` o `$graphLookup`: no son dos paradigmas, y el recorrido se arma encadenando joins.
- Redis para el stock: un script puede descontar los lotes juntos, pero la venta y la receta seguirían en Mongo. El corte queda entre los dos motores, que es justo el fracaso que la consigna trata como uno solo.
- Cassandra: una tabla por consulta y sin transacción entre tablas. La 14 y la 15 pasarían a compensaciones.
- SQL: un `CHECK` mira la misma fila. Las reglas de FarmaRed cruzan venta, receta, lote y sucursal.
- Escribir en los dos motores como pares: ante una falla no se sabe cuál es el correcto.

## 2. Arquitectura

Una sola fuente de verdad. Las escrituras empiezan en Mongo. Después del commit, `upsert_cliente` o `upsert_venta_y_receta` proyectan el cambio. Si Neo4j falla, la venta queda confirmada y las consultas 2, 3 y 10 lanzan `GrafoPendiente` hasta `reconstruir()`. `proyectar_todo()` vacía el grafo y lo rehace en una transacción de Neo4j.

El camino de una venta nueva: validar, armar el plan FEFO, confirmar lotes, receta, contadores y venta en una transacción de Mongo, y recién ahí proyectar. `rs0` es un replica set de un nodo: habilita esa transacción y no agrega réplicas ni alta disponibilidad.

No hay una transacción entre los dos motores. Escribir en los dos como pares dejaría, ante una falla, dos versiones sin saber cuál es la correcta.

## 3. Modelo lógico

Es el de los CSV, antes de elegir cómo se guarda. Ocho entidades: clientes, sucursales, farmacéuticos, proveedores, productos, lotes, recetas y ventas. El detalle de la venta es otra: no existe sin su venta. [P18, pp. 1–4]

Las relaciones de la consigna son N:1. La de venta a receta es opcional. [P18, p. 4]

| Relación | Cardinalidad |
|---|---|
| Farmacéutico → sucursal | N:1 |
| Producto → proveedor | N:1 |
| Lote → producto y lote → sucursal | N:1 |
| Receta → cliente | N:1 |
| Venta → cliente, venta → farmacéutico | N:1 |
| Venta → receta | N:1, opcional |
| Ítem → venta e ítem → producto | N:1 |

En cada motor esa relación se resuelve distinto, y eso ya es el modelo lógico de ese paradigma. [P18, p. 7]

- En Mongo el ítem va embebido en la venta. Cliente, farmacéutico, receta, producto, proveedor y sucursal se referencian por id. El lote es su propia colección.
- En Neo4j la relación es una arista: `TRABAJA_EN`, `ATENDIO`, `EN_SUCURSAL`, `REALIZO`, `PRESCRIPTA_A`, `CON_RECETA`, `INCLUYE`. `TRABAJA_EN` es la sucursal actual. `EN_SUCURSAL` es la de esa venta.

Proveedores y lotes no entran al grafo: ninguna consulta de grafo los recorre.

## 4. Modelo físico

Mongo, base `farmared`. El `_id` es el id de la cátedra (`C001`, `V001`). Las fechas son un `Date` a medianoche: Mongo no tiene un tipo de solo día.

Decisiones que conviene poder señalar en el diagrama:

- Los ítems van dentro de la venta. No existen sin ella, se leen juntos y el top 5 no necesita join. El precio del ítem es el de ese momento, no el del catálogo.
- Cada lote es un documento propio. El stock es lo más escrito, y así dos ventas de lotes distintos no pelean por el mismo documento.
- Cliente, farmacéutico, receta y producto se referencian. Se modifican solos; copiarlos obligaría a tocar todas las ventas.
- `id_sucursal` queda guardado en la venta. Si el farmacéutico cambia de sucursal después, las ventas viejas no se mueven. La 15, al completar, escribe la sucursal en la que el farmacéutico trabaja en ese momento.
- Índices únicos de DNI y matrícula. Índices compuestos de ventas por cliente y fecha, por farmacéutico y fecha, y de lotes para FEFO. Son pocos porque cada alta de venta los mantiene.

Neo4j no proyecta proveedores ni lotes: ninguna consulta de grafo los recorre. Con la carga completa hay 118 nodos y 163 relaciones. `TRABAJA_EN` es la sucursal actual del farmacéutico. `EN_SUCURSAL` es la sucursal de esa venta, y es la que usan las consultas.

`scripts/cargar.py` valida todo en memoria antes de borrar. Si algo falla, la base anterior queda. Después embebe los ítems, agrega `id_sucursal`, inserta, crea índices y la vista, y reconstruye el grafo. Correrla dos veces deja lo mismo. Recargar borra lo creado con la 13 y la 14, y una pendiente que la 15 haya completado vuelve a Pendiente.

| Colección | Cátedra | Propios |
|---|---|---|
| clientes | 8 | 10 |
| sucursales | 5 | 10 |
| farmaceuticos | 7 | 10 |
| proveedores | 5 | 10 |
| productos | 13 | 10 |
| stock_lotes | 18 | 10 |
| recetas | 9 | 10 |
| ventas (ítems) | 16 (22) | 10 (11) |

Los propios ejercitan bordes, no son relleno. [P18, pp. 1, 6] Los que más se preguntan: `V022` total exactamente 5000; `V020` anulada; `L023` y `L028` vencidos; `RC013` dispensa atrasada y `RC014` futura; `C009`, `C012` y `C013` sin compras; `PRD022` activo con proveedor inactivo; `F007` de la droguería.

Los motores no verifican claves foráneas. La carga valida las referencias de los CSV. Las escrituras validan cliente, farmacéutico, sucursal, producto y receta dentro de la transacción. La baja es lógica.

## 5. Si preguntan por una lectura que no está en la demo

Cada consulta es un módulo `src/consultas/qNN.py`, con propósito, parámetros, retorno y motor. Las que reciben argumentos son la 3, la 10, la 13, la 14 y la 15. El resto no lleva parámetros fijos en el código. [P18, pp. 6–7]

`hoy()` es el día de calendario de Argentina. Codespaces corre en UTC: entre las 21 y las 24, UTC ya es el día siguiente. Un lote se vende el día que vence (`vencimiento >= hoy()`). Sesenta días y el último año incluyen hoy. Esas dos ventanas son decisión del grupo: la consigna no dice si el día de hoy entra.

| Consulta | Motor | Cómo se cruza | Qué mostrar |
|---|---|---|---|
| 1 | Mongo | `$lookup` del proveedor | `PRD022` entra aunque `PRV015` esté inactivo. La consigna no pide proveedor activo. |
| 2 | Neo4j | `ATENDIO` y `EN_SUCURSAL` | Pendientes: `V012`, `V011`, `V021`, `V025`. |
| 3 | Neo4j | `REALIZO` y `PRESCRIPTA_A`, `UNION ALL` | Historial de `C006`. El parámetro es argumento. |
| 4 | Mongo | Agregación de recetas | Clientes con más de una: `C001`, `C002`, `C006`, `C011`, `C018`, todos con 2. |
| 5 | Mongo | Índice `ventas_farmaceutico_fecha` | Activos, anuladas afuera, y los de cero también. `F004` y `F010` no aparecen: están inactivos. |
| 6 | Mongo | Receta prolongada vigente con próxima anterior a hoy | `RC002`, `RC003`, `RC004`, `RC013`. `RC014` queda afuera: la próxima es el 2026-12-01. |
| 7 | Mongo | `$unwind` de ítems, solo Completada | Top 5: `PRD011` 7, `PRD005` 6, `PRD001` 5, `PRD004` 5, `PRD009` 2. |
| 8 | Mongo | Lote, producto, sucursal y proveedor | Menos de 50 unidades. `L019` tiene 80 y no entra. |
| 9 | Mongo | Filtro sobre la venta | Venta libre, total menor a 5000, sin anuladas. `V022` queda afuera por ser exactamente 5000. `V020`, por anulada. |
| 10 | Neo4j | Venta `EN_SUCURSAL` y cliente `REALIZO` | El farmacéutico puede estar inactivo: la consigna lo dice. Probar `S006` y `S002`. `S005` no tiene clientes. |
| 11 | Mongo | Vista por farmacéutico, año y mes; la consulta filtra el mes de `hoy()` | Solo Completada. Usa `fecha`, no `fecha_registro`: una reserva de octubre completada en noviembre entra en noviembre. |
| 12 | Mongo | Índice `ventas_cliente_fecha` | Sin ventas en el último año. Una anulada cuenta como venta: `C016` no entra. |

Si el grafo está atrasado, la 2, la 3 y la 10 lanzan `GrafoPendiente`. No devuelven el grafo viejo. Se vuelve con `reconstruir()`.

## 6. Si preguntan por las escrituras que no se ejecutan

Las tres reciben los datos como argumentos. [P18, pp. 6–7]

La 13 es el ABM. El alta valida DNI único, también si el cliente anterior está de baja, y exige número de afiliado salvo `Sin cobertura`. Modificar toca contacto y cobertura. Ciudad y provincia se tratan como contacto: es un supuesto del grupo. La baja pone `activo` en false y no borra el documento. Con la carga actual, el próximo id es `C019`.

La 14 registra una venta nueva ya Completada. No recibe precio, total ni fecha: copia el precio del catálogo, suma los ítems y usa `hoy()`. Valida cliente activo, farmacéutico activo de una Farmacia, productos activos y, si hace falta, receta vigente del mismo cliente. Una venta solo de venta libre rechaza la receta, para no consumir una dispensa de más.

La 15 parte de una venta Pendiente. La lee y la completa dentro de la misma transacción, con la condición `estado: Pendiente`. Descuenta en la sucursal actual del farmacéutico, pasa `fecha` al día de la entrega y guarda la reserva en `fecha_registro`. Los precios no se recalculan. Leer la 15 como ese cambio de estado es decisión del grupo: la consigna dice decrementar el stock de una venta registrada.

Las dos confirman lotes, receta, contadores y venta con `session.with_transaction`. Un rechazo o un error aborta todo. Un conflicto transitorio reintenta la función entera, que vuelve a leer. El descuento es `unidades >= n` y `$inc` negativo. FEFO ordena por vencimiento y, a igual fecha, por id de lote. El plan se arma completo antes de escribir.

Neo4j queda afuera. No hay una transacción entre los dos motores. Se proyecta después del commit. Si falla, la venta sigue confirmada y las consultas de grafo avisan hasta `reconstruir()`.

Casos del informe, con la base recién cargada. El de 200 unidades es el que pide la consigna: había receta y el stock no alcanzó, y no cambió nada.

| Llamada | Qué pasa |
|---|---|
| 200 de `PRD003`, `C006`, `F001`, `RC004` | Rechazo: no hay stock vigente. Siguen 26 ventas. `RC004` intacta. |
| 1 de `PRD003` con `F007` | Rechazo: `F007` es de la droguería. |
| 50 de `PRD003`, `C006`, `F001`, `RC003` | `V027`, ítem `D034`, $490.000. FEFO: 40 de `L005` y 10 de `L015`. `RC003` queda Completada, 3 de 3. |
| Otras 50 con `RC004` | `V028`, `D035`. Las 50 salen de `L015`, que queda en 40. `RC004` queda 2 de 3. |
| `V003` en la 15 | Rechazo: ya está Completada. |
| `V012` en la 15 | Rechazo: no hay stock en `S003`. Sigue Pendiente. |
| `V011` en la 15 | Completada. `fecha` pasa a hoy y `fecha_registro` queda 2026-10-12. `L014` baja de 45 a 44. `RC006` queda Completada. |

Compensar a mano se descartó: si el proceso se corta antes de deshacer, la receta queda con una dispensa consumida y otra lectura ve el estado a medias.

## 7. Si preguntan por el repositorio o el informe

La entrega que nombra la consigna es el enlace de GitHub y el PDF. [P18, p. 1] El informe está en `docs/informe.pdf`. La carátula tiene el grupo 16, los cuatro integrantes con legajo y el enlace.

El README dice cómo levantar Codespaces, cargar los datos y ejecutar cada consulta. El devcontainer instala dependencias, levanta los motores y verifica los CSV. No carga los datos: después va `python3 scripts/cargar.py`. [P18, pp. 5, 7]

El historial tiene commits de los cuatro. La consigna pide que se vea la participación de los tres integrantes; el grupo es de cuatro y los cuatro commitearon. Santiago tiene el commit de las consultas 4, 6 y 12.

Hay 48 pruebas sobre bases temporales. Cubren bordes, la carga repetible, el aborto de la transacción, la concurrencia y la proyección cuando Neo4j está caído. No hace falta correrlas en la defensa.

Limitaciones, si las piden: el grafo puede atrasarse entre el commit y la proyección; `reconstruir()` rehace todo; el nodo único no da alta disponibilidad; la carga no admite escrituras concurrentes; los motores van sin autenticación.

## Demo

Una de cada caso. Arrancar con la carga recién hecha. Las tres dejan la base como está: la 14 se ejecuta con 200 unidades y se rechaza.

Desde la raíz, y después con el directorio en `src/`:

```bash
python3 scripts/cargar.py
cd src
python3 -c "from consultas.q01 import ejecutar; print(ejecutar())"
python3 -c "from consultas.q02 import ejecutar; print(ejecutar())"
python3 -c "from consultas.q14 import ejecutar; print(ejecutar('C006', 'F001', [{'id_producto': 'PRD003', 'cantidad': 200}], 'Obra social', 'RC004'))"
```

- La 1 es solo Mongo. El producto referencia al proveedor y `$lookup` lo trae. `PRD022` aparece con `PRV015` inactivo, porque la consigna no pide que el proveedor esté activo.
- La 2 es Neo4j. Recorre farmacéutico, venta pendiente y sucursal. El resultado, con la carga del 15/11, es `V012`, `V011`, `V021` y `V025`.
- La 14 usa las dos. Pide 200 de amoxicilina y rechaza, porque en Palermo hay 140 vigentes. No llega a proyectar, y ni la venta ni la receta cambian. Si piden el caso que sí escribe y proyecta, son 50 unidades, y después se recarga.

## Preguntas cortas

- ¿Por qué dos motores y no cuatro? Cada motor de más suma otra frontera de consistencia. El par cubre las cinco filas de la consigna.
- ¿Por qué no `$graphLookup`? Sería un solo paradigma.
- ¿Qué pasa si Neo4j se cae a mitad de una venta? La venta queda en Mongo. Las consultas 2, 3 y 10 no responden con datos viejos hasta `reconstruir()`.
- ¿El stock puede quedar negativo? El update exige `unidades >= n`. Si otro cliente se llevó esas unidades, la transacción aborta.
- ¿Dos altas con el mismo DNI? El índice único `dni_unico` rechaza la segunda, aunque la primera esté de baja.
- ¿Una anulada cuenta en la 5? No. ¿En la 12? Sí: es una venta registrada en el último año. Es decisión del grupo.
- ¿Pendiente computa ingresos? No. Por eso la 11 solo suma Completada, y la 15 mueve `fecha` al día en que se entrega.
- ¿Por qué `GLIBC_TUNABLES`? Sin esa variable, Mongo 8.3.11 no arranca en Docker Desktop para Mac. En Codespaces, con otro kernel, arranca igual. Quedó fija para que el mismo compose sirva en las dos máquinas.
