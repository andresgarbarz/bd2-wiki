# Apunte 01 — Fundamentos de los SGBD

> **Al terminar vas a poder:** definir qué es un SGBD y para qué sirve, explicar por qué reemplaza al manejo de archivos, distinguir los tres niveles de abstracción, nombrar los lenguajes (DDL/DML) y los módulos internos, y responder la típica pregunta teórica "¿Qué es un SGBD?" del examen.
>
> **Fuentes:** T01 (clase 1). Pregunta de examen en P14, p. 3.

---

## 1. La idea en una frase

Un **sistema gestor de bases de datos** (SGBD, en inglés DBMS) es **una colección de datos interrelacionados más un conjunto de programas para acceder a ellos**. A la colección de datos se la llama *base de datos*; al software que la administra, *gestor*. [T01, p. 3]

Su objetivo principal: **almacenar y recuperar información de manera práctica y eficiente**, incluso cuando el volumen es grande. Para eso tiene que permitir dos cosas:

1. **Definir estructuras** donde guardar la información (tablas, colecciones, índices…).
2. **Manipular** esa información (consultar, insertar, modificar, borrar). [T01, p. 3]

Ejemplos de uso: bancos, aerolíneas, universidades, tarjetas de crédito, telecomunicaciones, ventas, producción y almacenes. [T01, p. 4]

## 2. ¿Por qué no alcanza con archivos?

Antes de los SGBD, cada sistema guardaba registros en archivos del sistema operativo y cada programa de aplicación sabía leer y escribir "su" archivo. Eso genera siete problemas que conviene saber de memoria, porque **justifican cada función del SGBD**: [T01, p. 5]

| Problema del sistema de archivos | Ejemplo | Qué hace el SGBD para evitarlo |
|---|---|---|
| **Redundancia e inconsistencia** | El domicilio del cliente está en el archivo de ventas y en el de cobranzas; se actualiza uno solo. | Un único esquema integrado; restricciones. |
| **Dificultad de acceso** | Para cada consulta nueva hay que escribir un programa nuevo. | Lenguaje de consultas declarativo (SQL). |
| **Aislamiento de datos** | Datos dispersos en archivos con formatos distintos. | Modelo de datos común. |
| **Problemas de integridad** | La regla "saldo ≥ 0" está escondida en el código de cada programa. | Restricciones declaradas en el esquema. |
| **Problemas de atomicidad** | Se cae el sistema a mitad de una transferencia: se debitó pero no se acreditó. | Transacciones (todo o nada). |
| **Anomalías de acceso concurrente** | Dos cajeros leen el mismo saldo y ambos lo actualizan. | Control de concurrencia. |
| **Problemas de seguridad** | Cualquier programa puede leer cualquier archivo. | Autorización por usuario, objeto y operación. |

> **Truco de examen:** si te preguntan "¿Qué es un SGBD?", no te quedes en la definición. Agregá *qué garantiza*: integridad, atomicidad/recuperación ante fallos, concurrencia y seguridad. Eso muestra que entendiste para qué existe. (Así lo respondiste vos en tus ejercicios tipo parcial, y es la respuesta correcta.)

## 3. Abstracción: los tres niveles

Un propósito central del SGBD es **esconder cómo se guardan los datos**. Para eso se piensa en tres niveles: [T01, p. 6]

| Nivel | Pregunta | Ejemplo |
|---|---|---|
| **Físico** (el más bajo) | ¿Cómo se almacenan *realmente*? | Páginas en disco, archivos, índices B-tree. |
| **Lógico** | ¿Qué datos hay y cómo se relacionan? | Tablas `Alumno`, `Materia`, `Cursa` con sus claves. |
| **De vistas** (el más alto) | ¿Qué subconjunto ve cada usuario? | Una vista para bedelía sin los datos de salud. |

La consecuencia práctica es la **independencia de datos**: se puede cambiar un índice (nivel físico) sin reescribir las consultas, o agregar una vista para un usuario sin tocar las tablas. *(La expresión "independencia de datos" es complemento del agente: no consta textualmente en T01.)*

## 4. Modelos de datos

Por debajo de la estructura de una base está el **modelo de datos**: un conjunto de herramientas conceptuales para describir **datos, relaciones, semántica y restricciones**. [T01, p. 7]

