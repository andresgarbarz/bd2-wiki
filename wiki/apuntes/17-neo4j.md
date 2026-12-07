# Apunte 17 — Neo4j: grafos de propiedad, Cypher, MERGE y clustering

> **Al terminar vas a poder:** explicar qué es una base orientada a grafos y cuándo conviene, distinguir tipos de grafos (dirigido, con peso, con etiquetas, de propiedad), leer y escribir Cypher (`CREATE`, `MATCH`, `WHERE`, `RETURN`, `SET`, `DELETE`, `DETACH DELETE`, caminos de longitud variable, `shortestPath`), diferenciar `CREATE`/`MATCH`/`MERGE`, crear índices y restricciones, y explicar las dos arquitecturas distribuidas del material (HA master–slave y Causal Clustering con Raft) con su clasificación CAP.
>
> **Fuentes:** T17; C06; P15; P14 p. 4. Las preguntas de Neo4j de tus parciales (2025-2Q 4; 2026-1Q 6 y 32) las marcaste SKIP: este apunte es para cubrirlas.

---

## 1. Por qué una base de grafos

- Muchas empresas tienen datos que sirven de poco porque **no conocen la relación entre ellos**; las bases orientadas a grafos (BDOG) ayudan a encontrar relaciones. [T17, p. 2]
- **Neo4j:** base de grafos **nativa**, escrita en Java, **transaccional y compatible con ACID**; guarda los datos como grafo, no como tablas. Versión 1.0 en 2010; la más popular de su categoría según DB-Engines. [T17, pp. 1, 15–16]
- **Rendimiento:** una consulta **toca el nodo y sus relaciones**, no el grafo entero. En vez de un join que combina tablas enteras y filtra, ir de un nodo a su vecino es **un paso**, sin importar el tamaño del grafo. [T17, pp. 6, 39]
- **Sin esquema rígido:** se agregan nodos, relaciones y propiedades sin migraciones; se le puede dar estructura con índices y restricciones. [T17, pp. 8, 28, 39]
- Casos típicos: redes sociales ("amigos de amigos"), recomendaciones, rutas, detección de fraude. Lo usan Walmart, Cisco, Lufthansa, entre otros. [T17, pp. 14, 40]

## 2. Tipos de grafos y grafo de propiedad

| Tipo | Qué tiene | Ejemplo |
|---|---|---|
| **No dirigido** | La relación se lee en ambos sentidos | Amistad en Facebook |
| **Dirigido** | La relación tiene sentido | "Seguir" en Twitter |
| **Con peso** | Valor numérico en la relación | Distancia entre ciudades |
| **Con etiquetas** | Etiquetas que tipifican nodos y relaciones | "amigo", "compañero de trabajo" |
| **De propiedad** | Con peso + etiquetas + **propiedades en nodos y relaciones** — el más completo | **El que usa Neo4j** |

[T17, pp. 3–5]

Conceptos: [T17, p. 18; [figura](../../material/figuras/T17-p17-grafo-propiedades.png)]

- **Nodo:** una entidad (persona, vino, ciudad).
- **Relación:** vínculo **dirigido** entre dos nodos, con un **tipo** (`:FRIEND`, `:likes`) y opcionalmente propiedades.
- **Propiedad:** par clave–valor en un nodo o relación (`name: "Alice"`, `rating: 97`).
- **Label:** asigna rol o tipo a un nodo (`:Person`, `:Wine`).

## 3. Cypher

Cypher describe **patrones** con dibujos ASCII: **nodos entre paréntesis**, **relaciones entre corchetes con flecha**. [T17, pp. 9–11, 20; [figura](../../material/figuras/T17-p9-patron-likes.png)]

```cypher
(a:Person {name: "Alice"})-[:likes]->(w:Wine)
```

Estructura general: [T17, p. 20]

```cypher
MATCH  [patrón de nodos y relaciones]
WHERE  [condiciones sobre propiedades]
RETURN [qué devolver]
```

### Crear, leer, modificar, borrar (el grafo de vinos de la clase)

