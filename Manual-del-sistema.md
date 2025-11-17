# Sistema de Gestión de Ventas - Alma Deporte

## 📋 Descripción del Sistema

### Introducción
El sistema de Alma Deporte se encarga de gestionar eficientemente las ventas y el control de pedidos desde el contacto con el cliente hasta la entrega del producto. Incluyendo horarios de atención, modalidades de entrega, proveedores, beneficios para clientes fieles y más. Además el sistema trabaja sobre una pagina web la cual permite a los clientes realizar compras, ver las distintas categorías disponibles, y hacer consultas del local.

### Alcance
El sistema abarca desde la venta en el local físico o pedido online hasta la entrega al cliente, incluyendo:
- Catálogo de productos
- Carrito de compras
- Gestión de pedidos
- Control de stock
- Administración general del emprendimiento (horarios de atención, packaging del producto)

## 🛠️ Tecnologías de Desarrollo

### Frontend (aspecto visual)
- **React**: JavaScript, HTML y CSS

### Backend (logica y procesamiento de datos)
- **Node.js** LTS
- **npm**

### Base de Datos
- **XAMPP MySQL**

## 🛠️ Estructura React 
```
> public (archivos de imagen)
  > imagenes 
  > ropa
> src (archivos JSX, JS, HTML y CSS)
  > componentes
    > Encabezado.jsx
    > TarjetaProducto.jsx
  > carrito
    > CarritoMensaje.jsx
  > datos 
    > producto.js
  > paginas 
    > Ayuda.jsx
    > Categorias.jsx 
    > Inicio.jsx
    > ListaPorductos.jsx 
    > Login.jsx
    > Ofertas.jsx 
    > Ubicacion.jsx
  > App.css (guarda todo el css de la web)
  > App.jsx (Main)
```

## 🗄️ Base de Datos

### Estructura
- La venta de ropa (vendedor a cliente)
- Los pedidos(de la tienda hasta el cliente)
- Los proveedores(relación como proveen en la tienda y hasta ahí)
- De la tienda(estante, stock, ns, etc)

### Tablas Principales

#### CLIENTES
| Campo | Tipo de Dato |
|-------|--------------|
| dni | int |
| nombre1 | varchar |
| nombre2 | varchar |
| apellido1 | varchar |
| apellido2 | varchar |
| email | varchar |
| beneficio | boolean |
| calle | varchar |
| altura | int |
| provincia | varchar |

#### PEDIDOS
| Campo | Tipo de Dato |
|-------|--------------|
| id | int |
| monto_total | float |
| fecha_pedido | date |
| estado | varchar |
| dni_cliente | int |

#### PRODUCTOS
| Campo | Tipo de Dato |
|-------|--------------|
| id | int |
| nombre | varchar |
| color | varchar |
| talle | varchar |
| stock | int |
| descripción | text |
| precio | float |
| id_pedido | int |

#### PAGOS
| Campo | Tipo de Dato |
|-------|--------------|
| id | int |
| método | varchar |
| fecha_pago | date |
| monto_final | float |
| desc_promociones | float |
| dni_cliente | int |

#### ENVÍOS
| Campo | Tipo de Dato |
|-------|--------------|
| cod_envio | int |
| método | varchar |
| calle | varchar |
| altura | varchar |
| fecha_estimada | varchar |
| fecha_entrega | varchar |
| costo_envio | boolean |
| id_pedido | int |

#### DETALLE_PEDIDOS
| Campo | Tipo de Dato |
|-------|--------------|
| id | int |
| cantidad | int |
| id_pedido | int |
| id_producto | int |

## 🚀 Instalación y Configuración

### Configuración de la Base de Datos

1. **Abrir terminal en XAMPP**

2. **Ejecutar los siguientes comandos:**
```sql
mysql -u root -p
```
```sql
DROP DATABASE IF EXISTS almadeporte;
CREATE DATABASE almadeporte;
USE almadeporte;
```

3. **Crear las tablas:**

```sql
CREATE TABLE clientes (
	dni int(8) NOT NULL,
	nombre1 varchar(70) NOT NULL,
	nombre2 varchar(70) NULL,
	apellido1 varchar(70) NOT NULL,
	apellido2 varchar(70) NULL,
	email varchar(100) NOT NULL,
	beneficio boolean NOT NULL, /*1 = fiel | 0 = no fiel*/
	calle varchar(70) NOT NULL,
	altura int(5) NOT NULL,
	provincia varchar(70) NOT NULL,
	CONSTRAINT pk_cli PRIMARY KEY (dni)
);

CREATE TABLE pagos (
	id int NOT NULL AUTO_INCREMENT,
	metodo varchar(50) NOT NULL, /*Tipos: Tarjeta, Efectivo y Transferencia*/
	fecha_pago date NOT NULL,
	monto_final decimal(8,2) NOT NULL, /*Cuanto paga en si c/s desc aplicado el cliente en base al monto_total. Ej: 100000.99*/
	desc_promociones decimal(3,2) NULL, /*Ej: Efectivo = 0.20(20%) | Fiel(1) = 0.10/15(10%/15%)*/
	dni_cliente int(8) NOT NULL,
	CONSTRAINT pk_idpgs PRIMARY KEY (id),
	CONSTRAINT fk_dc1 FOREIGN KEY (dni_cliente) REFERENCES clientes(dni)
);

CREATE TABLE pedidos (
	id int NOT NULL AUTO_INCREMENT,
	monto_total decimal(8,2) NOT NULL, /*Cuanto seria entre el costo_envio y precio x cantidad. Ej: 100000.99*/
	fecha_pedido date NOT NULL,
	estado varchar(10) NOT NULL, /*Tipos: Entregado, Pendiente y Rechazado*/
	dni_cliente int(8) NOT NULL,
	CONSTRAINT pk_idpds PRIMARY KEY (id),
	CONSTRAINT fk_dc2 FOREIGN KEY (dni_cliente) REFERENCES clientes(dni)
);

CREATE TABLE envios (
	cod_envio int NOT NULL AUTO_INCREMENT,
	metodo varchar (15) NOT NULL, /*Tipos: Domicilio, Local y Punto de encuentro (Ej: Alsina 505)*/
	calle varchar(70) NULL,
	altura int(5) NULL,
	fecha_estimada date NOT NULL, 
	fecha_entrega date NOT NULL, 
	costo_envio decimal(8,2) NOT NULL, /*Ej: 100000.99*/
	id_pedido int NOT NULL,
	CONSTRAINT pk_ev PRIMARY KEY (cod_envio),
	CONSTRAINT fk_idpds1 FOREIGN KEY (id_pedido) REFERENCES pedidos(id)
);

CREATE TABLE productos (
	id int NOT NULL AUTO_INCREMENT,
	nombre varchar(100) NOT NULL,
	color varchar(50) NOT NULL,
	talle varchar(50) NOT NULL,
	stock int(10) NOT NULL,
	descripcion text NOT NULL,
	precio decimal(8,2) NOT NULL, /*Ej: 100000.99*/
	CONSTRAINT pk_pp PRIMARY KEY (id)
);

CREATE TABLE detalle_pedidos (
	id int UNIQUE AUTO_INCREMENT,
	cantidad int(10) NOT NULL,
	id_pedido int NOT NULL,
	id_producto int NOT NULL,
	CONSTRAINT fk_idpds2 FOREIGN KEY (id_pedido) REFERENCES pedidos (id),
	CONSTRAINT fk_idprds1 FOREIGN KEY (id_producto) REFERENCES productos (id),
	CONSTRAINT pk_iddp PRIMARY KEY (id_pedido, id_producto)
);
```
