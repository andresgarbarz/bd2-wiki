# Apunte 07 — Restricciones de integridad declarativas

> **Al terminar vas a poder:** clasificar cualquier restricción (de dominio, de registro, de tabla, global; de estado o de transición), elegir el recurso declarativo (`CHECK`, `ASSERTION`), predecir el resultado de `DELETE`/`UPDATE` según las acciones referenciales (`RESTRICT`, `NO ACTION`, `CASCADE`, `SET NULL`, `SET DEFAULT`) y resolver los ejercicios de `MATCH SIMPLE/PARTIAL/FULL`. Este bloque da puntos fijos en todos los parciales ("procede / no procede").
>
> **Fuentes:** T09 pp. 1–25; práctica P06, P06A, P06B (TP 6).

---

## 1. Qué es una restricción de integridad (RI)

"Un SGBD debe ayudar a prevenir el ingreso incorrecto de datos." Una RI es una **condición que restringe los valores** que puede tener la base; describe, en tiempo de diseño, cuáles son los **estados correctos**. Ejemplos: el nombre del voluntario no puede ser nulo; un voluntario no aporta más de 10 horas semanales; sólo puede cambiar de tarea dos veces por año. [T09, p. 2]

¿Dónde se controla? En el código de la aplicación, o **en la base** (lo correcto: vale para todas las aplicaciones). Ante una violación, el SGBD **rechaza** la operación o **realiza acciones reparadoras**; en ambos casos la base debe quedar consistente. [T09, p. 3]

## 2. Clasificaciones

### Por su naturaleza [T09, p. 4]

| Tipo | Qué es | Ejemplo |
|---|---|---|
| **Inherente** | La impone el modelo de datos por definición, sin declarar nada. | En el modelo relacional, cada celda tiene un valor atómico; no hay filas con orden. |
| **Implícita** | Surge del esquema y se especifica al crearlo. | PK, FK, `NOT NULL`. |
| **Explícita** | Regla adicional del negocio que se agrega. Puede ser **declarativa** (`CHECK`, `ASSERTION`) o **procedural** (triggers). | "Máximo 30 empleados por área". |

### Por los estados involucrados [T09, p. 4]

- **De estado:** restringe los valores en **un momento** ("el sueldo es > 0").
- **De transición de estados:** restringe los **cambios** entre un estado y el siguiente ("el sueldo no puede bajar"). Las declarativas no ven el valor anterior → se implementan con **triggers** (`OLD` vs `NEW`), ver [apunte 08](08-triggers-y-sql-procedural.md).

Restricciones de estado típicas: **unicidad**, **no nulidad**, **dominio**, **cardinalidad** de una relación (máximo 5 proyectos por empleado) y **participación** obligatoria u opcional. [T09, p. 5]

### Por su alcance (la que más se pregunta) [T09, p. 15]

La especificación declarativa sigue la jerarquía atributo → tupla → tabla → base:

| Alcance | Qué involucra | Recurso SQL estándar | Ejemplo |
|---|---|---|---|
| **De dominio / atributo** | **Un** atributo | `CHECK` en la columna o `CREATE DOMAIN` | `nota BETWEEN 0 AND 10` |
| **De registro / tupla** | **Varios atributos de la misma fila** | `CHECK` de tabla sin subconsulta | `fecha_ascenso IS NULL OR fecha_ingreso < fecha_ascenso` |
| **De tabla** | **Varias filas de la misma tabla** | `CHECK` con subconsulta | máximo 30 empleados por área |
| **Global / de base de datos** | **Varias tablas** | `CREATE ASSERTION` | sueldo del empleado ≤ sueldo del gerente de su área |

Se activan siempre que una operación toca los datos involucrados, y **su incumplimiento rechaza la operación**. [T09, p. 15]

> **Pregunta de parcial (2025-2Q, 25 y 2026-1Q, 13):** "`ALTER TABLE vendedor ADD CONSTRAINT … CHECK (sueldo <= 5000 OR comision = 0)`. I) ¿Qué controla? II) ¿De qué tipo es? III) ¿Aplica a datos nuevos o existentes?" Respuesta: I) que un vendedor con sueldo mayor a 5000 tenga comisión 0. II) **De registro/tupla**: dos atributos de la misma fila. III) **A ambos**: el `ALTER TABLE … ADD CONSTRAINT` valida las filas existentes y falla si alguna no cumple; después se controla cada `INSERT`/`UPDATE`.

> **Pregunta de parcial (2025-2Q, 24):** "Recursos para implementar una RI que involucra varias tablas" → `ASSERTION` (estándar) o **trigger** (lo que realmente soportan los SGBD).

