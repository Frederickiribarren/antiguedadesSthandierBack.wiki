# Rutas de Productos

Este archivo define las rutas para gestionar productos en la API. Cada ruta está documentada con anotaciones Swagger para su integración automática en la documentación.

## Ubicación

`routes/Productos.js`

## Descripción

Las rutas permiten realizar operaciones CRUD sobre la entidad Producto, utilizando los controladores definidos en `controllers/productoControllers.js`.

---

## Endpoints

### 1. Obtener todos los productos

- **Método:** GET  
- **Ruta:** `/api/productos`
- **Descripción:** Devuelve una lista de todos los productos.
- **Respuesta exitosa:** 200, lista de productos.

---

### 2. Obtener un producto por ID

- **Método:** GET  
- **Ruta:** `/api/productos/{id}`
- **Parámetros:**  
  - `id` (path, requerido): ID del producto.
- **Descripción:** Devuelve el producto correspondiente al ID.
- **Respuestas:**  
  - 200: Producto encontrado.  
  - 404: Producto no encontrado.

---

### 3. Crear un nuevo producto

- **Método:** POST  
- **Ruta:** `/api/productos`
- **Body esperado:**  
  ```json
  {
    "producto": {
      "nombre": "string",
      "descripcion": "string",
      "precio": number
    }
  }
  ```
- **Descripción:** Crea un nuevo producto.
- **Respuesta exitosa:** 201, producto creado correctamente.

---

### 4. Actualizar un producto existente

- **Método:** PUT  
- **Ruta:** `/api/productos/{id}`
- **Parámetros:**  
  - `id` (path, requerido): ID del producto.
- **Body esperado:**  
  ```json
  {
    "producto": {
      "nombre": "string",
      "descripcion": "string",
      "precio": number
    }
  }
  ```
- **Descripción:** Actualiza los datos de un producto existente.
- **Respuesta exitosa:** 200, producto actualizado correctamente.

---

### 5. Eliminar un producto por ID

- **Método:** DELETE  
- **Ruta:** `/api/productos/{id}`
- **Parámetros:**  
  - `id` (path, requerido): ID del producto.
- **Descripción:** Elimina el producto correspondiente al ID.
- **Respuesta exitosa:** 200, producto eliminado correctamente.

---

## Notas

- Todas las rutas están documentadas para Swagger.
- El router debe ser importado y usado en el archivo principal de rutas de la aplicación.
```