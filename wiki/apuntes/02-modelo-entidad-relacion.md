# Apunte 02 — Modelo de entidades y relaciones (MER / DERE)

> **Al terminar vas a poder:** leer y construir un diagrama de entidades y relaciones extendido, clasificar atributos, fijar cardinalidades mínimas y máximas con lectura *look-across*, y explicar entidades débiles y jerarquías (exclusiva vs. compartida, total vs. parcial). Son dos de las cuatro preguntas teóricas fijas de los parciales.
>
> **Fuentes:** T02 (clase 2), P01 (TP 1). Preguntas de examen: P14, p. 3.

---

## 1. Por qué modelar

Los datos solos no significan nada: la **estructura y el contexto** les dan significado. El lenguaje natural es ambiguo, así que se usan representaciones especializadas, igual que una partitura o un mapa. [T02, pp. 2–3]

Un **modelo de datos** es una herramienta intelectual para plasmar una interpretación del mundo real: tiene que ser expresivo (mostrar cómo se relacionan los datos) y abstracto (no romperse ante cada cambio). [T02, p. 4]

Modelar es representar la realidad *relevante* con la mayor fidelidad posible. No se puede modelar todo: hay que **delimitar el alcance** e ignorar lo que no sirve al propósito. [T02, p. 5]

### Las tres etapas del diseño

```text
Realidad ──► Modelo CONCEPTUAL ──► Esquema LÓGICO ──► Esquema FÍSICO
             (MER: qué existe)     (tablas, claves)    (archivos, índices)
```

[T02, p. 6]

El **modelo conceptual** es **independiente del SGBD**: describe qué información existe y cómo se vincula, sin decir cómo se guarda. El más usado es el **Modelo de Entidades y Relaciones** de Chen (1976–77); sus extensiones forman el **MER extendido (MERE)**. [T02, pp. 5, 7]

> **Pregunta de examen (P14):** "¿Qué es el modelo conceptual de datos? Indique los elementos de un DER." Respuesta: representación de la realidad independiente del SGBD; elementos: **entidades, atributos, relaciones, cardinalidades, identificadores, entidades débiles y jerarquías**. [P14, p. 3]

## 2. Los tres elementos básicos

| Elemento | Definición | Ejemplo |
|---|---|---|
| **Entidad** | Objeto real o abstracto que existe y sobre el cual se desea guardar información. | `ALUMNO`, `MATERIA`, `FACTURA` |
| **Relación** (interrelación) | Asociación entre entidades. | `CURSA` (alumno–materia) |
| **Atributo** | Característica de una entidad o de una relación. | `nombre`, `fecha_inscripción` |

[T02, p. 8] En el diagrama, las entidades van en rectángulos, las relaciones en rombos y los atributos junto a lo que describen. [T02, p. 9]

## 3. Entidades

### Conjunto entidad vs. instancia

`ALUMNO` es el **conjunto entidad** (el tipo). `123, Carlos Sánchez` es una **instancia** o ejemplar. [T02, p. 11]

### Las tres propiedades que debe cumplir algo para ser entidad

1. **Tiene sentido que exista** dentro del sistema.
2. **Cada ejemplar se distingue** de los demás.
3. **Todos los ejemplares tienen las mismas propiedades** (atributos). [T02, p. 13]

### Fuertes y débiles

- **Regular o fuerte:** sus ejemplares existen por sí mismos (`ALUMNO`).
- **Débil:** **su existencia y su identificación dependen** de un ejemplar de otra entidad (la fuerte o propietaria). Ejemplos de la cátedra: `COPIA_LIBRO` depende de `ORIGINAL_LIBRO`; `RENGLON_REMITO` de `REMITO`; `PROVINCIA` del `PAÍS`. [T02, p. 12]

La débil tiene una **clave parcial** que sólo la distingue *dentro* de su fuerte: el renglón 1 existe en todos los remitos; "remito 500, renglón 1" es único.

Fuerte y débil se vinculan con una relación binaria **(1,1) : (\*,N)**: del lado de la fuerte la cardinalidad es **siempre 1**, porque un renglón no puede existir sin remito ni pertenecer a dos remitos. [T02, p. 34]

> **Pregunta de examen (P14):** "Defina entidad débil y cómo se deriva al modelo lógico." Definición: la de arriba. Derivación: tabla propia cuya **clave primaria = clave de la fuerte (también FK) + clave parcial propia**. [T03, p. 22; P14, p. 3] Ver [apunte 03](03-derivacion-ddl-y-dml.md).

## 4. Atributos

Cada atributo tiene un **dominio** (entero, texto, fecha…). Se clasifica en cinco dimensiones: [T02, pp. 14–17]

