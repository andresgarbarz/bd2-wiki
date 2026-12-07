# Apunte 19 — Amazon DynamoDB

> **Al terminar vas a poder:** explicar qué es DynamoDB y en qué se diferencia del paper Dynamo, describir su modelo (tabla, ítem, atributos tipados), diferenciar clave simple (hash) y compuesta (hash + range), distinguir `get-item`, `query` y `scan`, comparar índices locales (LSI) y globales (GSI), explicar la capacidad provisionada (RCU/WCU) y la consistencia por ítem, y dar una clasificación CAP justificada.
>
> **Fuentes:** T20; P17. No hay preguntas de DynamoDB en tus parciales cargados.

---

## 1. Qué es

- Servicio NoSQL **totalmente administrado** de AWS (**propietario y pago**, con capa gratuita): no se instala ni se opera un servidor; AWS distribuye datos y tráfico entre servidores según la capacidad pedida. Anunciado el 18 de enero de 2012. [T20, pp. 4, 6]
- **Multimodelo:** clave-valor *y* documentos ("key-value plus"); en DB-Engines figura 2.º en ambas categorías. [T20, pp. 2–3]
- Datos en **SSD**, **replicados automáticamente en varias zonas de disponibilidad** de una región. [T20, p. 4]
- **No es el sistema del paper *Dynamo* (2007)**: toma su modelo de datos y su nombre, pero la implementación es distinta. Las ideas clave del paper: **sin modelo relacional, disponibilidad > consistencia, escalabilidad "infinita"**. Surgió porque en 2004 Amazon llegaba al límite de escala de su Oracle. [T20, pp. 4–5]
- Clientes: Airbnb, Adobe, Siemens, Comcast. [T20, p. 4]

## 2. Modelo de datos

| DynamoDB | Relacional |
|---|---|
| Tabla | Tabla |
| **Ítem** | Fila |
| **Atributo** | Columna |

[T20, p. 5]

- Un ítem puede tener **los atributos que quiera**, con un tope de **400 KB por ítem**. [T20, pp. 4, 11]
- Al crear la tabla **sólo se declaran los atributos de la clave**; los demás se agregan al insertar (¿esquema libre? la clase lo deja como reflexión: es libre salvo la clave). [T20, p. 17]
- **JSON tipado:** cada valor lleva su tipo (`"S"` string, `"N"` número, …), a diferencia de MongoDB. **No se admiten strings vacíos.** [T20, pp. 11–12]

```json
{ "Title": {"S": "Moby Dick"}, "PublishYear": {"N": "1851"}, "ISBN": {"N": "12345"} }
```

## 3. Claves: simple y compuesta

DynamoDB es en esencia clave-valor, con dos tipos de clave: [T20, pp. 10, 14]

- **Partition key = hash key:** la clave de acceso, que además decide **en qué partición** se guarda el ítem. (En la clase: "PK no es Primary Key", es *partition key*.)
- **Sort key = range key:** ordena los ítems **dentro** de una partición y permite **búsquedas por rango**.

| Clave | Composición | Ejemplo | Identifica el ítem |
|---|---|---|---|
| **Simple** | Sólo hash | `ShoppingCart` con `ItemName` | El hash solo (único) |
| **Compuesta** | Hash + range | `Books` con `Title` (hash) + `PublishYear` (range) | El par: el mismo título puede tener varias ediciones |

[T20, pp. 14, 22; P17, p. 2]

Es **la misma idea que Cassandra** (partition key + clustering) ([apunte 15](15-cassandra-modelo-y-cql.md)).

## 4. Operaciones (AWS CLI contra DynamoDB Local)

En el TP se usa **DynamoDB Local** en Docker (`amazon/dynamodb-local`, puerto 8000) y **cada comando lleva `--endpoint-url http://localhost:8000`**; `aws configure` acepta credenciales de relleno. [P17, p. 1; T20, pp. 7–8]

```bash
# Crear tabla con clave simple
aws dynamodb create-table --table-name ShoppingCart \
  --attribute-definitions AttributeName=ItemName,AttributeType=S \
  --key-schema AttributeName=ItemName,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=1,WriteCapacityUnits=1

# Clave compuesta
aws dynamodb create-table --table-name Books \
  --attribute-definitions AttributeName=Title,AttributeType=S AttributeName=PublishYear,AttributeType=N \
  --key-schema AttributeName=Title,KeyType=HASH AttributeName=PublishYear,KeyType=RANGE \
  --provisioned-throughput ReadCapacityUnits=1,WriteCapacityUnits=1

aws dynamodb put-item    --table-name ShoppingCart --item '{"ItemName": {"S": "Tickle Me Elmo"}}'
aws dynamodb get-item    --table-name ShoppingCart --key  '{"ItemName": {"S": "Tickle Me Elmo"}}'
aws dynamodb delete-item --table-name ShoppingCart --key  '{"ItemName": {"S": "Tickle Me Elmo"}}'
aws dynamodb scan        --table-name ShoppingCart                     # ≈ SELECT *
aws dynamodb scan        --table-name ShoppingCart --select "COUNT"    # ≈ SELECT COUNT(*)

# Query: ediciones de Moby Dick publicadas después de 1980
aws dynamodb query --table-name Books \
  --expression-attribute-values '{":title": {"S": "Moby Dick"}, ":year": {"N": "1980"}}' \
  --key-condition-expression 'Title = :title AND PublishYear > :year' \
  --projection-expression 'ISBN'
```

[T20, pp. 12–16, 22] (Se omitió `--endpoint-url` por brevedad.)

| Operación | Qué hace | Costo |
|---|---|---|
| `get-item` | Un ítem por su **clave completa** | Mínimo |
| `query` | Ítems de **una partición** (igualdad en el hash), opcionalmente con condición sobre el range | Bajo |
| `scan` | Recorre **toda la tabla** | Alto |

