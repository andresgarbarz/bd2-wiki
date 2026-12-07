# Apunte 10 — Transacciones y concurrencia

> **Al terminar vas a poder:** definir transacción y ACID, recorrer el diagrama de estados, reconocer en un cronograma las anomalías (race condition, dirty read, non-repeatable read, phantom read), elegir el nivel de aislamiento mínimo que las evita, y comparar bloqueos compartidos/exclusivos, control optimista y timestamps.
>
> **Fuentes:** T11 pp. 14–30. Preguntas de parcial: 2026-1Q 17 y 31.

---

## 1. Transacción

Una **transacción** es la **unidad lógica de procesamiento** de la base: un conjunto de operaciones que se tratan como un todo. Se delimita con *inicio* y *fin* de transacción. [T11, p. 14]

```sql
START TRANSACTION;        -- o BEGIN
UPDATE cuenta SET saldo = saldo - 100 WHERE id = 1;
UPDATE cuenta SET saldo = saldo + 100 WHERE id = 2;
COMMIT;                   -- o ROLLBACK para deshacer todo
```

Qué puede fallar en el medio: caída del sistema, error de la transacción o del sistema, excepciones detectadas por la propia transacción, el control de concurrencia (que la aborta), fallo de disco, catástrofes físicas. [T11, p. 15]

> En MySQL, sin `START TRANSACTION`, cada sentencia es su propia transacción (*autocommit*). Lo mismo en PostgreSQL. [T08, p. 1]

## 2. ACID

| Propiedad | Significa | Quién la garantiza |
|---|---|---|
| **Atomicidad** | **Todo o nada**: si una parte falla, no queda ningún cambio. | Recovery (undo) — [apunte 11](11-recovery-y-wal.md) |
| **Consistencia** | Lleva la base de un **estado válido a otro válido**; todo dato escrito cumple las reglas. | Restricciones + la lógica de la transacción |
| **Aislamiento** (*Isolation*) | La ejecución concurrente deja el mismo estado que si se hubieran ejecutado **una detrás de otra**. | Control de concurrencia |
| **Durabilidad** | Lo confirmado **persiste** aunque se corte la luz o caiga el sistema. | Recovery (WAL, redo) |

[T11, pp. 16–17]

## 3. Estados y operaciones

Estados: [T11, pp. 18, 20]

```text
                 ┌──────────────► Parcialmente confirmada ──────► Confirmada
   Activa ───────┤                        │
                 └──────────────► Fallida ◄┘ ─────────────────► Abortada
```

- **Activa:** mientras se ejecuta.
- **Parcialmente confirmada:** ejecutó la última instrucción, pero todavía no es definitiva (falta asegurar que se puede escribir).
- **Fallida:** se descubrió que no puede seguir.
- **Abortada:** se deshizo y la base volvió al estado anterior.
- **Confirmada:** terminó con éxito.

El [diagrama original](../../material/figuras/T11-p20-estados-transaccion.png) muestra las transiciones.

Operaciones: inicio de transacción, **leer/escribir**, fin de transacción (se chequea si se puede confirmar), **commit** (los cambios se pueden enviar con seguridad a la base) y **rollback/abortar** (se deshacen). [T11, p. 19]

## 4. ¿Por qué concurrencia?

Ejecutar una transacción por vez es simple pero ineficiente. La ejecución **concurrente** mejora: [T11, pp. 21–22]

- **Productividad:** CPU y disco trabajan en paralelo → más transacciones por unidad de tiempo.
- **Tiempo de espera:** una transacción corta no espera a que termine una larga; baja el tiempo medio de respuesta.

El precio: las transacciones pueden interferir. El **control de concurrencia** del SGBD controla esas interacciones para no romper la consistencia. [T11, p. 21]

## 5. Anomalías de concurrencia

Usamos **TX1** y **TX2** para dos transacciones.

| Anomalía | Qué pasa | Ejemplo |
|---|---|---|
| **Race condition** (actualización perdida) | El resultado depende del orden; una escritura pisa otra. | TX1 y TX2 leen saldo 100; TX1 escribe 150, TX2 escribe 80 → se pierde el +50. |
| **Dirty read** (lectura sucia) | TX1 lee un dato que TX2 modificó **sin confirmar**; TX2 hace rollback → TX1 leyó algo que nunca existió. | Un cliente ve un saldo actualizado que luego se revierte. |
| **Non-repeatable read** (lectura no repetible) | TX1 lee un dato; TX2 lo **modifica** y confirma; TX1 lo vuelve a leer y **cambió**. | TX1 lee el precio, TX2 lo cambia, TX1 relee otro precio. |
| **Phantom read** (lectura fantasma) | TX1 lee un **conjunto** de filas con una condición; TX2 **inserta o borra** filas que cumplen la condición; TX1 repite y aparecen/desaparecen filas. | TX1 cuenta registros, TX2 inserta uno, TX1 cuenta de nuevo y da distinto. |

[T11, pp. 23–24]