```cypher
// Nodos
CREATE (w:Wine {name: "Prancing Wolf", style: "ice wine", vintage: 2015})
CREATE (p:Publication {name: "Wine Expert Monthly"})

// Relación entre nodos existentes: primero MATCH, después CREATE
MATCH (p:Publication {name: "Wine Expert Monthly"}), (w:Wine {name: "Prancing Wolf"})
CREATE (p)-[r:reported_on {rating: 97}]->(w)

// Leer
MATCH (n) RETURN n;                                         // todo el grafo
MATCH (p:Publication)-[r:reported_on]-(v:Wine) RETURN v     // vinos reseñados

// Modificar una propiedad de la relación (UPDATE)
MATCH (p:Publication)-[b:reported_on]-(w:Wine)
SET b.rating = 98
RETURN p, b, w

// Borrar una relación y luego un nodo
MATCH ()-[r:short_lived_relationship]-() DELETE r
MATCH (e:EphemeralNode) DELETE e

// Vaciar todo el grafo
MATCH (n) DETACH DELETE n
```

[T17, pp. 20–25]

- **`DELETE` de un nodo con relaciones falla**: primero hay que borrar sus relaciones, o usar **`DETACH DELETE`**, que borra el nodo **y** sus relaciones. [T17, pp. 21–22] *(El error al borrar un nodo con relaciones es complemento del agente.)*
- Sin flecha (`-`), el patrón ignora el sentido; con `->` o `<-` lo exige.

### Dirección: el ejemplo Alice / Patty

Patty `-[:friends]->` Tom y Patty `-[:friends]->` Alice; Alice `-[:likes]->` un vino. [T17, pp. 25–26]

```cypher
MATCH (p:Person {name: "Alice"})-->(n) RETURN n;                  // un vino
MATCH (p1:Person {name: "Alice"})-->(p2:Person) RETURN p2.name;   // nada: nadie sale de Alice hacia una persona
MATCH (p1:Person {name: "Patty"})-->(p2:Person) RETURN p2.name;   // Alice y Tom
```

### Amigos de amigos y caminos de longitud variable

```cypher
// Amigos de amigos de Patty (dos saltos, sin importar el sentido)
MATCH (fof:Person)-[:friends]-(p1:Person)-[:friends]-(p:Person {name: "Patty"})
RETURN fof.name;
```

[T17, p. 27]

- `[:FRIEND*2..3]` = **entre 2 y 3 saltos** de esa relación; `[:FRIEND*..5]` = hasta 5.
- `shortestPath(...)` devuelve el camino más corto: [T17, p. 13; [figura](../../material/figuras/T17-p13-shortestpath.png)]

```cypher
MATCH (you {name: "You"})
MATCH (expert)-[:WORKED_WITH]->(db:Database {name: "Neo4j"})
MATCH path = shortestPath( (you)-[:FRIEND*..5]-(expert) )
RETURN db, expert, path
```

> **Parcial (ejercicio tipo de la cátedra):** "Redactá en lenguaje natural la pregunta que responde esta consulta": [P14, p. 4]
> ```cypher
> MATCH (:User {name: 'Mary'})-[:FRIENDS_WITH*2..3]-(friend_of_friend:User)
> WHERE NOT (:User {name: 'Mary'})-[:FRIENDS_WITH]-(friend_of_friend)
> RETURN DISTINCT friend_of_friend.name
> ```
> **Respuesta:** "¿Cuáles son los nombres (sin repetir) de los usuarios que están a 2 o 3 saltos de amistad de Mary pero que **no son amigos directos** de ella?" — es decir, sugerencias de amistad. (Formulación del agente.) Detalle: el patrón podría devolver a la propia Mary si hay un ciclo; en un enunciado real se agrega `AND friend_of_friend.name <> 'Mary'`.

### Funciones útiles

```cypher
MATCH (n) RETURN count(n)                 // cantidad de nodos
MATCH ()-->() RETURN count(*)             // cantidad de relaciones
CALL db.labels()                          // etiquetas
CALL db.relationshipTypes()               // tipos de relación
CALL db.schema.visualization()            // meta-grafo
RETURN distance(point({longitude: -58.479259, latitude: -34.582507}),
                point({longitude: -58.479198, latitude: -34.581724}))   // 87.34 m
```

