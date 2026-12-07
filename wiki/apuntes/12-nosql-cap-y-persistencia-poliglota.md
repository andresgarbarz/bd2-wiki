# Apunte 12 — NoSQL, escalabilidad, CAP, BASE y persistencia políglota

> **Al terminar vas a poder:** explicar por qué surgió NoSQL, diferenciar escalabilidad vertical y horizontal, enunciar el teorema CAP con la clasificación de la cátedra (MongoDB CP, Cassandra AP, relacionales CA), contrastar ACID con BASE, nombrar las cuatro familias NoSQL con ejemplos, y definir persistencia y programación políglota. Este apunte es la base de todo el bloque NoSQL (apuntes 13 a 19).
>
> **Fuentes:** T13 pp. 1–28, C01. Preguntas de parcial: 2025-2Q 3, 5 y 13; 2026-1Q 14.

---

## 1. Por qué aparece NoSQL

Con la web en tiempo real hubo que procesar **volúmenes enormes** de datos con muchísimas lecturas y escrituras. Los relacionales mostraron límites: baja eficiencia para ciertas aplicaciones, aumento de operaciones, grandes conjuntos de transacciones, sentencias complejas y, sobre todo, **dificultad para escalar**. [T13, pp. 2–3]

Un **modelo no relacional**: no sigue el esquema entidad-relación, **no impone una estructura** fija y guarda los datos en distintos formatos. [T13, p. 4]

Propiedades que presenta la cátedra: ausencia de esquema en los registros, alta velocidad de respuesta, estructura distribuida y escalabilidad. [T13, pp. 6–9]

| Ventajas | Desventajas |
|---|---|
| Escalabilidad horizontal | Menos madurez para algunas empresas |
| Manejo de enormes cantidades de datos | Falta de experiencia |
| Sin cuellos de botella; escalamiento sencillo | No trata datos críticos que requieren ACID (*ver matiz abajo*) |
| Distintas bases para distintos proyectos | Problemas de compatibilidad |
| Corren en clusters de máquinas baratas | |

[T13, pp. 10–11]

> **Matiz (complemento del agente):** "no maneja ACID" es una generalización de la diapositiva. MongoDB, por ejemplo, soporta transacciones multi-documento. En el examen, repetí la idea de la cátedra (NoSQL prioriza disponibilidad y escala) y, si te dan lugar, agregá el matiz. Ver [dudas](../dudas-y-conflictos.md).

## 2. Escalabilidad vertical vs. horizontal

| | Vertical (*scale up*) | Horizontal (*scale out*) |
|---|---|---|
| Qué se hace | Agrandar **un** servidor (más CPU, RAM, disco) | **Agregar servidores** y repartir datos/carga |
| Límite | El hardware más grande que se pueda comprar | Prácticamente agregar nodos |
| Costo | Máquinas caras | Máquinas baratas (*commodity*) |
| Típico de | Relacionales clásicos | NoSQL (sharding, particionado) |

[T13, pp. 9–10; [figura](../../material/figuras/T13-p9-escalabilidad-vertical-horizontal.png)]

Para escalar horizontalmente hay dos técnicas que vas a ver en cada motor:

- **Particionado / sharding:** cada nodo guarda **una parte** de los datos → escala la capacidad.
- **Replicación:** cada dato se guarda en **varios** nodos → da disponibilidad y tolerancia a fallos.

## 3. Teorema CAP (de Brewer)

En un sistema distribuido es **imposible garantizar a la vez** las tres propiedades; hay que elegir dos: [T13, p. 12]

| Letra | Propiedad | Definición de la cátedra |
|---|---|---|
| **C** | Consistencia | Una vez escrito, el dato está disponible y **actualizado para todos** los usuarios. [T13, p. 14] |
| **A** | Disponibilidad | El servicio funciona **ininterrumpidamente y sin degradación**. [T13, p. 15] |
| **P** | Tolerancia a particiones | Una operación se completa **aunque falle una parte de la red**. [T13, p. 16] |

