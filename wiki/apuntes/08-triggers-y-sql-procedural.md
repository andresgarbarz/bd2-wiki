# Apunte 08 — Triggers, stored procedures, funciones y cursores

> **Al terminar vas a poder:** explicar qué es el SQL procedural y para qué sirve cada pieza (trigger, procedimiento, función), diseñar un trigger (evento, tiempo de activación, granularidad, condición, acción), predecir el resultado de `FOR EACH ROW` vs `FOR EACH STATEMENT`, saber por qué un trigger no es una restricción de integridad, y escribir un stored procedure y un cursor en MySQL.
>
> **Fuentes:** T09 pp. 25–38, T10, T07 pp. 11–12; práctica P07 (TP 7), P09, SQL02, SQL03.

---

## 1. SQL procedural

Permite guardar **código procedural junto con sentencias SQL dentro de la base**; el SGBD lo ejecuta cuando el usuario lo invoca, directa o indirectamente. [T10, p. 2]

- **Ventajas:** centraliza en el SGBD la lógica común a varias aplicaciones; es más eficiente (la cátedra habla de cerca de un orden de magnitud, porque evita ir y volver entre aplicación y base).
- **Desventaja:** **cada proveedor tiene su propio lenguaje** (PL/pgSQL en PostgreSQL, el de MySQL, T-SQL en SQL Server). SQL:1999 lo estandarizó tarde. [T10, p. 2]

SQL:1999 agregó bloques `BEGIN … END`, variables y constantes, y control de flujo: `IF-THEN-ELSE (ELSIF)`, `WHILE`, `FOR`, `LOOP`, `REPEAT`. [T10, p. 4]

| Pieza | Cómo se invoca | Usos típicos |
|---|---|---|
| **Trigger** | **Automáticamente** por el SGBD ante un evento | Mantener datos derivados (saldo, total de factura); reglas de negocio que no se pueden declarar; auditoría |
| **Stored procedure** | **Explícitamente** por el usuario (`CALL`) | Procesos con control de flujo, bucles, cursores; reportes; cálculos intensivos; abstraer tablas |
| **Función** | Desde una consulta, un trigger o un procedimiento | Cálculos reutilizables; devuelven un valor (o una tabla en PostgreSQL) |

[T10, pp. 3, 5]

## 2. Triggers

### Qué es

Código **no declarativo** almacenado que **se dispara automáticamente** ante un evento. Es una regla **ECA — Evento, Condición, Acción**: [T09, p. 26]

- **Evento:** la sentencia que lo dispara.
- **Condición:** expresión booleana; si da **FALSO o DESCONOCIDO, no se ejecuta** (sólo en triggers de fila).
- **Acción:** el código que se ejecuta.

### Los cinco componentes de un trigger

```sql
-- PostgreSQL (T09, p. 27)
CREATE TRIGGER nombre
{ BEFORE | AFTER | INSTEAD OF }                         -- tiempo de activación
{ INSERT | UPDATE [OF columnas] | DELETE | TRUNCATE }    -- evento (se pueden combinar con OR)
ON tabla_o_vista
[ FOR EACH { ROW | STATEMENT } ]                         -- granularidad
[ WHEN (condición) ]                                     -- condición
EXECUTE PROCEDURE funcion_trigger();                     -- acción
```

| Componente | Opciones |
|---|---|
| **Evento** | `INSERT`, `UPDATE` (opcionalmente de ciertas columnas), `DELETE` [T09, p. 28] |
| **Tiempo** | `BEFORE` (antes de la sentencia), `AFTER` (después), `INSTEAD OF` (en lugar de; para vistas) [T09, p. 28] |
| **Granularidad** | `FOR EACH ROW`: una vez **por fila afectada**. `FOR EACH STATEMENT`: una vez **por sentencia**, afecte las filas que afecte. **Default del estándar: STATEMENT.** [T09, p. 29] |
| **Referencias** | `NEW` (fila nueva) y `OLD` (fila vieja). `INSERT` sólo tiene NEW; `DELETE` sólo OLD; `UPDATE` ambos. En triggers de sentencia se refiere a conjuntos de filas. [T09, p. 30] |

### Reglas de la acción [T09, pp. 31–32]

