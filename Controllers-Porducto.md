# Controlador de Productos

Este archivo contiene los controladores para manejar las solicitudes HTTP relacionadas con productos. Cada función responde a una acción específica sobre la entidad `Producto` y utiliza el modelo correspondiente.

## Métodos del controlador

### 1. `getAll(req, res)`
Obtiene todos los productos.

- **Método HTTP:** GET
- **Ruta esperada:** `/productos`
- **Respuesta exitosa:** 200, lista de productos en formato JSON.
- **Errores:** 500, error interno del servidor.

---

### 2. `getById(req, res)`
Obtiene un producto por su ID.

- **Método HTTP:** GET
- **Ruta esperada:** `/productos/:id`
- **Parámetros:**  
  - `id` (params): ID del producto.
- **Respuesta exitosa:** 200, producto encontrado.
- **Errores:**  
  - 404, producto no encontrado.  
  - 500, error interno del servidor.

---

### 3. `create(req, res)`
Crea un nuevo producto.

- **Método HTTP:** POST
- **Ruta esperada:** `/productos`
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
- **Respuesta exitosa:** 201, mensaje de producto creado.
- **Errores:** 500, error interno del servidor.

---

### 4. `update(req, res)`
Actualiza un producto existente.

- **Método HTTP:** PUT o PATCH
- **Ruta esperada:** `/productos/:id`
- **Parámetros:**  
  - `id` (params): ID del producto.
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
- **Respuesta exitosa:** 200, mensaje de producto actualizado.
- **Errores:**  
  - 404, producto no encontrado.  
  - 500, error interno del servidor.

---

### 5. `deleteProducto(req, res)`
Elimina un producto por su ID.

- **Método HTTP:** DELETE
- **Ruta esperada:** `/productos/:id`
- **Parámetros:**  
  - `id` (params): ID del producto.
- **Respuesta exitosa:** 200, mensaje de producto eliminado.
- **Errores:**  
  - 404, producto no encontrado.  
  - 500, error interno del servidor.

---

## Notas

- Todos los métodos son asíncronos y usan el modelo `Productos` para interactuar con la base de datos.
- Las respuestas y parámetros están documentados para Swagger.
- Los errores se manejan devolviendo un mensaje y el código HTTP correspondiente.
```
