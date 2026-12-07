# Apunte 04 — Consultas SQL y valores nulos

> **Al terminar vas a poder:** escribir y leer cualquier `SELECT` del nivel de la materia (filtros, agregación, `GROUP BY/HAVING`, joins internos y externos, subconsultas con `IN`, `EXISTS`, `ANY`, `ALL`), predecir el resultado cuando hay `NULL`, y resolver los ejercicios de examen de "¿qué devuelve esta consulta?" y "¿cuál de estas soluciones es correcta?".
>
> **Fuentes:** T05A, T05B, T05C; práctica P03 (TP 3), P14. Es el tema con más puntos en los parciales anteriores.

---

## 1. La forma de un SELECT

```sql
SELECT   [DISTINCT] columnas | expresiones [AS alias]   -- QUÉ
FROM     tablas (y joins)                                -- DE DÓNDE
[WHERE   condiciones sobre filas]
[GROUP BY columnas de agrupamiento]
[HAVING  condiciones sobre grupos]
[ORDER BY columnas [ASC|DESC]]
[LIMIT n [OFFSET m]];
```

[T05B, p. 2; T05A, p. 21]

- SQL es **declarativo**: decís qué querés, no cómo buscarlo. [T05A, p. 3]
- **El resultado de una consulta es una tabla** (un número es una tabla de 1×1). Por eso una consulta puede usarse donde va una tabla. [T05A, p. 3]
- No distingue mayúsculas en palabras clave; se estila MAYÚSCULAS para reservadas. [T05A, p. 4]

### Orden lógico de evaluación (clave para entender errores)

```text
FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

*(Complemento del agente: el orden lógico no figura como lista en las diapositivas, pero explica las reglas que sí figuran.)* De acá salen las reglas:

- **No se puede usar una función de agregación en `WHERE`** (todavía no hay grupos). Se usa `HAVING`. [T05A, p. 35]
- Un alias definido en `SELECT` no existe todavía en `WHERE`.

## 2. Consultas sobre una tabla

```sql
SELECT * FROM institucion;                         -- todas las columnas (evitarlo: traé sólo lo necesario)
SELECT id_institucion, nombre_institucion FROM institucion;
SELECT DISTINCT id_coordinador FROM voluntario;    -- sin repetidos
SELECT DISTINCT id_institucion, id_coordinador FROM voluntario;  -- DISTINCT aplica a la COMBINACIÓN
```

[T05A, pp. 6–9] Por defecto **se devuelven duplicados**; `DISTINCT` los elimina y se aplica a **todas** las columnas de la lista, no sólo a la primera. [T05A, pp. 8–9]

### WHERE y operadores

- Comparación: `= <> != < > <= >=`; lógicos: `AND OR NOT`. [T05A, p. 10]
- `BETWEEN x AND y` **incluye los extremos** (= `a >= x AND a <= y`). `NOT BETWEEN` = `a < x OR a > y`. [T05A, p. 13]
- `LIKE` con comodines: `%` = cero o más caracteres; `_` = exactamente uno. `nombre LIKE '_a%n'` → segunda letra *a*, termina en *n*. [T05A, p. 14]
- `IN (v1, v2, …)` = `x = v1 OR x = v2 OR …`. [T05B, p. 13; T05C, p. 8]
- `IS NULL` / `IS NOT NULL`: **la única forma correcta de preguntar por nulos**. [T05A, p. 15]

**¡Paréntesis!** `AND` tiene más precedencia que `OR`:

```sql
WHERE (id_coordinador = 100 OR id_coordinador = 124) AND id_institucion = 50;   -- correcto
WHERE  id_coordinador = 100 OR id_coordinador = 124  AND id_institucion = 50;   -- trae coordinados por 100 de CUALQUIER institución
```

[T05A, pp. 18–19]

### Orden y límite

- `ORDER BY apellido DESC, nombre` — ascendente por defecto; varias columnas; va **al final**. [T05A, p. 20]
- `LIMIT n OFFSET m` (PostgreSQL y MySQL); siempre junto con `ORDER BY`, si no "los primeros 10" no significa nada. [T05A, pp. 21–22] MySQL también acepta `LIMIT m, n` (`LIMIT 0, 30`). [T05C, p. 10] SQL Server usa `TOP 3`. [T05C, p. 9]

### Utilidades (T05C)

- Comentarios `/* … */`; `CONCAT(apellido, ' ', nombre)`; alias de columna `AS total`; alias de tabla con o sin `AS`. [T05C, pp. 1–3]
- `CASE WHEN … THEN … ELSE … END` para valores condicionales. [T05C, pp. 5–6] (La sintaxis `"alias" = CASE …` de la p. 5 es de SQL Server; en MySQL: `CASE … END AS rango`.)
- Fechas MySQL: `DAY(f)`, `MONTH(f)`, `YEAR(f)`. `DATEPART`, `DATENAME`, `DATEDIFF(parte, f1, f2)` y `GETDATE()` son de **SQL Server**. [T05C, pp. 11–16] En MySQL: `DATEDIFF(f2, f1)` (días), `TIMESTAMPDIFF(YEAR, fecha_nac, CURDATE())` (edad en años), `CURDATE()`/`NOW()`.

## 3. Funciones de agregación

`SUM`, `AVG`, `STDDEV` (numéricas); `MAX`, `MIN` (cualquier tipo, incluso fechas); `COUNT`. [T05A, pp. 24–25]

```sql
SELECT MAX(fecha_nacimiento) AS mas_joven,   -- ¡la fecha mayor es la persona más joven!
       MIN(fecha_nacimiento) AS mas_viejo
