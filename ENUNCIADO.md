\# Enunciado del Proyecto: Sistema de Gestión Ammu-Nation

\*\*Desarrollador:\*\* Yaros Vera Severich | \*\*Materia:\*\* Base de Datos II



\## 1. Descripción Completa (El Enunciado)

La armería táctica "Ammu-Nation" requiere implementar un sistema centralizado para gestionar el flujo de sus ventas diarias y el control de su inventario. Actualmente, el registro se lleva de forma manual, lo que genera problemas de sobreventa de artículos sin stock y pérdida de historial en los precios. 



El nuevo sistema debe permitir que cada \*\*Producto\*\* (armas, municiones, blindaje) esté clasificado bajo una \*\*Categoría\*\* específica. Cada vez que un \*\*Cliente\*\* visita la tienda, se le debe generar una \*\*Venta\*\* (factura), la cual contendrá múltiples \*\*Detalles de Venta\*\* (los artículos específicos que está comprando, la cantidad y el subtotal).



\## 2. Reglas del Negocio Clave

\* \*\*Regla de Stock Estricto:\*\* Es imposible procesar un detalle de venta si la "Cantidad" solicitada es mayor al "Stock Actual" del producto.

\* \*\*Regla de Histórico de Precios:\*\* El "Precio Unitario" guardado en el Detalle de Venta no debe modificarse nunca, incluso si el "Precio de Venta" del producto sube en el futuro.

\* \*\*Regla de Identificación:\*\* Para ganar "Nivel de Respeto", todo cliente debe registrarse con un Apodo/Alias; si no quiere dar datos, el sistema asignará el ID a un perfil genérico de "Cliente Anónimo".



\## 3. Entidades, Atributos y Relaciones

\* \*\*Categorias:\*\* `ID\_Categoria` (PK), `Nombre\_Categoria`, `Descripcion`.

\* \*\*Productos:\*\* `ID\_Producto` (PK), `Nombre\_Arma`, `Calibre`, `Precio\_Venta`, `Stock\_Actual`, `ID\_Categoria` (FK).

\* \*\*Clientes:\*\* `ID\_Cliente` (PK), `Apodo\_Alias`, `Nivel\_Respeto`, `Fecha\_Registro`.

\* \*\*Ventas:\*\* `ID\_Venta` (PK), `Fecha\_Transaccion`, `Total\_Venta`, `ID\_Cliente` (FK).

\* \*\*Detalle\_Ventas:\*\* `ID\_Detalle` (PK), `ID\_Venta` (FK), `ID\_Producto` (FK), `Cantidad`, `Precio\_Unitario`, `Subtotal`.



\## 4. Diagrama ER (Entidad-Relación)



```mermaid

erDiagram

&#x20;   CATEGORIA ||--|{ PRODUCTO : "clasifica a"

&#x20;   PRODUCTO ||--o{ DETALLE\_VENTA : "registrado en"

&#x20;   VENTA ||--|{ DETALLE\_VENTA : "incluye"

&#x20;   CLIENTE ||--o{ VENTA : "realiza"



&#x20;   CATEGORIA {

&#x20;       int ID\_Categoria PK

&#x20;       string Nombre\_Categoria

&#x20;   }

&#x20;   PRODUCTO {

&#x20;       int ID\_Producto PK

&#x20;       string Nombre\_Arma

&#x20;       int Stock\_Actual

&#x20;       int ID\_Categoria FK

&#x20;   }

&#x20;   CLIENTE {

&#x20;       int ID\_Cliente PK

&#x20;       string Apodo\_Alias

&#x20;   }

&#x20;   VENTA {

&#x20;       int ID\_Venta PK

&#x20;       date Fecha\_Transaccion

&#x20;       int ID\_Cliente FK

&#x20;   }

&#x20;   DETALLE\_VENTA {

&#x20;       int ID\_Detalle PK

&#x20;       int Cantidad

&#x20;       int ID\_Venta FK

&#x20;       int ID\_Producto FK

&#x20;   }