## 3. No nulidad y unicidad

```sql
CREATE TABLE empleado (
  id_emp  INT NOT NULL,
  dni     INT NOT NULL,
  nombre  VARCHAR(40) NOT NULL DEFAULT 'S/N',
  CONSTRAINT pk_empleado PRIMARY KEY (id_emp),
  CONSTRAINT uq_empleado_dni UNIQUE (dni)
);
```

[T09, p. 6] La PK implica `UNIQUE` + `NOT NULL`. Un `UNIQUE` admite NULL (en MySQL, varios NULL).

## 4. Integridad referencial (RIR)

Una **FK** de la tabla A (referenciante) es un conjunto de columnas cuyos valores deben coincidir con la **clave** de la tabla B (referenciada), **o ser nulos**. A y B pueden ser la misma tabla. [T09, p. 7]

```sql
CONSTRAINT fk_nombre FOREIGN KEY (cols) REFERENCES tabla_ref (cols_ref)
  [MATCH {FULL | PARTIAL | SIMPLE}]
  [ON UPDATE accion]
  [ON DELETE accion]
-- accion = NO ACTION | RESTRICT | CASCADE | SET NULL | SET DEFAULT
```

[T09, p. 8]

### Acciones referenciales

¿Qué pasa si se **borra** o se **modifica la PK** de una fila de B que está referenciada desde A? [T09, pp. 9–10]

| Acción | Efecto en B | Efecto en A |
|---|---|---|
| **NO ACTION** (default) | **Rechaza** la operación | — |
| **RESTRICT** | **Rechaza** (igual que NO ACTION, pero se chequea **antes** de las otras RI) | — |
| **CASCADE** | Borra / modifica | **Propaga**: borra las filas que referencian / actualiza su FK |
| **SET NULL** | Borra / modifica | Pone **NULL** en la FK (sólo si admite nulos) |
| **SET DEFAULT** | Borra / modifica | Pone el **valor por defecto** en la FK |

**Importante:** las acciones se definen en la FK (tabla A) pero se disparan por operaciones sobre la tabla **referenciada** (B). Insertar en A una FK inexistente o actualizar la FK de A a un valor inexistente se **rechaza siempre**, sin importar la acción.

#### Ejemplo de clase [T09, p. 11]

`EMPLEADO(idE, …, AreaT)` con FK `AreaT → AREA(idArea)`. Datos: empleados 1 y 2 en el área 101; el área 102 no tiene empleados.

| Operación | NO ACTION / RESTRICT | CASCADE | SET NULL |
|---|---|---|---|
| `DELETE FROM area WHERE idArea = 101` | **Rechazada** | Borra el área y los empleados 1 y 2 | Borra el área; `AreaT = NULL` en 1 y 2 |
| `DELETE FROM area WHERE idArea = 102` | Procede (nadie la referencia) | Procede | Procede |
| `DELETE FROM area` | **Rechazada** (101 está referenciada; la sentencia es atómica) | Borra todo | Borra áreas; empleados con NULL |
| `UPDATE area SET idArea = 201 WHERE idArea = 101` | **Rechazada** | `AreaT = 201` en 1 y 2 | `AreaT = NULL` en 1 y 2 |
| `UPDATE area SET idArea = 202 WHERE idArea = 102` | Procede | Procede | Procede |

#### Cómo resolver un "¿procede?" de examen

1. ¿La operación es sobre la tabla **referenciada** o la **referenciante**?
2. Si es sobre la referenciante: ¿el nuevo valor de FK existe en la referenciada (o es NULL según el MATCH)? Si no, **no procede**.
3. Si es sobre la referenciada: ¿hay filas que la referencian? Si no, procede. Si sí, aplicá la acción de **esa** RIR (borrado o modificación según la operación).
4. Si la acción es CASCADE o SET NULL, **seguí la cadena**: el efecto puede tocar otra tabla con sus propias RIR; si alguna rechaza, **toda la operación se rechaza**.
5. Además chequeá **PK duplicada** y `NOT NULL` (p. ej. SET NULL sobre una FK que es parte de la PK no es posible).

> **Ejercicio de parcial (2023-2Q, ej. 8; sin fecha, ej. 2):**
> a) "Borrar la carrera 1": está referenciada por `Materia` y la RIR dice `ON DELETE RESTRICT` → **no procede**.
> b) "Cambiar (1, F2) por (1, F1)": quedaría una **PK duplicada** → **no procede** (no es tema de FK sino de unicidad).
> c) Insertar una FK compuesta con un componente NULL y el otro inexistente: depende del MATCH (ver abajo).
> En los parciales 2025-2Q y 2026-1Q aparecen las respuestas "No procede por RIR 2", "No procede por restricción de unicidad", "Procede", "Procede con MATCH SIMPLE": son este mismo tipo de ejercicio. [Parciales anteriores](../../practica/examenes-anteriores/README.md)