FROM voluntario;
```

[T05A, p. 25]

### COUNT y los nulos — se pregunta siempre

| Expresión | Qué cuenta |
|---|---|
| `COUNT(*)` | **filas**, sin mirar valores |
| `COUNT(col)` | filas donde `col` **no es NULL** |
| `COUNT(DISTINCT col)` | valores distintos no nulos |

- `SUM`, `AVG`, `MIN`, `MAX` **ignoran los NULL**. [T05A, p. 27; T05B, p. 29]
- Si **todos** los valores son NULL (o no hay filas), `SUM/AVG/MIN/MAX` devuelven **NULL**, no 0. [T05B, p. 29]
- `AVG(porcentaje)` promedia sólo los no nulos; para contarlos como 0: `AVG(COALESCE(porcentaje, 0))`. [T05A, p. 27]

> **Ejercicio de parcial (P14):** `tarea` tiene 20 filas y `min_horas` es NULL en todas. `SELECT SUM(min_horas), COUNT(*), COUNT(min_horas) FROM tarea;` → **(NULL, 20, 0)**, opción D. [P14, p. 2; T05B, p. 29]

## 4. GROUP BY y HAVING

`GROUP BY` parte las filas en grupos y las funciones de agregación se calculan **por grupo**, devolviendo **una fila por grupo**. [T05A, pp. 29–30]

```sql
SELECT id_institucion, COUNT(*) AS cantidad_voluntarios
FROM voluntario
GROUP BY id_institucion;
```

Reglas: [T05A, pp. 31–35]

1. **Toda columna del `SELECT` que no esté dentro de una función de agregación debe estar en el `GROUP BY`.**
2. Una columna del `GROUP BY` puede no aparecer en el `SELECT`.
3. Para filtrar **grupos** se usa `HAVING`; `WHERE` filtra **filas** antes de agrupar.

```sql
SELECT id_coordinador, COUNT(*) AS cantidad
FROM voluntario
GROUP BY id_coordinador
HAVING COUNT(*) > 7;          -- coordinadores con más de 7 voluntarios

