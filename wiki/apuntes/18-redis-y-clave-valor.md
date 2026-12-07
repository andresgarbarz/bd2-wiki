# Apunte 18 — Bases clave-valor y Redis

> **Al terminar vas a poder:** explicar el modelo clave-valor y cuándo conviene (y cuándo no), usar las estructuras de Redis con sus comandos (strings, hashes, listas, sets, sorted sets), manejar expiración, transacciones (`MULTI`/`EXEC`/`DISCARD`/`WATCH`), pub/sub, persistencia (RDB vs. AOF), replicación y Sentinel, y dar la clasificación CAP con sus matices.
>
> **Fuentes:** T18; T19; P16; P16A. No hay preguntas de Redis en tus parciales cargados, pero es tema del final.

---

## 1. El modelo clave-valor

- Es, en esencia, una **tabla hash**: se accede **sólo por clave**. Operaciones básicas: **PUT**, **GET**, **DEL**. [T18, pp. 2–3]
- El **valor es opaco** (un BLOB): la base no lo interpreta; su formato lo define la aplicación. [T18, p. 3]
- Ese acceso directo por clave es lo que da **rendimiento y escalabilidad**. [T18, p. 3]
- Productos: Redis, DynamoDB, Riak, Memcached, Aerospike, Oracle NoSQL. [T18, p. 4]

| Conviene | No conviene |
|---|---|
| **Sesiones web** (toda la sesión en un PUT/GET) | **Relaciones** entre datos |
| **Perfiles / preferencias** por `userId` | **Transacciones** de varias operaciones |
| **Carrito de compras** por usuario | **Consultar por el contenido** del valor |
| Cachés, contadores, rankings | Operaciones sobre **conjuntos de claves** distintos |

[T18, pp. 6–7]

## 2. Redis

**RE**mote **DI**ctionary **S**erver: almacén de **estructuras de datos en memoria** con **persistencia opcional** en disco; se usa como **base de datos, caché o broker de mensajes**. Puerto por defecto **6379**. Muy rápido (más de 100.000 `SET` por segundo en el benchmark citado). [T18, p. 9; T19, pp. 1, 4–5]

A diferencia de un clave-valor "puro", **el valor puede ser una estructura** (lista, hash, set…) y Redis ofrece operaciones sobre ella.

Convención de prefijos: **`S`** sets, **`H`** hashes, **`Z`** sorted sets, **`L`/`R`** listas (izquierda/derecha). Cada colección admite hasta 2³² elementos por clave. [T19, pp. 7–8] Convención de nombres de claves: `objeto:id:campo` (`user:luc:name`).

## 3. Estructuras y comandos

### Strings

```
SET 7wks http://www.sevenweeks.org/      → OK
GET 7wks                                 → "http://www.sevenweeks.org/"
MSET gog http://www.google.com yah http://www.yahoo.com
MGET gog yah 7wks
SET count 10
INCR count                               → 11  (atómico: contadores)
SETNX pelicula2 "Frozen II"              → 0 si ya existe (SET if Not eXists)
EXISTS pelicula1                         → 1 / 0
DEL pelicula3
KEYS *                                   → lista las claves (evitar en producción)
```

[T19, pp. 6–7, 9; P16A]

### Expiración (caché)

```
SET ice "I'm melting..."
EXPIRE ice 10        → vive 10 segundos
TTL ice              → segundos restantes; -1 si no tiene expiración; -2 si ya no existe
PERSIST ice          → le quita el TTL
```

[T19, p. 16; P16A] Esto es lo que convierte a Redis en **caché**: el dato se borra solo.

### Hashes — varios campos bajo una clave

En lugar de `MSET user:luc:name "Luc" user:luc:password "s3cret"` (dos claves), un hash: [T19, pp. 8–9]

