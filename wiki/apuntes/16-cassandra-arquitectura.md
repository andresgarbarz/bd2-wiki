# Apunte 16 — Cassandra: arquitectura, escritura, lectura, borrado y consistencia

> **Al terminar vas a poder:** explicar la arquitectura peer-to-peer (anillo, tokens, coordinador, gossip, data centers), recorrer una escritura (commit log → memtable → SSTable → compactación), explicar por qué escribir es barato y leer es caro, qué es un tombstone y por qué existe el período de gracia, cómo funciona un Bloom filter, y calcular `QUORUM` y decidir si una combinación de niveles de consistencia garantiza leer lo último (`R + W > RF`), incluido el mecanismo DIGEST y el read repair.
>
> **Fuentes:** T16 pp. 11–49; C04; C05. Preguntas de parcial: 2025-2Q 8 y 26; 2026-1Q 11 y 30; sin fecha ej. 7 y 8. Ejercicios adicionales resueltos: arquitectura, escritura, borrado, configuración y Bloom filters.

---

## 1. Arquitectura peer-to-peer

- **No hay maestro ni nodos "principales":** todos los nodos cumplen el mismo rol. Eso elimina el **punto único de falla**. [T16, pp. 12, 26]
- Los datos se reparten en un **anillo** (*ring*): a cada fila se le calcula un **token** con una función hash de su partition key, y cada nodo es responsable de un rango de tokens (de −2⁶³ a 2⁶³). [T16, pp. 12, 24, 44]
- **Particionadores** que menciona la clase: `RandomPartitioner` (hash; reparte uniforme) y `OrderPreservingPartitioner` (mantiene el orden de las claves). [T16, p. 60] *Complemento del agente:* el actual por defecto es `Murmur3Partitioner`, también por hash.
- **Coordinador:** el nodo al que se conecta el cliente **coordina esa operación**: determina qué nodos tienen las réplicas, les reenvía el pedido, espera las respuestas que exige el nivel de consistencia y contesta al cliente. **Cualquier nodo puede serlo**, y lo es sólo para ese pedido (el driver decide a cuál conectarse). [T16, pp. 12, 26, 37; [figura](../../material/figuras/T16-p25-coordinador-replicas.png)]
- **Gossip ("chisme"):** protocolo en segundo plano por el que los nodos se cuentan periódicamente lo que saben (quién está vivo, qué rango guarda cada uno) y detectan nodos caídos, como se propaga una epidemia: el vecino le informa al vecino. [T16, p. 28]
- **Data centers:** agrupación lógica de nodos para tener los datos cerca del usuario, separar cargas (análisis vs. tiempo real) y sobrevivir a la caída de un sitio entero. [T16, pp. 12, 29]

> **Ejercicio adicional (tu respuesta, correcta):** "¿Hay un nodo maestro?" → No; el rol de coordinador se asume por pedido. "¿Ventajas de varios data centers?" → leer y escribir contra el más cercano (menos latencia) y seguir funcionando si cae uno entero.

## 2. Replicación

- El **keyspace** define el **factor de replicación (RF)**: cuántas copias de cada dato hay. RF = 3 → cada partición vive en 3 nodos distintos. [T16, p. 59]
- `SimpleStrategy` (un data center) o `NetworkTopologyStrategy` (varios; RF por data center). [T16, p. 59]
- Si un nodo se cae, sus réplicas responden. [T16, p. 44]

```sql
CREATE KEYSPACE sensores
  WITH REPLICATION = {'class': 'SimpleStrategy', 'replication_factor': 3};
```

**No confundir:** el **RF** dice **cuántas copias existen**; el **nivel de consistencia (CL)** dice **cuántas réplicas tienen que responder** a una operación para darla por exitosa. La escritura se manda a **todas** las réplicas igual; el CL sólo decide cuántas confirmaciones espera el coordinador. [T16, pp. 36, 44]

## 3. Camino de una escritura en un nodo

[T16, pp. 30–34; [figura](../../material/figuras/T16-p31-escritura-local.png)]

