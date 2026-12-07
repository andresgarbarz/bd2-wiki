# Apunte 03 — Del DER a las tablas: derivación, DDL y DML

> **Al terminar vas a poder:** transformar cualquier DERE en un esquema relacional (entidades, 1:N, N:N, unarias, multivaluados, débiles, jerarquías), escribir los `CREATE TABLE` con claves y restricciones, modificarlos con `ALTER TABLE`, cargar y cambiar datos con `INSERT/UPDATE/DELETE`, y traducir la sintaxis PostgreSQL de las diapositivas a MySQL.
>
> **Fuentes:** T03, T04, C01; práctica P02 (TP 2).

---

## 1. Vocabulario relacional mínimo

- Una base relacional es un conjunto de **tablas** (relaciones); cada tabla tiene **filas** (tuplas) y **columnas** (atributos). [T03, pp. 4–5]
- **Esquema de la tabla** (cabecera, *comprensión*): nombre y columnas. **Estado** (*extensión*): las filas que tiene en un momento. [T03, p. 5]
- Cada columna tiene un **dominio** (tipo de dato + valores posibles). [T03, p. 5]
- **Clave:** subconjunto de columnas que identifica cada fila. Si hay varias, se elige una **clave primaria (PK)** y las demás son **claves alternativas** (`UNIQUE`). [T03, p. 4]
- **Clave extranjera (FK):** columnas de una tabla T que referencian la clave de otra tabla T' e imponen la **restricción de integridad referencial**: no puede haber una FK apuntando a algo que no existe. [T03, p. 4]
- **Las filas no tienen orden.** Si no ponés `ORDER BY`, el orden que ves es arbitrario. [T03, p. 6]
- Los metadatos de las tablas (qué columnas, tipos, restricciones) se guardan en **tablas del sistema** (catálogo). [T03, p. 3]

## 2. Reglas de derivación (DERE → tablas)

Memorizá esta tabla; es lo que se aplica mecánicamente en el TP 2 y en el examen.

### Entidades [T03, p. 7]

1. **Una tabla por entidad**, con su nombre.
2. El **identificador → PRIMARY KEY**.
3. Atributo **simple univaluado → columna**.
4. Atributo **compuesto → se despliega** en sus componentes (`calle`, `numero`, `piso`…).
5. **Obligatorio → `NOT NULL`**; **opcional →** sin `NOT NULL`.
6. **Multivaluado → otra tabla** con la clave de la entidad + el valor (la PK es la combinación).

```text
ALUMNO(LU, nombre, calle, numero, tutor?)        teléfonos multivaluado →
TELEFONO_ALUMNO(LU, telefono)   PK(LU, telefono)  FK LU → ALUMNO
```

### Relaciones [T03, pp. 11–18]

| Construcción | Cómo se deriva |
|---|---|
| **Binaria 1:N** | La PK del lado **1** viaja como **FK** a la tabla del lado **N**. |
| **Unaria 1:N** | FK a la misma tabla, **renombrada** según el rol (`id_jefe` → `empleado.id`). |
| **Binaria o unaria N:N** | **Tabla nueva** cuya PK es la **yuxtaposición** de las PK participantes; cada una es FK a su tabla. |
| **Ternaria** | Tabla nueva con las claves de las tres. |
| **Atributo de relación 1:N** | Va a la tabla del lado N (junto a la FK). |
| **Atributo de relación N:N / ternaria** | Va a la tabla de la relación. |

> ¿Por qué en 1:N la FK va del lado N? Porque cada fila del lado N tiene **a lo sumo un** "padre": cabe en una columna. Del lado 1 harían falta muchas columnas.

> ¿Y la cardinalidad mínima? Si cada fila del lado N **debe** tener padre (mín 1), la FK lleva `NOT NULL`. Si es opcional (mín 0), la FK admite `NULL`.

### Jerarquías [T03, pp. 19–21]

- Tabla para el **supertipo** con los atributos comunes y el identificador.
- Tabla para **cada subtipo** con sus atributos propios; **su PK es la PK del supertipo**, que además es FK al supertipo.
- En jerarquías **exclusivas**, el **discriminante** (`tipo`) va en la tabla del **supertipo**.

```text
ADJUNTO(id_adjunto, nombre, tamanio, tipo)        -- tipo ∈ {audio, imagen}
AUDIO(id_adjunto, duracion)    FK id_adjunto → ADJUNTO
IMAGEN(id_adjunto, resolucion) FK id_adjunto → ADJUNTO
```