```
HMSET user:luc name "Luc" password "s3cret"
HGET user:luc password        → "s3cret"
HGETALL user:luc              → campos y valores
HKEYS user:luc                → "name", "password"   (los campos)
HVALS user:luc                → "Luc", "s3cret"      (los valores)
```

(El libro usa `HVALS` para ver las claves y está mal: es `HKEYS`. [T19, p. 8])

### Listas — ordenadas, admiten repetidos; colas y pilas

```
RPUSH eric:wishlist 7wks gog prag
LRANGE eric:wishlist 0 -1     → todos (0 = primero, -1 = último)
LREM eric:wishlist 0 gog      → borra todas las apariciones de gog
LPOP eric:wishlist            → saca por la izquierda
RPOPLPUSH eric:wishlist eric:visited   → saca de la cola de una y la pone en la cabeza de otra
LLEN / LINDEX
```

[T19, pp. 9–10; P16A]

- **Cola (FIFO):** `LPUSH` + `RPOP` (entra por un extremo, sale por el otro).
- **Pila (LIFO):** `LPUSH` + `LPOP` (o `RPUSH` + `RPOP`): mismo extremo. [T19, p. 10]
- **Lista bloqueante:** `BRPOP comments 60` espera hasta 60 s a que otro cliente haga `LPUSH comments …`: sirve para colas de trabajo. [T19, p. 11]

### Sets — sin orden, sin repetidos

```
SADD news nytimes.com pragprog.com
SADD tech pragprog.com apple.com
SMEMBERS news
SINTER news tech     → pragprog.com
SDIFF  news tech     → nytimes.com
SUNION news tech
SISMEMBER BD_NoSQL "Oracle"   → 0
SINTERSTORE / SUNIONSTORE / SDIFFSTORE, SMOVE, SCARD, SPOP, SREM, SRANDMEMBER
```

[T19, pp. 11–13; P16A]

### Sorted sets — miembros únicos con *score*: rankings

Como un set, pero cada miembro tiene un **score**; se recorren ordenados por score. **Los miembros son únicos; los scores pueden repetirse.** Caso típico: tabla de posiciones. [T19, p. 14]

```
ZADD visits 500 7wks 9 gog 9999 prag
ZINCRBY visits 1 prag                  → "10000"
ZRANGE visits 0 1                      → gog, 7wks   (de menor a mayor)
ZREVRANGE visits 0 -1 WITHSCORES       → prag 10000, 7wks 500, gog 9
ZRANGEBYSCORE visits 9 10000           → extremos incluidos
ZRANGEBYSCORE visits (9 9999           → "(" excluye el 9
ZRANGEBYSCORE visits -inf inf
ZCOUNT productosNoSQL 50 100
ZREM productosNoSQL redis
```

[T19, pp. 14–15; P16A]

> **TP 12:** las películas con puntaje IMDB que hay que "ordenar y filtrar por score" van en un **sorted set**: `ZADD peliculas 9.3 "The Shawshank Redemption" … 7.7 "The theory of everything"`, después `ZREVRANGE peliculas 0 -1 WITHSCORES` o `ZRANGEBYSCORE peliculas 8.5 +inf`. [P16, p. 2] (Resolución sugerida por el agente.)

### Resumen: qué estructura elegir

| Necesito… | Estructura |
|---|---|
| Un valor, un contador, una URL corta | String (`INCR` para contar) |
| Un objeto con campos | Hash |
| Una cola o una pila; últimos N eventos | Lista |
| Pertenencia, sin repetidos; intersecciones | Set |
| Un ranking / ordenar por puntaje | Sorted set |

### Otros

- **Bases numeradas:** `SELECT 1` cambia de base (la 0 es la default); `MOVE clave 2`; `FLUSHDB` borra la base actual y `FLUSHALL` **todas**. En Redis Cluster sólo existe la base 0. [T19, pp. 17–18]
- **Pub/Sub:** `SUBSCRIBE comments` en uno o más clientes; `PUBLISH comments "…"` desde otro devuelve cuántos suscriptores lo recibieron. [T19, pp. 21–22]

