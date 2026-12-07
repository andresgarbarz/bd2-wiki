# Apunte 06 — Planes de ejecución e índices

> **Al terminar vas a poder:** explicar qué hace el optimizador, diferenciar `EXPLAIN` de `EXPLAIN ANALYZE` (V/F clásico de examen), leer un plan (nodos, costo, filas estimadas vs. reales), saber cuándo un índice se usa y cuándo no (prefijo izquierdo, `LIKE '%…'`), y comparar índices B-tree y hash.
>
> **Fuentes:** T08 (PostgreSQL), T11 pp. 31–38 (índices), P05 (TP 5, MySQL).

---

## 1. La idea

SQL es declarativo: decís *qué* querés. El **optimizador** (parte del procesador de consultas, [apunte 01](01-fundamentos-sgbd.md)) elige *cómo*: qué tabla leer primero, si recorrer toda la tabla o usar un índice, qué algoritmo de join. Ese "cómo" es el **plan de ejecución**, un árbol de operaciones.

El optimizador estima el **costo** de cada plan posible usando **estadísticas** de las tablas (cantidad de páginas y de filas, distribución de valores) y elige el más barato. Si las estadísticas están viejas, puede elegir mal. [T08, pp. 1, 7–8]

## 2. EXPLAIN vs EXPLAIN ANALYZE — de memoria

`EXPLAIN` no es SQL estándar, pero casi todos los motores lo tienen. [T08, p. 1]

| Comando | ¿Ejecuta la sentencia? | Qué muestra |
|---|---|---|
| `EXPLAIN <sql>` | **No** | El plan elegido con **estimaciones** (costo, filas). |
| `EXPLAIN ANALYZE <sql>` | **Sí** | El plan **y** lo que pasó de verdad: tiempos reales, filas reales, `loops`, tiempo de planificación y de ejecución. |

[T08, pp. 1–2, 6–7]

Como `EXPLAIN ANALYZE` **ejecuta**, si lo usás sobre un `INSERT`/`UPDATE`/`DELETE` modifica los datos. Para medir sin cambiar nada: [T08, p. 1]

```sql
BEGIN;
EXPLAIN ANALYZE UPDATE …;
ROLLBACK;
```

> **V/F de parcial (2023-2Q, ej. 7):**
> a) "EXPLAIN ANALYZE muestra los tiempos de la planificación pero no ejecuta la sentencia" → **Falso** (sí la ejecuta).
> b) "EXPLAIN ANALYZE sólo ejecuta la sentencia y muestra los tiempos de ejecución" → **Falso** (también planifica y muestra estimado vs. real).
> c) "EXPLAIN ANALYZE planifica, ejecuta y muestra los tiempos de planificación y ejecución" → **Verdadero**.

Variantes PostgreSQL: `EXPLAIN VERBOSE` (agrega las columnas de salida de cada nodo), `EXPLAIN (ANALYZE, BUFFERS)` (agrega páginas leídas desde caché —*hit*— o desde disco —*read*—). [T08, pp. 7, 10]

En MySQL (TP 5): `SET @@explain_format = TREE;` y luego `EXPLAIN …` / `EXPLAIN ANALYZE …` (en MySQL, `EXPLAIN ANALYZE` sólo existe en formato árbol). [P05, p. 1]

## 3. Cómo leer un plan

```text
Aggregate  (cost=1855.06..1855.07 rows=1 width=0) (actual time=10.035..10.035 rows=1 loops=1)
  ->  Seq Scan on t  (cost=0.00..1572.65 rows=112965 width=0) (actual time=0.010..5.581 rows=100000 loops=1)
Planning time: 0.053 ms
Execution time: 10.088 ms
```

[T08, p. 2]

- **Se lee de adentro hacia afuera** (de la hoja a la raíz): primero `Seq Scan` lee la tabla, después `Aggregate` cuenta.
- `cost=inicio..total`: unidades **abstractas** del planificador (no milisegundos). Inicio = costo hasta la primera fila; total = hasta la última.
- `rows`: filas **estimadas**; `actual … rows`: filas **reales**. Si difieren mucho (acá 112 965 vs. 100 000), las estadísticas están desactualizadas → `ANALYZE tabla` las recalcula. [T08, pp. 7–8]
- `width`: tamaño promedio de fila en bytes.
- `loops`: cuántas veces se ejecutó el nodo.

