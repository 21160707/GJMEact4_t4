# GJMEact4_t4 - API REST con Laravel y Sanctum

## Descripción

Este proyecto fue desarrollado como parte de la **Actividad 4** de la materia **Programación Web**.

Consiste en una **API REST** desarrollada con **Laravel 12**, que implementa autenticación mediante **Laravel Sanctum**, permitiendo el registro e inicio de sesión de usuarios mediante tokens de acceso.

Además, incluye un CRUD completo para la administración de productos, utilizando respuestas en formato JSON, validaciones, API Resources y rutas protegidas mediante middleware.

Todas las pruebas de la API fueron realizadas y documentadas utilizando **Bruno**.

---

# Objetivos del proyecto

- Construir una API REST utilizando Laravel.
- Implementar autenticación por tokens con Sanctum.
- Proteger rutas mediante middleware.
- Crear un CRUD completo para una entidad.
- Validar datos de entrada.
- Utilizar API Resources para controlar la salida JSON.
- Documentar y probar todos los endpoints.

---

# Tecnologías utilizadas

| Tecnología | Versión | Descripción |
|------------|----------|-------------|
| Laravel | 12 | Framework Backend |
| PHP | 8.3 | Lenguaje de programación |
| MySQL | 8 | Base de datos |
| Laravel Sanctum | Última | Autenticación mediante Tokens |
| Eloquent ORM | Integrado | Acceso a Base de Datos |
| API Resources | Integrado | Formato de respuestas JSON |
| Form Request Validation | Integrado | Validación de datos |
| Bruno | Última | Pruebas de la API |
| Git | - | Control de versiones |
| GitHub | - | Repositorio del proyecto |
| Nginx | 1.18 | Servidor Web |
| PHP-FPM | 8.3 | Procesamiento PHP |
| Ubuntu Server | 22.04 | Sistema Operativo del VPS |

---

# Arquitectura del proyecto

```
Cliente (Bruno)

        │

        ▼

API REST Laravel

        │

Rutas (api.php)

        │

Controladores

        │

Validaciones

        │

API Resources

        │

Modelos Eloquent

        │

MySQL
```

---

# Base de datos

La base de datos utilizada es:

```
gjme_api
```

### Tablas principales

- users
- personal_access_tokens
- productos

Además de las tablas propias de Laravel:

- migrations
- cache
- jobs
- failed_jobs

---

# Funcionalidades implementadas

## Autenticación

- Registro de usuarios
- Inicio de sesión
- Generación de Token
- Logout
- Protección mediante Sanctum

## Productos

- Crear producto
- Consultar productos
- Consultar producto individual
- Actualizar producto
- Eliminar producto

## Validaciones

Se implementaron validaciones para:

- Nombre
- Categoría
- Precio
- Stock
- Proveedor

En caso de error, la API responde con:

```
HTTP 422
```

---

# API Resources

La salida JSON es controlada mediante API Resources para evitar exponer información sensible.

Ejemplo:

```json
{
    "id": 1,
    "nombre": "Laptop Dell",
    "categoria": "Laptops",
    "precio": "15000.00",
    "stock": 10,
    "proveedor": "Dell México"
}
```

---

# Seguridad

Se implementó Laravel Sanctum para proteger los endpoints privados.

Las rutas protegidas requieren el encabezado:

```
Authorization

Bearer TOKEN
```

Si el token no es válido, Laravel responde con:

```
401 Unauthorized
```

---

# Endpoints

## Autenticación

| Método | Endpoint | Protección |
|---------|----------|------------|
| POST | /api/register | Pública |
| POST | /api/login | Pública |
| POST | /api/logout | Token |
| GET | /api/user | Token |

---

## Productos

| Método | Endpoint |
|---------|----------|
| GET | /api/productos |
| GET | /api/productos/{id} |
| POST | /api/productos |
| PUT | /api/productos/{id} |
| DELETE | /api/productos/{id} |

Todos requieren autenticación mediante Sanctum.

---

# URL del proyecto

## API desplegada

```
http://217.15.171.252
```

---

# Ejemplo de consulta

```
GET

http://217.15.171.252/api/productos
```

Respuesta:

```json
{
    "data":[]
}
```

---

# Instalación

Clonar el proyecto

```bash
git clone https://github.com/21160707/GJMEact4_t4.git
```

Entrar al proyecto

```bash
cd GJMEact4_t4
```

Instalar dependencias

```bash
composer install
```

Copiar el archivo de entorno

```bash
cp .env.example .env
```

Generar la llave

```bash
php artisan key:generate
```

Configurar la base de datos en:

```
.env
```

Ejecutar migraciones

```bash
php artisan migrate
```

Iniciar servidor

```bash
php artisan serve
```

---

# Pruebas

Todas las pruebas fueron realizadas utilizando **Bruno**.

La colección utilizada se encuentra dentro del proyecto:

```
/bruno
```

---

# Evidencias

Se verificó el funcionamiento de:

- Registro
- Login
- Logout
- CRUD completo
- Protección de rutas
- Validaciones
- API Resources
- Tokens Sanctum

---

# Autor

**Gerardo Jared Martínez Espina**

Materia:

**Programación Web**

Actividad:

**Actividad 4 - API REST con Laravel Sanctum**

2026