## 4. Transacciones

```
MULTI                   → OK
SET prag http://pragprog.com   → QUEUED
INCR count                     → QUEUED
EXEC                    → 1) OK  2) OK
```

[T19, p. 7; T18, pp. 12–14]

- `MULTI` abre la transacción y **encola** los comandos (responden `QUEUED`); `EXEC` los ejecuta **todos juntos, sin que se intercale otro cliente**.
- `DISCARD` **vacía la cola** y termina la transacción **sin ejecutar nada**.
- **`DISCARD` no es `ROLLBACK`:** `ROLLBACK` (PostgreSQL/MySQL) **deshace** cambios ya aplicados; `DISCARD` **cancela** comandos que todavía no se ejecutaron. [T19, p. 7]
- **No hay rollback** si un comando falla durante el `EXEC` (p. ej. tipo de dato equivocado): los demás se ejecutan igual. Y si el servidor cae en el medio, puede persistir sólo una parte. [T18, pp. 12–13]
- **`WATCH clave`:** bloqueo **optimista** — si la clave cambia antes del `EXEC`, la transacción se **aborta** (el cliente reintenta). [T18, p. 14]
- **Scripts Lua:** se ejecutan de forma **atómica**; ningún otro cliente corre comandos mientras tanto. [T18, p. 31]

> **TP 12:** "Probar `MULTI`/`DISCARD` y compararlo con el `ROLLBACK` de PostgreSQL" → la diferencia es exactamente la de arriba. [P16, p. 1]

## 5. Persistencia: RDB vs. AOF

Redis vive en memoria; la persistencia es opcional (se puede apagar). [T18, pp. 17–24]

| | **RDB** (snapshots) | **AOF** (*Append Only File*) |
|---|---|---|
| Qué guarda | Una **foto** de todos los datos cada cierto tiempo | **Cada escritura**, en un log |
| Configuración | `save 900 1`, `save 300 10`, `save 60 10000` (segundos / cambios mínimos) [T19, p. 25] | `fsync`: nunca, **cada segundo**, o en cada escritura |
| Ventajas | Archivo compacto, ideal para backups; reinicio más rápido con muchos datos; lo graba un **proceso hijo** | Mucho más durable: con `fsync` cada segundo se pierde **como máximo 1 segundo** |
| Desventajas | Ante un crash se pierden los cambios **desde el último snapshot** (minutos) | Archivo más grande; reinicio más lento |

- Si ambos están activos, al reiniciar se usa el **AOF** (es el más completo). **Recomendación de la clase: AOF + snapshots RDB periódicos.** [T18, pp. 22–24]
- Forzar un snapshot: `SAVE` **bloquea** a los demás clientes (no usar en producción); **`BGSAVE`** lo hace en segundo plano. [T19, p. 25]
- El AOF es el equivalente del **WAL / commit log** ([apunte 11](11-recovery-y-wal.md), [apunte 16](16-cassandra-arquitectura.md)).

## 6. Replicación y Sentinel

- **Maestro–réplica (esclavo):** la réplica intenta ser una copia exacta del maestro; tras una desconexión pide una **resincronización parcial** o, si no alcanza, una **completa** con un snapshot. Configuración: `replicaof 127.0.0.1 6379` (antes `slaveof`). [T18, pp. 15–16; T19, p. 28]
- **Sentinel:** proceso que **vigila** maestro y réplicas y, si el maestro cae, **promueve una réplica** (failover automático). El **quórum** es cuántos Sentinel deben coincidir en que el maestro cayó. Se recomiendan **al menos 3 Sentinel** para un quórum de 2. Servidor, Sentinel y cliente pueden convivir en una máquina, pero no conviene. [T18, pp. 25–27]
- **Escalar más allá de la RAM de una máquina:** repartir claves entre varios servidores (el hands-on usa `Redis::Distributed` de Ruby; hoy existe Redis Cluster). [T19, pp. 30–35]