1. **Commit log** (disco, secuencial): se registra **toda** escritura → **durabilidad**. Si el nodo se cae, al volver **se relee el commit log** para reconstruir lo que estaba sólo en memoria. Es el WAL de Cassandra ([apunte 11](11-recovery-y-wal.md)).
2. **Memtable** (memoria): estructura por familia de columnas donde se guarda la escritura. Con el commit log y la memtable escritos, **la escritura ya es exitosa**. [T16, p. 37]
3. **Flush:** cuando la memtable se llena, se **vuelca entera a una SSTable** en disco y se libera la memoria.
4. **SSTable** (*Sorted String Table*): archivo en disco **inmutable**: nunca se modifica después de escrito. Una actualización o un borrado se escriben como dato nuevo (con timestamp más reciente) y terminan en **otra** SSTable.
5. **Compactación** (periódica): **fusiona varias SSTables en menos**, quedándose con la versión más nueva de cada dato y descartando las viejas → lecturas más eficientes.

| Componente | Dónde vive | Para qué |
|---|---|---|
| **Commit log** | Disco | Durabilidad / recuperación ante fallos |
| **Memtable** | Memoria | Acumular escrituras y responder rápido |
| **SSTable** | Disco | Almacenamiento definitivo, inmutable |

> **Parcial (2025-2Q, 8; 2026-1Q, 11; sin fecha, ej. 7):** te dan descripciones o un dibujo de un nodo con memoria y disco y tenés que ubicar/identificar **Commit log** (disco), **Memtable** (memoria) y **SSTable** (disco). Leé con cuidado el orden en que vienen las descripciones: tus respuestas fueron "SStable, Memtable, Commit Log" y "SStable, Commit Log, Memtable", que corresponden a enunciados con orden distinto.

### ¿Por qué escribir es barato y leer es caro?

- **Escribir** = agregar al final del commit log + meter el dato en memoria. No hay que buscar la versión anterior ni reescribir archivos. [T16, p. 32]
- **Leer**: el dato de una partición puede estar **repartido entre la memtable y varias SSTables** (por la inmutabilidad). Hay que mirar todas y quedarse con el **timestamp más nuevo**. Si no hubo compactación reciente, es lento. [T16, pp. 33, 40]

## 4. Borrado: tombstones y período de gracia

[T16, pp. 38–39]

- Como las SSTables son inmutables, **borrar no borra**: se escribe una **marca de borrado (tombstone)** con su timestamp, que sigue el mismo camino que una escritura (commit log → memtable → SSTable). Al leer, si el tombstone es más nuevo que el dato, la fila no se devuelve.
- Los datos marcados se eliminan **definitivamente en la compactación**.
- **Período de gracia** (`gc_grace_seconds`, 10 días por defecto — complemento del agente): el tombstone **no se puede descartar** antes, porque es el único aviso del borrado para una réplica que estaba **caída**. Si esa réplica vuelve después de que los demás ya tiraron el tombstone, **"resucita" el dato borrado**. Por eso se recomienda correr `repair` periódicamente. [T16, pp. 39, 47]
- **Fecha de caducidad (TTL):** un dato puede vencer y Cassandra lo marca como eliminado. (T16 lo llama "LLTS", probable errata; ver [dudas](../dudas-y-conflictos.md).)

## 5. Bloom filters

**Problema:** en una lectura por partition key, Cassandra tendría que abrir cada SSTable para ver si la clave está. **Solución:** cada SSTable tiene un Bloom filter que **descarta rápido** las que seguro no la tienen. [C04, pp. 1–2]

**Cómo funciona:** un vector de bits (todo en 0) y varias funciones hash. [C04, pp. 3–6]

- **Insertar** "Juan": los hashes dan 2, 5 y 8 → se ponen esos bits en 1. [[figura](../../material/figuras/C04-p4-insertar-juan.png)]
- **Consultar** "Pedro": los hashes dan 2, 4 y 8; el bit 4 está en 0 → **Pedro definitivamente no está**. [[figura](../../material/figuras/C04-p5-consultar-pedro.png)]
- Si todos los bits consultados están en 1 → **"puede estar"** (otros elementos pudieron haberlos encendido) → hay que ir a la SSTable a confirmar.

| El filtro dice | ¿Está realmente? | Nombre |
|---|---|---|
| No está | No | Correcto: se descarta la SSTable |
| No está | Sí | **Falso negativo: imposible** |
| Puede estar | Sí | Correcto: se lee y se encuentra |
| Puede estar | No | **Falso positivo: posible** (una lectura de más) |

[C04, p. 6; [figura](../../material/figuras/C04-p6-falso-positivo.png)]

