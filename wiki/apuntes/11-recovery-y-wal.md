# Apunte 11 — Recovery y Write-Ahead Logging (WAL)

> **Al terminar vas a poder:** explicar por qué el buffer pool pone en riesgo la atomicidad y la durabilidad, enunciar la regla de oro del WAL, describir un log record (LSN, PageLSN), recorrer las tres fases de ARIES (analysis, redo, undo) y comparar el recovery de PostgreSQL con el de MySQL/InnoDB (redo log, undo log, doublewrite, binlog).
>
> **Fuentes:** T12. Conecta con la durabilidad de Cassandra (commit log, [apunte 16](16-cassandra-arquitectura.md)).

---

## 1. El problema: el buffer pool

Escribir cada cambio directamente en disco sería carísimo. Por eso el motor modifica las páginas **en RAM** (el *buffer pool*) y las baja a disco **más tarde**. Las páginas modificadas que todavía no bajaron se llaman **dirty pages**. [T12, p. 3]

Eso amenaza dos propiedades ACID: [T12, p. 3]

- **Durabilidad:** si hubo `COMMIT`, el cambio tiene que sobrevivir a un crash **aunque la página todavía esté sólo en RAM**.
- **Atomicidad:** si la transacción **no** llegó a `COMMIT` pero algunas de sus páginas ya bajaron a disco, hay que poder **deshacerlas**.

La solución: un **log secuencial** (*append-only*, sólo se agrega al final), que es barato de escribir. Las páginas de datos bajan después, a su ritmo. [T12, p. 3]

## 2. La regla de oro del WAL

> **Antes de escribir a disco una página modificada, hay que escribir primero en el log, en disco, el registro que describe ese cambio.**
> **Y antes de confirmar un COMMIT al cliente, el log de esa transacción tiene que estar físicamente en disco (`fsync`).**

[T12, p. 4]

Secuencia de un cambio: [T12, p. 4]

1. **Modificar** la página en el buffer pool (RAM).
2. **Loguear:** generar el log record (LSN, página, valor viejo y nuevo).
3. **`fsync()`:** forzar el log record a disco.
4. **Confirmar** el `COMMIT` al cliente.

La página de datos puede bajar a disco cuando sea: si hay un crash, el log permite reconstruirla.

## 3. Anatomía de un log record

| Campo | Para qué |
|---|---|
| **LSN** (*Log Sequence Number*) | Identificador único y **creciente** del registro. |
| **TxID** | Qué transacción hizo el cambio. |
| **Página / offset** | Qué página y qué parte se modificó. |
| **Valor viejo** | Para hacer **undo** (rollback). |
| **Valor nuevo** | Para hacer **redo** tras un crash. |

Además, **cada página guarda su PageLSN**: el LSN del último cambio que ya tiene aplicado. Al recuperar, si `PageLSN ≥ LSN del registro`, ese cambio ya está en la página y **no hace falta rehacerlo**. [T12, p. 5]

## 4. ARIES

*Algorithm for Recovery and Isolation Exploiting Semantics*: la base, con variantes, de casi todos los motores. Tres fases al reiniciar después de un crash: [T12, p. 6]

| Fase | Qué hace |
|---|---|
| **1. Analysis** | Recorre el log **desde el último checkpoint** para reconstruir qué transacciones estaban **activas** y qué páginas estaban **sucias**. |
| **2. Redo** | **Rehace todos** los cambios logueados desde ese punto —**incluso los de transacciones que después abortaron**— hasta dejar la base en el estado exacto previo al crash ("repetir la historia"). |
| **3. Undo** | **Deshace** los cambios de las transacciones que **no habían hecho COMMIT**, usando los valores viejos del log. |

**Checkpoint:** cada tanto se fuerza a disco cierto estado del buffer pool y del log, para que al reiniciar no haya que analizar el log desde el principio de los tiempos. [T12, p. 6]

> Redo da **durabilidad** (lo confirmado vuelve); undo da **atomicidad** (lo no confirmado se va).

## 5. PostgreSQL: WAL nativo

- El log se llama directamente **WAL**: archivos de 16 MB en `pg_wal/` (antes `pg_xlog/`), cada registro con su LSN. Es **redo físico** de páginas. [T12, p. 8]
- **No tiene undo log separado:** gracias a **MVCC** (control de concurrencia multiversión), las versiones viejas de las filas **ya están en la tabla**. Abortar es simplemente no usar la versión nueva. [T12, p. 8]
- Al reiniciar: **sólo redo** desde el último checkpoint; no hay fase de undo explícita. [T12, p. 8]
- Parámetros: `wal_level` (cuánto se loguea), `checkpoint_timeout`, `synchronous_commit` (si el COMMIT espera el `fsync`). [T12, p. 8]

