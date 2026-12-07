# Apunte 09 — Seguridad: usuarios, privilegios, roles y grafo de permisos

> **Al terminar vas a poder:** distinguir autenticación de autorización, escribir `CREATE USER`, `GRANT`, `REVOKE` y roles en MySQL, armar el **grafo de permisos** de una secuencia de `GRANT` con `WITH GRANT OPTION` y resolver qué conserva cada usuario después de un `REVOKE … CASCADE`. Este ejercicio está en **todos** los parciales anteriores.
>
> **Fuentes:** T11 pp. 1–13; práctica P08, P08A (TP 8), P14 p. 3.

---

## 1. Conceptos

La seguridad protege los datos contra **accesos no autorizados**, **destrucción o alteración malintencionadas** e **inconsistencias introducidas por accidente**. [T11, p. 2]

**Amenazas** — pérdida de: [T11, p. 3]

- **Integridad:** cambios no autorizados (intencionales o accidentales).
- **Disponibilidad:** el dato no está accesible para quien tiene derecho.
- **Confidencialidad:** lo lee quien no debe.

**Niveles** donde hay que defender: sistema de base de datos, sistema operativo, red, físico y humano. Basta que uno sea débil. [T11, p. 4]

| Concepto | Pregunta | Ejemplo |
|---|---|---|
| **Autenticación** | ¿**Quién** sos? | usuario + contraseña al conectarse |
| **Autorización** | ¿**Qué** podés hacer? | `SELECT` sobre `voluntario`, sí; `DELETE`, no |

[T11, p. 5] El **cifrado** protege datos confidenciales (tarjetas, contraseñas): quien accede sin clave no puede leerlos. [T11, p. 6]

MySQL ofrece: administración de cuentas, gestión de permisos y conexiones seguras (SSL). [T11, p. 7]

## 2. Usuarios en MySQL

Un usuario se define por **nombre + host** (desde dónde se conecta) y contraseña. El superusuario es `root`; se recomienda **no usarlo en aplicaciones**. [T11, pp. 8–9]

```sql
CREATE USER 'analista'@'localhost'     IDENTIFIED BY 'clave';  -- sólo desde la misma máquina
CREATE USER 'analista'@'192.168.1.100' IDENTIFIED BY 'clave';  -- sólo desde esa IP
CREATE USER 'analista'@'%'             IDENTIFIED BY 'clave';  -- desde cualquier IP
```

[T11, p. 9] Ojo: `'analista'@'localhost'` y `'analista'@'%'` son **dos cuentas distintas**.

## 3. GRANT y REVOKE

```sql
GRANT permisos ON base.tabla TO 'usuario'@'host' [WITH GRANT OPTION];
REVOKE permisos ON base.tabla FROM 'usuario'@'host';
```

[T11, pp. 10, 12] Permisos: `ALL`, `CREATE`, `DROP`, `DELETE`, `INSERT`, `SELECT`, `UPDATE`. **`WITH GRANT OPTION` (WGO)** permite al receptor **otorgar ese permiso a otros**. [T11, p. 10]

```sql
GRANT ALL ON midb.usuarios TO 'juan'@'%' WITH GRANT OPTION;
GRANT ALL ON midb.* TO 'admin'@'%';                 -- todas las tablas de midb
GRANT SELECT ON midb.log TO 'auditor'@'192.168.1.100';
GRANT SELECT, UPDATE (horas_aportadas) ON voluntarios.voluntario TO 'analista'@'localhost';  -- por columna
REVOKE ALL ON midb.* FROM 'admin'@'%';
SHOW GRANTS FOR 'analista'@'localhost';
```

[T11, p. 13] La diapositiva pide `FLUSH PRIVILEGES` después; en MySQL actual sólo hace falta si se editan las tablas de privilegios a mano (`GRANT`/`REVOKE` recargan solos). [T11, p. 12; ver [dudas](../dudas-y-conflictos.md)]

**Seguridad por vistas:** dar permiso sobre una **vista** (y no sobre la tabla) limita columnas o filas visibles. Ver [apunte 05](05-vistas.md). [T07, p. 18]