[T17, pp. 29–31]

## 4. Índices y restricciones

Neo4j **no impone un esquema rígido** como un relacional, pero permite dar estructura con índices y restricciones sobre etiquetas: [T17, p. 28]

```cypher
CREATE INDEX FOR (w:Wine) ON (w.name);
CREATE CONSTRAINT FOR (p:Publication) REQUIRE p.name IS UNIQUE;
:schema                       // ver índices y restricciones
DROP INDEX index_name;
DROP CONSTRAINT constraint_df66ae8;
```

(En la diapositiva la restricción es sobre `Publication` pero el error de ejemplo menciona `Person`: es una inconsistencia del material; ver [dudas](../dudas-y-conflictos.md).)

## 5. `CREATE` vs. `MATCH` vs. `MERGE`

| | Qué hace |
|---|---|
| `CREATE` | **Siempre crea** un patrón nuevo (si lo corrés dos veces, tenés dos nodos iguales). |
| `MATCH` | **Busca** patrones existentes; no crea nada. |
| `MERGE` | **Busca el patrón completo; si no existe, lo crea** ("get or create"). |

[C06, p. 2]

```cypher
MERGE (p:Persona {id: 101})
ON CREATE SET p.nombre = 'Ana', p.alta = date()     // sólo si lo creó
ON MATCH  SET p.ultimoAcceso = datetime()           // sólo si ya existía
RETURN p
```

`SET` fuera de esas cláusulas corre en ambos casos. [C06, p. 3]

**Relaciones con MERGE — práctica recomendada:** primero resolver los nodos, después la relación, porque `MERGE` opera sobre el **patrón completo** (si hacés `MERGE (a:Persona {id:1})-[:CONOCE]->(b:Persona {id:2})` y el patrón entero no existe, puede crear nodos duplicados). [C06, p. 4]

```cypher
MERGE (a:Persona {id: 1})
MERGE (b:Persona {id: 2})
MERGE (a)-[:CONOCE]->(b)
```

**MERGE no reemplaza las restricciones:** no elimina duplicados que ya existían y, con concurrencia, dos `MERGE` simultáneos pueden crear el mismo nodo. Se protege la identidad con una restricción `UNIQUE` sobre una clave estable (no usar como identidad una propiedad que cambia). [C06, p. 5]

## 6. Distribución: dos arquitecturas

### a) High Availability (HA) — T17, Neo4j 3.x Enterprise

- **Master y slaves**; el master se elige automáticamente; se coordinaba con **ZooKeeper**. [T17, p. 36]
- **Los slaves aceptan escrituras** y las sincronizan con el master; si el master cae, un slave asume. [T17, p. 36]
- **Replica el grafo completo**: no hace sharding de subgrafos (eso limita el tamaño, aunque a decenas de miles de millones de nodos). [T17, p. 40]
- **CAP: AP.** Cada slave responde con lo que tiene, que puede estar atrasado respecto del master → **eventualmente consistente**; por eso se recomienda para cargas de **mayormente lectura**. [T17, p. 40]

### b) Causal Clustering con Raft — anexo C06

- **Primarios:** participan del consenso **Raft**; uno es **líder** y el resto **seguidores** (un *candidato* pide votos en una elección). Confirman escrituras **por mayoría**. [C06, pp. 6–7]
- **Secundarios:** réplicas **de lectura**, **no votan**, replican de forma asíncrona → escalan lecturas. [C06, p. 6]
- **Cómo se confirma una escritura:** (1) el cliente la envía; (2) el líder la agrega a su log; (3) la replica a los seguidores; (4) la **mayoría** confirma; (5) se compromete y se aplica. [C06, p. 8]
- **Tolerancia a fallas:** para tolerar **F** fallas de primarios hacen falta **N ≥ 2F + 1**. [C06, p. 9]

| Primarios | Quórum | Fallas toleradas |
|---|---|---|
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

- **Bookmarks:** el cliente guarda el punto de progreso de su transacción; una lectura posterior espera a una réplica que ya llegó a ese punto → **read your own writes** aunque el secundario esté atrasado. [C06, p. 10]