- Puede ser una sentencia o un bloque `BEGIN … END` con `IF`, `FOR`, `WHILE`.
- **No puede tener DDL** (`CREATE`, `ALTER`, `DROP`).
- Un trigger **BEFORE no debería modificar datos** (`INSERT/UPDATE/DELETE`): puede disparar otros triggers BEFORE que quedan pendientes.
- **Es atómica:** si cualquier sentencia del trigger falla, se deshace **toda** la acción **y también la sentencia que lo disparó**.
- Un evento puede activar **varios triggers**.
- **Cascada:** si un trigger dispara otro, se suspende el primero, se ejecuta el anidado y luego se retoma. Puede formar cadenas "infinitas"; los SGBD limitan su longitud.

### Para qué se usan [T09, p. 33]

1. Mantener **datos derivados** (generación automática).
2. Forzar **reglas de integridad complejas** o con reparaciones específicas.
3. **Propagar actualizaciones**.
4. **Auditoría** (logs) y chequeos de seguridad.
5. **Mantener vistas** (por ejemplo, actualizar vistas no actualizables con `INSTEAD OF`, ver [apunte 05](05-vistas.md)).

### Ejemplos de clase

**Restricción de transición** — el sueldo no puede bajar: [T09, p. 34]

```sql
CREATE TRIGGER sueldo_no_se_reduce
BEFORE UPDATE OF sueldo ON empleado
FOR EACH ROW
WHEN (OLD.sueldo > NEW.sueldo)
EXECUTE PROCEDURE funcion_error();
```

**Dato derivado** — cantidad de empleados por área: [T09, pp. 35–36]

```sql
-- PostgreSQL: una función de trigger para los tres eventos, usando TG_OP
CREATE FUNCTION cant_total_empleados() RETURNS trigger AS $body$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE area SET cant_emp = cant_emp + 1 WHERE id_area = NEW.AreaT;  RETURN NEW;
  END IF;
  IF TG_OP = 'UPDATE' THEN
    UPDATE area SET cant_emp = cant_emp - 1 WHERE id_area = OLD.AreaT;
    UPDATE area SET cant_emp = cant_emp + 1 WHERE id_area = NEW.AreaT;  RETURN NEW;
  END IF;
  IF TG_OP = 'DELETE' THEN
    UPDATE area SET cant_emp = cant_emp - 1 WHERE id_area = OLD.AreaT;  RETURN OLD;
  END IF;
END; $body$ LANGUAGE plpgsql;

CREATE TRIGGER incrementar_emp_area
AFTER INSERT OR UPDATE OF AreaT OR DELETE ON empleado
FOR EACH ROW EXECUTE PROCEDURE cant_total_empleados();
```

**Lo mismo en MySQL** (un trigger por evento, siempre `FOR EACH ROW`, sin `WHEN`):

```sql
DELIMITER $$
CREATE TRIGGER emp_ai AFTER INSERT ON empleado
FOR EACH ROW
BEGIN
  UPDATE area SET cant_emp = cant_emp + 1 WHERE id_area = NEW.AreaT;
END $$

CREATE TRIGGER emp_bu_sueldo BEFORE UPDATE ON empleado
FOR EACH ROW
BEGIN
  IF NEW.sueldo < OLD.sueldo THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'El sueldo no puede bajar';
  END IF;
END $$
DELIMITER ;
```

Diferencias MySQL: sólo `BEFORE`/`AFTER` (**no** `INSTEAD OF`), un evento por trigger, **sólo `FOR EACH ROW`**, `NEW.col`/`OLD.col` sin dos puntos, error con `SIGNAL SQLSTATE '45000'`. Ver [dialectos](../temas/08-dialectos-sql.md).

### FOR EACH ROW vs FOR EACH STATEMENT — ejercicio del TP 7

```sql
CREATE TRIGGER autoDecremento AFTER INSERT ON empleado_1
FOR EACH ROW
UPDATE empleado_2 SET sueldo = sueldo - (SELECT MIN(sueldo) * 0.05 FROM empleado_1);
```

`EMPLEADO_2` = {⟨100, 500⟩, ⟨200, 600⟩}; `EMPLEADO_1` vacía. **Una sola sentencia** inserta sueldos 700, 300 y 700. [P07, p. 1]

**a) FOR EACH ROW** — se dispara 3 veces, y como es AFTER, cada vez la fila ya está en `empleado_1`:

| Disparo | `empleado_1` | MIN | Descuento | `EMPLEADO_2` |
|---|---|---|---|---|
| tras 700 | {700} | 700 | 35 | 465 / 565 |
| tras 300 | {700, 300} | 300 | 15 | 450 / 550 |
| tras 700 | {700, 300, 700} | 300 | 15 | **435 / 535** |

**b) FOR EACH STATEMENT** — se dispara **una vez**, al final: MIN = 300, descuento 15 → **485 / 585**.