-- NO VÁLIDO: WHERE COUNT(*) > 7
```

> **Ejercicio de parcial (2023-2Q):** `SELECT id_jefe, id_tarea, SUM(sueldo) FROM empleado GROUP BY id_jefe, id_tarea HAVING SUM(sueldo) > 10000;` → "lista la suma de sueldos de los empleados **por cada jefe en cada tarea**, si esa suma supera 10000". Agrupar por dos columnas = un grupo por **combinación** (jefe, tarea). [Examen 2023-2Q, ej. 2](../../practica/examenes-anteriores/README.md)

## 5. Consultas sobre varias tablas: joins

### El ensamble

Para combinar tablas hay que mirar el esquema y encontrar las **condiciones de ensamble** (FK = PK). Con *n* tablas hacen falta **n − 1** condiciones. [T05B, pp. 3–5]

```sql
-- Estilo viejo (producto cartesiano + WHERE)
SELECT nombre, apellido
FROM voluntario v, institucion i, direccion d
WHERE v.id_institucion = i.id_institucion
  AND i.id_direccion  = d.id_direccion
  AND d.provincia = 'Texas';

-- Estilo JOIN (preferido)
SELECT v.nombre, v.apellido
FROM voluntario v
JOIN institucion i ON v.id_institucion = i.id_institucion
JOIN direccion  d ON i.id_direccion  = d.id_direccion
WHERE d.provincia = 'Texas';
```

[T05B, pp. 5, 7]

Tipos de ensamble interno: [T05B, p. 6]

- **INNER JOIN:** sólo filas que tienen pareja.
- **Equi-join:** inner join cuya condición es una igualdad.
- **NATURAL JOIN:** equi-join automático por **todas las columnas con el mismo nombre**, que aparecen una sola vez. Peligroso: si dos tablas comparten una columna que no es la FK (p. ej. `nombre`), el join se rompe en silencio.
- Si un nombre de columna se repite en dos tablas, **calificalo** (`v.nombre`).

### Ensamble externo (OUTER JOIN)

El inner join **descarta las filas sin pareja**. El outer join las conserva y **rellena con NULL** las columnas del otro lado. [T05B, p. 31]

| Tipo | Conserva todas las filas de… |
|---|---|
| `LEFT [OUTER] JOIN` | la tabla de la izquierda |
| `RIGHT [OUTER] JOIN` | la tabla de la derecha |
| `FULL [OUTER] JOIN` | ambas (MySQL no lo tiene: se simula con `LEFT … UNION … RIGHT`) |

```sql
-- Todas las instituciones, con sus voluntarios si los tienen
SELECT i.nombre_institucion, v.apellido
FROM institucion i
LEFT JOIN voluntario v ON v.id_institucion = i.id_institucion;

-- Anti-join: instituciones SIN voluntarios
SELECT i.nombre_institucion
FROM institucion i
LEFT JOIN voluntario v ON v.id_institucion = i.id_institucion
WHERE v.nro_voluntario IS NULL;
```

> **Patrón de examen — jerarquía (2023-2Q, mensajería P14):** "datos de la obra más el responsable, que es el arquitecto si es privada o el ingeniero si es civil". Como cada obra está en *un* subtipo, se hace `LEFT JOIN` a cada subtipo y `COALESCE` elige el que no es NULL:
>
> ```sql
> SELECT o.*, COALESCE(p.arquitecto, c.ingeniero_resp) AS responsable
> FROM obra o
> LEFT JOIN obra_privada p ON p.id_obra = o.id_obra
> LEFT JOIN obra_civil   c ON c.id_obra = o.id_obra;
> ```
>
> Con `INNER JOIN` a ambos subtipos el resultado sería **vacío** (ninguna obra es de los dos). Alternativa: `CASE o.tipo WHEN 'privada' THEN p.arquitecto ELSE c.ingeniero_resp END`.

## 6. Subconsultas

Un `SELECT` dentro de otro, "como una consulta en dos pasos". [T05B, p. 8]

### De una fila (escalares)

Con operadores `= < > <> <= >=`. **Quien escribe la consulta debe garantizar que devuelve una sola fila**; si devuelve más, error de ejecución. [T05B, pp. 9–10]

```sql
SELECT nombre, apellido FROM voluntario
WHERE horas_aportadas = (SELECT MIN(horas_aportadas) FROM voluntario);