| Dimensión | Opciones | Ejemplo |
|---|---|---|
| **Presencia** | obligatorio / opcional | `nombre` obligatorio; `tutor` opcional |
| **Cardinalidad** | univaluado / multivaluado | `edad` univaluado; `teléfonos` multivaluado |
| **Rol** | identificador principal (IP) / identificador alternativo / descriptor | `LU` IP; `DNI` alternativo; `apellido` descriptor |
| **Composición** | simple / compuesto | `dirección` = calle + número + piso + depto |
| **Origen** | nativo / derivado | `edad` derivada de `fecha_nac` |

Reglas sobre el identificador: [T02, pp. 18–19]

- Todo conjunto entidad tiene **al menos un identificador principal**; puede ser **compuesto**.
- ¿Puede ser **multivaluado**? **No**: tiene que dar un único valor por instancia.
- ¿Puede ser **opcional**? **No**: si falta, la instancia no se puede identificar.

## 5. Relaciones

Igual que con entidades: **conjunto relación** (el tipo, `CURSA`) e **instancia de relación** (Carlos cursa Bases de Datos). Una instancia es válida si satisface la frase "X cursa Y". [T02, pp. 21–22]

Características de un tipo de relación: [T02, p. 23]

- **Nombre** único.
- **Grado:** cantidad de entidades que participan → unaria (1), binaria (2), ternaria (3)… [T02, p. 24]
- **Cardinalidad** (tipo de correspondencia).
- Puede tener **atributos propios** (p. ej., `nota` en `CURSA`).

### Cardinalidad: mínimo y máximo

La cardinalidad se escribe como **(mín, máx)** sobre cada línea. [T02, pp. 26–27]

- **Máxima:** 1, N (variable) o un número fijo *a*.
- **Mínima:** **0 = opcional**, **1 = obligatoria** (mandatoria), o un número *a*. [T02, pp. 27, 33]

Según las máximas, las relaciones binarias son **1:1**, **1:N** o **N:N**. [T02, p. 25]

### Lectura *look-across* (estilo Chen) — lo más importante

La cátedra lee las cardinalidades **sobre la línea de la entidad destino**. [T02, p. 26] La pregunta es:

> "¿Con cuántos ejemplares de E2 se relaciona **cada** ejemplar de E1, como mínimo y como máximo?" → lo escribís **del lado de E2**.

Ejemplo de la cátedra: `ALUMNO —(0,N)— practica —(1,N)— DEPORTE` (en p. 32 la columna izquierda es el lado de `ALUMNO` y la derecha el de `DEPORTE`) significa: [T02, pp. 31–33]

- Un alumno practica **al menos uno** y puede practicar **varios** deportes → (1,N) escrito del lado de `DEPORTE`.
- Un deporte puede **no ser practicado por nadie** o por varios alumnos → (0,N) escrito del lado de `ALUMNO`.

**Método infalible:** escribí las dos frases en castellano antes de poner números.

1. "Cada alumno practica **como mínimo \_\_ y como máximo \_\_** deportes."
2. "Cada deporte es practicado por **como mínimo \_\_ y como máximo \_\_** alumnos."

### Patrones

- **1:N** — "Cada carrera pertenece a un único departamento; cada departamento tiene muchas carreras." [T02, p. 29]
- **N:N** — "Cada alumno practica varios deportes; cada deporte lo practican varios alumnos." [T02, p. 30]
- **Unaria (recursiva/reflexiva)** — una entidad consigo misma, con **roles**: "cada pieza forma parte de otras piezas / está formada por otras piezas". [T02, p. 28] Otro ejemplo clásico: `EMPLEADO` *es jefe de* `EMPLEADO`.

## 6. Jerarquías (relaciones ES-UN / ISA)

Un **supertipo** se especializa en **subtipos** que heredan sus atributos y agregan los propios. Hay dos preguntas **independientes**: [T02, p. 35]

| Pregunta | Opción A | Opción B |
|---|---|---|
| ¿Una instancia puede estar en varios subtipos? | **Exclusiva:** a lo sumo uno. | **Compartida (solapada):** puede estar en varios. |
| ¿Toda instancia del supertipo está en algún subtipo? | **Total:** sí, siempre. | **Parcial:** puede no estar en ninguno. |

Ejemplos:

- `VEHÍCULO` → `AUTO` / `MOTO`: **exclusiva** (un vehículo no es ambas cosas).
- `PERSONA` → `PROFESOR` / `ALUMNO`: **compartida** (un ayudante alumno es ambas).
- Si existen vehículos que no son ni auto ni moto (un camión no modelado), es **parcial**.