> **Actividad de la cátedra (C06, pp. 12–13)** — 3 primarios y 2 secundarios:
> - Falla el líder → con 2 de 3 primarios vivos, **se elige un nuevo líder** y se mantiene el quórum.
> - Falla otro primario → con 1 de 3 **no hay mayoría**: **no se pueden confirmar escrituras nuevas**.
> - Un cliente escribe y lee de un secundario → riesgo de **leer un estado viejo**; el **bookmark** lo evita.
> - `MERGE` busca o crea; `UNIQUE` protege la identidad ante concurrencia.
> - **Raft = consenso; Causal Clustering = arquitectura distribuida.**

**Neo4j vs. Cassandra:** Neo4j en clúster tiene primarios con Raft (líder único de escritura, consenso por mayoría); Cassandra no tiene líder y configura la consistencia por operación (con consenso sólo en casos puntuales como las LWT). [C06, p. 11]

### Neo4j y CAP: tres respuestas según la fuente

| Fuente | Arquitectura | Clasificación |
|---|---|---|
| T17, p. 40 | Neo4j **HA** (master–slave) | **AP** |
| T19, p. 36 | Neo4j en una instancia, sin sharding | **CA** |
| C06 (inferencia) | Causal Clustering: sin mayoría no escribe | Se comporta como **CP** para escrituras |

En el examen: **decí de qué arquitectura hablás** y justificá. La respuesta "de libro" del TP es **AP** (Neo4j HA). Registrado en [dudas](../dudas-y-conflictos.md). La fila de C06 es inferencia del agente.

## 7. Fortalezas y debilidades (TP 11, ej. 5)

| Fortalezas | Debilidades |
|---|---|
| Ideal para datos muy relacionados; recorridos en tiempo constante por salto | No hace sharding de subgrafos (HA replica el grafo completo) |
| Sin esquema ni tipos rígidos | Nomenclatura (nodo/relación en vez de vértice/arista) |
| ACID | Licencia: Community GPL; Enterprise (HA, backups) paga |
| Cypher legible; REST; búsquedas con Lucene | Requiere aprender a modelar grafos |

[T17, pp. 39–40]

---

## Errores típicos

- Usar `CREATE` para "asegurarse" de que existe un nodo (duplica): eso es `MERGE`.
- `DELETE` de un nodo que todavía tiene relaciones (usar `DETACH DELETE`).
- Olvidar que `-->` exige sentido y `--` no.
- Leer `*2..3` como "2 o 3 nodos" (son saltos/relaciones).
- Dar la clasificación CAP sin decir qué arquitectura.
- Creer que `MERGE` resuelve duplicados concurrentes sin restricción `UNIQUE`.

## Autoevaluación

1. Escribí la consulta: "vinos que le gustan a alguien que confía en la revista Wine Expert Monthly".
2. ¿Qué devuelve `MATCH (a:Person {name:'Tom'})<-[:friends]-(b) RETURN b.name` en el grafo de la clase?
3. ¿Qué diferencia hay entre correr dos veces `CREATE (:Persona {id:1})` y dos veces `MERGE (:Persona {id:1})`?
4. Con 5 primarios, ¿cuántos pueden caer sin perder escrituras?

<details><summary>Respuestas</summary>

1. `MATCH (:Publication {name: "Wine Expert Monthly"})<-[:trusts]-(p:Person)-[:likes]->(w:Wine) RETURN DISTINCT w`
2. Los que tienen una relación `friends` **hacia** Tom: Patty y Kofi.
3. `CREATE` deja dos nodos; `MERGE` deja uno (el segundo lo encuentra).
4. 2 (el quórum es 3).
</details>

## Para practicar

- [TP 11 — Neo4j](../../practica/tp-11/README.md) (consigna incorporada; sin resolución en la wiki).
- [Parciales anteriores](../../practica/examenes-anteriores/README.md): ejercicio Cypher de P14 y las preguntas Neo4j que salteaste.
- Página resumen: [Neo4j: grafos y Cypher](../temas/23-neo4j-grafos-y-cypher.md).
- Siguiente: [Apunte 18 — Redis y bases clave-valor](18-redis-y-clave-valor.md).