Verificado en el motor para (a); ver [tu resolución](../../practica/tp-07/solucion.md).

### Modelo de ejecución SQL:99 (orden exacto) [T09, p. 38]

1. Triggers **BEFORE de sentencia**.
2. Para cada fila afectada:
   a. triggers **BEFORE de fila**;
   b. se bloquea y actualiza la fila y se chequean las **RI declarativas** (el bloqueo dura hasta el fin de la transacción);
   c. triggers **AFTER de fila**.
3. Verificación **diferida** de RI declarativas.
4. Triggers **AFTER de sentencia**.

Consecuencia: un BEFORE de fila puede **corregir** `NEW` antes de que se chequeen las restricciones; un AFTER ve la fila ya guardada.

### Triggers vs. restricciones declarativas — pregunta conceptual clásica [T09, p. 37]

- Un trigger **permite forzar** una regla, pero **no es una RI**.
- Un trigger **no verifica los datos ya almacenados** cuando se crea; una RI declarativa (`ALTER TABLE … ADD CONSTRAINT`) sí valida la carga existente.
- **Regla:** usar triggers **sólo cuando la RI no se puede expresar declarativamente**.

T10 lo resume por niveles: atributo y fila → **constraint** (aunque se pueda con trigger); tabla → `CHECK` con subconsulta, que PostgreSQL y MySQL no soportan → **triggers**; global → `ASSERTION`, que nadie implementa → **triggers en varias tablas**. [T10, pp. 14–18]

### Diseñar triggers para una restricción global

"Todo empleado trabaja en el mismo departamento que el jefe del departamento" involucra `EMPLEADO` y `DEPARTAMENTO`. Si sólo ponés un trigger en `EMPLEADO`, alguien puede cambiar el jefe en `DEPARTAMENTO` y nadie lo controla. **Hay que poner triggers en todas las tablas cuyos cambios pueden violar la regla** y decidir evento, tiempo y granularidad de cada uno. [T10, pp. 18–19]

Método:

1. Escribí la restricción como "no existe violación".
2. Para cada tabla involucrada, preguntate: ¿un `INSERT` puede violarla? ¿Un `UPDATE` de qué columnas? ¿Un `DELETE`?
3. Un trigger `BEFORE` por cada operación crítica que busque la violación y haga `SIGNAL` (rechazo) o repare.

## 3. Procedimientos y funciones

### PostgreSQL: todo es función

En PostgreSQL **todo es función**; un "procedimiento" es una función que devuelve `void`. [T10, p. 6]

```sql
CREATE OR REPLACE FUNCTION sumador(un_numero INTEGER) RETURNS INTEGER AS $$
BEGIN
  RETURN un_numero + 1;
END; $$ LANGUAGE plpgsql;

SELECT sumador(19);   -- 20
```

[T10, p. 7] Declaraciones: `ALIAS FOR $1`, `CONSTANT`, `DEFAULT`, `%ROWTYPE` (variable con la forma de una fila) y `%TYPE` (con el tipo de una columna). [T10, p. 8] También puede **devolver una tabla** (`RETURNS TABLE(…)` + `RETURN QUERY` o `RETURN NEXT`) y usarse en el `FROM`. [T10, pp. 12–13]

### MySQL: procedimiento con validación (ejercicio de la cátedra, P09)

```sql
DELIMITER $$
CREATE PROCEDURE RegistrarEntrega(
  IN p_id_tp INT, IN p_legajo INT, IN p_fecha DATE, IN p_archivo_url VARCHAR(255))
BEGIN
  DECLARE v_fecha_entrega DATE;
  SELECT fecha_entrega INTO v_fecha_entrega FROM TrabajoPractico WHERE id_tp = p_id_tp;
  IF p_fecha <= v_fecha_entrega THEN
    INSERT INTO Entrega(id_tp, legajo_alumno, fecha, archivo_url)
    VALUES (p_id_tp, p_legajo, p_fecha, p_archivo_url);
  ELSE
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'La entrega fue realizada fuera de término.';
  END IF;
END $$
DELIMITER ;

CALL RegistrarEntrega(2, 1001, '2025-05-30', 'url_tp2_lucia.pdf');   -- se inserta
CALL RegistrarEntrega(2, 1002, '2025-06-02', 'url_tp2_juan.pdf');    -- error
```

[P09, pp. 1–2] Piezas: parámetros `IN`/`OUT`/`INOUT`, `DECLARE`, `SELECT … INTO`, `IF`, `SIGNAL`. `DELIMITER $$` es necesario en el cliente para que los `;` internos no corten la definición. Implementación completa: [SQL02](../../material/catedra/practica/recursos/p09-ejercicio-stored-procedure.sql).