### Tipos de MATCH (FK compuestas con nulos)

Sólo importan cuando la FK tiene **varias columnas** y **alguna puede ser NULL**. Si **ninguna** columna es NULL, siempre debe existir la fila referenciada. Si alguna es NULL: [T09, pp. 12–13]

| MATCH | Regla cuando hay algún NULL |
|---|---|
| **SIMPLE** (default en SQL estándar y PostgreSQL) | **Basta con que una columna sea NULL**: se acepta sin chequear el resto. |
| **PARTIAL** | Las columnas **no nulas** deben coincidir con **alguna** fila de la referenciada. |
| **FULL** | O **todas** son NULL, o **ninguna** (y existe la referencia). Mezcla → rechazo. |

#### Tabla de clase [T09, p. 14]

`AREA(TipoA, IdArea)` contiene (A,1), (B,1), (B,2). Altas en `EMPLEADO(TipoA, IdArea)`:

| FK insertada | SIMPLE | PARTIAL | FULL | Razonamiento |
|---|---|---|---|---|
| (A, 1) | ok | ok | ok | sin nulos, existe |
| (A, 2) | X | X | X | sin nulos, **no existe** |
| (NULL, NULL) | ok | ok | ok | todos nulos |
| (NULL, 1) | ok | ok (existe algún área con IdArea=1) | **X** (mezcla) | |
| (C, NULL) | ok | **X** (no hay ningún TipoA = C) | **X** | |

Truco: **SIMPLE es el más permisivo, FULL el más estricto**; PARTIAL está en el medio.

> **En MySQL** la semántica es siempre la de **MATCH SIMPLE**; escribir `MATCH FULL/PARTIAL` no lo implementa. InnoDB tampoco soporta `SET DEFAULT` y trata `NO ACTION` como `RESTRICT`. Detalle en [dudas](../dudas-y-conflictos.md). Si el enunciado no aclara el MATCH, asumí SIMPLE y decilo.

## 5. Dominio / atributo

Define los valores válidos de **un** atributo. Casos particulares: `NOT NULL`, `DEFAULT`, `PRIMARY KEY`, `UNIQUE`. [T09, p. 17] Condiciones posibles: comparación, `BETWEEN` (incluye extremos), `IN`, `LIKE`, `IS [NOT] NULL`, combinadas con `AND`/`OR`/`NOT`. [T09, p. 18]

```sql
-- Estándar: dominio reutilizable
CREATE DOMAIN sueldo_valido AS NUMERIC(7,2) NOT NULL
  CHECK (VALUE BETWEEN 0 AND 50000);
CREATE TABLE empleado (…, sueldo sueldo_valido, …);

-- Equivalente en la columna (también MySQL, sin DOMAIN)
sueldo NUMERIC(7,2) NOT NULL CHECK (sueldo BETWEEN 0 AND 50000)
```

[T09, p. 19]

> **Detalle fino:** la condición de un `CHECK` debe evaluar **VERDADERO o DESCONOCIDO** para que se acepte la fila. Es decir, **un `CHECK` sobre una columna NULL pasa** (UNKNOWN no rechaza). Al revés que en el `WHERE`, que sólo deja pasar TRUE. [T09, pp. 17, 20] Por eso `CHECK (sueldo > 0)` no impide que `sueldo` sea NULL: hace falta `NOT NULL`.

## 6. CHECK de registro (tupla)

Combina atributos de **una misma fila**; se comprueba en cada fila insertada o actualizada. [T09, p. 20]

```sql
ALTER TABLE empleado ADD CONSTRAINT ck_ascenso
  CHECK (fecha_ascenso IS NULL OR fecha_ingreso < fecha_ascenso);
```

[T09, p. 21] Leelo como "o no ascendió, o si ascendió, la fecha de ascenso es posterior al ingreso". Patrón general de implicación: **"si P entonces Q" = `NOT P OR Q`**.

## 7. CHECK de tabla

Involucra **varias filas de la misma tabla** → necesita una **subconsulta**. [T09, p. 22]

```sql
-- Estándar SQL (MySQL NO admite subconsultas en CHECK)
ALTER TABLE empleado ADD CONSTRAINT area_max
  CHECK (NOT EXISTS (SELECT 1 FROM empleado
                     GROUP BY tipoA, idArea
                     HAVING COUNT(*) > 30));
```

## 8. ASSERTION (global)

