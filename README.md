\# Sistema de Gestión de Ventas e Inventario - Ammu-Nation



\*\*Desarrollador:\*\* Yaros Vera Severich

\*\*Materia:\*\* Base de Datos II | \*\*UPDS\*\*



\## 1. Referencia y Caso de Estudio

Para el desarrollo de la arquitectura de la base de datos relacional, se tomó como referencia de estudio repositorios de Sistemas de Gestión de Bases de Datos (DBMS) enfocados en operaciones CRUD y puntos de venta.

\* \*\*Repositorio de referencia:\*\* \[https://github.com/Code-Institute-Solutions/postgres-and-python](https://github.com/Code-Institute-Solutions/postgres-and-python)



\## 2. Lenguaje de Programación y Tecnologías

De acuerdo a las habilidades y experiencia previa en desarrollo web, el stack tecnológico seleccionado es:

\* \*\*Base de Datos:\*\* PostgreSQL (Gestión mediante pgAdmin 4).

\* \*\*Backend:\*\* PHP (Conexión mediante PDO).

\* \*\*Frontend:\*\* HTML, CSS, JS (Diseño adaptado a la temática táctica "Ammu-Nation").



\## 3. Reglas del Negocio

1\. \*\*Control de Stock Estricto:\*\* No se puede realizar la venta de un artículo si la cantidad solicitada supera el stock disponible en el inventario.

2\. \*\*Integridad de Precios:\*\* El precio de venta registrado en una factura no puede ser alterado posteriormente, garantizando el histórico contable.

3\. \*\*Registro de Clientes:\*\* Toda venta debe estar asociada a un Cliente registrado; de lo contrario, se asignará a un "Cliente Anónimo".

4\. \*\*Clasificación de Inventario:\*\* Todo producto debe pertenecer obligatoriamente a una Categoría definida.



\## 4. Relevamiento: Entidades, Atributos y Relaciones



\### Entidades y Atributos

\* \*\*Categorias:\*\* `ID\_Categoria` (PK), `Nombre\_Categoria`, `Descripcion`.

\* \*\*Productos:\*\* `ID\_Producto` (PK), `Nombre\_Arma`, `Calibre`, `Precio\_Venta`, `Stock\_Actual`, `ID\_Categoria` (FK).

\* \*\*Clientes:\*\* `ID\_Cliente` (PK), `Apodo\_Alias`, `Nivel\_Respeto`, `Fecha\_Registro`.

\* \*\*Ventas:\*\* `ID\_Venta` (PK), `Fecha\_Transaccion`, `Total\_Venta`, `ID\_Cliente` (FK).

\* \*\*Detalle\_Ventas:\*\* `ID\_Detalle` (PK), `ID\_Venta` (FK), `ID\_Producto` (FK), `Cantidad`, `Precio\_Unitario`, `Subtotal`.



\### Relaciones Principales

\* Una \*\*Categoría\*\* puede tener muchos \*\*Productos\*\* (1:N).

\* Un \*\*Cliente\*\* puede realizar muchas \*\*Ventas\*\* (1:N).

\* Una \*\*Venta\*\* tiene muchos \*\*Detalles de Venta\*\*, y un \*\*Producto\*\* puede estar en muchos Detalles de Venta (Relación N:M rota por la tabla Detalle\_Ventas).