**Cómo distinguir non-repeatable de phantom:** si cambia el **valor de una fila que ya habías leído** (UPDATE) → non-repeatable. Si cambia **cuántas filas** devuelve la misma consulta (INSERT/DELETE) → phantom.

## 6. Niveles de aislamiento

De menor a mayor aislamiento: [T11, p. 28]

| Nivel | Dirty read | Non-repeatable read | Phantom read | Rendimiento |
|---|---|---|---|---|
| **READ UNCOMMITTED** | posible | posible | posible | el mayor |
| **READ COMMITTED** | **evita** | posible | posible | |
| **REPEATABLE READ** | evita | **evita** | posible | |
| **SERIALIZABLE** | evita | evita | **evita** | el menor |

Más aislamiento = menos anomalías pero **menos concurrencia**. Elegí el **mínimo** que evita la anomalía que te preocupa.

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;   -- MySQL: para la próxima transacción
START TRANSACTION;
…
COMMIT;
```

*En MySQL/InnoDB el default es REPEATABLE READ, y en la práctica evita muchos fantasmas con bloqueos de rango (next-key locks); PostgreSQL usa READ COMMITTED por defecto. Para el examen, respondé con la tabla del estándar.* (Complemento del agente.)

> **Ejercicio de parcial (2026-1Q, 17):** TX1 ejecuta dos veces la misma consulta y la segunda vez obtiene **más filas**, porque en el medio TX2 insertó y confirmó. I) ¿Qué anomalía es? **Phantom read.** II) ¿Qué nivel la evita? **SERIALIZABLE** (`SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;`). [Examen 2026-1Q](../../practica/examenes-anteriores/README.md)

## 7. Mecanismos de control de concurrencia

### Bloqueos (*locking*) — pesimista [T11, p. 25]

| Tipo | Permite | Bloquea |
|---|---|---|
| **Compartido (S, *shared*)** | que **varias** transacciones **lean** | que alguien **escriba** hasta que se libere |
| **Exclusivo (X)** | que **una sola** transacción **lea y escriba** | a todas las demás, **para leer y para escribir** |

Matriz de compatibilidad (complemento del agente): S con S → compatible; S con X, X con S, X con X → incompatibles (hay que esperar).

> **V/F de parcial (2026-1Q, 31):** la afirmación confundía los dos bloqueos → **Falso**. Recordá: compartido = muchos leen, nadie escribe; exclusivo = uno lee y escribe, nadie más hace nada.

Ejemplos de bloqueo explícito antes de actualizar: [T11, pp. 29–30]

```sql
-- PostgreSQL y MySQL
BEGIN;
SELECT * FROM productos WHERE id = 1 FOR UPDATE;   -- bloqueo exclusivo de la fila
UPDATE productos SET stock = stock - 1 WHERE id = 1;
COMMIT;
-- SQL Server: SELECT * FROM productos WITH (UPDLOCK);
```

(La diapositiva de p. 30 rotula el `FOR UPDATE` como "control de versiones", pero es un **bloqueo**.)

### Control optimista (versiones) [T11, p. 26]

**No bloquea.** Deja trabajar y, **antes de confirmar**, verifica si los datos cambiaron desde que los leyó; si cambiaron, hay **conflicto** y la transacción debe manejar el error (reintentar). Conviene cuando los conflictos son raros.

### Ordenamiento por timestamps [T11, p. 27]

Cada transacción recibe un **sello de tiempo** y las operaciones conflictivas se ejecutan **en el orden de los sellos**: si dos transacciones modifican el mismo registro, **gana la de timestamp más bajo** (la más vieja).

---

## Errores típicos

- Confundir phantom (filas nuevas/borradas) con non-repeatable (valor cambiado).
- Decir que READ COMMITTED evita las lecturas no repetibles.
- Invertir los bloqueos compartido y exclusivo.
- Pensar que la Consistencia la garantiza sólo el SGBD: también depende de que la transacción esté bien escrita.
- Creer que "parcialmente confirmada" = confirmada.

## Autoevaluación

1. TX2 actualiza un precio sin confirmar; TX1 lo lee; TX2 hace rollback. ¿Anomalía? ¿Nivel mínimo que la evita?
2. ¿Qué propiedad ACID garantiza que una transferencia no quede "a medias" tras un corte de luz? ¿Y que una transferencia confirmada no se pierda?
3. ¿Puede TX2 obtener un bloqueo compartido sobre una fila en la que TX1 tiene uno exclusivo?
4. ¿Cuándo conviene el control optimista?

<details><summary>Respuestas</summary>

1. Dirty read; READ COMMITTED.
2. Atomicidad; Durabilidad.
3. No: el exclusivo bloquea también las lecturas de otras transacciones.
4. Cuando los conflictos son poco frecuentes: evita el costo de bloquear, y sólo paga (reintentando) en los casos raros de conflicto.
</details>

## Para seguir

- Página resumen: [Seguridad y transacciones](../temas/13-seguridad-y-transacciones.md).
- Siguiente: [Apunte 11 — Recovery y WAL](11-recovery-y-wal.md).