Este patrón aparece en los ejercicios de examen ("mensajería": obtener los datos comunes del adjunto más duración o resolución según el tipo) y se consulta con `LEFT JOIN` a cada subtipo + `COALESCE` o `CASE`. Ver el [apunte 04](04-consultas-sql.md). [P14, p. 1]

### Entidades débiles [T03, p. 22]

PK = **identificador propio (clave parcial) + PK de la fuerte**. La parte heredada también es FK.

```text
REMITO(nro_remito, fecha)
RENGLON_REMITO(nro_remito, nro_renglon, producto, cantidad)
   PK(nro_remito, nro_renglon)   FK nro_remito → REMITO
```

## 3. `CREATE TABLE`

Estructura general: columnas con su tipo y **restricciones de columna** (`NOT NULL`, `DEFAULT`, `UNIQUE`, `PRIMARY KEY`, `REFERENCES`) y **restricciones de tabla** (`CHECK`, `UNIQUE(...)`, `PRIMARY KEY(...)`, `FOREIGN KEY(...) REFERENCES ...`). [T03, pp. 23–24]

```sql
-- MySQL
CREATE TABLE carrera (
    id_carrera     CHAR(5)      NOT NULL,
    nombre_carrera VARCHAR(100) NOT NULL,
    plan_estudio   CHAR(6)      NOT NULL,
    CONSTRAINT pk_carrera PRIMARY KEY (id_carrera)
);

CREATE TABLE alumno (
    lu         INT          NOT NULL,
    documento  INT          NOT NULL,
    apellido   VARCHAR(30)  NOT NULL,
    fecha_nac  DATE,                         -- opcional
    CONSTRAINT pk_alumno PRIMARY KEY (lu),
    CONSTRAINT uq_alumno_doc UNIQUE (documento)  -- identificador alternativo
);

CREATE TABLE alumno_carrera (                -- relación N:N
    lu         INT     NOT NULL,
    id_carrera CHAR(5) NOT NULL,
    CONSTRAINT pk_alumno_carrera PRIMARY KEY (lu, id_carrera),
    CONSTRAINT fk_ac_alumno  FOREIGN KEY (lu)         REFERENCES alumno (lu),
    CONSTRAINT fk_ac_carrera FOREIGN KEY (id_carrera) REFERENCES carrera (id_carrera)
);
```

[T03, pp. 9, 15–16] La PK también puede agregarse después: `ALTER TABLE alumno ADD CONSTRAINT pk_alumno PRIMARY KEY (lu);` [T03, p. 9]

**Orden de creación:** primero las tablas sin FK, después las que referencian. Si hay **referencias circulares**, creá las tablas y agregá una de las FK luego con `ALTER TABLE`.

**Buenas prácticas:** nombrar todas las restricciones (`pk_`, `fk_`, `uq_`, `ck_`), así después se pueden borrar por nombre; elegir el tipo por el dominio (no por los datos del ejemplo).

## 4. `ALTER TABLE` y `DROP TABLE`

Las diapositivas muestran **PostgreSQL**. [T04, pp. 3–6] Equivalencias:

| Acción | PostgreSQL (diapositiva) | MySQL |
|---|---|---|
| Agregar columna | `ADD COLUMN c tipo` | igual |
| Quitar columna | `DROP COLUMN c` | igual |
| Renombrar columna | `RENAME COLUMN a TO b` | igual |
| Cambiar tipo | `ALTER COLUMN c TYPE t` | `MODIFY COLUMN c t` |
| Default | `ALTER COLUMN c SET DEFAULT v` / `DROP DEFAULT` | igual |
| Nulidad | `ALTER COLUMN c SET NOT NULL` / `DROP NOT NULL` | `MODIFY COLUMN c t NOT NULL` / `NULL` |
| Agregar restricción | `ADD CONSTRAINT n ...` | igual |
| Quitar FK | `DROP CONSTRAINT n` | `DROP FOREIGN KEY n` |
| Quitar PK | `DROP CONSTRAINT n` | `DROP PRIMARY KEY` |

```sql
ALTER TABLE alumno ADD COLUMN condicion VARCHAR(10) DEFAULT 'Regular';
ALTER TABLE curso  ADD CONSTRAINT uq_tit UNIQUE (titulo);
ALTER TABLE alumno ADD CONSTRAINT fk_alumno_univ
      FOREIGN KEY (nom_univ) REFERENCES universidad (nom_univ);
```

[T04, pp. 4, 6]