SELECT id_tarea, MIN(horas_aportadas) FROM voluntario
GROUP BY id_tarea
HAVING MIN(horas_aportadas) > (SELECT AVG(horas_aportadas) FROM voluntario);
```

[T05B, p. 10]

### De varias filas: IN, EXISTS, ANY, ALL [T05B, p. 11]

| Operador | Verdadero si… |
|---|---|
| `x IN (sub)` | x está entre los valores devueltos |
| `EXISTS (sub)` | la subconsulta devuelve **al menos una fila** |
| `x op ANY (sub)` | la comparación vale para **al menos un** valor |
| `x op ALL (sub)` | la comparación vale para **todos** los valores |

```sql
-- IN
SELECT nro_voluntario, nombre, apellido FROM voluntario
WHERE id_tarea IN (SELECT id_tarea FROM tarea WHERE nombre_tarea LIKE 'ORG%');

-- EXISTS (correlacionada: la interna usa una columna de la externa)
SELECT nro_voluntario, nombre, apellido FROM voluntario v
WHERE EXISTS (SELECT 1 FROM tarea t
              WHERE t.id_tarea = v.id_tarea AND t.nombre_tarea LIKE 'ORG%');

-- Voluntarios que son coordinadores (de alguien)
SELECT nro_voluntario FROM voluntario v1
WHERE EXISTS (SELECT 1 FROM voluntario v2 WHERE v2.id_coordinador = v1.nro_voluntario);
```

[T05B, pp. 12, 15, 18]

- **Correlacionada:** la subconsulta se evalúa (lógicamente) una vez por fila externa. `EXISTS` corta en cuanto encuentra una fila. [T05B, pp. 14–15]
- `IN` y `EXISTS` dan lo mismo si la consulta está bien escrita. **`NOT IN` y `NOT EXISTS` NO son sinónimos: los separa el NULL.** [T05B, p. 16]
- Truco: `> ALL (sub)` = mayor que el máximo; `> ANY (sub)` = mayor que el mínimo. `= ANY` equivale a `IN`.

## 7. NULL y la lógica de tres valores — el tema trampa

### Qué es NULL

`NULL` **no es un valor, es la ausencia de valor**. No es 0 ni cadena vacía. [T05A, p. 15; T05B, p. 24] Puede significar cosas distintas: atributo inaplicable, aplicable pero desconocido, inexistente, indefinido, no provisto, o generado por un outer join. Usar un mismo NULL para todo pierde semántica. [T05B, pp. 24–25]

### Reglas

- Aritmética con NULL → **NULL** (`sueldo + comision` es NULL si `comision` es NULL). [T05B, p. 26]
- Comparación con NULL (`=`, `<>`, `<`…) → **UNKNOWN** (desconocido). [T05B, pp. 26–27]
- `WHERE` sólo deja pasar filas cuya condición es **TRUE**; FALSE y UNKNOWN se descartan. [T05B, p. 28]

> **Ojo con T05A:** las pp. 12 y 16 dicen que una comparación con NULL da "siempre FALSO". T05B (pp. 26–28) lo precisa: da **UNKNOWN**. En un `WHERE` el efecto es el mismo (la fila no sale), pero **con `NOT` cambia**: `NOT FALSE` = TRUE, `NOT UNKNOWN` = UNKNOWN. Usá siempre la versión de T05B.

### Tablas de verdad (U = UNKNOWN)

| AND | T | F | U |
|---|---|---|---|
| **T** | T | F | U |
| **F** | F | F | F |
| **U** | U | F | U |

| OR | T | F | U |
|---|---|---|---|
| **T** | T | T | T |
| **F** | T | F | U |
| **U** | T | U | U |

`NOT U = U`. *(Las tablas son complemento del agente; T05B, p. 27 define los tres valores pero las tablas son ilegibles en el texto extraído.)*

### Otros comportamientos [T05B, pp. 28–29]

- `DISTINCT` y `GROUP BY`: **NULL se considera duplicado de NULL** (se agrupan juntos), aunque NULL = NULL sea UNKNOWN.
- `ORDER BY`: la cátedra dice que **NULL es el "mayor"** (eso pasa en PostgreSQL). *En MySQL NULL va primero en ASC, es decir, se trata como el menor.* (Complemento del agente; ver [dudas](../dudas-y-conflictos.md).)

### La trampa del NOT IN

`x NOT IN (v1, v2, NULL)` = `x <> v1 AND x <> v2 AND x <> NULL` → el último término es UNKNOWN, entonces el AND **nunca es TRUE** → **no devuelve ninguna fila**. [T05B, p. 30]

> **Ejercicio de parcial (2023-2Q, ej. 10):** `JUGO(marca)` tiene `'RINDE2','TANG','ADES',NULL`; `SABOR(marca)` tiene `'TANG','ADES','BAGGIO',NULL`. `SELECT marca FROM jugo WHERE marca NOT IN (SELECT marca FROM sabor);` devuelve **0 filas**. ¿Es lo esperado? **Sí: el NULL de `SABOR.marca` vuelve UNKNOWN todas las comparaciones.** (Opción a.) Si no hubiera NULL en `SABOR`, saldría `RINDE2`; el NULL de `JUGO` nunca sale, con o sin NOT IN.

> **Ejercicio de parcial (2023-2Q, ej. 9):** "instituciones con director que no registran voluntarios". Opciones:
> - `… AND i.id_institucion NOT IN (SELECT id_institucion FROM voluntario)` → **falla** si algún voluntario tiene `id_institucion` NULL.
> - `JOIN voluntario v ON i.id_institucion <> v.id_institucion` → **falla**: combina cada institución con voluntarios de *otras*.
> - `WHERE i.id_director <> NULL AND …` → **falla**: `<> NULL` es UNKNOWN, no sale nada.
> - `WHERE i.id_director IS NOT NULL AND NOT EXISTS (SELECT 1 FROM voluntario v WHERE v.id_institucion = i.id_institucion)` → **correcta**.

**Regla práctica: para "los que NO tienen…" usá `NOT EXISTS` (o `LEFT JOIN … IS NULL`), no `NOT IN`.** Si usás `NOT IN`, agregá `WHERE col IS NOT NULL` en la subconsulta.

### Alternativas al NULL en el diseño [T05B, pp. 32–36]

| Estrategia | Ventaja | Problema |
|---|---|---|
| **NULL** | no inventa valores | lógica trivaluada, ambigüedad |
| **Valor por defecto** (`'ZZZ'`, `-1`) | es un valor normal, sin lógica trivaluada | puede confundirse con uno real; `UPDATE peso = peso + 3` convierte −1 en 2; tiene que ser del mismo tipo |
| **Partir la tabla** (la columna opcional va a otra tabla) | no hay nulos almacenados | más tablas y joins; al recomponer con outer join vuelven los NULL |

No hay receta única: se pueden combinar; lo importante es **saber siempre dónde puede haber nulos**. [T05B, p. 36]

## 8. Método para resolver un ejercicio de SQL

1. Leé el esquema: PK, FK y **qué columnas admiten NULL**.
2. Marcá qué tablas necesitás y el camino de FK entre ellas.
3. Decidí: ¿necesito una fila por *entidad* (usar `EXISTS`/`IN` o `DISTINCT`) o por *combinación* (join)?
4. "Al menos N…" → `GROUP BY … HAVING COUNT(DISTINCT …) >= N`.
5. "Todos / ninguno" → `NOT EXISTS`.
6. "Aunque no tenga…" → `LEFT JOIN`.
7. "Los 3 más…" → `ORDER BY … LIMIT 3`.
8. Revisá cada NULL: ¿filtra filas que no debería?

### Ejemplo resuelto: "investigadores que dirigieron proyectos en al menos 3 institutos distintos de Buenos Aires" (P14)

```sql
SELECT i.id_invest, i.nombre, i.fec_nac
FROM investigador i
JOIN proyecto  p ON p.id_invest = i.id_invest
JOIN instituto t ON t.id_inst   = p.id_inst
JOIN campus    c ON c.id_campus = t.id_campus
WHERE c.provincia = 'Buenos Aires'
GROUP BY i.id_invest, i.nombre, i.fec_nac
HAVING COUNT(DISTINCT p.id_inst) >= 3;    -- DISTINCT: dos proyectos en el mismo instituto cuentan una vez
```

[P14, p. 1] Resolución completa (con las vistas pedidas) en [practica/parcial/solucion.md](../../practica/parcial/solucion.md).

---

## Errores típicos

- `WHERE COUNT(*) > 3` en lugar de `HAVING`.
- Columna en el `SELECT` que no está en el `GROUP BY` (MySQL con `ONLY_FULL_GROUP_BY` lo rechaza).
- `= NULL` / `<> NULL` en lugar de `IS [NOT] NULL`.
- `NOT IN` con subconsulta que puede devolver NULL.
- `COUNT(*)` cuando se quería contar valores no nulos o distintos.
- `INNER JOIN` donde el enunciado dice "aunque no tenga…".
- `SELECT *` en un join (trae columnas repetidas) cuando se pedían los datos de una tabla: usar `p.*`.
- Joins que multiplican filas → hace falta `DISTINCT` o un semi-join con `EXISTS`.
- `LIKE 'Drama%'` cuando se pedía igualdad exacta.

## Autoevaluación

1. ¿Qué devuelve `SELECT COUNT(*), COUNT(comision), AVG(comision) FROM empleado;` si hay 5 empleados y sólo 2 tienen comisión (100 y 300)?
2. Reescribí sin `NOT IN`: "productos que nunca se vendieron".
3. `WHERE NOT (precio > 100)` sobre una fila con `precio` NULL: ¿sale la fila?
4. ¿Por qué `SELECT id_tarea, apellido, COUNT(*) FROM voluntario GROUP BY id_tarea;` está mal?
5. ¿Qué diferencia hay entre `WHERE` y `HAVING`?

<details><summary>Respuestas</summary>

1. `(5, 2, 200)`: AVG ignora los NULL (400 / 2).
2. `SELECT p.* FROM producto p WHERE NOT EXISTS (SELECT 1 FROM detalle_venta d WHERE d.id_producto = p.id_producto);`
3. No: `precio > 100` es UNKNOWN, `NOT UNKNOWN` es UNKNOWN, y el WHERE sólo deja TRUE.
4. `apellido` no está en el `GROUP BY` ni en una función de agregación: hay muchos apellidos por grupo.
5. `WHERE` filtra filas antes de agrupar y no admite agregaciones; `HAVING` filtra grupos después de agrupar.
</details>

## Para practicar

- TP 3: [consigna](../../material/catedra/practica/tp-03-sql-simples.pdf), [esquema de películas](../../material/figuras/P03-p1-esquema-peliculas.png), [tus consultas](../../practica/tp-03/consultas.sql).
- Ejercicios tipo parcial (investigadores, mensajería, voluntarios, películas): [resolución](../../practica/parcial/solucion.md).
- [Parciales anteriores](../../practica/examenes-anteriores/README.md): 2023-2Q ej. 1, 2, 3, 9, 10.
- Páginas resumen: [consultas SQL](../temas/05-consultas-sql.md), [nulos](../temas/06-nulos-y-logica-trivaluada.md).
- Siguiente: [Apunte 05 — Vistas](05-vistas.md).
