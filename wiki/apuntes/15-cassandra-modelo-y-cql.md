# Apunte 15 — Cassandra: modelo de datos y CQL

> **Al terminar vas a poder:** ubicar a Cassandra entre las familias NoSQL, nombrar sus elementos (cluster, keyspace, familia de columnas, fila, columna) con su equivalente relacional, diseñar tablas **a partir de las consultas**, declarar una `PRIMARY KEY` con partition key y clustering columns, saber qué `WHERE` acepta Cassandra y cuál rechaza (y por qué existe `ALLOW FILTERING`), y escribir el CQL básico (keyspace, tabla, insert, update, delete, colecciones, índices).
>
> **Fuentes:** T16 pp. 1–24, 50–74; P12; P13. Preguntas de parcial: 2025-2Q 7, 23, 29; 2026-1Q 5; sin fecha ej. 8. Ejercicio adicional resuelto: sensores.

---

## 1. Qué es Cassandra

- Base NoSQL **distribuida**, iniciada por Facebook, de código abierto desde 2008 y proyecto Apache desde 2009; escrita en Java. [T16, p. 22]
- Familia **de columnas** (*wide-column*): combina rasgos de clave-valor (toda fila tiene una clave única) y de base orientada a columnas (cada fila tiene una serie de pares columna–valor). [T16, p. 14; [figura](../../material/figuras/T16-p1-familias-columnas.png)]
- **Peer-to-peer**, sin maestro, **escala linealmente** (el doble de nodos ≈ el doble de operaciones por segundo) y horizontalmente con hardware barato. Consistencia **eventual y configurable**, incluso por query. [T16, pp. 11–12]
- Según CAP, la cátedra la clasifica como **AP**. [T13, p. 18]

> **Parcial (sin fecha, ej. 8):** "CQL sólo permite consultas, no modificaciones" → **Falso** (tiene `SELECT`, `INSERT`, `UPDATE`, `DELETE` y DDL, sin joins). "Cassandra es una base SQL" → **Falso**: es NoSQL de familias de columnas. "Es peer-to-peer y usa gossip" → **Verdadero**. "Replica cada dato en RF nodos" → **Verdadero**.

## 2. Elementos y equivalencias con el modelo relacional

| Cassandra | Qué es | Equivale a |
|---|---|---|
| **Cluster** | Conjunto completo de nodos (uno o más data centers). | La **instancia** / servidor |
| **Data center** | Agrupación lógica de nodos (por ubicación o por carga de trabajo). | — |
| **Keyspace** | Agrupa tablas y define la **replicación** (estrategia y factor). Uno por aplicación. | **Base de datos / esquema** |
| **Familia de columnas** (tabla CQL) | Agregación de filas, ordenada por la clave. | **Tabla** |
| **Fila** | Agregación de columnas, identificada por su clave (*row key*). | **Fila** |
| **Columna** | Internamente: **nombre, valor y timestamp**. | **Columna** |

[T16, pp. 29, 50–59]

> **Parcial (2025-2Q, 7):** emparejar → Keyspace: base de datos; Column Family: tabla; Fila: fila; Columna: columna; Cluster: instancia.

**El timestamp de cada columna** es metadato del motor: lo usa para resolver conflictos entre réplicas ("gana el más reciente"; [apunte 16](16-cassandra-arquitectura.md)). No es una columna de negocio. [T16, pp. 50, 52, 54]

## 3. Cambio de mentalidad: se diseña desde las consultas

En relacional partís de las **entidades** y normalizás; después cualquier consulta sale con joins. En Cassandra **no hay joins ni subconsultas**, así que: [T16, pp. 13, 16–19]

1. **Primero se listan las consultas** de la aplicación.
2. Se elige una **partition key que reparta bien** los datos por todo el cluster (evitar cuellos de botella).
3. Se busca que **cada consulta lea la menor cantidad posible de particiones** (idealmente una).
4. Resultado: **una tabla por consulta** y **datos repetidos (desnormalización)**. Es lo esperable, no un error.

El costo: si un dato copiado cambia (p. ej. el título de una canción copiado en cada playlist), la **aplicación** tiene que actualizar todas las copias. [P12, p. 2]