> **"OJO" de la cátedra:** `SET NOT NULL` sobre una columna que ya tiene `NULL` **falla**: las restricciones nuevas se validan contra las filas existentes. Lo mismo pasa con `ADD CONSTRAINT ... CHECK`. [T04, p. 5] Esto se pregunta en el final: "¿la restricción aplica a los datos nuevos o también a los existentes?" → a ambos; si un dato existente no cumple, el `ALTER` falla.

`DROP TABLE t [CASCADE | RESTRICT]` borra definición y filas. **RESTRICT** (por defecto) rechaza si hay objetos que dependen de la tabla; **CASCADE** borra también los dependientes, recursivamente. Es sintaxis PostgreSQL; en MySQL hay que eliminar primero las FK o tablas que dependen. [T04, p. 7]

## 5. DML: `INSERT`, `UPDATE`, `DELETE`

```sql
INSERT INTO curso (id_curso, titulo) VALUES (208, 'Bases de Datos');
-- duracion no se indicó → toma su DEFAULT (60)
INSERT INTO curso VALUES (134, 'Comunicación de Datos', 45);
-- sin lista de columnas: hay que dar valores para todas, en orden

UPDATE curso SET duracion = duracion + 20;               -- ¡todas las filas!
UPDATE instituto SET encargado = 'Juan Perez' WHERE cod_instituto = 'ISBD';

DELETE FROM ofrece;                                       -- ¡todas! (si las FK lo permiten)
DELETE FROM ofrece WHERE cod_instituto = 'ISBD';
```

[T04, pp. 8–9]

Qué controla el SGBD en cada operación:

- `NOT NULL`, `UNIQUE`, `PRIMARY KEY` y `CHECK` en `INSERT` y `UPDATE`.
- La FK impide **insertar** una referencia que no existe y puede impedir **borrar/actualizar** la fila referenciada (según `ON DELETE`/`ON UPDATE`, ver [apunte 07](07-integridad-y-restricciones.md)).
- **Consejo:** antes de un `UPDATE`/`DELETE`, corré un `SELECT` con el mismo `WHERE`.

## Dialectos: PostgreSQL vs MySQL

La materia usa **MySQL** en el laboratorio (versión 9.7.2, levantado con Docker en la Clase I). [C01, pp. 15–17] Pero muchas diapositivas están en PostgreSQL o SQL Server. En el examen te pueden mostrar cualquiera; vos respondé el concepto y, si escribís código, aclará el dialecto. Mapa completo: [dialectos](../temas/08-dialectos-sql.md).

---

## Errores típicos

- Poner la FK del lado 1 en una relación 1:N.
- En N:N, olvidar que la PK de la tabla puente es la **combinación** de ambas FK.
- En la débil, poner como PK sólo la clave parcial.
- En jerarquías exclusivas, poner el discriminante en el subtipo.
- Olvidar que `ALTER TABLE ... ADD CONSTRAINT` valida los datos existentes.

## Autoevaluación

1. `DEPARTAMENTO (1,1) —tiene— (1,N) EMPLEADO` (look-across: cada empleado en exactamente un depto.). ¿Dónde va la FK y lleva `NOT NULL`?
2. Derivá: `PERSONA` (IP `dni`) con atributo multivaluado `emails`.
3. ¿Qué pasa al ejecutar `ALTER TABLE alumno MODIFY COLUMN tutor VARCHAR(50) NOT NULL;` si hay alumnos sin tutor?
4. Escribí en MySQL cómo quitar la FK `fk_ofrece_cur` de `ofrece`.

<details><summary>Respuestas</summary>

1. En `EMPLEADO` (lado N), como `id_depto` con `NOT NULL` porque cada empleado debe tener departamento.
2. `PERSONA(dni, ...)`; `EMAIL_PERSONA(dni, email)` con PK `(dni, email)` y FK `dni → PERSONA`.
3. Falla: hay filas con `NULL` que violan la restricción nueva.
4. `ALTER TABLE ofrece DROP FOREIGN KEY fk_ofrece_cur;`
</details>

## Para practicar

- TP 2: [consigna](../../material/catedra/practica/tp-02-creates.pdf) — tus scripts: [ej. 1](../../practica/tp-02/ejercicio-01.sql), [ej. 2](../../practica/tp-02/ejercicio-02.sql), [ej. 3](../../practica/tp-02/ejercicio-03.sql).
- Páginas resumen: [derivación y DDL](../temas/03-modelo-relacional-y-ddl.md), [alteración y DML](../temas/04-alteracion-y-dml.md).
- Siguiente: [Apunte 04 — Consultas SQL](04-consultas-sql.md).
