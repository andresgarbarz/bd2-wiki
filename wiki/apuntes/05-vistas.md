# Apunte 05 — Vistas

> **Al terminar vas a poder:** crear vistas (sobre tablas y sobre otras vistas), decidir si una vista es actualizable con la **propiedad de preservación de clave**, predecir qué pasa con `INSERT`/`UPDATE` según `WITH CHECK OPTION` `LOCAL` o `CASCADED`, explicar las vistas materializadas y los triggers `INSTEAD OF`. Vistas aparece en **todos** los parciales anteriores.
>
> **Fuentes:** T06, T07; práctica P04 (TP 4), P14.

---

## 1. Qué es una vista

- Es una **relación derivada** de una o más tablas y/o vistas, definida **dándole nombre a una consulta**. [T06, p. 3]
- Es una **tabla virtual**: habitualmente **no guarda datos**; las filas se generan al consultarla. [T06, p. 3; T06, p. 8]
- Forma parte del **esquema externo** (el nivel de vistas del [apunte 01](01-fundamentos-sgbd.md)): muestra a un grupo de usuarios la parte de la base que le interesa y oculta el resto. [T06, p. 2]
- Se consulta como cualquier tabla. Actualizarla tiene condiciones. [T06, p. 3]

```sql
CREATE VIEW nom_vista [(col_1, …, col_n)]
AS consulta
[WITH [CASCADED | LOCAL] CHECK OPTION];
```

[T06, p. 4] Si no listás columnas, toman los nombres del `SELECT`; si dos columnas de tablas distintas se llaman igual, hay que renombrarlas. [T06, p. 4]

```sql
CREATE VIEW prov_comp AS                       -- desde una tabla
SELECT id_proveedor, nombre, ciudad FROM proveedor WHERE rubro = 'Computadoras';

CREATE VIEW prov_comp_tandil AS                -- desde otra vista
SELECT * FROM prov_comp WHERE ciudad = 'Tandil';

CREATE VIEW prov_envios_tandil AS              -- desde un ensamble
SELECT p.id_proveedor, p.nombre, e.id_articulo
FROM proveedor p JOIN envio e ON p.id_proveedor = e.id_proveedor
WHERE p.rubro = 'Computadoras' AND p.ciudad = 'Tandil';
```

[T06, pp. 5–6] Se borra con `DROP VIEW nom [RESTRICT | CASCADE]` (RESTRICT por defecto: rechaza si algo depende de la vista). [T06, p. 7]

## 2. Ventajas y desventajas

**Ventajas** [T07, p. 18]

- Simplifican lo que ve el usuario.
- Muestran datos distintos a usuarios distintos sobre la misma base.
- Guardan consultas complejas o frecuentes.
- Dan **independencia de datos** (ocultan cambios en las tablas base).
- **Seguridad:** se otorgan privilegios sobre la vista y no sobre la tabla. Por columnas (ocultar antecedentes penales) o por filas (ocultar películas no aptas). Ver [apunte 09](09-seguridad.md).

**Desventajas** [T07, p. 19]

- La actualización a través de vistas está restringida.
- Rendimiento: cada acceso re-ejecuta la consulta (¿conviene materializar?).
- Si se materializa, hay que sincronizar y se duplican datos.
- Cambios en las tablas base (agregar columnas) no se reflejan hasta recrear la vista.

## 3. Actualizaciones en dos sentidos

**Tabla base → vista:** siempre automático. La vista no tiene copia, así que al consultarla se recalcula (o, si es materializada, se mantiene incrementalmente). [T06, p. 8]

**Vista → tabla base:** el problema. Un `INSERT`/`UPDATE`/`DELETE` sobre la vista tiene que traducirse **sin ambigüedad** a las tablas base. ¿Cómo propagar un cambio sobre un campo derivado, una suma, un `DISTINCT` o una fila que no conserva la clave? A veces no hay una única traducción. [T06, pp. 9–10]

Si hay vistas sobre vistas (T → V1 → V2 → … → Vn), **Vi es actualizable sólo si Vi−1 lo es**. [T06, p. 10]

## 4. Propiedad de preservación de clave

Es **la condición** de actualizabilidad: [T06, p. 11]

- La actualización debe ser **una sola, del mismo tipo**, sobre la tabla base **cuya clave "heredó" la vista**.
- Se cumple si **cada fila de esa tabla aparece como máximo una vez en la vista**.
  - Vista de una tabla: la clave de la vista es la de la tabla.
  - Vista de ensamble: la clave de la vista es la de **alguna** de las tablas.
