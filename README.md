# Posts-API

[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-12.0+-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)

## 📝 Descripción

**Posts-API** es una API RESTful desarrollada con Laravel que proporciona funcionalidades CRUD (Create, Read, Delete) para la gestión de posts. Este proyecto está diseñado como una aplicación de práctica de desarrollo de APIs con Laravel, incluyendo autenticación mediante Sanctum, versionado de APIs, y una arquitectura escalable.

### ✨ Características

- **Autenticación JWT** con Laravel Sanctum
- **API Versionada** (V1 y V2)
- **Base de datos SQLite** para desarrollo rápido
- **CRUD** para posts

## 🛠️ Tecnologías Utilizadas

- **PHP 8.2+** - Lenguaje de programación backend
- **Laravel 12.0+** - Framework PHP para desarrollo web
- **SQLite** - Base de datos ligera y portable
- **Laravel Sanctum** - Autenticación API

## 📋 Prerrequisitos

### Software Requerido

- **PHP 8.2 o superior**
- **Composer** (gestor de dependencias de PHP)
- **Node.js** (versión 18 o superior)
- **npm** o **yarn** (gestor de paquetes de Node.js)
- **Git** (control de versiones)
- **SQLite**

```

## 🚀 Instalación y Configuración

### 1. Clonar el Repositorio

```bash
git clone git@github.com:OscarS05/Posts-API-laravel.git
cd api-laravel
```

### 2. Instalar Dependencias

```bash
# Instalar dependencias de PHP
composer install

# Instalar dependencias de Node.js
npm install
```

### 3. Configurar Variables de Entorno

```bash
# Copiar archivo de configuración
cp .env.example .env

# Generar clave de aplicación
php artisan key:generate
```

### 4. Configurar Base de Datos

```bash
# Crear archivo de base de datos SQLite
touch database/database.sqlite

# Ejecutar migraciones
php artisan migrate

# (Opcional) Ejecutar seeders para datos de prueba
php artisan db:seed
```

### 5. Configurar Autenticación

```bash
# Publicar configuración de Sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
```

## 🏃‍♂️ Ejecutar el Proyecto

### Servidor de Desarrollo

```bash
# Iniciar servidor de desarrollo
php artisan serve

# El servidor estará disponible en: http://localhost:8000
```

### Comando de Desarrollo Completo

```bash
# Ejecutar todos los servicios de desarrollo
composer run dev

# Esto ejecutará:
# - Servidor Laravel (http://localhost:8000)
```

## 📚 Endpoints de la API

### Autenticación

```
POST /api/login
```

### Posts (V1)
```
GET    /api/v1/posts          - Listar posts (con paginación)
GET    /api/v1/posts/{id}     - Obtener post específico
DELETE /api/v1/posts/{id}     - Eliminar post
```

### Posts (V2)
```
GET    /api/v2/posts          - Listar posts
GET    /api/v2/posts/{id}     - Obtener post específico
```

### Autenticación Requerida

Todos los endpoints de posts requieren autenticación. Incluye el token en el header:

```
Authorization: Bearer {token}
```

## 📁 Estructura del Proyecto

```
api-laravel/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── Api/
│   │   │       ├── V1/
│   │   │       │   └── PostController.php
│   │   │       ├── V2/
│   │   │       └── LoginController.php
│   │   └── Resources/
│   └── Models/
├── database/
│   ├── migrations/
│   └── database.sqlite
├── routes/
│   └── api.php
```

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.