## 4. Roles

Un **rol** es un conjunto de permisos con nombre que se asigna a usuarios: cambiar el rol cambia a todos. [T11, p. 11]

```sql
CREATE USER 'dev1'@'localhost' IDENTIFIED BY 'dev1pass';
CREATE ROLE 'app_developer';
GRANT SELECT ON mydb.tabla TO 'app_developer';   -- permisos al rol
GRANT 'app_developer' TO 'dev1'@'localhost';     -- rol al usuario
SHOW GRANTS FOR 'dev1'@'localhost' USING 'app_developer';
DROP ROLE 'app_developer';                       -- los usuarios pierden esos permisos
```

[T11, p. 11] En MySQL, un rol otorgado no está activo hasta `SET ROLE` o `SET DEFAULT ROLE` (complemento del agente; ver [TP 8](../../practica/tp-08/solucion.md)).

## 5. El grafo de permisos — lo que se evalúa

Las diapositivas no desarrollan la teoría del grafo; la usan el TP 8, el ejemplo P08A y los parciales. *Las reglas siguientes son complemento del agente, consistentes con P08A y con la resolución de los parciales.*

### Reglas

1. **El dueño (owner)** de un objeto —quien lo creó— o el **administrador** tiene todos los permisos con WGO. Es la **raíz**.
2. **Sólo podés otorgar lo que tenés con WGO.** Si recibiste `SELECT` sin WGO, un `GRANT SELECT … TO otro` **falla**.
3. Podés otorgar **menos** de lo que tenés (algunas columnas de un `UPDATE`), nunca más.
4. Cada `GRANT` exitoso es una **arista** *otorgante → receptor* rotulada con el permiso (y "WGO" si corresponde).
5. **Un usuario conserva un permiso mientras exista al menos un camino desde la raíz hasta él** con ese permiso.
6. `REVOKE … CASCADE`: se borra la arista y **todo lo que quede sin camino**. `REVOKE … RESTRICT`: se **rechaza** si dejaría a alguien sin camino.
7. Un usuario sólo puede revocar lo que **él mismo** otorgó.

Ejemplo P08A: User 0 revoca a User 1 el `INSERT`; User 2 pierde el `INSERT` que le había dado User 1, pero **conserva** el `UPDATE` y el `DELETE` que recibió directamente de User 0. [P08A]

### Método para resolver un ejercicio

1. Dibujá un nodo por usuario; el administrador/owner arriba.
2. Procesá los `GRANT` **en orden**: para cada uno, verificá que el otorgante tenga el permiso **con WGO en ese momento**; si no, marcá **error** y no dibujes la arista.
3. Para cada `REVOKE`, borrá la arista indicada.
4. Desde la raíz, recorré: todo permiso al que no se llega por algún camino **se pierde** (y con él las aristas que salían de ese usuario por ese permiso).
5. Listá los permisos finales por usuario, indicando cuáles tienen WGO.

### Ejemplo resuelto (2023-2Q, ej. 6)

U0 es administrador. El enunciado original no está en el repositorio: la secuencia está **reconstruida a partir de tu respuesta** (se omite el paso c, en el que U0 sólo actualiza un dato):

| Paso | Sentencia | Efecto |
|---|---|---|
| a | U0: `GRANT SELECT ON es, esj TO U1` | U1 lee ES y ESJ (sin WGO). |
| b | U0: `GRANT INSERT, UPDATE ON empleado TO U1 WITH GRANT OPTION` | U1 inserta y actualiza EMPLEADO y puede otorgarlo. |
| d | U0: `GRANT SELECT ON empleado TO U1, U3 WITH GRANT OPTION` | U1 y U3 leen EMPLEADO con WGO. |
| e | U1: `GRANT SELECT ON empleado TO U2 WITH GRANT OPTION` | Válido: U1 tiene SELECT con WGO. |
| f | U2: `GRANT SELECT ON empleado TO U3` | Válido: U3 tiene ahora **dos caminos** (U0 y U2). |
| g | U0: `GRANT SELECT ON esj TO U3` | U3 lee ESJ. |
| h | U1: `REVOKE SELECT ON empleado FROM U2 CASCADE` | U2 pierde su único camino → pierde SELECT y su WGO. La arista U2 → U3 desaparece, pero **U3 conserva SELECT** por el camino directo desde U0. |

