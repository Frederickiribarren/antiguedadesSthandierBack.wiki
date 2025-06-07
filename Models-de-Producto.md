# Modelo: Productos

Este archivo define el modelo de datos y las operaciones para la tabla `productos` en la base de datos.

## Ubicación

`models/productos.js`

## Descripción

El modelo `Productos` contiene métodos asíncronos para interactuar con la tabla `productos` usando un pool de conexiones MySQL. Cada método está documentado para su integración con Swagger.

## Métodos

### 1. `getAll()`
Obtiene todos los productos de la base de datos.

- **Retorna:**  
  - Un array con todos los productos si existen.
  - Un mensaje si no hay productos disponibles.

---

### 2. `getById(jsonBody)`
Obtiene un producto por su ID.

- **Parámetros:**  
  - `jsonBody.id`: ID del producto a buscar.
- **Retorna:**  
  - El producto encontrado o `undefined` si no existe.

---

### 3. `create(jsonBody)`
Crea un nuevo producto.

- **Parámetros:**  
  - `jsonBody.producto`: Objeto con los datos del producto (`nombre`, `descripcion`, `precio`).
- **Retorna:**  
  - Mensaje de éxito si se crea correctamente.
  - Lanza un error si faltan datos obligatorios.

---

### 4. `update(jsonBody)`
Actualiza un producto existente.

- **Parámetros:**  
  - `jsonBody.id`: ID del producto a actualizar.
  - `jsonBody.producto`: Objeto con los nuevos datos (`nombre`, `descripcion`, `precio`).
- **Retorna:**  
  - Mensaje de éxito si se actualiza correctamente.

---

### 5. `delete(jsonBody)`
Elimina un producto por su ID.

- **Parámetros:**  
  - `jsonBody.id`: ID del producto a eliminar.
- **Retorna:**  
  - Mensaje de éxito si se elimina correctamente.

---

## Ejemplo de uso

```javascript
const Productos = require('./models/productos');

// Obtener todos los productos
const lista = await Productos.getAll();

// Crear un producto
await Productos.create({
  producto: { nombre: "Vaso", descripcion: "Vaso antiguo", precio: 100 }
});