- `query` exige **igualdad sobre la partition key**; la condición de rango (`>`, `BETWEEN`, …) va sobre la sort key. Mismo principio que Cassandra.
- Si proyectás un atributo que algunos ítems no tienen (`Note`), esos ítems aparecen como `{}`: no se omiten. [T20, pp. 16–17]

## 5. Índices secundarios: LSI vs. GSI

Más allá de la clave, se pueden consultar otros atributos con índices: [T20, pp. 17–21]

| | **LSI** (*Local Secondary Index*) | **GSI** (*Global Secondary Index*) |
|---|---|---|
| Partition key | **La misma** que la tabla | **Cualquier atributo** |
| Sort key | **Otra** (alternativa) | Cualquiera / opcional |
| Alcance | Dentro de cada partición ("local") | Toda la tabla ("global") |
| ¿Se puede crear después? | **No: se define al crear la tabla** | **Sí** |
| Ejemplo de clase | `TemperatureIndex` sobre `SensorData`: hash `SensorId`, range `Temperature` | Buscar en `BonestormData` por `Avatar` |

> **TP 13, ej. 3 — diferencia entre LSI y GSI:** el LSI comparte la partition key de la tabla y sólo cambia la sort key, y hay que planificarlo al crear la tabla; el GSI puede usar cualquier atributo como clave y se puede agregar después. [P17, p. 2; T20, p. 18]

## 6. Capacidad y consistencia

- **Modo provisionado:** se reserva capacidad en **RCU** (lectura: **4 KB/s** por unidad) y **WCU** (escritura: **1 KB/s** por unidad). Se puede cambiar después; se suele empezar con 1 y 1. [T20, pp. 22–23]
- **Consistencia por ítem** (como a nivel fila en un relacional): **no hay operaciones atómicas entre ítems**; un `query` sobre un índice o un `scan` **puede no ver lo último**. [T20, p. 6]
- Lecturas **eventualmente consistentes** (por defecto) o **fuertemente consistentes**, que cuestan **el doble**. [T20, p. 23]

## 7. Fortalezas y debilidades (TP 13, ej. 6)

| Fortalezas | Debilidades |
|---|---|
| Sin instalación ni administración | **Aprovisionar capacidad** es delicado |
| Escala casi sin límite (si hay presupuesto) | **Planificar los índices** (LSI fijos desde el inicio) |
| Índices secundarios y consultas por rango, raros en NoSQL | Hacer **encajar el modelo con el particionamiento** |
| Integración con el ecosistema AWS | **Costo** y dependencia del proveedor (*lock-in*) |
| | Sin consultas estilo SQL ni joins; consistencia sólo por ítem |

[T20, pp. 6, 32–33] Conclusión del libro: si no tenés un problema "con forma de DynamoDB", probablemente te conviene PostgreSQL u otra relacional. [T20, pp. 32–33]

**Cuándo usarla:** acceso por clave a gran escala y latencia predecible (carritos, sesiones, perfiles, IoT por sensor y tiempo), sin querer operar servidores. (Síntesis del agente.)

## 8. CAP (TP 13, ej. 7)

- T20 **no** asigna una etiqueta al servicio DynamoDB. La guía visual pone al **paper Dynamo** en **AP** (con Cassandra y Riak). [T20, p. 31; [figura](../../material/figuras/T20-p31-guia-visual-cap.png)]
- Respuesta razonada: **AP por diseño** (lecturas eventualmente consistentes por defecto, replicación entre zonas, herencia de Dynamo: disponibilidad > consistencia), con la opción de pedir lecturas fuertemente consistentes por operación, como en Cassandra. (Argumentación del agente a partir de [T20, pp. 5, 6, 23, 31].)
- Ver [dudas](../dudas-y-conflictos.md) para las etiquetas CAP que no coinciden entre unidades.

---

## Errores típicos

- Decir que DynamoDB **es** el sistema del paper Dynamo.
- Leer "PK" como primary key (es partition key).
- Creer que se puede agregar un LSI a una tabla existente.
- Usar `scan` para lo que resuelve un `query`.
- Pensar que una consulta sobre un índice siempre ve el último valor.
- Olvidar `--endpoint-url` al trabajar con DynamoDB Local.

## Autoevaluación

1. Tabla `Pedidos` con hash `ClienteId` y range `Fecha`. ¿Cómo obtenés los pedidos de un cliente en marzo? ¿Y todos los pedidos de marzo de todos los clientes?
2. ¿Por qué un LSI hay que pensarlo al crear la tabla?
3. Un ítem de 6 KB, ¿cuántas RCU consume una lectura fuertemente consistente? ¿Y una eventual?
4. ¿Qué diferencia hay entre `get-item` y `query`?

<details><summary>Respuestas</summary>

1. `query` con `ClienteId = :c AND Fecha BETWEEN :ini AND :fin`. Para todos los clientes, o un `scan` con filtro (caro) o un **GSI** con partition key por mes (p. ej. `Mes`).
2. Porque DynamoDB no permite crearlo ni modificarlo después.
3. 6 KB / 4 KB → 2 RCU (redondeando hacia arriba); la eventual cuesta la mitad, 1 RCU. (El redondeo es complemento del agente.)
4. `get-item` trae un ítem con la clave completa; `query` trae los ítems de una partición, opcionalmente filtrados por rango de la sort key.
</details>

## Para practicar

- [TP 13 — DynamoDB](../../practica/tp-13/README.md) (consigna incorporada; sin resolución en la wiki).
- Página resumen: [DynamoDB](../temas/25-dynamodb.md).
- Volver al [índice de apuntes](README.md).