- **Es estructural, no depende de los datos actuales.** Aunque hoy haya un solo empleado por departamento, eso no convierte a `DEPARTAMENTO` en la tabla que preserva la clave. [T06, p. 11; T07, p. 6]
- En una cadena de vistas, basta que una no preserve la clave para que la propiedad se pierda. [T06, p. 11]

(Oracle la llamó *key-preserved*; cada SGBD la interpreta a su manera.) [T06, p. 11]

### Vistas de una tabla (σ-π) actualizables según el estándar [T06, p. 12]

Una vista sobre una tabla (o vista actualizable) es actualizable si:

1. **Conserva todas las columnas de la clave primaria.**
2. **No tiene funciones de agregación ni información derivada.**
3. **No tiene `DISTINCT`.**
4. **No tiene subconsultas en el `SELECT`.**

Se llaman **σ-π** (sólo selección de filas y proyección de columnas). Igual, la operación falla si viola una restricción de la tabla base (p. ej. una columna `NOT NULL` sin default que la vista no muestra → el `INSERT` falla). [T06, p. 12]

Ejemplos [T06, p. 13]:

| Vista | ¿Actualizable? | Por qué |
|---|---|---|
| `PROV_TANDIL(id_proveedor, nombre)` con `WHERE ciudad='Tandil'` | Sí | σ-π con la PK |
| `PROV_COMP(nombre, ciudad)` | No (estándar) | no conserva `id_proveedor` |
| `TOTAL_ARTICULO(articulo, total)` con `SUM … GROUP BY` | No | agregación: una fila de la vista resume muchas |

### Vistas de ensamble (σ-π-⋈) [T07, pp. 4–8]

Según SQL:1999, una vista de varias tablas **sólo puede modificar una**: la que **preserva la clave**. No puede usar `UNION`, `INTERSECT` ni `EXCEPT`. Los ensambles deben ser por pares FK → PK.

¿Cuál preserva la clave? Depende de dónde está la FK: [T07, p. 5]

| Caso | Dónde está la FK | Origen | Tabla que preserva la clave | Ejemplo de T07 |
|---|---|---|---|---|
| (1) FK = clave | la FK es toda la PK | jerarquía tipo-subtipo | el **subtipo** | `ING_TANDIL`: `INGENIERO ⋈ EMPLEADO` → clave `I.id_empleado` |
| (2) FK en atributos no clave | la FK no toca la PK | relaciones 1:1, N:1 | la del lado **N** (la que tiene la FK) | `EMPL_SISTEMAS`: `EMPLEADO ⋈ DEPARTAMENTO` → clave `E.id_empleado` |
| (3) FK ⊂ clave | la FK es parte de la PK | N:N, ternarias, débiles | la **tabla de la relación** | `EMPL_PROY`: `TRABAJA ⋈ EMPLEADO` → clave `(T.id_empleado, T.id_proyecto)` |

[T07, pp. 6–8] Regla mnemotécnica: **preserva la clave la tabla "más específica"**, la que tiene la FK. La tabla referenciada (el "padre") aparece repetida (un departamento se repite por cada empleado) o tiene un dominio más amplio (hay empleados que no son ingenieros).

### En MySQL [T07, pp. 13–16]

MySQL declara **no actualizable** una vista con: agregaciones, `DISTINCT`, `GROUP BY`, `HAVING`, `UNION [ALL]`, subconsultas en el `SELECT`, referencias a vistas no actualizables, subconsultas en el `WHERE` que referencian una tabla del `FROM`, sólo literales, `ALGORITHM = TEMPTABLE`, y algunas variantes de joins. [T07, p. 13]

Pero con joins **depende de la operación** (capturas de pp. 14–16): un `UPDATE` que toca columnas de una sola tabla base puede funcionar; un `INSERT` sólo si va a una tabla; un `DELETE` sobre una vista de ensamble se rechaza. **Justificá cada operación por separado.**

> **Para el examen** respondé con la regla del estándar: "No es actualizable porque [tiene agregación / DISTINCT / no conserva la PK / …]; cada fila de la vista no se corresponde con una única fila de la tabla base."

## 5. Migración de tuplas y WITH CHECK OPTION

Problema: [T06, p. 14]

```sql
CREATE VIEW prov_tandil AS SELECT * FROM proveedor WHERE ciudad = 'Tandil';
UPDATE prov_tandil SET ciudad = 'Azul';
```

Se actualiza la tabla, pero las filas **dejan de cumplir el `WHERE`** y desaparecen de la vista: **migración de tuplas**.

