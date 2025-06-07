
# Guía para Conexión a MySQL y Documentación Swagger en Node.js

## 1. Configura las variables de entorno

Crea un archivo `.env` en la raíz de tu proyecto con el siguiente contenido (ajusta los valores según tu entorno):

```
DB_HOST=localhost
DB_PORT=3306
DB_NAME=antiguedadessthandier
DB_USER=root
DB_PASSWORD=
PORT=3001
```

Estas variables serán usadas para conectar tu aplicación a la base de datos y definir el puerto del servidor.

---

## 2. Configura la conexión a MySQL

En el archivo `config/db.js`:

- Se cargan las variables de entorno con `dotenv`.
- Se verifica que todas las variables necesarias estén presentes.
- Se crea un pool de conexiones usando `mysql2/promise`.

**Ejemplo de código:**

```javascript
require('dotenv').config();
const mysql = require('mysql2/promise');

// Verifica que todas las variables de conexión sean requeridas
const requiredEnvVars = ['DB_HOST', 'DB_USER', 'DB_NAME', 'DB_PORT'];
requiredEnvVars.forEach((envVar) => {
  if (!process.env[envVar]) {
    throw new Error(`Falta variable de entorno: ${envVar}`);
  }
});

// Crear un pool de conexiones a la base de datos
const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});

module.exports = pool;
```

---

## 3. Usa el pool de conexiones en tus rutas o controladores

Importa el pool donde lo necesites para hacer consultas a la base de datos:

```javascript
const pool = require('./config/db');

const [rows] = await pool.query('SELECT * FROM productos');
```

---

## 4. Documenta tu API con Swagger

En el archivo `swagger.js`:

- Se configura Swagger con `swagger-jsdoc`.
- Se define la información básica de la API y el servidor.
- Se indica dónde buscar los comentarios de las rutas para generar la documentación.

**Ejemplo de código:**

```javascript
const swaggerJsDoc = require("swagger-jsdoc");

const swaggerDefinition = {
  openapi: "3.0.0",
  info: {
    title: "API de Productos y Precios",
    version: "1.0.0",
    description: "Documentación de la API para gestionar productos y precios",
  },
  servers: [
    {
      url: "http://localhost:3001",
      description: "Servidor local",
    },
  ],
};

const options = {
  swaggerDefinition,
  apis: ["./routes/*.js"], // Aquí se buscan los comentarios para la documentación
};

const swaggerSpec = swaggerJsDoc(options);

module.exports = swaggerSpec;
```

---

## 5. Integra Swagger en tu aplicación principal

En `app.js`:

- Importa y usa Swagger UI para servir la documentación en `/api-docs`.

**Fragmento relevante:**

```javascript
const swaggerUi = require('swagger-ui-express');
const swaggerSpec = require('./swagger');

app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerSpec));
```

---

## 6. Estructura de rutas

Tus rutas principales están en `routes/index.js`, donde se agrupan y gestionan los endpoints de productos y precios.

---

## 7. Inicia tu servidor

Ejecuta tu aplicación con:

```
node app.js
```

Accede a la documentación Swagger en:  
[http://localhost:3001/api-docs](http://localhost:3001/api-docs)

---

## Resumen

1. Crea y configura el archivo `.env`.
2. Configura la conexión a MySQL en `config/db.js`.
3. Usa el pool de conexiones en tus rutas/controladores.
4. Configura Swagger en `swagger.js`.
5. Integra Swagger en tu app principal.
6. Organiza tus rutas en la carpeta `routes`.
7. Inicia el servidor y consulta la documentación.

¡Listo! Así puedes conectar tu app Node.js a MySQL y documentar tu API de forma sencilla.