**Resultado final:** U1: SELECT, INSERT, UPDATE sobre EMPLEADO con WGO + SELECT sobre ES y ESJ. U2: nada. U3: SELECT sobre ESJ y SELECT sobre EMPLEADO con WGO. [Examen 2023-2Q](../../practica/examenes-anteriores/README.md)

Los parciales 2025-2Q (32) y 2026-1Q (16) repiten la estructura con otras tablas (`CLIENTE`, `INVESTIGADOR`) y agregan dos trampas:

- **`UPDATE` por columnas:** `GRANT UPDATE (id_invest, nombre)` sólo permite actualizar esas columnas.
- **Sentencia que falla:** un usuario que intenta otorgar o usar un permiso que no tiene (p. ej. `INSERT` sobre una tabla en la que sólo tiene `SELECT`) → la sentencia **falla** y hay que decirlo.

### Teoría vs. MySQL

| Aspecto | Teoría | MySQL |
|---|---|---|
| Owner | el creador | no existe; se simula con `GRANT ALL … WITH GRANT OPTION` |
| WGO | por permiso | un único flag por nivel (tabla, base) |
| `REVOKE … CASCADE` | propaga por el grafo | **no existe**: no guarda de quién recibió cada uno |

Por eso el TP 8 pide resolver la cascada **desde la teoría**. [P08, pp. 1–2; resolución en [TP 8](../../practica/tp-08/solucion.md)]

---

## Errores típicos

- Confundir autenticación y autorización.
- Dejar que un usuario otorgue un permiso que recibió **sin** WGO.
- Al revocar en cascada, borrar el permiso de alguien que tiene **otro camino** desde la raíz.
- Olvidar que la WGO es del permiso concreto: tener `SELECT` con WGO no deja otorgar `UPDATE`.
- Revocar "en nombre de otro": U0 no puede revocar una arista que otorgó U1 (salvo que cascadee desde una suya).

## Autoevaluación

1. A crea `usuario`. Ejecuta: `GRANT INSERT ON usuario TO B WITH GRANT OPTION; GRANT SELECT ON usuario TO B WITH GRANT OPTION; GRANT SELECT ON usuario TO C;` ¿Quién puede ejecutar `GRANT SELECT ON A.usuario TO D`?
2. Después, B ejecuta `GRANT INSERT ON usuario TO D;` y A ejecuta `REVOKE INSERT ON usuario FROM B CASCADE;`. ¿Qué conserva cada uno?
3. ¿Por qué MySQL no puede implementar `REVOKE … CASCADE`?

<details><summary>Respuestas</summary>

1. A (owner) y B (tiene SELECT con WGO). C no (sin WGO).
2. B pierde INSERT (conserva SELECT con WGO). D pierde INSERT (su único camino pasaba por B). C conserva SELECT.
3. Porque guarda los privilegios como un conjunto por usuario y objeto, sin registrar de quién recibió cada uno: no tiene el grafo para saber qué queda sin camino.
</details>

## Para practicar

- TP 8: [consigna](../../material/catedra/practica/tp-08-seguridad.pdf), [grafo de ejemplo P08A](../../material/catedra/practica/recursos/p08-ejemplo-grafo-permisos.png), [resolución](../../practica/tp-08/solucion.md).
- Roles y privilegios del tipo parcial (P14): [resolución](../../practica/parcial/solucion.md).
- [Parciales anteriores](../../practica/examenes-anteriores/README.md): 2023-2Q ej. 6; 2025-2Q 32; 2026-1Q 16.
- Página resumen: [Seguridad y transacciones](../temas/13-seguridad-y-transacciones.md).
- Siguiente: [Apunte 10 — Transacciones y concurrencia](10-transacciones-y-concurrencia.md).
