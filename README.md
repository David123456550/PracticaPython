# PracticaPython

Base de datos: GREEN HOUSE
1. Tabla: categorias
   
   Campo	Tipo de dato	Clave

   id_categoria	INT AUTO_INCREMENT	PK

   nombre	VARCHAR(60)	

   descripcion	VARCHAR(255)	

   activo	BOOLEAN	


2. Tabla: proveedores
   
Campo	Tipo de dato	Clave

   id_proveedor	INT AUTO_INCREMENT	PK

   nombre	VARCHAR(100)	

   cif	VARCHAR(20)	UNIQUE

   telefono	VARCHAR(15)	

   email	VARCHAR(100)	

   direccion	VARCHAR(150)	

   ciudad	VARCHAR(60)	

   activo	BOOLEAN	

3. Tabla: productos
   
Campo	Tipo de dato	Clave

   id_producto	INT AUTO_INCREMENT	PK

   nombre	VARCHAR(100)	

   descripcion	VARCHAR(255)	

   precio	DECIMAL(10,2)	

   stock	INT	

   stock_minimo	INT	

   id_categoria	INT	FK

   id_proveedor	INT	FK

   fecha_alta	DATE	

   activo	BOOLEAN	

4. Tabla: clientes
   
Campo	Tipo de dato	Clave

   id_cliente	INT AUTO_INCREMENT	PK

   nombre	VARCHAR(60)	

   apellidos	VARCHAR(100)	

   telefono	VARCHAR(15)	

   email	VARCHAR(100)	

   direccion	VARCHAR(150)	

   ciudad	VARCHAR(60)	

   fecha_registro	DATE	


5. Tabla: ventas
    
Campo	Tipo de dato	Clave

   id_venta	INT AUTO_INCREMENT	PK

   fecha	DATETIME	

   id_cliente	INT	FK

   metodo_pago	VARCHAR(30)	

   estado	VARCHAR(20)	

   total	DECIMAL(10,2)	


6. Tabla: detalle_venta
    
Campo	Tipo de dato	Clave

   id_detalle	INT AUTO_INCREMENT	PK

   id_venta	INT	FK

   id_producto	INT	FK

   cantidad	INT	

   precio_unitario	DECIMAL(10,2)	

   subtotal	DECIMAL(10,2)	Calculado


Resumen de las relaciones
- categorias → productos (1:N).
- proveedores → productos (1:N).
- clientes → ventas (1:N).
- ventas → detalle_venta (1:N).
- productos → detalle_venta (1:N).
PK = clave primaria.
FK = clave foránea.
UNIQUE = valor que no se puede repetir.

Así tienes las seis tablas organizadas para diseñar la base de datos en DBeaver y después crear sus formularios en PySide6.
