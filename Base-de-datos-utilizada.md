# Modelo Entidad-Relación y Script de Base de Datos

Este archivo SQL crea la base de datos y las tablas principales para el sistema **Antigüedades Sthandier**, incluyendo inserciones de ejemplo.

---

## 1. Creación de la base de datos

```sql
CREATE DATABASE AntiguedadesSthandier;
USE AntiguedadesSthandier;
```
Crea y selecciona la base de datos principal.

---

## 2. Tablas principales

### **productos**
Almacena los productos disponibles.

- `id`: Identificador único (PK)
- `nombre`: Nombre del producto
- `descripcion`: Descripción del producto
- `precio`: Precio del producto (puede ser nulo)
- `imagenes`: URLs de imágenes en formato JSON

---

### **precios**
Permite asociar múltiples precios a un producto (por ejemplo, diferentes tamaños).

- `id`: Identificador único (PK)
- `producto_id`: Relación con `productos` (FK)
- `nombre`: Nombre del tipo de precio (ej: "Pieza Mediana")
- `precio`: Valor del precio

---

### **faqs**
Preguntas frecuentes para mostrar información útil a los usuarios.

- `id`: Identificador único (PK)
- `titulo`: Pregunta o título
- `respuesta`: Respuesta a la pregunta
- `activo`: Si la pregunta está activa o no

---

### **about**
Información general sobre la empresa.

- `id`: Identificador único (PK)
- `descripcion`: Descripción de la empresa

---

### **reservas**
Registra las reservas hechas por los clientes.

- `id`: Identificador único (PK)
- `producto_id`: Producto reservado (FK)
- `cliente_nombre`: Nombre del cliente
- `cliente_correo`: Correo del cliente
- `fecha_reserva`: Fecha y hora de la reserva
- `estado`: Estado de la reserva (`reservado`, `cancelado`, `pagado`)

---

### **envios**
Registra los envíos asociados a una reserva.

- `id`: Identificador único (PK)
- `reserva_id`: Relación con la reserva (FK)
- `metodo_envio`: Método de envío (por defecto 'Starken')
- `estado_envio`: Estado del envío (`pendiente`, `enviado`, `entregado`)

---

## 3. Inserción de datos de ejemplo

- **productos**: Se insertan tres productos con sus imágenes.
- **precios**: Se insertan precios para un producto con diferentes variantes.
- **faqs**: Preguntas frecuentes sobre ubicación, redes sociales y contacto.
- **about**: Descripción de la empresa.

---

## 4. Relaciones

- **precios** → **productos**: Un producto puede tener varios precios.
- **reservas** → **productos**: Una reserva está asociada a un producto.
- **envios** → **reservas**: Un envío está asociado a una reserva.

---

## 5. Notas

- Las claves foráneas están configuradas con `ON DELETE CASCADE` para mantener la integridad referencial.
- El campo `imagenes` en productos es un JSON con URLs de imágenes.
- El modelo permite gestionar productos, precios, reservas, envíos, preguntas frecuentes y la información general de la empresa.

---

## 6. Ejecución

Puedes ejecutar este script en tu gestor de base de datos MySQL para crear y poblar la base de datos inicial del sistema.

---
```