En el ejemplo de cinco SSTables, el filtro descarta la 1, la 2 y la 4, y sólo se leen la 3 y la 5. **Más memoria para el filtro → menos falsos positivos.** [C04, p. 7; [figura](../../material/figuras/C04-p7-descartar-sstables.png)]

> **Ejercicio adicional (V/F, tus respuestas correctas):** "Si el filtro dice que no está, la SSTable no se abre" → **V**. "Si dice que está, el dato seguro está" → **F** (puede haber falsos positivos). "Sirve para tocar menos disco en las lecturas" → **V**.

T16 p. 30 lo llama "un tipo especial de caché": es impreciso; no guarda datos, sólo responde "no está / puede estar".

## 6. Niveles de consistencia (consistency level)

El CL se elige **por operación** (lectura o escritura), incluso por query: [T16, pp. 11, 44–46; tablas: [lecturas](../../material/figuras/T16-p45-consistencia-lecturas.png), [escrituras](../../material/figuras/T16-p46-consistencia-escrituras.png)]

| Nivel | Réplicas que deben responder |
|---|---|
| `ONE` / `TWO` / `THREE` | 1 / 2 / 3 |
| `QUORUM` | **mayoría** de las réplicas (de todos los data centers) |
| `LOCAL_QUORUM` | mayoría en el data center del coordinador |
| `EACH_QUORUM` | mayoría en **cada** data center |
| `ALL` | todas |
| `ANY` (sólo escritura) | cualquier nodo, aunque sea guardando un *hint* |

### La fórmula de QUORUM

La cátedra la escribe `Quorum = (sum_of_replication_factors / 2) + 1` [T16, p. 45]. Como es una cantidad de nodos, la división es **entera**:

> **QUORUM = ⌊RF / 2⌋ + 1**

| RF | QUORUM | Fallas que tolera |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 6 | 4 | 2 |

> **Corrección de tu parcial (2025-2Q, 26):** respondiste `QUORUM = (RF/2) + 1`. Con RF = 3 eso da 2,5: escribí siempre **`floor(RF/2) + 1`** (división entera). En el parcial 2026-1Q ya lo usaste bien.

### ¿Cuándo leo siempre lo último? `R + W > RF`

Si **R** (réplicas que responden la lectura) más **W** (réplicas que confirmaron la escritura) **supera RF**, los dos conjuntos **se solapan en al menos una réplica**, que tiene el dato nuevo; como se elige el timestamp más reciente, la lectura devuelve lo último (*consistencia fuerte*). *(Complemento del agente: la desigualdad no está en las diapositivas, pero es la justificación estándar y la usaste en tus respuestas.)*

| RF | W | R | R + W > RF | ¿Fuerte? |
|---|---|---|---|---|
| 3 | `QUORUM` = 2 | `QUORUM` = 2 | 4 > 3 | Sí |
| 3 | `ONE` = 1 | `ONE` = 1 | 2 > 3 no | No (eventual) |
| 3 | `ALL` = 3 | `ONE` = 1 | 4 > 3 | Sí, pero una escritura falla si cae un nodo |
| 5 | `QUORUM` = 3 | `QUORUM` = 3 | 6 > 5 | Sí |

**Trade-off:** `ONE` = menos latencia y más disponibilidad, pero se puede leer un dato viejo. `QUORUM` = consistencia, más latencia, y **falla** si no hay mayoría viva. Un nodo caído con RF = 3 **no** impide operar con `ONE` ni con `QUORUM`; sí con `ALL`.

> **Parcial (2026-1Q, 30) — RF = 5, escritura y lectura en QUORUM (tu respuesta, correcta):**
> a) QUORUM = ⌊5/2⌋ + 1 = **3** nodos, para escritura y lectura.
> b) **Sí** hay consistencia fuerte: 3 + 3 = 6 > 5.
> c) La escritura confirmada dejó el dato nuevo en al menos 3 nodos → como mucho 2 desactualizados. La lectura consulta 3 → **al menos uno** tiene el timestamp más reciente, y Cassandra se queda con ese.
> d) Las réplicas viejas se corrigen con **read repair**: al detectar timestamps distintos, se les escribe el valor más reciente.

> **Parcial (sin fecha, ej. 8b):** "El nivel de consistencia es fijo para todo el cluster" → **Falso**, se define por query.

## 7. Lectura: direct read, digest y read repair

En cada nodo: primero la **memtable**; si falta algo, las **SSTables** (con ayuda de los Bloom filters). [T16, p. 40] Entre nodos, la cátedra distingue tres mecanismos: [T16, pp. 41–42]

