# 🏎️ F1 Store

[![CI](https://github.com/SantiagoMacht/f1-store/actions/workflows/ci.yml/badge.svg)](https://github.com/SantiagoMacht/f1-store/actions/workflows/ci.yml)

Tienda web de ropa y accesorios de equipos de **Fórmula 1**, desarrollada en **PHP con arquitectura MVC** y base de datos **MySQL**. Tiene catálogo público, filtrado por categoría, registro / inicio de sesión de usuarios y un **panel de administración** para gestionar productos y categorías.

> La API REST del mismo proyecto está en el repositorio [f1-store-api](https://github.com/SantiagoMacht/f1-store-api).

<!--
  CAPTURAS: guardá 2 o 3 capturas en docs/ (home, detalle de producto, panel admin) y descomentá:
  ![Home](docs/home.png)
  ![Panel de administración](docs/admin.png)
-->

---

## ✨ Funcionalidades

**Sitio público**
- Listado de todos los productos.
- Filtrado de productos por categoría (gorras, remeras, buzos, camperas, chombas).
- Página de detalle de cada producto.

**Usuarios**
- Registro con contraseña **hasheada** (`password_hash` / `password_verify`).
- Inicio y cierre de sesión con sesiones de PHP.

**Panel de administración** (requiere iniciar sesión)
- Alta, baja y modificación (ABM) de **productos**.
- Alta, baja y modificación de **categorías**.

## 🛠️ Tecnologías y conceptos aplicados

| | |
|---|---|
| Backend | PHP 8, PDO |
| Base de datos | MySQL / MariaDB |
| Arquitectura | **MVC** (Modelos, Vistas, Controladores) + router propio |
| URLs | URLs semánticas con `.htaccess` (`/productos`, `/product/5`, `/administrar`) |
| Seguridad | Consultas preparadas (prevención de SQL Injection), contraseñas con hash, rutas de admin protegidas por sesión |
| Frontend | HTML (plantillas `.phtml`), CSS, JavaScript |

## 🗃️ Modelo de datos

![Diagrama Entidad-Relación](DER.png)

- `category` — categorías de productos.
- `products` — productos (nombre, precio, stock, imagen) relacionados con una categoría.
- `users` — usuarios registrados (email único, contraseña hasheada).

## 🚀 Instalación local

### Requisitos
- [XAMPP](https://www.apachefriends.org/) (Apache + PHP 8 + MySQL) o similar.
- El módulo **mod_rewrite** de Apache habilitado (en XAMPP viene activo).

### Pasos

1. **Clonar el repo dentro de `htdocs`:**
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/SantiagoMacht/f1-store.git
   ```
2. **Iniciar Apache y MySQL** desde el panel de XAMPP.
3. **Crear la base de datos:**
   - Entrar a http://localhost/phpmyadmin
   - Crear una base llamada `formula1`.
   - Pestaña **Importar** → elegir [`database/formula1.sql`](database/formula1.sql).

   > Si la base `formula1` está vacía, la app también crea las tablas automáticamente la primera vez que se abre.
4. **Configurar la conexión** (si tu MySQL no usa `root` sin contraseña) en [`database/config.php`](database/config.php):
   ```php
   const MYSQL_USER = 'root';
   const MYSQL_PASS = '';
   const MYSQL_DB   = 'formula1';
   const MYSQL_HOST = 'localhost';
   ```
5. **Abrir** http://localhost/f1-store/
6. **Crear un usuario** desde *Registrarse* e iniciar sesión para acceder al panel de administración.

## 🧭 Rutas principales

| Ruta | Descripción |
|---|---|
| `/` o `/home` | Página de inicio |
| `/productos` | Listado de productos |
| `/productsbycategory/:id` | Productos de una categoría |
| `/product/:id` | Detalle de un producto |
| `/registrar` | Formulario de registro |
| `/inicioSesion` | Formulario de inicio de sesión |
| `/administrar` | Panel de administración *(requiere sesión)* |
| `/about` | Información del proyecto |

## 📁 Estructura

```
f1-store/
├── router.php            # Punto de entrada: decide qué controlador atiende cada URL
├── .htaccess             # Redirige todas las URLs a router.php
├── app/
│   ├── controllers/      # productController, adminController, authController, aboutController
│   ├── models/           # Acceso a datos con PDO (model.php crea las tablas si no existen)
│   ├── views/            # Clases que renderizan las plantillas
│   └── helper/           # AuthHelper: manejo de sesión
├── templates/            # Plantillas .phtml (header, footer, formularios, listados)
├── database/             # config.php y script SQL
├── css/ js/ img/
└── DER.png               # Diagrama entidad-relación
```

## 🗺️ Próximas mejoras

- [ ] Roles de usuario (hoy cualquier usuario registrado puede administrar).
- [ ] Subida de imágenes de productos desde el panel.
- [ ] Carrito de compras.
- [ ] Mover la configuración de la base a variables de entorno.

## 👥 Autores

Proyecto grupal de la materia **Web 2** — Tecnicatura Universitaria en Desarrollo de Aplicaciones Informáticas (TUDAI), 2023.

- Santiago Macht
- Juan Cruz Olaechea

**Uso de marcas:** Fórmula 1, F1 y los nombres y logos de los equipos pertenecen a sus respectivos dueños. Se usan **solo con fines educativos**, en el marco de un trabajo práctico universitario y sin fines comerciales.
