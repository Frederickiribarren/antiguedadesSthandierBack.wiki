# Rutas principales de la API

Este archivo define el enrutador principal de la API, agrupando y gestionando las rutas de los diferentes módulos del proyecto.

## Ubicación

`routes/index.js`

## Descripción

- Importa y asocia las rutas de los módulos de productos y precios.
- Centraliza el manejo de rutas no encontradas para devolver un error 404 personalizado.
- Exporta el enrutador para ser utilizado en la aplicación principal.

---

## Estructura y funcionamiento

1. **Importación de dependencias y módulos**
   - Se importa Express y se crea un enrutador.
   - Se importan las rutas de productos y precios.

2. **Asociación de rutas**
   - Las rutas de productos se asocian bajo `/productos`.
   - Las rutas de precios se asocian bajo `/precios`.
   - Esto permite que cualquier petición a `/api/productos` o `/api/precios` sea gestionada por sus respectivos módulos.

3. **Manejo de rutas no encontradas**
   - Si una ruta no coincide con las anteriores, se captura y responde con un error 404 y un mensaje personalizado.

4. **Exportación**
   - El enrutador se exporta para ser utilizado en el archivo principal de la aplicación (`app.js`).

---

## Ejemplo de uso

En tu archivo principal (`app.js`):

```javascript
const routes = require('./routes/index');
app.use('/api', routes);
```

Esto hará que todas las rutas de productos y precios estén disponibles bajo `/api/productos` y `/api/precios`.

---

## Notas

- Este patrón permite organizar y escalar la API de forma sencilla y modular.
- El middleware de error 404 ayuda a identificar rutas mal escritas o no implementadas.
```