## 7. Seguridad

Pensado para **clientes de confianza en una red de confianza**: no exponer el puerto a Internet. `requirepass` + `AUTH` exigen contraseña, pero **no cifran** el transporte. La aplicación debe mediar el acceso. [T18, pp. 28–30; T19, p. 25]

## 8. Bloom filters en Redis

Mismo concepto que en Cassandra ([apunte 16](16-cassandra-arquitectura.md)): responde "no está" (seguro) o "puede estar" (falsos positivos posibles). En Redis se puede implementar con **`SETBIT` / `GETBIT`** sobre un string usado como vector de bits, o desde la versión 4 con el **módulo RedisBloom**. [T19, pp. 32–33; P16, p. 2]

## 9. Fortalezas, debilidades y CAP

| Fortalezas | Debilidades |
|---|---|
| Velocidad (en memoria), estructuras ricas, simple | El tamaño práctico es la **RAM** disponible |
| Sirve de caché, cola, pub/sub, contador, ranking | Un corte antes del snapshot puede **perder escrituras** |
| Persistencia configurable, replicación, Sentinel | No consulta por el contenido del valor; sin relaciones |

[T19, pp. 34–35]

**CAP — dos respuestas en el material:**

- **T19, p. 36:** Redis (y Neo4j) **CA**: en una instancia, sin sharding, la partición no es el problema (y la misma lámina duda de aplicar CAP a algo no distribuido).
- **T20, p. 31:** la guía visual ubica Redis en **CP**. [[figura](../../material/figuras/T20-p31-guia-visual-cap.png)]

En el examen: **instancia única → CA (T19); con replicación/cluster → CP según la guía de T20**, y justificá. Ver [dudas](../dudas-y-conflictos.md).

---

## Errores típicos

- Decir que `DISCARD` hace rollback.
- Creer que si un comando falla dentro de `EXEC`, se deshacen los demás.
- Usar una lista para un ranking (es un sorted set) o un set cuando importa el orden.
- Confundir `HKEYS` (campos) con `HVALS` (valores).
- Decir que RDB no pierde datos, o que AOF no puede perder nada (depende del `fsync`).
- Usar `SAVE` en producción en lugar de `BGSAVE`.

## Autoevaluación

1. Querés guardar las últimas 100 búsquedas de un usuario. ¿Estructura y comandos?
2. ¿Qué devuelve `TTL` sobre una clave sin expiración? ¿Y sobre una que no existe?
3. Una transacción `MULTI; INCR a; LPUSH a x; EXEC` con `a` string numérico: ¿qué pasa con el `INCR`?
4. ¿Qué perdés como máximo con AOF y `fsync` cada segundo? ¿Y con RDB `save 300 10`?
5. ¿Cuántos Sentinel recomienda la clase y por qué?

<details><summary>Respuestas</summary>

1. Lista: `LPUSH busquedas:u1 "texto"` y `LTRIM busquedas:u1 0 99` (LTRIM es complemento del agente); leer con `LRANGE busquedas:u1 0 -1`.
2. -1; -2.
3. Se aplica igual: el `LPUSH` falla por tipo incorrecto, pero no hay rollback.
4. Alrededor de 1 segundo; con RDB, todo lo escrito desde el último snapshot (hasta varios minutos).
5. Al menos 3, para que un quórum de 2 pueda decidir aunque uno falle.
</details>

## Para practicar

- [TP 12 — Redis](../../practica/tp-12/README.md) (consigna incorporada; sin resolución en la wiki) y la [solución de cátedra P16A](../../material/catedra/practica/recursos/p16a-solucion-ejercicio-redis.txt).
- Página resumen: [Redis y clave-valor](../temas/24-redis-clave-valor.md).
- Siguiente: [Apunte 19 — DynamoDB](19-dynamodb.md).