**El WAL sirve para más que recovery** — el mismo log se reutiliza para: [T12, p. 9]

- **Replicación streaming:** se envían los registros a réplicas, que los re-aplican (el mismo redo).
- **PITR** (*Point-In-Time Recovery*): backup base + archivo continuo del WAL → volver a cualquier instante.
- **Replicación lógica:** decodificar el WAL a nivel fila para otros sistemas.

Idea clave: recovery, replicación y PITR son **tres formas de reproducir la misma secuencia de cambios**. [T12, p. 9]

## 6. MySQL / InnoDB: varios logs, cada uno con su rol

| Mecanismo | Qué es | Para qué |
|---|---|---|
| **Redo log** (`ib_logfile` / `#innodb_redo`) | **El WAL** propiamente dicho: cambios físicos a páginas, en un buffer circular de tamaño fijo. | **Crash recovery** (redo). |
| **Undo log** | Valores **anteriores** de las filas. | **Rollback** y **snapshots MVCC** para lecturas consistentes. |
| **Doublewrite buffer** | Área auxiliar donde la página se escribe **antes** que en su lugar final. | Proteger contra **escrituras parciales de página** (*partial page writes*). |
| **Binary log (binlog)** | Log **lógico**, separado, a nivel fila. | **Replicación y PITR**. **No** es el mecanismo de crash recovery. |

[T12, p. 10]

InnoDB hace **checkpoint difuso** (*fuzzy*) en forma continua y al reiniciar aplica **ARIES completo**: analysis (último checkpoint), redo (con el redo log) y undo (de las no confirmadas, con el undo log). [T12, p. 11]

> **"Gotcha clásico de examen" según la cátedra: redo log ≠ binlog.** El redo log es el WAL físico de crash recovery; el binlog es lógico, para replicación y PITR. Para mantenerlos consistentes, InnoDB hace un **two-phase commit interno** entre ambos; PostgreSQL no lo necesita porque tiene un único WAL. [T12, p. 11]

## 7. Comparativa

| | PostgreSQL | MySQL / InnoDB |
|---|---|---|
| Log físico principal | WAL (`pg_wal/`) | Redo log (`ib_logfile`) |
| Deshacer transacciones abortadas | MVCC, sin undo log | Undo log dedicado |
| Log para replicación / PITR | El mismo WAL | Binlog (lógico, separado) |
| Protección contra escrituras parciales | `full_page_writes` | Doublewrite buffer |
| Algoritmo de recovery | Redo-only (variante gracias a MVCC) | ARIES completo |

[T12, p. 12]

## 8. Para llevarse (la cátedra lo resume así) [T12, p. 13]

1. **El log siempre va primero:** por eso el buffer pool puede ser volátil sin romper la durabilidad.
2. **Un log puede servir para todo:** PostgreSQL reutiliza el WAL para recovery, replicación y PITR.
3. **El undo no siempre es un log:** MVCC (PostgreSQL) y undo logs (InnoDB) son dos formas válidas de lograr atomicidad.

---

## Errores típicos

- Decir que el COMMIT espera a que se escriban las **páginas de datos**: espera al **log**.
- Creer que el redo sólo rehace transacciones confirmadas (ARIES rehace todo y después deshace).
- Confundir redo log con binlog.
- Decir que PostgreSQL tiene undo log.

## Autoevaluación

1. ¿Por qué escribir el log es más barato que escribir las páginas?
2. Una transacción hizo COMMIT, su página estaba en RAM y se cortó la luz. ¿Qué fase de ARIES la recupera y con qué dato del log?
3. Una transacción sin COMMIT ya había bajado una página a disco. ¿Qué fase la arregla y con qué dato?
4. ¿Para qué sirve el PageLSN?
5. ¿Qué log de InnoDB usarías para montar una réplica?

<details><summary>Respuestas</summary>

1. Porque es secuencial (sólo se agrega al final), mientras que las páginas están dispersas por el disco.
2. Redo, con el valor nuevo.
3. Undo, con el valor viejo.
4. Para saber si un cambio del log ya está aplicado en la página y evitar rehacerlo.
5. El binlog.
</details>

## Para seguir

- Página resumen: [Recovery y WAL](../temas/14-recovery-y-wal.md).
- Siguiente bloque, NoSQL: [Apunte 12 — NoSQL, CAP y persistencia políglota](12-nosql-cap-y-persistencia-poliglota.md).