Fórmula simple del costo de un recorrido secuencial en PostgreSQL: [T08, p. 9]

```text
costo = páginas × seq_page_cost + filas × cpu_tuple_cost      (seq_page_cost = 1, cpu_tuple_cost = 0.01)
```

Las páginas y filas salen del catálogo `pg_class` (`relpages`, `reltuples`). [T08, p. 1]

### Nodos que vas a ver

| Nodo | Qué hace |
|---|---|
| **Seq Scan** / *Table scan* (MySQL) | Recorre toda la tabla. |
| **Index Scan** / *Index lookup* | Usa el índice para ubicar filas y después va a la tabla. |
| **Index Only Scan** / *Covering index* | Todo lo pedido está en el índice: **no toca la tabla**. |
| **Filter** | Condición aplicada después de leer (no aprovecha índice). |
| **Index Cond** | Condición resuelta **con** el índice. |
| **Sort**, **HashAggregate**, **Limit** | Ordenar, agrupar con tabla hash, cortar. |
| **Gather / Parallel Seq Scan** | Ejecución en paralelo con *workers*. |

Ejemplo de plan con agrupamiento (de abajo arriba): `Seq Scan` → `HashAggregate (Group Key: username)` → `Sort (sum(play) DESC)` → `Limit`. [T08, pp. 4–5]

Se puede "forzar" al planificador apagando estrategias en la sesión (`SET enable_seqscan = off;`), útil para comparar planes. [T08, pp. 8–9]

## 4. Índices

### Qué son

Estructuras **complementarias** asociadas a columnas que **aceleran las búsquedas**, como el índice de un libro: en vez de leer todo, buscás en el índice en qué bloque de disco está el registro. [T11, p. 31]

```sql
CREATE INDEX idx_sucursal_nombre ON sucursal (nombre_sucursal);
DROP INDEX idx_sucursal_nombre;            -- MySQL: DROP INDEX idx ON sucursal;
```

[T11, p. 35] Definir una **PRIMARY KEY o UNIQUE crea automáticamente un índice** (así el motor puede verificar la unicidad rápido). [P05, pp. 1–2]

**Costo:** cada índice ocupa espacio y **hace más lentos los `INSERT`/`UPDATE`/`DELETE`**, porque hay que mantenerlo. *(Complemento del agente.)*

### Tipos [T11, pp. 32–34]

- **Ordenados (B-tree):** valores en orden. Sirven para igualdad **y rangos**.
  - **Primario / con agrupación (clustered):** el orden del índice es el orden físico del archivo. Normalmente sobre la PK. (En InnoDB, la tabla *es* el índice de la PK.)
  - **Secundario / sin agrupación:** orden distinto al físico; puede haber varios.
  - **Multinivel:** índice sobre el índice cuando es muy grande → estructura de árbol.
- **Asociativos (hash):** una función hash reparte los valores en *buckets*.

### B-tree vs. hash [T11, pp. 36–38]

| | B-tree | Hash |
|---|---|---|
| `=` | Sí | Sí (muy rápido) |
| `<`, `>`, `BETWEEN` | **Sí** | **No** |
| `ORDER BY` | Sí | **No** |
| `LIKE 'Pat%'` (constante sin comodín inicial) | **Sí** | No |
| `LIKE '%Pat%'` | No | No |
| Búsqueda por parte de la clave | Sí (prefijo izquierdo) | **No**: sólo clave completa |

`CREATE INDEX myindex ON users (dni) USING HASH;` [T11, p. 38] — en InnoDB igual se crea un B-tree; hash real sólo en motores como `MEMORY`. Ver [dialectos](../temas/08-dialectos-sql.md).

### Cuándo se usa un índice (ejemplo `graduados`, T08)

Tabla de 8532 graduados, consulta `WHERE apellido = 'Lugones' AND nombre = 'Facundo Lorenzo'`: [T08, pp. 18–21]