1. **Direct read request:** el coordinador le pide **el dato completo** a una réplica.
2. **Digest request:** a las otras réplicas (tantas como pida el CL) les pide sólo un **resumen (hash)** del dato y lo compara con el de la lectura directa.
3. **(Background) read repair:** si hay diferencias, las réplicas con **timestamp más antiguo** se sobrescriben con el dato más actual.

Ejemplo de la cátedra (RF = 3): [C05; [recurso](../../material/catedra/teoria/recursos/c05-cassandra-digest.png)]

| Réplica | Timestamp |
|---|---|
| A | 10:00 |
| **B** | **10:05** ← gana |
| C | 09:58 |

Los digests no coinciden → hay inconsistencia → se devuelve el de **mayor timestamp** (B) y se actualizan A y C en segundo plano. Esto exige **relojes sincronizados** entre nodos. [T16, p. 54]

*Complemento del agente:* desde Cassandra 4.0 ya no existe el read repair "en segundo plano" probabilístico; se configura por tabla (`BLOCKING` o `NONE`). Para el examen, explicá el mecanismo como la cátedra.

**Bloom filter vs. digest:** los dos usan hashes, pero el Bloom filter actúa **dentro de un nodo** (qué SSTables leer) y el digest **entre réplicas** (si están de acuerdo).

## 8. Mantenimiento y seguridad

`repair` periódico para réplicas inconsistentes; usuarios y roles con `GRANT`/`REVOKE`, cifrado de comunicaciones y backups. [T16, pp. 47–49]

## 9. Cassandra y CAP

La cátedra la clasifica como **AP**: sin maestro, cualquier réplica acepta escrituras y los dos lados de una partición de red siguen respondiendo; las réplicas se reconcilian después (consistencia eventual). **Matiz:** con `QUORUM` en lectura y escritura se comporta como CP (consistente, pero falla si no hay mayoría). [T13, p. 18; T16, pp. 11, 44–46; [TP 10](../../practica/tp-10/solucion.md)]

---

## Errores típicos

- Confundir **RF** (copias) con **CL** (confirmaciones).
- Escribir `QUORUM = RF/2 + 1` sin redondear hacia abajo.
- Decir que la escritura sólo va a CL réplicas (va a todas; el CL dice cuántas esperar).
- Creer que borrar elimina el dato del disco en el momento.
- Decir que el Bloom filter puede dar falsos negativos, o que "encuentra" el dato.
- Pensar que el coordinador es un nodo fijo o un maestro.
- Ubicar la memtable en disco o el commit log en memoria.

## Autoevaluación

1. RF = 4. ¿Cuánto es QUORUM? ¿Escritura `QUORUM` + lectura `ONE` garantiza leer lo último?
2. RF = 3, escritura `ONE`, lectura `ALL`. ¿Es fuerte? ¿Qué pasa si cae un nodo?
3. ¿Por qué un tombstone no se elimina en la primera compactación?
4. Un nodo se reinicia con datos en la memtable que no llegaron a SSTable. ¿Se pierden?
5. ¿Qué se compara en un digest request y qué se hace si no coincide?

<details><summary>Respuestas</summary>

1. ⌊4/2⌋ + 1 = 3. 3 + 1 = 4, que no es > 4 → **no** garantiza.
2. 1 + 3 = 4 > 3 → sí. Pero si cae un nodo, la lectura `ALL` falla.
3. Porque hay que esperar el período de gracia: una réplica caída tiene que llegar a recibir el borrado; si no, el dato reaparece.
4. No: se reconstruyen desde el commit log.
5. Hashes del dato de cada réplica contra el de la lectura directa; si difieren, se devuelve el de mayor timestamp y se reparan las réplicas viejas (read repair).
</details>

## Para practicar

- [Parciales anteriores](../../practica/examenes-anteriores/README.md): 2025-2Q 8, 26; 2026-1Q 11, 30; sin fecha 7 y 8; ejercicios adicionales de Cassandra (arquitectura, escritura, borrado, configuración, Bloom filters).
- Páginas resumen: [almacenamiento y Bloom](../temas/21-cassandra-almacenamiento-y-bloom.md), [consistencia y DIGEST](../temas/22-cassandra-consistencia-y-digest.md).
- Siguiente: [Apunte 17 — Neo4j](17-neo4j.md).