**Solución: `WITH CHECK OPTION` (WCO).** Con WCO, un `INSERT` o `UPDATE` hecho **a través de la vista** se **rechaza** si la fila resultante no cumple la condición de la vista. [T06, p. 15]

- **CASCADED** (por defecto): se chequea contra la condición de esta vista **y de todas las vistas subyacentes**.
- **LOCAL**: se chequea sólo contra la condición **de esta vista** (y las vistas inferiores que tengan su propio WCO).
- Sólo para vistas automáticamente actualizables. Date recomienda usar WCO y critica LOCAL. [T06, p. 15]

> *Matiz MySQL (complemento del agente):* con `LOCAL`, MySQL igual verifica las condiciones de las vistas inferiores **que tengan su propio** `CHECK OPTION`; lo que no hace es verificar las inferiores **sin** WCO. Detalle en [dudas](../dudas-y-conflictos.md).

### Ejemplo de clase, resuelto [T06, pp. 16–17]

```sql
CREATE VIEW envios500 AS SELECT * FROM envio WHERE cantidad >= 500;
```

| Operación | Sin WCO | Con WCO |
|---|---|---|
| `INSERT … ('PR1','A1',500)` | se inserta y se ve | se inserta y se ve |
| `INSERT … ('PR2','A2',300)` | se inserta en `ENVIO` pero **no se ve** en la vista | **rechazado** (300 < 500) |
| `UPDATE … SET cantidad=100 WHERE id_proveedor='PR1'` | se actualiza; la fila **migra** (desaparece) | **rechazado** |

Ahora una vista sobre otra:

```sql
CREATE VIEW envios500_999 AS SELECT * FROM envios500 WHERE cantidad < 1000 WITH ??? CHECK OPTION;
UPDATE envios500_999 SET cantidad = 300 WHERE id_proveedor = 'PR1' AND id_articulo = 'A1';
```

- **CASCADED:** 300 < 1000 cumple la propia, pero 300 ≥ 500 **no** cumple la de `envios500` → **rechazado**.
- **LOCAL:** sólo chequea `cantidad < 1000` → **se ejecuta**; la fila desaparece de ambas vistas (y `envios500` no tiene WCO propio).

> **Ejercicio de parcial (2023-2Q, ej. 5):** "Explique la diferencia de usar WITH CHECK OPTION y no usarla, con un ejemplo." Respuesta: con WCO, todo `INSERT`/`UPDATE` a través de la vista que deje la fila fuera del `WHERE` se rechaza; sin WCO se ejecuta, la fila queda en la tabla base pero no se ve en la vista. Si la fila cumple el `WHERE`, el efecto es el mismo con o sin WCO. Ejemplo: vista de jugadores con más de 100 goles; insertar uno con 8 goles. [Examen 2023-2Q](../../practica/examenes-anteriores/README.md)

> **Ejercicio de parcial (sin fecha, ej. 1):** cadena `movimiento` (tabla) ← `MovimientoUSDT` (vista sin WCO) ← vista con `LOCAL CHECK OPTION`. Una inserción que cumple la condición de la vista superior pero no la de `MovimientoUSDT` **se inserta** en la tabla y no aparece en las vistas, porque LOCAL no chequea la vista inferior y esta no tiene WCO propio. Las que violan un `CHECK` de la **tabla** se rechazan siempre: esa restricción no depende de la vista.

## 6. Actualizar vistas no actualizables: triggers INSTEAD OF

Si la vista no es automáticamente actualizable, se puede definir un **trigger `INSTEAD OF`** que **intercepta** la operación y ejecuta, en su lugar, lo que el diseñador decida, de forma invisible para el usuario. Por defecto son `FOR EACH ROW`. **La responsabilidad de que la semántica sea correcta es de quien lo escribe.** [T07, p. 11]

```sql
-- Sintaxis estándar (T07, p. 12). MySQL NO soporta INSTEAD OF.
CREATE TRIGGER insert_info_tutores
INSTEAD OF INSERT ON info_tutores          -- vista Alumno ⋈ Profesor
FOR EACH ROW
BEGIN
  IF NOT EXISTS (SELECT * FROM alumno WHERE nro_al = :new.nro_al)
    THEN INSERT INTO alumno VALUES (:new.nro_al, :new.nom_al, :new.id_tutor);
    ELSE UPDATE alumno SET id_tutor = :new.id_tutor WHERE nro_al = :new.nro_al;
  END IF;
  IF NOT EXISTS (SELECT * FROM profesor WHERE id_prof = :new.id_tutor)
    THEN INSERT INTO profesor VALUES (:new.id_tutor, :new.nom_tut);
    ELSE UPDATE profesor SET nombre = :new.nom_tut WHERE id_prof = :new.id_tutor;
  END IF;
END;
```

