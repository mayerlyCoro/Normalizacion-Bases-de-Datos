# 🗃️ Normalización de bases de datos: de 1FN a 3FN

<div align="center">

**GUÍA DE ESTUDIO Y PRÁCTICA · BASES DE DATOS RELACIONALES**

![MySQL](https://img.shields.io/badge/MySQL-SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Nivel](https://img.shields.io/badge/Nivel-Inicial%20a%20intermedio-16803C?style=flat-square)
![Formas normales](https://img.shields.io/badge/Formas%20normales-1FN%20%7C%202FN%20%7C%203FN-7950A2?style=flat-square)

*De una tabla desordenada a una base de datos bien diseñada.*

</div>

### 🚀 Tu ruta de aprendizaje

```mermaid
flowchart LR
    A[Tabla sin normalizar] --> B[1FN: un valor por celda]
    B --> C[2FN: toda la clave]
    C --> D[3FN: sin dependencias transitivas]
    style A fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    style B fill:#fef3c7,stroke:#b45309,color:#78350f
    style C fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style D fill:#dcfce7,stroke:#15803d,color:#14532d
```

| 🔴 1FN | 🟠 2FN | 🟢 3FN |
|---|---|---|
| ¿Hay listas en las celdas? | ¿Un dato depende de parte de la clave? | ¿Un dato depende de otro atributo no clave? |
| Separa valores. | Separa dependencias parciales. | Separa dependencias transitivas problemáticas. |


> [!NOTE]
> **🎯 Objetivo:** aprender a reconocer problemas de diseño, identificar dependencias funcionales y transformar una tabla sin normalizar en un conjunto de tablas relacionadas, sin perder información.

## 🧭 Índice

- 🧠 [1. Qué es normalizar](#capitulo-1)
- 🧩 [2. Conceptos fundamentales](#capitulo-2)
- 1️⃣ [3. Primera forma normal](#capitulo-3)
- 2️⃣ [4. Segunda forma normal](#capitulo-4)
- 3️⃣ [5. Tercera forma normal](#capitulo-5)
- 🎓 [6. Ejemplo completo: universidad](#capitulo-6)
- 💻 [7. Implementación en MySQL](#capitulo-7)
- 📝 [8. Ejercicios para practicar](#capitulo-8)
- 🏁 [9. Resumen y autoevaluación](#capitulo-9)

<a id="capitulo-1"></a>

---

## 🧠 1. Qué es normalizar

La normalización es un proceso de diseño que organiza los datos en relaciones (tablas) para reducir redundancias innecesarias y evitar inconsistencias. No significa simplemente crear muchas tablas: significa guardar cada hecho donde corresponde y relacionarlo con los demás mediante claves.

### 💡 1.1. ¿Qué sucede si guardamos todo en una tabla?

Observa el ejemplo de ventas de las diapositivas:

| id_venta | cliente | teléfono | producto | categoría | precio | proveedor | ciudad_proveedor |
|---|---|---|---|---|---:|---|---|
| 1 | Ana | 70111111 | Laptop | Tecnología | 5200 | TecnoBol | La Paz |
| 2 | Ana | 70111111 | Mouse | Tecnología | 80 | TecnoBol | La Paz |
| 3 | Luis | 71222222 | Silla | Muebles | 350 | MuebleSur | Sucre |

Aquí se mezclan hechos sobre clientes, productos, proveedores y ventas. Ana y su teléfono aparecen dos veces, igual que el proveedor TecnoBol y su ciudad.

### 💡 1.2. Las tres anomalías

| Anomalía | ¿Qué significa? | Ejemplo |
|---|---|---|
| Inserción | No se puede registrar un hecho independiente sin registrar otro. | Si la única tabla exige una venta, no podemos registrar un nuevo proveedor sin inventar una venta. |
| Actualización | Un mismo hecho debe modificarse en varias filas. | Ana cambia su teléfono: si actualizamos solo la primera venta, tendremos dos teléfonos contradictorios. |
| Eliminación | Al eliminar un hecho se pierde otro que queríamos conservar. | Si borramos la única venta de una silla, también desaparecen sus datos del único registro donde se guardaban. |

La solución es separar los datos según sus dependencias. Repetir una clave foránea en varias filas sí es normal: representa relaciones, no necesariamente redundancia problemática.

<a id="capitulo-2"></a>

---

## 🧩 2. Conceptos fundamentales

| Concepto | Explicación | Ejemplo |
|---|---|---|
| Entidad | Objeto del que queremos guardar información. | Estudiante, materia. |
| Atributo | Característica de una entidad. | Nombre, edad. |
| Registro o tupla | Una fila de la tabla. | Los datos de Ana. |
| Clave candidata | Conjunto mínimo de atributos que identifica una fila de manera única. | Código de estudiante, si es único. |
| Clave primaria (PK) | Clave candidata elegida como identificador principal. | id_estudiante. |
| Clave foránea (FK) | Atributo o conjunto que referencia una clave de otra tabla (o de la misma tabla). | id_carrera en estudiante. |
| Clave compuesta | Clave formada por más de un atributo. | id_estudiante + id_materia. |
| Atributo atómico | Valor tratado como una unidad según las necesidades del sistema. | Una nota. |
| Atributo multivaluado | Atributo que admite varios valores para una entidad. | Varios teléfonos de un cliente. |
| Atributo compuesto | Atributo que puede desglosarse en componentes con significado. | Dirección: calle, número, ciudad. |

### 💡 2.1. Clave simple frente a clave compuesta

En ESTUDIANTE, `id_estudiante` identifica a una persona. En INSCRIPCION, un estudiante puede cursar varias materias y una materia puede tener varios estudiantes.

| id_estudiante | id_materia | nota |
|---|---|---:|
| E01 | M01 | 88 |
| E01 | M02 | 75 |
| E02 | M01 | 92 |

Ni E01 ni M01 identifican una fila por separado. La combinación `(id_estudiante, id_materia)` sí identifica la inscripción, si solo permitimos una inscripción por estudiante y materia. Si permitimos repetir una materia en diferentes gestiones, debemos incorporar la gestión u otro identificador adecuado.

### 💡 2.2. Dependencia funcional

Se escribe `A → B` y significa que un mismo valor de A determina siempre un mismo valor de B, según las reglas del negocio.

```text
id_estudiante → nombre_estudiante
id_materia → nombre_materia
(id_estudiante, id_materia) → nota
```

Si sabemos el código del estudiante, sabemos su nombre. Pero conocer su nombre no garantiza conocer su código: dos personas pueden llamarse Ana.

Las dependencias no se deducen únicamente de unos cuantos registros. Deben cumplirse en todos los datos válidos del sistema.

### 💡 2.3. Tres tipos que debes distinguir

| Tipo | Ejemplo | Interpretación |
|---|---|---|
| Total | (estudiante, materia) → nota | Se necesita toda la clave compuesta. |
| Parcial | estudiante → nombre_estudiante | Basta una parte de la clave compuesta. |
| Transitiva | empleado → departamento → nombre_departamento | Un hecho depende de otro atributo intermedio. |

<a id="capitulo-3"></a>

---

## 1️⃣ 3. Primera forma normal (1FN)

> [!TIP]
> **Pregunta clave: ¿cada celda tiene un solo valor y cada fila puede identificarse?**

Una relación en 1FN no contiene listas dentro de una celda ni grupos de columnas repetidos. Los valores se manejan individualmente y se identifica cada registro.

### 🧪 3.1. Ejemplo: materias de una estudiante

**❌ Tabla inicial:**

| id_estudiante | nombre | materias |
|---|---|---|
| 1 | Ana | Matemáticas, Física, Química |

> [!WARNING]
> **Problema:** la celda `materias` contiene tres valores independientes. No podemos tratarlos cómodamente como registros individuales.

**✅ Solución mínima en 1FN:**

| id_estudiante | nombre | materia |
|---|---|---|
| 1 | Ana | Matemáticas |
| 1 | Ana | Física |
| 1 | Ana | Química |

En este ejemplo la clave puede ser `(id_estudiante, materia)`, suponiendo que los nombres identifican materias de forma única y que no se repiten inscripciones. En un sistema real es preferible usar códigos de materia.

**¿Por qué se repite Ana?** Porque todavía estamos resolviendo la atomicidad. La 1FN no obliga a eliminar todas las repeticiones. Las siguientes formas normales corrigen otras dependencias.

### 🧪 3.2. Ejemplo: varios teléfonos y correos

| id_cliente | nombre | telefonos | correos |
|---|---|---|---|
| 1 | Luis | 71111111, 72222222 | luis@gmail.com, luis@hotmail.com |

Como teléfonos y correos son listas independientes, podemos separarlos directamente en tres tablas:

**CLIENTES**

| id_cliente (PK) | nombre |
|---|---|
| 1 | Luis |

**TELEFONOS_CLIENTE** (PK compuesta: id_cliente, telefono)

| id_cliente (FK) | telefono |
|---|---|
| 1 | 71111111 |
| 1 | 72222222 |

**CORREOS_CLIENTE** (PK compuesta: id_cliente, correo)

| id_cliente (FK) | correo |
|---|---|
| 1 | luis@gmail.com |
| 1 | luis@hotmail.com |

Así no inventamos una relación entre un teléfono y un correo que no existe.

Tampoco es una buena solución usar `telefono1`, `telefono2`, `telefono3`: si aparece un cuarto teléfono habría que cambiar la estructura de la tabla.

> Un nombre completo no tiene que dividirse obligatoriamente en 1FN. Si el sistema lo trata como una sola unidad, puede ser atómico; si necesita consultar nombres y apellidos por separado, conviene separarlos.

<a id="capitulo-4"></a>

---

## 2️⃣ 4. Segunda forma normal (2FN)

> [!TIP]
> **Pregunta clave: ¿cada atributo no clave depende de toda la clave candidata y no solo de una parte?**

Primero debemos cumplir 1FN. Después eliminamos dependencias parciales: ningún atributo no primo (que no pertenece a ninguna clave candidata) debe depender de un subconjunto propio de una clave candidata. En los ejemplos sencillos analizaremos la clave primaria compuesta. Si todas las claves candidatas son simples, la 2FN se cumple automáticamente una vez alcanzada 1FN.

### 🧪 4.1. Ejemplo: inscripción de estudiantes

| id_estudiante | id_materia | nombre_estudiante | nombre_materia | nota |
|---|---|---|---|---:|
| 1 | BD01 | Ana | Base de Datos | 88 |
| 1 | PR01 | Ana | Programación | 75 |
| 2 | BD01 | Luis | Base de Datos | 92 |

Clave compuesta: `(id_estudiante, id_materia)`.

| Atributo | Depende de | ¿Problema de 2FN? |
|---|---|---|
| nombre_estudiante | id_estudiante | Sí, dependencia parcial. |
| nombre_materia | id_materia | Sí, dependencia parcial. |
| nota | id_estudiante + id_materia | No, dependencia total. |

Si cambiamos la materia, el nombre de Ana no cambia. Si cambiamos el estudiante, el nombre de Base de Datos no cambia. Pero para saber la nota necesitamos tanto el estudiante como la materia.

**Solución: ESTUDIANTE**

| id_estudiante (PK) | nombre |
|---|---|
| 1 | Ana |
| 2 | Luis |

**MATERIA**

| id_materia (PK) | nombre |
|---|---|
| BD01 | Base de Datos |
| PR01 | Programación |

**INSCRIPCION** (PK compuesta: id_estudiante, id_materia)

| id_estudiante (FK) | id_materia (FK) | nota |
|---|---|---:|
| 1 | BD01 | 88 |
| 1 | PR01 | 75 |
| 2 | BD01 | 92 |

Ahora cada nombre se almacena donde corresponde y la nota sigue vinculada a ambos códigos. Podemos reconstruir los registros con JOIN.

### 💡 4.2. Otro ejemplo: detalle de venta

| id_venta | id_producto | nombre_producto | cantidad | precio_unitario |
|---|---|---|---:|---:|
| 100 | P10 | Mouse | 2 | 80 |
| 101 | P10 | Mouse | 3 | 80 |

Suponiendo un precio fijo de catálogo, `id_producto → nombre_producto, precio_unitario`. La cantidad depende de `(id_venta, id_producto)`.

Solución:

- PRODUCTO(id_producto PK, nombre_producto, precio_unitario)
- DETALLE_VENTA(id_venta, id_producto FK, cantidad), PK compuesta: (id_venta, id_producto).

En un sistema completo, `id_venta` también referencia la tabla VENTA. Si el precio es el realmente cobrado en cada venta y puede variar, debe conservarse en DETALLE_VENTA: no depende necesariamente solo del producto. La normalización depende de las reglas del negocio.

<a id="capitulo-5"></a>

---

## 3️⃣ 5. Tercera forma normal (3FN)

> [!TIP]
> **Pregunta clave: ¿un atributo descriptivo depende de otro atributo no clave en vez de depender directamente de la clave?**

Primero cumplimos 2FN. En los casos habituales de claves simples, eliminamos las dependencias transitivas entre atributos no clave. La idea es que cada hecho descriptivo permanezca en la entidad que lo determina.

### 🧪 5.1. Ejemplo: empleados y departamentos

| id_empleado | nombre | id_departamento | nombre_departamento |
|---|---|---|---|
| 7 | María | D02 | Sistemas |
| 8 | Pedro | D02 | Sistemas |
| 9 | Rosa | D03 | Contabilidad |

Clave primaria: id_empleado. Todos los valores son individuales y la clave candidata es simple, por lo que cumple 1FN y 2FN bajo las reglas del ejemplo.

Pero existe esta cadena:

```text
id_empleado → id_departamento → nombre_departamento
```

El nombre del departamento no depende directamente del empleado: depende del código del departamento. Si Sistemas cambia de nombre, tendríamos que modificar varias filas.

**Solución: DEPARTAMENTO**

| id_departamento (PK) | nombre_departamento |
|---|---|
| D02 | Sistemas |
| D03 | Contabilidad |

**EMPLEADO**

| id_empleado (PK) | nombre | id_departamento (FK) |
|---|---|---|
| 7 | María | D02 |
| 8 | Pedro | D02 |
| 9 | Rosa | D03 |

No eliminamos `id_departamento` del empleado: es la clave foránea que permite recuperar la información del departamento.

### 🧪 5.2. Ejemplo: clientes y ciudades

| id_cliente | nombre | id_ciudad | nombre_ciudad | departamento |
|---|---|---|---|---|
| 1 | Ana | C01 | Sucre | Chuquisaca |
| 2 | Luis | C01 | Sucre | Chuquisaca |

Dependencias:

```text
id_cliente → nombre, id_ciudad
id_ciudad → nombre_ciudad, departamento
```

Solución: CLIENTE(id_cliente PK, nombre, id_ciudad FK) y CIUDAD(id_ciudad PK, nombre_ciudad, departamento).

### 🧪 5.3. Ejemplo: productos y categorías

| id_producto | nombre_producto | id_categoria | nombre_categoria | descripcion_categoria |
|---|---|---|---|---|
| P1 | Laptop | CAT1 | Tecnología | Equipos y accesorios |
| P2 | Mouse | CAT1 | Tecnología | Equipos y accesorios |

Como el código de categoría determina su nombre y descripción, los guardamos en CATEGORIA. PRODUCTO conserva el código de categoría como FK.

**Precisión técnica:** formalmente, para cada dependencia funcional no trivial `X → A`, la 3FN exige que X sea superclave o que A sea un atributo primo (pertenezca a alguna clave candidata). Los ejemplos de esta guía usan la regla introductoria de eliminar dependencias transitivas problemáticas.

<a id="capitulo-6"></a>

---

## 🎓 6. Ejemplo completo: universidad

Este caso complementa las diapositivas y conecta con las cuatro entidades trabajadas en MySQL. Para facilitar el análisis, asumimos que cada estudiante pertenece a una carrera, cada materia pertenece a una carrera y solo hay una inscripción por pareja estudiante-materia. Los datos son ficticios.

### 🔧 Paso 0. Tabla sin normalizar

| id_estudiante | nombre | edad | id_carrera | carrera | facultad | duracion | materias (código, nombre, semestre, nota) |
|---|---|---:|---|---|---|---:|---|
| 1 | Ana | 20 | 1 | Sistemas | Ingeniería | 5 | (1, Programación, 1, 85); (4, Base de Datos, 4, 90) |
| 4 | Luis | 23 | 1 | Sistemas | Ingeniería | 5 | (4, Base de Datos, 4, 70) |
| 2 | Carlos | 22 | 2 | Derecho | Derecho | 5 | (2, Derecho Civil, 3, 70) |

Problemas: varias materias por celda, repetición de datos de carrera y mezcla de datos de estudiante, materia e inscripción.

### 🔧 Paso 1. Aplicar 1FN

Separamos los valores de materias en filas y columnas individuales. Cada fila representa una inscripción. Distinguimos carrera del estudiante y carrera de la materia, aunque coincidan en estos datos.

| estudiante_id | estudiante | edad | carrera_est_id | carrera_est | facultad_est | duracion_est | materia_id | materia | semestre | carrera_mat_id | nota |
|---|---|---:|---|---|---|---:|---|---|---:|---|---:|
| 1 | Ana | 20 | 1 | Sistemas | Ingeniería | 5 | 1 | Programación | 1 | 1 | 85 |
| 1 | Ana | 20 | 1 | Sistemas | Ingeniería | 5 | 4 | Base de Datos | 4 | 1 | 90 |
| 4 | Luis | 23 | 1 | Sistemas | Ingeniería | 5 | 4 | Base de Datos | 4 | 1 | 70 |
| 2 | Carlos | 22 | 2 | Derecho | Derecho | 5 | 2 | Derecho Civil | 3 | 2 | 70 |

Clave candidata: `(estudiante_id, materia_id)`. Cada celda tiene un valor y las cuatro inscripciones son identificables.

### 🔧 Paso 2. Aplicar 2FN

Identificamos dependencias:

```text
estudiante_id → estudiante, edad, carrera_est_id, carrera_est, facultad_est, duracion_est
materia_id → materia, semestre, carrera_mat_id
(estudiante_id, materia_id) → nota
```

Los datos del estudiante y de la materia dependen de partes de la clave compuesta. Los separamos, dejando la nota en la inscripción.

**ESTUDIANTE (todavía en 2FN)**

| id_estudiante | nombre | edad | id_carrera | carrera | facultad | duracion |
|---|---|---:|---|---|---|---:|
| 1 | Ana | 20 | 1 | Sistemas | Ingeniería | 5 |
| 4 | Luis | 23 | 1 | Sistemas | Ingeniería | 5 |
| 2 | Carlos | 22 | 2 | Derecho | Derecho | 5 |

**MATERIA**

| id_materia | nombre | semestre | id_carrera |
|---|---|---:|---|
| 1 | Programación | 1 | 1 |
| 4 | Base de Datos | 4 | 1 |
| 2 | Derecho Civil | 3 | 2 |

**INSCRIPCION**

| id_estudiante | id_materia | nota |
|---|---|---:|
| 1 | 1 | 85 |
| 1 | 4 | 90 |
| 4 | 4 | 70 |
| 2 | 2 | 70 |

### 🔧 Paso 3. Aplicar 3FN

Todavía hay una dependencia transitiva en ESTUDIANTE:

```text
id_estudiante → id_carrera → carrera, facultad, duracion
```

Creamos CARRERA y dejamos solamente su código en ESTUDIANTE. MATERIA también referencia CARRERA.

**CARRERA**

| id_carrera (PK) | nombre | facultad | duracion |
|---|---|---|---:|
| 1 | Sistemas | Ingeniería | 5 |
| 2 | Derecho | Derecho | 5 |

**ESTUDIANTE**

| id_estudiante (PK) | nombre | edad | id_carrera (FK) |
|---|---|---:|---|
| 1 | Ana | 20 | 1 |
| 4 | Luis | 23 | 1 |
| 2 | Carlos | 22 | 2 |

MATERIA e INSCRIPCION conservan los registros del paso anterior. Para mantener las cuatro columnas del laboratorio podemos agregar `id_inscripcion` como clave primaria y una restricción UNIQUE sobre la pareja estudiante-materia.

```mermaid
erDiagram
    CARRERA ||--o{ ESTUDIANTE : pertenece
    CARRERA ||--o{ MATERIA : contiene
    ESTUDIANTE ||--o{ INSCRIPCION : realiza
    MATERIA ||--o{ INSCRIPCION : corresponde
    CARRERA {
        int id_carrera PK
        string nombre
        string facultad
        int duracion
    }
    ESTUDIANTE {
        int id_estudiante PK
        string nombre
        int edad
        int id_carrera FK
    }
    MATERIA {
        int id_materia PK
        string nombre
        int semestre
        int id_carrera FK
    }
    INSCRIPCION {
        int id_inscripcion PK
        int id_estudiante FK
        int id_materia FK
        int nota
    }
```

Bajo las dependencias indicadas, las cuatro tablas cumplen 3FN. Si la facultad tuviera código y otros datos propios, podría ser necesario crear también una tabla FACULTAD. La normalización no exige una cantidad fija de tablas.

<a id="capitulo-7"></a>

---

## 💻 7. Implementación en MySQL

Este ejemplo usa una base separada para no modificar la base `universidad` del laboratorio. Ejecutar una vez en una base nueva. Abrir CMD e ingresar:

```cmd
mysql -u root -p
```

Introducir la contraseña de MySQL y ejecutar:

```sql
CREATE DATABASE universidad_normalizada;
USE universidad_normalizada;

CREATE TABLE carrera (
    id_carrera INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    facultad VARCHAR(100) NOT NULL,
    duracion INT NOT NULL
);

CREATE TABLE estudiante (
    id_estudiante INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    edad INT NOT NULL,
    id_carrera INT NOT NULL,
    FOREIGN KEY (id_carrera) REFERENCES carrera(id_carrera)
);

CREATE TABLE materia (
    id_materia INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    semestre INT NOT NULL,
    id_carrera INT NOT NULL,
    FOREIGN KEY (id_carrera) REFERENCES carrera(id_carrera)
);

CREATE TABLE inscripcion (
    id_inscripcion INT PRIMARY KEY,
    id_estudiante INT NOT NULL,
    id_materia INT NOT NULL,
    nota INT NOT NULL,
    UNIQUE (id_estudiante, id_materia),
    FOREIGN KEY (id_estudiante) REFERENCES estudiante(id_estudiante),
    FOREIGN KEY (id_materia) REFERENCES materia(id_materia)
);

INSERT INTO carrera VALUES
(1, 'Sistemas', 'Ingenieria', 5),
(2, 'Derecho', 'Derecho', 5);

INSERT INTO estudiante VALUES
(1, 'Ana', 20, 1),
(4, 'Luis', 23, 1),
(2, 'Carlos', 22, 2);

INSERT INTO materia VALUES
(1, 'Programacion', 1, 1),
(4, 'Base de Datos', 4, 1),
(2, 'Derecho Civil', 3, 2);

INSERT INTO inscripcion VALUES
(1, 1, 1, 85),
(2, 1, 4, 90),
(3, 4, 4, 70),
(4, 2, 2, 70);
```

Primero insertamos en las tablas referenciadas (carrera, estudiante y materia) y después en inscripción. Las claves foráneas impiden inscripciones que apunten a estudiantes o materias inexistentes. UNIQUE impide repetir la misma pareja.

### 💡 7.1. ¿Cómo recuperamos los datos separados?

```sql
SELECT e.nombre AS estudiante,
       c.nombre AS carrera,
       m.nombre AS materia,
       i.nota
FROM inscripcion i
INNER JOIN estudiante e ON i.id_estudiante = e.id_estudiante
INNER JOIN carrera c ON e.id_carrera = c.id_carrera
INNER JOIN materia m ON i.id_materia = m.id_materia
ORDER BY i.id_inscripcion;
```

Resultado esperado:

| estudiante | carrera | materia | nota |
|---|---|---|---:|
| Ana | Sistemas | Programacion | 85 |
| Ana | Sistemas | Base de Datos | 90 |
| Luis | Sistemas | Base de Datos | 70 |
| Carlos | Derecho | Derecho Civil | 70 |

El JOIN anterior recupera los datos principales de las inscripciones. Para reconstruir todas las columnas del paso 1 añadimos edad, facultad, duración, semestre y códigos; la carrera de la materia está disponible en `m.id_carrera`.

### 💡 7.2. Comprobar una ventaja de la normalización

```sql
UPDATE carrera SET nombre = 'Ingenieria de Sistemas'
WHERE id_carrera = 1;
```

Ahora el JOIN mostrará el nuevo nombre para todos los estudiantes de esa carrera, sin modificar individualmente las inscripciones. La modificación afecta a un único registro de carrera.

<a id="capitulo-8"></a>

---

## 📝 8. Ejercicios para practicar

Resuelve primero sin abrir la solución. Identifica claves, dependencias, forma normal incumplida y tablas resultantes.

### 🧪 Ejercicio 1. Primera forma normal

| id_cliente | nombre | telefonos |
|---|---|---|
| 1 | Rosa | 70000001, 70000002 |
| 2 | Juan | 70000003 |

<details>
<summary>🔍 Ver solución explicada</summary>

El problema es que una celda tiene varios teléfonos. Creamos CLIENTE(id_cliente PK, nombre) y TELEFONO(id_cliente FK, telefono), con clave compuesta (id_cliente, telefono). Guardamos tres filas de teléfonos: (1, 70000001), (1, 70000002), (2, 70000003). No perdemos ningún número.

</details>

### 🧪 Ejercicio 2. Segunda forma normal

| id_pedido | id_producto | nombre_producto | cantidad |
|---|---|---|---:|
| 1 | P01 | Teclado | 2 |
| 2 | P01 | Teclado | 1 |
| 2 | P02 | Mouse | 3 |

<details>
<summary>🔍 Ver solución explicada</summary>

Clave compuesta: (id_pedido, id_producto). `id_producto → nombre_producto` es una dependencia parcial. Creamos PRODUCTO(id_producto PK, nombre_producto) y DETALLE_PEDIDO(id_pedido, id_producto FK, cantidad) con PK compuesta. En el sistema completo id_pedido también referencia PEDIDO. La cantidad depende de la pareja completa.

</details>

### 🧪 Ejercicio 3. Tercera forma normal

| id_producto | producto | id_categoria | categoria |
|---|---|---|---|
| 1 | Laptop | C01 | Tecnología |
| 2 | Mouse | C01 | Tecnología |
| 3 | Silla | C02 | Muebles |

<details>
<summary>🔍 Ver solución explicada</summary>

`id_producto → id_categoria → categoria` es una dependencia transitiva. Creamos CATEGORIA(id_categoria PK, nombre) con dos registros y PRODUCTO(id_producto PK, nombre, id_categoria FK) con tres registros. El código de categoría se conserva en PRODUCTO para recuperar su nombre con JOIN.

</details>

### 🧪 Ejercicio 4. Aplicación completa: biblioteca

Un préstamo pertenece a un lector y contiene varios libros. Cada préstamo registra una fecha y cada libro pertenece a una editorial. Un libro aparece como máximo una vez por préstamo.

| id_prestamo | fecha | id_lector | lector | libros (id, título, id_editorial, editorial) |
|---|---|---|---|---|
| 10 | 2026-11-20 | L1 | Ana | (B1, Historia, E1, Andina); (B2, Matemáticas, E1, Andina) |
| 11 | 2026-11-21 | L2 | Luis | (B1, Historia, E1, Andina) |

<details>
<summary>🔍 Ver solución paso a paso</summary>

**1FN:** convertir las listas en tres filas individuales. Clave: (id_prestamo, id_libro).

**2FN:** id_prestamo determina fecha, id_lector y lector; id_libro determina título, id_editorial y editorial. Separar PRESTAMO, LIBRO y DETALLE_PRESTAMO. El detalle conserva las dos claves.

**3FN:** id_lector determina lector; id_editorial determina editorial. Separar LECTOR y EDITORIAL.

Diseño final:

- LECTOR(id_lector PK, nombre)
- EDITORIAL(id_editorial PK, nombre)
- LIBRO(id_libro PK, titulo, id_editorial FK)
- PRESTAMO(id_prestamo PK, fecha, id_lector FK)
- DETALLE_PRESTAMO(id_prestamo FK, id_libro FK), PK compuesta.

Se conservan los dos préstamos y sus tres asociaciones con libros.

</details>

<a id="capitulo-9"></a>

---

## 🏁 9. Resumen y autoevaluación

| Forma | Requisito | Problema que corrige | Pregunta para identificarlo |
|---|---|---|---|
| 1FN | Valores atómicos | Listas y grupos repetidos | ¿Hay varios valores en una celda? |
| 2FN | Cumple 1FN; sin dependencias parciales de atributos no primos | Datos que dependen de parte de una clave candidata | ¿Necesito toda la clave compuesta para conocer este atributo? |
| 3FN | Cumple 2FN; elimina dependencias transitivas problemáticas | Datos descriptivos que dependen de otros atributos no clave | ¿Este atributo pertenece realmente a otra entidad? |

Regla de memoria para los casos habituales: **cada dato, de la clave, de toda la clave y de nada más que la clave.**

### ⚠️ Errores frecuentes

- Creer que 1FN elimina todas las repeticiones.
- Confundir una clave foránea repetida con un error de normalización.
- Crear un ID artificial y asumir que desaparecieron las dependencias originales.
- Confundir dependencia parcial (parte de una clave) con transitiva (cadena de dependencias).
- Borrar la clave foránea al separar tablas y perder las relaciones.
- Suponer dependencias por coincidencias en una pequeña muestra.
- Separar atributos arbitrariamente sin verificar que sea posible reconstruir los datos originales.

### ✅ Lista de comprobación

- [ ] Identifiqué qué representa cada fila.
- [ ] Determiné las claves candidatas y elegí la primaria.
- [ ] Definí las reglas del negocio y dependencias funcionales.
- [ ] Eliminé listas y grupos repetidos.
- [ ] Eliminé dependencias parciales.
- [ ] Eliminé dependencias transitivas problemáticas.
- [ ] Definí las claves foráneas necesarias.
- [ ] Comprobé que las uniones reconstruyen la información sin perder registros ni inventar combinaciones.

### 💡 Preguntas rápidas

1. ¿Una tabla con una lista de tres materias en una celda cumple 1FN?
2. ¿Qué forma normal elimina dependencias parciales?
3. ¿Qué forma normal resuelve la cadena empleado → departamento → nombre_departamento?
4. ¿Es incorrecto que una misma clave foránea aparezca varias veces?
5. ¿Agregar una clave primaria artificial elimina automáticamente las dependencias parciales y transitivas?

<details>
<summary>🔍 Ver respuestas</summary>

1. No. 2. Segunda forma normal. 3. Tercera forma normal, en el ejemplo habitual. 4. No; puede representar una relación de uno a muchos. 5. No; hay que analizar todas las claves candidatas y las dependencias reales.

</details>

---

**📚 Material base:** *Normalización de Bases de Datos*, Univ. Mayerly Belen Coro, diapositivas 3–17, 28–31. Se desarrollaron explicaciones adicionales, ejemplos con múltiples registros, precisiones técnicas, un caso integrador de universidad, código MySQL y ejercicios de práctica. El alcance se limita a 1FN, 2FN y 3FN.