## 4. La `PRIMARY KEY`: partition key + clustering columns

```
PRIMARY KEY ( (partition key), clustering1, clustering2, … )
```

- **Partition key** (1 o más columnas, obligatoria): su **hash** (*token*) decide **en qué nodo** vive la fila. Las filas con la misma partition key forman **una partición** y se guardan **físicamente juntas**.
- **Clustering columns** (0 o más, opcionales): **ordenan** las filas **dentro** de la partición y, junto con la partition key, hacen **única** cada fila.

[T16, pp. 12, 56, 63–69]

| Declaración | Partition key | Clustering |
|---|---|---|
| `PRIMARY KEY (a)` | `a` | ninguna → una fila por partición |
| `PRIMARY KEY (a, b, c)` | `a` | `b`, después `c` |
| `PRIMARY KEY ((a, b), c)` | `(a, b)` compuesta | `c` |
| `PRIMARY KEY ((idusuario, mes), nombre, registro)` | `(idusuario, mes)` | `nombre`, `registro` |

[T16, pp. 64, 66, 69; figuras: [claves compuestas](../../material/figuras/T16-p64-claves-compuestas.png), [particiones](../../material/figuras/T16-p65-particiones-clustering.png), [formas](../../material/figuras/T16-p69-formas-primary-key.png)]

**Los paréntesis importan:** `(a, b, c)` agrupa por `a`; `((a, b), c)` agrupa por el par.

El orden se elige con `WITH CLUSTERING ORDER BY (col DESC)`; así la partición ya queda guardada en ese orden y no hace falta `ORDER BY`.

> **Parcial (2026-1Q, 5 y 2025-2Q, 29):** "Diferencia entre partition key y clustering key" → **La partition key determina en qué nodo se guarda la fila (distribución y balanceo de carga); la clustering key ordena las filas dentro de la partición y las diferencia entre sí.** Ejemplo: `PRIMARY KEY (blogId, month, day)` guarda juntos los posts del mismo blog, ordenados por mes y luego por día.

## 5. Qué `WHERE` acepta Cassandra

Regla práctica (tu respuesta del parcial 2025-2Q, 23, que es correcta):

1. Hay que restringir **toda la partition key** con `=` (o `IN`).
2. Después se pueden restringir las **clustering columns de izquierda a derecha**, en su orden de declaración y **sin saltear ninguna** (la última puede ser un rango: `>`, `<`, `>=`).
3. `ORDER BY` sólo sobre clustering columns, y sólo con la partition key restringida.
4. Cualquier otra cosa → **error**, salvo que agregues **`ALLOW FILTERING`** o haya un **índice secundario**.

[T16, pp. 67–71; P12, p. 2] (El punto 2 detallado es complemento del agente: T16 p. 67 lo resume de forma incompleta.)

Ejemplo de clase: con `PRIMARY KEY ((idusuario, mes), nombre)`, filtrar sólo por `mes` se **rechaza**; con `mes` **e** `idusuario` se identifica la partición y se acepta. [T16, p. 68; [figura](../../material/figuras/T16-p68-consulta-partition-key-compuesta.png)]

### ¿Por qué se rechaza? ¿Qué es `ALLOW FILTERING`?

Si no das la partition key, Cassandra no sabe en qué nodo buscar: tendría que **leer todas las particiones de todos los nodos** y descartar casi todo. Lo rechaza para que el costo no sea una sorpresa: [T16, pp. 70–71]

> *Cannot execute this query as it might involve data filtering and thus may have unpredictable performance. If you want to execute this query despite the performance unpredictability, use ALLOW FILTERING.*

`ALLOW FILTERING` = "ya sé que es caro, hacelo igual". **No optimiza nada.**

### Índices

- **Primario:** la propia clave; cada nodo sabe qué rango de tokens guarda, así que el acceso por clave es eficiente. [T16, p. 61]
- **Secundario** (`CREATE INDEX`): índice sobre otra columna, implementado como una **tabla oculta** en cada nodo. Útil en casos puntuales; **no recomendado** cuando hay que revisar mucho para devolver poco. [T16, p. 62; P12, p. 3]
- **Si una consulta por otra columna es frecuente, la solución de diseño es otra tabla** particionada por esa columna.