### Trigger vs. procedimiento — pregunta del TP 7

¿Ambos mantienen la información actualizada **en todo momento**? **No**: el trigger se ejecuta solo en cada cambio; el procedimiento sólo cuando alguien lo llama. ¿Y los datos preexistentes? **Ninguno** de los dos los procesa al crearse: hay que cargar el estado inicial (p. ej. con un `INSERT … SELECT` o llamando una vez al procedimiento). [P07, p. 1; T09, p. 37]

## 4. Cursores

Un **cursor** recorre las filas de una consulta **secuencialmente, de a una, sin poder volver atrás**. [T10, p. 9]

Ciclo de vida: **DECLARE → OPEN → FETCH (en bucle) → CLOSE**. En PostgreSQL la variable `FOUND` dice si el `FETCH` trajo una fila. [T10, pp. 9–11]

```sql
-- MySQL: sumar horas por voluntario con un cursor (adaptación, ver SQL03)
DELIMITER $$
CREATE PROCEDURE total_horas()
BEGIN
  DECLARE fin INT DEFAULT 0;
  DECLARE v_horas INT;
  DECLARE total INT DEFAULT 0;
  DECLARE cur CURSOR FOR SELECT horas_aportadas FROM voluntario;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET fin = 1;   -- MySQL no tiene FOUND
  OPEN cur;
  bucle: LOOP
    FETCH cur INTO v_horas;
    IF fin = 1 THEN LEAVE bucle; END IF;
    SET total = total + COALESCE(v_horas, 0);
  END LOOP;
  CLOSE cur;
  SELECT total;
END $$
DELIMITER ;
```

Orden obligatorio en MySQL: variables → cursores → handlers. Adaptación de la cátedra del cursor de T10: [SQL03](../../material/catedra/practica/recursos/t10-cursor-postgresql-adaptado-mysql.sql).

> Ojo: casi todo lo que hace un cursor se puede hacer con un solo `SELECT` (aquí `SUM`). En el examen, usá cursores cuando el enunciado lo pida o cuando la lógica fila a fila no se pueda expresar en SQL.

---

## Errores típicos

- Decir que el default es `FOR EACH ROW`: en el estándar es **STATEMENT** (en MySQL sólo existe ROW).
- Usar `OLD` en un trigger de `INSERT` o `NEW` en uno de `DELETE`.
- Olvidar que el trigger AFTER de fila ve la tabla con la fila ya insertada.
- Poner triggers en una sola de las tablas de una restricción global.
- Creer que crear un trigger corrige los datos existentes.
- Usar `INSTEAD OF` en MySQL.

## Autoevaluación

1. ¿Qué componente de un trigger decide si se ejecuta una vez por fila o una vez por sentencia? ¿Cuál es el default del estándar?
2. Diseñá (en palabras) los triggers para "el total de una factura es la suma de sus renglones".
3. Un `UPDATE` afecta 0 filas. ¿Se ejecuta un trigger `AFTER UPDATE FOR EACH ROW`? ¿Y uno `FOR EACH STATEMENT`?
4. ¿Por qué es mejor un `CHECK` que un trigger para "el sueldo no puede ser negativo"?

<details><summary>Respuestas</summary>

1. La granularidad; `FOR EACH STATEMENT`.
2. Sobre `RENGLON`: AFTER INSERT (sumar al total de `NEW.nro_factura`), AFTER DELETE (restar del de `OLD.nro_factura`), AFTER UPDATE de cantidad, precio o factura (restar lo viejo de `OLD`, sumar lo nuevo a `NEW`).
3. El de fila no (no hay filas); el de sentencia sí, una vez.
4. Porque es una restricción de atributo expresable declarativamente; el `CHECK` también valida los datos existentes y no depende de que alguien recuerde los eventos. [T10, p. 14; T09, p. 37]
</details>

## Para practicar

- TP 7: [consigna](../../material/catedra/practica/tp-07-restricciones-avanzadas.pdf), [resolución](../../practica/tp-07/solucion.md), [triggers](../../practica/tp-07/triggers.sql).
- Ejercicio de stored procedures: [consigna](../../material/catedra/practica/p09-ejercicio-stored-procedure.pdf), [espacio de práctica](../../practica/ejercicio-stored-procedure/README.md).
- Página resumen: [SQL procedural](../temas/12-sql-procedural.md).
- Siguiente: [Apunte 09 — Seguridad](09-seguridad.md).