[T07, pp. 11–12] Habría que definir triggers análogos para `UPDATE` y `DELETE`. En PostgreSQL se implementa con una función de trigger. Más sobre triggers en el [apunte 08](08-triggers-y-sql-procedural.md).

## 7. Vistas materializadas

Cuando el rendimiento no alcanza, la vista se **materializa**: el SGBD **calcula y guarda físicamente** el resultado, como una tabla. [T07, p. 17]

- Se puede consultar como una tabla **e incluso indexar**.
- **Costo:** duplicación de datos y necesidad de **sincronizar** con las tablas base.
- Decisiones: ¿qué materializar? ¿Refrescar regenerando o incrementalmente? ¿Inmediatamente, periódicamente o a pedido? [T07, p. 17]

```sql
-- PostgreSQL
CREATE MATERIALIZED VIEW alumnos_2017 AS
SELECT * FROM alumno WHERE anio_ingreso = 2017
WITH DATA;          -- WITH NO DATA: crea la estructura sin cargarla
```

[T07, p. 21] **MySQL no tiene vistas materializadas nativas** (se simulan con una tabla + triggers o eventos). [Página resumen de dialectos](../temas/08-dialectos-sql.md)

> **Pregunta V/F de parcial (2025-2Q):** sobre vistas materializadas vs. comunes. Recordá: la común re-ejecuta el `SELECT` en cada uso; la materializada lee un resultado ya calculado (mejor rendimiento, admite índices) a costa de **poder quedar desactualizada** y ocupar espacio.

---

## Errores típicos

- Decir que una vista "guarda los datos" (sólo la materializada).
- Decidir la actualizabilidad mirando los datos actuales (es estructural).
- En un ensamble, elegir como tabla que preserva la clave la referenciada (el "padre").
- Confundir LOCAL y CASCADED: CASCADED es el **más estricto** y es el **default**.
- Creer que WCO afecta al `DELETE`: sólo controla `INSERT` y `UPDATE` (un `DELETE` no puede hacer migrar filas).
- Responder "es actualizable" sin dar el motivo estructural.

## Autoevaluación

1. ¿Es actualizable `CREATE VIEW v AS SELECT DISTINCT ciudad FROM proveedor;`? ¿Por qué?
2. `CREATE VIEW v AS SELECT e.id_emp, e.nombre, d.nombre AS depto FROM empleado e JOIN departamento d ON e.id_depto = d.id_depto;` ¿Qué tabla preserva la clave? ¿Se podría modificar `depto` vía la vista según el estándar?
3. Con `v1 = SELECT * FROM t WHERE x > 10` (sin WCO) y `v2 = SELECT * FROM v1 WHERE x < 20 WITH LOCAL CHECK OPTION`: ¿qué pasa con `INSERT INTO v2 … x = 5`? ¿Y con CASCADED?
4. Nombrá dos ventajas y dos desventajas de una vista materializada.

<details><summary>Respuestas</summary>

1. No: tiene `DISTINCT` (y no conserva la PK); una fila de la vista corresponde a muchas filas de la tabla.
2. `EMPLEADO` (caso 2, la FK está en el lado N). No: `depto` viene de `DEPARTAMENTO`, que no preserva la clave.
3. LOCAL: 5 < 20 cumple → se inserta en `t`, pero no se ve en ninguna vista. CASCADED: 5 > 10 no cumple → rechazado.
4. Ventajas: respuesta rápida; se puede indexar. Desventajas: duplicación de datos; puede quedar desactualizada y hay que sincronizarla.
</details>

## Para practicar

- TP 4: [consigna](../../material/catedra/practica/tp-04-vistas.pdf), [esquema de envíos](../../material/figuras/P04-p1-esquema-envios.png), [tu resolución](../../practica/tp-04/solucion.md).
- Ejercicio de investigadores con vistas (P14): [resolución](../../practica/parcial/solucion.md).
- [Parciales anteriores](../../practica/examenes-anteriores/README.md): 2023-2Q ej. 4 b y 5; sin fecha ej. 1; 2025-2Q 11 y 27; 2026-1Q 18.
- Página resumen: [Vistas](../temas/09-vistas.md).
- Siguiente: [Apunte 06 — Planes de ejecución e índices](06-planes-de-ejecucion-e-indices.md).