Restricción sobre **cualquier cantidad de tablas**; no pertenece a ninguna tabla en particular. [T09, p. 23]

```sql
CREATE ASSERTION salario_valido CHECK (NOT EXISTS (
  SELECT 1 FROM empleado e, empleado g, area a
  WHERE e.sueldo > g.sueldo AND e.AreaT = a.idArea AND g.idE = a.gerente));
```

[T09, p. 24]

- SQL no tiene "para todo X, P(X)": se escribe como **"no existe X tal que no P(X)"** → `NOT EXISTS (… violación …)`. [T09, p. 24]
- **Los SGBD comerciales no soportan ASSERTION** (sería muy caro verificarlas ante cada cambio). [T09, p. 23] En la práctica se implementan con **triggers**.

> **Ejercicio de parcial (2023-2Q, ej. 4a):** "Un constructor no puede tener más de 4 obras sin terminar simultáneamente." Involucra `ejecuta` y `obra` → **global** → `CREATE ASSERTION max_4 CHECK (NOT EXISTS (SELECT 1 FROM ejecuta e JOIN obra o ON e.id_obra = o.id_obra WHERE o.anio_finalizacion IS NULL GROUP BY e.tipo_doc, e.nro_doc HAVING COUNT(*) > 4));`

## 9. ¿Y cuando no alcanza lo declarativo?

Para restricciones complejas, assertions no soportadas, acciones referenciales que el motor no implementa o reparaciones distintas del rechazo, se usan **triggers, procedimientos y funciones**. [T09, pp. 16, 25] Siguiente apunte.

---

## Errores típicos

- Confundir **de registro** (varios atributos, una fila) con **de tabla** (varias filas).
- Creer que `ON DELETE CASCADE` se dispara al borrar en la tabla **referenciante**.
- Olvidar que la acción de **borrado** y la de **modificación** son independientes (R1: borrado C, modificación R).
- No seguir la cascada a otras tablas.
- Pensar que `CHECK` rechaza los NULL.
- Proponer una `ASSERTION` en MySQL.

## Autoevaluación

1. Clasificá y elegí recurso: a) "El código de sucursal empieza con 'S_'". b) "Descripción y presentación de un producto no pueden ser ambas nulas". c) "Cada proveedor provee como máximo 20 productos" (tabla `provee`). d) "Un proveedor sólo provee a sucursales de su localidad".
2. FK `(tipo, nro) → cliente(zona, nroC)`; existe el cliente (A, 1). ¿Se acepta `(NULL, 7)` con SIMPLE, PARTIAL y FULL?
3. R1 tiene `ON DELETE CASCADE` de `trabaja_en` → `proyecto`, y R3 tiene `ON DELETE RESTRICT` de `auspicio` → `trabaja_en`. Si se borra un proyecto con un `trabaja_en` que tiene un auspicio, ¿qué pasa?
4. ¿Por qué un trigger no es exactamente una restricción de integridad?

<details><summary>Respuestas</summary>

1. a) Dominio/atributo, `CHECK (cod_sucursal LIKE 'S\_%')`. b) Registro, `CHECK (descripcion IS NOT NULL OR presentacion IS NOT NULL)`. c) Tabla, `CHECK (NOT EXISTS (SELECT 1 FROM provee GROUP BY id_prov HAVING COUNT(*) > 20))`. d) Global, `ASSERTION`.
2. SIMPLE sí; PARTIAL no (no hay cliente con nroC = 7); FULL no (mezcla).
3. El CASCADE intenta borrar la fila de `trabaja_en`, pero R3 lo impide → **se rechaza toda la operación**.
4. Porque no verifica los datos ya almacenados (sólo actúa ante eventos futuros); una RI declarativa sí valida la carga existente. [T09, p. 37]
</details>

## Para practicar

- TP 6: [consigna](../../material/catedra/practica/tp-06-restricciones-declarativas.pdf), [esquemas](../../material/figuras/README.md), [resolución](../../practica/tp-06/solucion.md).
- Ejercicios extra: [cuentas](../../material/catedra/practica/recursos/p06-ejercicio-rir-cuentas.png), [asignaciones](../../material/catedra/practica/recursos/p06-ejercicio-rir-asignaciones.png).
- [Parciales anteriores](../../practica/examenes-anteriores/README.md): 2023-2Q ej. 4a y 8; sin fecha ej. 2; 2025-2Q 17–19, 24, 25, 30; 2026-1Q 3, 4, 7, 9, 13, 15, 28.
- Página resumen: [Integridad y restricciones](../temas/11-integridad-y-restricciones.md).
- Siguiente: [Apunte 08 — Triggers y SQL procedural](08-triggers-y-sql-procedural.md).