| Consulta sobre `lista_reproduccion PRIMARY KEY (id, nro_cancion)` | Particiones | Resultado |
|---|---|---|
| `WHERE id = …` | una | Se acepta; `ORDER BY nro_cancion` funciona |
| `WHERE artista = …` | todas | **Rechazada** |
| `… ALLOW FILTERING` | todas | Funciona, sin optimizar |
| Con `CREATE INDEX ON …(artista)` | todos los nodos, por la tabla oculta | Funciona; más lento que por clave |

[P12, pp. 2–3; [resolución TP 10](../../practica/tp-10/solucion.md)]

## 6. CQL básico

CQL es un **derivado reducido de SQL**; se usa desde `cqlsh`. [T16, p. 13]

```sql
CREATE KEYSPACE demo_cql_music
  WITH replication = {'class': 'SimpleStrategy', 'replication_factor': '1'};
USE demo_cql_music;

CREATE TABLE lista_reproduccion (
  id uuid, nro_cancion int, cancion_id uuid,
  titulo text, album text, artista text,
  PRIMARY KEY (id, nro_cancion));   -- id: partition key; nro_cancion: clustering

INSERT INTO lista_reproduccion (id, nro_cancion, cancion_id, titulo, artista, album)
VALUES (62c36092-82a1-3a00-93d1-46196ee77204, 1, 7db1a490-5878-11e2-bcfd-0800200c9a66,
        'Asilo', 'Jorge Drexler', 'Salvavidas de Hielo');

SELECT * FROM lista_reproduccion
WHERE id = 62c36092-82a1-3a00-93d1-46196ee77204 ORDER BY nro_cancion DESC;
```

[P12, pp. 1–2; T16, p. 59]

- `SimpleStrategy` para un data center; `NetworkTopologyStrategy` para varios (RF por data center). [T16, p. 59]
- **`INSERT` es un *upsert*:** si la clave ya existe, **pisa la fila sin error** (Cassandra no lee antes de escribir). Por eso conviene meter un id en la clave cuando un nombre o una fecha pueden repetirse. ([TP 10](../../practica/tp-10/solucion.md); complemento del agente.)
- Una fila por `INSERT` (no hay `VALUES (…), (…)`).
- `SELECT *` sin `WHERE` devuelve en el orden del **hash** de la partition key, no en el de inserción.
- **Colecciones:** `set<text>`, `list<…>`, `map<…,…>`; también contadores, tipos de usuario (UDT) y tuplas. [T16, p. 57]

```sql
ALTER TABLE lista_reproduccion ADD etiquetas set<text>;
UPDATE lista_reproduccion SET etiquetas = etiquetas + {'2017'} WHERE id = … AND nro_cancion = 1;
CREATE INDEX indice_etiquetas ON lista_reproduccion (etiquetas);
SELECT * FROM lista_reproduccion WHERE etiquetas CONTAINS '2017';
```

[P12, p. 3]

- **Borrados:** con la clave primaria completa se borra una fila; con sólo la partition key, **toda la partición** (la playlist entera). Después vienen `DROP TABLE` y `DROP KEYSPACE`. [P12, p. 3]
- **Vista materializada:** misma información con otra primary key; se modifica la tabla base y el motor mantiene la vista. [T16, p. 72]
- Hay funciones agregadas (`SUM(players)` en la clase), aunque T16 p. 6 dice que `sum`/`avg` se calculan en el cliente: esa contradicción está registrada en [dudas](../dudas-y-conflictos.md). [T16, pp. 6, 73]

## 7. Ejercicio modelo: sensores (resuelto por vos)

**Consulta:** "mediciones de un sensor en un día, en orden cronológico".

```sql
CREATE TABLE mediciones_por_sensor_dia (
  id_sensor text, dia date, fecha_hora timestamp,
  tipo text, valor double, ciudad text,
  PRIMARY KEY ((id_sensor, dia), fecha_hora)
) WITH CLUSTERING ORDER BY (fecha_hora ASC);

SELECT * FROM mediciones_por_sensor_dia
WHERE id_sensor = 'S01' AND dia = '2026-10-01';
```