Combinaciones: [T13, p. 17]

- **CP:** consistente aunque haya partición, pero **puede dejar de estar disponible**.
- **AP:** siempre disponible aunque haya partición, pero **puede haber inconsistencia** (no todos los nodos tienen lo mismo).
- **CA:** disponible y consistente, **sin admitir particiones** (en la práctica: un sistema no distribuido).

### Clasificación de la cátedra (memorizala)

Según el [gráfico de T13](../../material/figuras/T13-p18-clasificacion-cap.png): [T13, p. 18]

| Motor | CAP |
|---|---|
| **MongoDB** | **CP** |
| **Cassandra** | **AP** |
| **MySQL / PostgreSQL** (relacionales) | **CA** |

Otras unidades: Neo4j HA → AP [T17, p. 40]; Redis y Neo4j en instancia única → CA [T19, p. 36]; la guía visual de T20 pone a Redis en CP y al **paper Dynamo** en AP [T20, p. 31]. Si te preguntan, **citá la arquitectura y la fuente** (ver [apunte 17](17-neo4j.md), [18](18-redis-y-clave-valor.md), [19](19-dynamodb.md)).

> **Parcial (2025-2Q, 3 y 13):** "¿Cassandra según CAP?" → **AP**. "¿MySQL?" → **CA**.

> **Matiz (complemento del agente):** formalmente, la elección entre C y A aparece **cuando hay una partición**; sin partición se pueden tener ambas. Además, la C de CAP (todos ven el último valor) **no es** la C de ACID (cumplir las restricciones). Cassandra, por ejemplo, puede comportarse como CP si configurás `QUORUM` en lecturas y escrituras ([apunte 16](16-cassandra-arquitectura.md)).

## 4. ACID vs. BASE

**BASE** = **B**asically **A**vailable, **S**oft state, **E**ventual consistency: disponible todo el tiempo, con un estado flexible, y **eventualmente consistente** (en un instante puede no serlo, pero con el tiempo converge). [T13, pp. 19–20; [figura](../../material/figuras/T13-p19-base.png)]

| ACID (relacionales) | BASE (muchos NoSQL) |
|---|---|
| Fuerza la consistencia **en todo momento** | Acepta inconsistencias **transitorias** |
| Sacrifica parte de la disponibilidad | Gana disponibilidad |
| Estado rígido | Estado flexible |

[T13, p. 20]

**Consistencia eventual:** si dejan de llegar escrituras, todas las réplicas terminan teniendo el mismo valor; mientras tanto, dos usuarios pueden leer cosas distintas.

## 5. Las cuatro familias NoSQL

| Familia | Modelo | Ejemplos | Bueno para |
|---|---|---|---|
| **Clave-valor** | Pares (clave, valor); el valor es opaco para la base; la validación queda en la aplicación. | Redis, Riak, DynamoDB | Cachés, sesiones, contadores, rankings |
| **Documentos** | Pares clave → documento (JSON/BSON); **sin esquema estricto**: documentos de una colección pueden tener campos distintos. | MongoDB, Couchbase | Catálogos, perfiles, contenido con estructura variable |
| **Familias de columnas** | Filas con columnas agrupadas en familias; los datos se guardan por secciones de columnas. | Cassandra, HBase | Escrituras masivas, series de tiempo, IoT |
| **Grafos** | Nodos y relaciones con propiedades; registros de longitud variable. | Neo4j, HyperGraphDB | Redes sociales, recomendaciones, caminos |

[T13, pp. 21–27; [taxonomía](../../material/figuras/T13-p21-taxonomia-nosql.png)]

### ¿SQL o NoSQL?

No es "uno u otro". Pensá en: estructura de los datos (fija o variable), necesidad de transacciones fuertes, volumen y escala, patrón de consultas (joins complejos vs. acceso por clave). [T13, p. 28] De ahí sale la persistencia políglota.