| Índices existentes | Plan | Comentario |
|---|---|---|
| ninguno | `Seq Scan` (2,1 ms) | lee las 8532 filas |
| `(apellido)` | `Index Scan`, `Index Cond: apellido`, `Filter: nombre` (0,18 ms) | el índice resuelve una condición; la otra se filtra |
| `(apellido, nombre)` | `Index Scan`, `Index Cond: apellido AND nombre` (0,11 ms) | resuelve ambas |
| `(apellido, nombre)` y consulta **sólo por `nombre`** | **`Seq Scan`** | `nombre` no es el **prefijo izquierdo** |
| `(apellido, nombre)` y `apellido LIKE '%' AND nombre = …` | **`Seq Scan`** | el `LIKE '%'` impide usar el índice |

**Regla del prefijo izquierdo:** un índice compuesto `(a, b, c)` sirve para filtrar por `a`, por `a, b` o por `a, b, c`, **no** por `b` sola ni por `c` sola. *(Formulación del agente a partir de los ejemplos de T08 y del TP 5.)* El orden en que escribís las condiciones en el `WHERE` no importa: el optimizador las reordena. [T08, pp. 20–21]

### Caso real: la API de COVID (T08)

`SELECT count(*)` sobre ~30 millones de filas tardaba más de un minuto. La aplicación agregaba filtros inútiles (`LIKE '%'` en varias columnas y un rango de fechas absurdo, 2000–2100). Comparando costos con y sin esos filtros se ve el overhead; una consulta **específica** que usa el índice (`fallecido = 'SI' AND clasificacion_resumen = 'Confirmado'`) responde en **26 ms** con un `Index Only Scan`. Moraleja: **no agregues condiciones que nadie pidió**. [T08, pp. 11–17]

> La diapositiva dice que bajar el costo de 933 897 a 511 017 es "un incremento del 45,3 %": es una **disminución**. Ver [dudas](../dudas-y-conflictos.md). [T08, p. 16]

### Lo que se ve en el TP 5 (MySQL)

- PK o `UNIQUE` sobre `codigo` + `WHERE codigo = 10` → acceso **`const`** (costo 0: la fila se resuelve en la optimización).
- PK compuesta `(codigo, nombre)` + `WHERE codigo = 10` → usa el **prefijo** (`ref`), y es *covering* si sólo pedís `nombre`.
- Índice **no único** → se pierde `const`; queda `ref`.
- Detalle en tu [resolución del TP 5](../../practica/tp-05/solucion.md).

> **Pregunta de parcial (2025-2Q, 12):** "¿Por qué el plan usa un índice sobre `codigo` en `materia`?" → porque `codigo` es PK (o `UNIQUE`) y eso **crea un índice** automáticamente.

---

## Errores típicos

- Decir que `EXPLAIN` ejecuta la consulta, o que `EXPLAIN ANALYZE` no.
- Tomar el `cost` como milisegundos.
- Creer que un índice compuesto sirve para cualquiera de sus columnas.
- Proponer un índice hash para un rango o un `ORDER BY`.
- Pensar que más índices siempre es mejor (penalizan las escrituras).

## Autoevaluación

1. ¿Qué hay que hacer para medir con `EXPLAIN ANALYZE` un `DELETE` sin borrar datos?
2. Existe un índice `(provincia, ciudad)`. ¿Cuál de estas consultas lo puede usar? a) `WHERE ciudad = 'Tandil'` b) `WHERE provincia = 'BA'` c) `WHERE provincia = 'BA' AND ciudad = 'Tandil'`.
3. ¿Qué indica que en un plan las filas estimadas sean 50 veces las reales?
4. ¿Por qué un índice hash no ayuda en `WHERE precio BETWEEN 10 AND 20`?

<details><summary>Respuestas</summary>

1. Envolverlo en una transacción: `BEGIN; EXPLAIN ANALYZE DELETE …; ROLLBACK;`
2. b y c (prefijo izquierdo). a no.
3. Que las estadísticas están desactualizadas o la estimación es mala; correr `ANALYZE` y revisar el plan.
4. Porque el hash no conserva el orden de los valores: sólo sirve para igualdad.
</details>

## Para practicar

- TP 5: [consigna](../../material/catedra/practica/tp-05-planes-ejecucion.pdf), [resolución](../../practica/tp-05/solucion.md), [script](../../practica/tp-05/planes.sql).
- Página resumen: [Planes de ejecución](../temas/10-planes-de-ejecucion.md).
- Siguiente: [Apunte 07 — Integridad y restricciones](07-integridad-y-restricciones.md).