- **Modelo entidad–relación (MER):** gráfico, se usa para *diseñar* (apunte 02).
- **Modelo relacional:** tablas; se usa para *almacenar* (apunte 03).
- Otros: orientado a objetos, objeto-relacional, semiestructurado (de ahí salen los documentos JSON de MongoDB, apunte 13). [T01, p. 7]

## 5. Lenguajes

- **Esquema:** el diseño general de la base. [T01, p. 8]
- **DDL / LDD (lenguaje de definición):** define el esquema → `CREATE`, `ALTER`, `DROP`.
- **DML / LMD (lenguaje de manipulación):** accede y modifica datos → `SELECT`, `INSERT`, `UPDATE`, `DELETE`.
  - **Declarativos (no procedimentales):** decís *qué* querés, no *cómo* obtenerlo. SQL es declarativo. Son los más usados hoy.
  - **Procedimentales:** decís paso a paso cómo obtenerlo.
- Las aplicaciones acceden mediante interfaces como **ODBC** y **JDBC**. [T01, p. 8]

> Ejemplo: `SELECT nombre FROM alumno WHERE lu = 123;` no dice si usar un índice o recorrer la tabla; eso lo decide el optimizador (apunte 06).

## 6. Usuarios y DBA

Hay usuarios normales, programadores de aplicaciones y **administradores (DBA)**. Funciones del DBA: [T01, p. 9]

- definir el esquema y la organización física;
- definir estructuras y métodos de acceso (índices);
- otorgar autorizaciones (apunte 09);
- mantener la base (backups, espacio, rendimiento).

## 7. Módulos internos del SGBD

| Módulo | Responsabilidad |
|---|---|
| **Gestor de transacciones** | Mantener la base consistente pese a fallos, y que las transacciones concurrentes no entren en conflicto. |
| **Procesador de consultas** | Compilar y ejecutar sentencias DDL y DML (incluye al optimizador). |
| **Gestor de almacenamiento** | Hacer de interfaz entre los datos de bajo nivel guardados y las aplicaciones/consultas. |

[T01, p. 10]

## 8. Arquitecturas de aplicación

- **Dos capas:** el cliente (front end) habla directo con el servidor de base de datos.
- **Tres capas:** entre el cliente y la base hay un **servidor de aplicaciones** que concentra la lógica. [T01, p. 11]

Hoy casi todo es de tres capas (navegador → backend → base). El TPO es un ejemplo: la aplicación Python es la capa intermedia.

La clase también presenta PostgreSQL: open source, nacido del proyecto Ingres de Berkeley, primera versión en 1997, multiplataforma y escrito en C. [T01, p. 12] En esta materia vas a ver ejemplos en PostgreSQL y en MySQL; el laboratorio usa MySQL (ver el [apunte 03](03-derivacion-ddl-y-dml.md#dialectos-postgresql-vs-mysql)).

---

## Errores típicos

- Confundir **base de datos** (los datos) con **SGBD** (el software).
- Decir que el nivel de vistas "es donde están las vistas SQL" y nada más: es el nivel de **lo que ve cada usuario**; las vistas SQL son una forma de implementarlo.
- Pensar que "declarativo" significa "sin programación": significa que no se especifica el procedimiento de acceso.

## Autoevaluación

1. ¿Qué problema del manejo de archivos aparece si el mismo cliente tiene dos domicilios distintos en dos archivos?
2. ¿En qué nivel de abstracción describís que `Alumno` se relaciona con `Materia`? ¿Y que la tabla tiene un índice B-tree sobre `lu`?
3. Nombrá los tres módulos del SGBD y qué hace cada uno.
4. Respondé como en el examen: "¿Qué es un SGBD?" (3 o 4 líneas).

<details><summary>Respuestas</summary>

1. Redundancia e inconsistencia de datos.
2. Lógico; físico.
3. Gestor de transacciones (consistencia ante fallos y concurrencia), procesador de consultas (compila y ejecuta DDL/DML), gestor de almacenamiento (interfaz entre datos físicos y programas).
4. Un SGBD es una colección de datos interrelacionados y un conjunto de programas para definirlos, almacenarlos y recuperarlos de forma práctica y eficiente. Se ubica entre los usuarios y los datos y se ocupa de la integridad, la atomicidad y recuperación ante fallos, el acceso concurrente y la seguridad.
</details>

## Para seguir

- Siguiente: [Apunte 02 — Modelo de entidades y relaciones](02-modelo-entidad-relacion.md).
- Página resumen de la wiki: [Introducción a SGBD](../temas/01-introduccion-sgbd.md).