> **Pregunta de examen (P14):** "¿Qué diferencia hay entre una jerarquía exclusiva y una compartida?" Exclusiva: cada ocurrencia del supertipo pertenece **a lo sumo a un** subtipo. Compartida: **puede pertenecer a varios** a la vez. Dar un ejemplo de cada uno suma. [P14, p. 3]

Las jerarquías exclusivas necesitan un **atributo discriminante** (`tipo`) que dice a qué subtipo pertenece cada instancia; al derivar, va en la tabla del supertipo. [T03, p. 19]

## 7. Cómo construir un MER desde un enunciado

No hay un algoritmo, sólo heurísticas (Chen): [T02, p. 36]

1. **Sustantivos → candidatos a entidad** (o a atributo). "Los ALUMNOS cursan MATERIAS".
2. **Verbos → candidatos a relación**. "Los alumnos CURSAN materias".
3. Decidí qué datos guardar de cada entidad y de cada relación (atributos).
4. Para cada relación, escribí las dos frases y fijá **mín y máx**.
5. Preferí relaciones binarias; usá ternarias sólo cuando el hecho depende de las tres entidades a la vez.

### ¿Entidad o atributo?

Es entidad si necesita **identidad propia**, tiene **atributos propios** o se relaciona con **otras cosas**. Si sólo es un valor descriptivo, es atributo.

### Ejemplo guiado (de la clase)

"Sistema de compras: clientes con id, nombre y apellido, fecha de nacimiento, dirección y teléfono; opcionalmente otro teléfono y varios celulares. Facturas identificadas por tipo y número, con fecha, cliente, importe y los productos que la componen." [T02, p. 20]

- `CLIENTE` (IP `id`; `nombre_apellido`; `fecha_nac`; `dirección` **compuesto**; `teléfono` obligatorio; `teléfono_2` **opcional**; `celulares` **multivaluado**).
- `FACTURA` (IP **compuesto** `tipo + número`; `fecha`; `importe_total` — posiblemente **derivado**).
- `PRODUCTO` (IP `código`; `descripción`; `precio_actual`).
- `CLIENTE (1,1) — emite — (0,N) FACTURA`: cada factura es de exactamente un cliente; un cliente puede tener cero o muchas facturas. *(La línea (1,1) va del lado del cliente con look-across.)*
- `FACTURA — contiene — PRODUCTO`: N:N con atributos **de la relación** `cantidad` y `precio_unitario` (el precio vendido, que no tiene por qué ser el actual del producto).

> **Error clásico (TP 1):** guardar el *nombre del cliente* como atributo de la factura en lugar de relacionarlas, o usar el precio actual del producto como si fuera el histórico. El precio de la venta pertenece a la relación. [P01, p. 1]

---

## Errores típicos

- Leer las cardinalidades del lado equivocado. Siempre *look-across*.
- Confundir "(0,N)" con "cero o N exactos": es **de 0 a muchos**.
- Elegir como identificador un atributo opcional o multivaluado.
- Dibujar una débil con cardinalidad (0,1) hacia la fuerte: debe ser (1,1).
- Pensar que exclusiva/compartida y total/parcial son la misma pregunta.

## Autoevaluación

1. ¿Puede un identificador principal ser compuesto? ¿Y multivaluado? ¿Por qué?
2. "Un empleado trabaja en exactamente un departamento; un departamento tiene al menos un empleado." Escribí las cardinalidades con look-across.
3. ¿Por qué la cardinalidad del lado de la entidad fuerte es siempre 1 en una relación identificatoria?
4. `CUENTA` → `CAJA_AHORRO` / `CUENTA_CORRIENTE`, y toda cuenta es de alguno de los dos tipos y nunca de ambos. Clasificá la jerarquía.

<details><summary>Respuestas</summary>

1. Compuesto sí; multivaluado no, porque debe dar un único valor que distinga cada instancia.
2. `EMPLEADO —(1,N)— trabaja — (1,1)— DEPARTAMENTO`: del lado del departamento va (1,1) (cada empleado → exactamente un depto.); del lado del empleado va (1,N) (cada depto. → al menos un empleado).
3. Porque cada instancia débil depende de exactamente una fuerte para existir e identificarse: no puede tener cero ni dos propietarias.
4. Exclusiva y total.
</details>

## Para practicar

- TP 1: [consigna](../../material/catedra/practica/tp-01-modelos-diagramas.pdf) y [tu resolución](../../practica/tp-01/solucion.md).
- Página resumen: [Modelo de entidades y relaciones](../temas/02-modelo-entidad-relacion.md).
- Siguiente: [Apunte 03 — Derivación, DDL y DML](03-derivacion-ddl-y-dml.md).