## 6. Persistencia políglota

- **Programación políglota** (Neal Ford, 2006): escribir una aplicación en **varios lenguajes**, usando el más adecuado para cada parte (p. ej. Java en el back, otro en el front). [C01, p. 4]
- **Persistencia políglota:** el mismo concepto aplicado a bases de datos: **usar distintas tecnologías de almacenamiento** en una aplicación, cada una para lo que mejor resuelve. Usar un único tipo para todo puede no ser performante; cada vez es más común combinar varios. [C01, p. 5]

Factores para decidir qué base usar: tipo (relacional vs. NoSQL columnar, clave-valor, grafos, documentos), **durabilidad**, **disponibilidad**, **consistencia**, **escalabilidad** y **seguridad**. [C01, p. 6] Caso citado: MongoDB + Neo4j (Wanderu). [C01, p. 6]

> **Parcial (2025-2Q, 5 y 2026-1Q, 14):** I. "Usar diferentes tecnologías de almacenamiento según la necesidad" → **Persistencia políglota**. II. "Usar diferentes lenguajes de programación en una aplicación" → **Programación políglota**.

**El TPO FarmaRed es persistencia políglota:** MongoDB para la mayoría de las consultas y Neo4j para las de relaciones (Q02, Q03, Q10). Ver [decisiones de arquitectura](../../entregas/decisiones-arquitectura.md).

## 7. Docker (lo mínimo, Clase I)

- **Docker:** plataforma para desarrollar y ejecutar aplicaciones en **contenedores**. Son flexibles, livianos, adaptables, portables y escalables. [C01, p. 8]
- **Imagen:** paquete ejecutable con todo lo necesario (código, runtime, bibliotecas, variables, configuración). **Contenedor:** una instancia en ejecución de una imagen. [C01, p. 9]
- **Contenedor vs. VM:** el contenedor **comparte el kernel** del host y es un proceso liviano; la VM ejecuta un **sistema operativo invitado completo** sobre un hipervisor. [C01, p. 10]

```bash
docker pull mysql:9.7.2
docker run --name MyMySql -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=mydb -p 3306:3306 -d mysql:9.7.2
docker exec -it MyMySql bash
```

[C01, pp. 15–16] En este repo: `make db-up` / `make db-shell` (ver [laboratorio](../../laboratorio/README.md)).

---

## Errores típicos

- Decir que CA es posible en un sistema distribuido real con particiones.
- Asignar a MongoDB AP o a Cassandra CP sin aclarar la configuración: en el examen, la respuesta de cátedra es **MongoDB CP, Cassandra AP**.
- Confundir persistencia políglota (bases) con programación políglota (lenguajes).
- Pensar que "sin esquema" significa "sin estructura": cada documento tiene estructura, pero no tiene que ser igual a la de los demás.

## Autoevaluación

1. ¿Qué diferencia hay entre sharding y replicación en cuanto a lo que resuelven?
2. ¿Qué sacrifica un sistema AP durante una partición?
3. Explicá con un ejemplo la consistencia eventual.
4. Para una red social con "amigos de amigos" y un catálogo de productos con atributos variables, ¿qué familias usarías?

<details><summary>Respuestas</summary>

1. Sharding reparte los datos (escala capacidad); replicación los copia (disponibilidad y tolerancia a fallos).
2. La consistencia: puede responder con datos desactualizados.
3. Publico una foto; un amigo la ve enseguida y otro, conectado a otra réplica, recién un segundo después. Al final, todos la ven.
4. Grafos (Neo4j) para la red; documentos (MongoDB) para el catálogo. Eso es persistencia políglota.
</details>

## Para seguir

- Página resumen: [NoSQL y CAP](../temas/15-nosql-y-cap.md), [persistencia políglota y Docker](../temas/07-persistencia-poliglota-y-docker.md).
- Siguiente: [Apunte 13 — MongoDB: modelado, CRUD e índices](13-mongodb-modelado-crud-indices.md).