- **Partition key `(id_sensor, dia)`:** las dos van con `=` y juntas ubican **una** partición. El `dia` es un *bucket*: evita que la partición de un sensor crezca sin límite.
- **Clustering `fecha_hora`:** ordena y distingue cada medición. Si dos mediciones tienen el mismo instante, la segunda pisa a la primera (upsert).
- `tipo`, `valor` y `ciudad` van en la misma fila porque la consulta los necesita y no hay join.

## 8. Ejercicio modelo: TP 10 parte II (blog)

| Consulta | Tabla | `PRIMARY KEY` |
|---|---|---|
| Usuario por username | `usuarios_por_username` | `(username)` |
| Usuario por cuenta de X | `usuarios_por_cuenta_x` | `(cuenta_x)` |
| Noticias de un usuario, más nuevas primero | `noticias_por_usuario` | `((username), fecha_publicacion, id_noticia)`, `DESC` |
| Comentarios en un rango de fechas | `comentarios_por_dia` | `((dia), momento, id_comentario)` |

El mismo usuario se guarda en **dos** tablas (una por cada forma de buscarlo). Los comentarios se agrupan **por día** para no tener una partición gigante. Detalle completo en la [resolución](../../practica/tp-10/solucion.md). [P13, pp. 1–2]

---

## Errores típicos

- Diseñar desde el DER y normalizar "como en SQL".
- Confundir `PRIMARY KEY (a, b)` (partición `a`) con `PRIMARY KEY ((a, b))` (partición del par).
- Filtrar por una columna que no es clave sin `ALLOW FILTERING` ni índice, o filtrar por una clustering column salteando la anterior.
- Creer que `ALLOW FILTERING` o un índice secundario arreglan el diseño.
- Pensar que un `INSERT` con clave repetida falla (pisa).
- Elegir una partition key que pone todo en un nodo (p. ej. una constante) o que crece sin límite.

## Autoevaluación

1. Tabla `ventas PRIMARY KEY ((sucursal), fecha, id_venta)`. ¿Cuáles se aceptan? a) `WHERE sucursal = 'X'` b) `WHERE fecha = '2026-01-01'` c) `WHERE sucursal = 'X' AND fecha > '2026-01-01'` d) `WHERE sucursal = 'X' AND id_venta = 5`.
2. ¿Qué diferencia hay entre `PRIMARY KEY (pais, ciudad)` y `PRIMARY KEY ((pais, ciudad))`?
3. Necesitás "productos de una categoría ordenados por precio". Proponé la tabla.
4. ¿Qué pasa si insertás dos veces una fila con la misma clave primaria?

<details><summary>Respuestas</summary>

1. a) Sí. b) No (falta la partition key). c) Sí (partición completa y rango sobre la primera clustering). d) No: saltea `fecha` (requiere `ALLOW FILTERING`).
2. En la primera, la partición es el país y las ciudades son filas ordenadas dentro de ella; en la segunda, cada par país-ciudad es una partición con una sola fila.
3. `CREATE TABLE productos_por_categoria (categoria text, precio decimal, id_producto uuid, nombre text, PRIMARY KEY ((categoria), precio, id_producto)) WITH CLUSTERING ORDER BY (precio ASC, id_producto ASC);` El `id_producto` evita que dos productos con el mismo precio se pisen.
4. La segunda pisa a la primera, sin error.
</details>

## Para practicar

- [TP 10, partes I y II](../../practica/tp-10/README.md) (CQL ejecutable en el laboratorio: `make cql-shell`).
- [Parciales anteriores](../../practica/examenes-anteriores/README.md): 2025-2Q 7, 23, 29; 2026-1Q 5; sin fecha 8; ejercicio adicional de sensores.
- Página resumen: [Cassandra: modelado y CQL](../temas/20-cassandra-modelado-y-cql.md).
- Siguiente: [Apunte 16 — Cassandra: arquitectura, escritura, lectura y consistencia](16-cassandra-arquitectura.md).
