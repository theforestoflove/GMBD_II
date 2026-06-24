# Proyecto Docker Compose: PostgreSQL y MongoDB

## Descripción

Este proyecto implementa dos sistemas de bases de datos utilizando Docker Compose:

* **PostgreSQL** como base de datos relacional (RDBMS).
* **MongoDB** como base de datos documental (NoSQL).

Ambos servicios se ejecutan en contenedores independientes administrados por un único archivo `docker-compose.yml`.

---

## Requisitos

* Docker
* Docker Compose

Verificar instalación:

```bash
docker --version
docker compose version
```

---

## Estructura del Proyecto

```text
.
├── docker-compose.yml
└── README.md
```

---

## Levantar los Contenedores

Ejecutar el siguiente comando desde la carpeta del proyecto:

```bash
docker compose up -d
```

Verificar que los contenedores estén en ejecución:

```bash
docker ps
```

---

## PostgreSQL

### Acceder al Contenedor

```bash
docker exec -it postgres_db psql -U admin -d empresa
```

### Creación de Tablas

```sql
CREATE TABLE clientes (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(100) UNIQUE
);

CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INT NOT NULL,
    producto VARCHAR(100) NOT NULL,
    cantidad INT NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);
```

### Inserción de Datos

```sql
INSERT INTO clientes (nombre, correo) VALUES
('Juan Perez', 'juan@gmail.com'),
('Maria Lopez', 'maria@gmail.com'),
('Carlos Rojas', 'carlos@gmail.com');

INSERT INTO pedidos (cliente_id, producto, cantidad) VALUES
(1, 'Laptop', 1),
(2, 'Mouse', 2),
(3, 'Monitor', 1);
```

### Consulta Relacional

```sql
SELECT c.nombre, p.producto, p.cantidad
FROM clientes c
JOIN pedidos p ON c.id = p.cliente_id;
```

---

## MongoDB

### Acceder al Contenedor

```bash
docker exec -it mongo_db mongosh
```

### Crear Base de Datos

```javascript
use tienda
```

### Insertar 10 Documentos

```javascript
db.productos.insertMany([
  { nombre: "Laptop", precio: 800, stock: 10 },
  { nombre: "Mouse", precio: 20, stock: 50 },
  { nombre: "Teclado", precio: 35, stock: 30 },
  { nombre: "Monitor", precio: 200, stock: 15 },
  { nombre: "Impresora", precio: 150, stock: 8 },
  { nombre: "Auriculares", precio: 50, stock: 25 },
  { nombre: "Webcam", precio: 40, stock: 20 },
  { nombre: "Tablet", precio: 300, stock: 12 },
  { nombre: "SSD", precio: 90, stock: 18 },
  { nombre: "Router", precio: 60, stock: 22 }
]);
```

### Consultar Registros

```javascript
db.productos.find().pretty()
```

### Contar Documentos

```javascript
db.productos.countDocuments()
```

---

## Detener los Contenedores

```bash
docker compose down
```

---


