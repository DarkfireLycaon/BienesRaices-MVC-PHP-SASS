# Bienes Raíces — MVC en PHP con SASS

Aplicación web inmobiliaria construida en **PHP sin framework**, siguiendo el patrón **MVC** con un router propio y un modelo base tipo *Active Record*. Incluye un sitio público para consultar propiedades y un panel de administración protegido por login para gestionar propiedades y vendedores.

## Descripción

El proyecto resuelve el flujo completo de una inmobiliaria sencilla:

- **Zona pública:** página de inicio con las 3 propiedades más recientes, sección «Nosotros», listado completo de propiedades, detalle de cada propiedad, blog y formulario de contacto.
- **Zona privada:** acceso con email y contraseña, panel de administración y CRUD de propiedades y de vendedores.
- **Formulario de contacto** que envía un correo HTML mediante PHPMailer sobre SMTP, con campos condicionales según el visitante prefiera ser contactado por teléfono (con fecha y hora) o por email.
- **Subida de imágenes** de propiedades procesadas con Intervention Image (driver GD) y redimensionadas a 800×600.
- **Front-end** con SASS compilado mediante Gulp, modo oscuro, menú móvil responsive y assets optimizados (CSS minificado, JS concatenado y minificado, imágenes optimizadas y versiones WebP).

## Características

- Router propio (`Router.php`) con rutas GET/POST, renderizado de vistas dentro de un layout común y control de acceso a rutas protegidas mediante sesión.
- Patrón Active Record (`models/ActiveRecord.php`): `guardar()`, `crear()`, `actualizar()`, `eliminar()`, `all()`, `get($cantidad)`, `find($id)`, sanitización de atributos y manejo de errores de validación.
- Modelos `Propiedad`, `Vendedor` y `Admin` con validaciones propias (por ejemplo, descripción de al menos 50 caracteres, imagen obligatoria, teléfono de 10 dígitos).
- Autenticación contra la tabla `usuarios` verificando la contraseña con `password_verify()` y sesión PHP (`$_SESSION['login']`).
- Notificaciones de resultado en el panel (creado / actualizado / eliminado) según el código recibido por query string.
- Autoload PSR-4 con Composer (`Model\`, `Controllers\`, `MVC\`).

## Stack tecnológico

| Capa | Tecnología |
| --- | --- |
| Backend | PHP (POO, sin framework), MySQLi |
| Base de datos | MySQL / MariaDB |
| Dependencias PHP | `intervention/image` ^3.8, `phpmailer/phpmailer` ^6.9 (Composer) |
| Front-end | HTML, JavaScript vanilla, SASS |
| Build de assets | Node.js + Gulp 4 (`gulp-sass`, PostCSS/autoprefixer, cssnano, terser, imagemin, gulp-webp) |
| Servidor | Apache/Nginx apuntando a `public/`, o servidor integrado de PHP para desarrollo |

> El `composer.json` no fija una versión mínima de PHP. Se requieren las extensiones **mysqli** y **GD** (esta última la usa el driver de Intervention Image configurado en `PropiedadController`).

## Arquitectura y estructura

```text
.
├── Router.php                  # Router MVC: rutas GET/POST, render() y protección por sesión
├── controllers/
│   ├── PaginasController.php   # Páginas públicas y envío del formulario de contacto
│   ├── PropiedadController.php # Panel admin + CRUD de propiedades (con imagen)
│   ├── VendedorController.php  # CRUD de vendedores
│   └── loginController.php     # Login / logout
├── models/
│   ├── ActiveRecord.php        # Modelo base (persistencia, validación, imágenes)
│   ├── propiedad.php           # Tabla `propiedades`
│   ├── vendedor.php            # Tabla `vendedor`
│   └── admin.php               # Tabla `usuarios` (autenticación)
├── views/
│   ├── layout.php              # Layout principal
│   ├── paginas/                # index, nosotros, propiedades, propiedad, blog, contacto
│   ├── propiedades/            # admin, crear, actualizar, formulario
│   ├── vendedores/             # crear, actualizar, formulario
│   └── auth/login.php
├── includes/
│   ├── app.php                 # Bootstrap: funciones, BD y autoload
│   ├── config/database.php     # Conexión MySQLi desde variables de entorno
│   ├── funciones.php           # Helpers (templates, sanitización, notificaciones…)
│   └── templates/              # header, anuncios y formularios reutilizables
├── public/
│   ├── index.php               # Front controller: definición de todas las rutas
│   ├── build/                  # CSS/JS/imágenes compilados por Gulp
│   └── imagenes/               # Imágenes subidas de las propiedades
├── src/
│   ├── scss/                   # Fuentes SASS (base, layout, internas)
│   ├── js/                     # app.js (dark mode, menú, contacto) y modernizr.js
│   └── img/                    # Imágenes fuente
├── composer.json / composer.lock
├── package.json / package-lock.json
└── gulpfile.js                 # Tareas css, javascript, imagenes, versionWebp y watch
```

El flujo de una petición es: `public/index.php` registra las rutas en el `Router` → `comprobarRutas()` resuelve método y `PATH_INFO`, inicia la sesión y despacha al controlador → el controlador consulta los modelos (Active Record sobre MySQLi) y llama a `$router->render(vista, datos)`, que inyecta la vista en `views/layout.php`.

## Requisitos

- PHP con extensiones `mysqli` y `gd`.
- MySQL o MariaDB en ejecución.
- Composer.
- Node.js y npm (solo si se quieren recompilar los assets; `public/build/` ya viene generado en el repositorio).

## Instalación y ejecución local

```bash
git clone https://github.com/DarkfireLycaon/BienesRaices-MVC-PHP-SASS.git
cd BienesRaices-MVC-PHP-SASS

# Dependencias PHP
composer install

# Dependencias de front-end y compilación de assets (opcional)
npm install
npm run build        # compila SASS/JS/imágenes una vez
# npm run dev        # Gulp en modo watch durante el desarrollo
```

### Base de datos

El repositorio **no incluye script SQL ni migraciones**. Hay que crear la base de datos y las tablas que usan los modelos. El siguiente esquema está reconstruido a partir de las columnas declaradas en `models/` (ajustar tipos y longitudes según necesidad):

```sql
CREATE DATABASE bienesraices;
USE bienesraices;

CREATE TABLE vendedor (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(60) NOT NULL,
    apellido VARCHAR(60) NOT NULL,
    telefono VARCHAR(15) NOT NULL
);

CREATE TABLE propiedades (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(120) NOT NULL,
    precio DECIMAL(12,2) NOT NULL,
    imagen VARCHAR(255) NOT NULL,
    descripcion TEXT NOT NULL,
    habitaciones INT NOT NULL,
    wc INT NOT NULL,
    Estacionamiento INT NOT NULL,
    Creado DATE NOT NULL,
    Vendedores_id INT NOT NULL,
    FOREIGN KEY (Vendedores_id) REFERENCES vendedor(id)
);

CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(120) NOT NULL,
    password VARCHAR(255) NOT NULL   -- hash generado con password_hash()
);
```

Para poder entrar al panel hay que insertar al menos un usuario en `usuarios` con la contraseña guardada como hash compatible con `password_verify()` (por ejemplo, generado con `password_hash('tu-clave', PASSWORD_DEFAULT)`). No hay registro de usuarios en la aplicación.

### Configuración / variables de entorno

La conexión se lee en `includes/config/database.php` desde `$_ENV`:

| Variable | Descripción |
| --- | --- |
| `DB_HOST` | Host de MySQL/MariaDB |
| `DB_USER` | Usuario de la base de datos |
| `DB_PASS` | Contraseña de la base de datos |
| `DB_NAME` | Nombre de la base de datos |

El `.gitignore` contempla un `includes/.env`, pero el código actual **no incluye un cargador de `.env`** (no hay dependencia tipo phpdotenv): las variables deben llegar al proceso PHP desde el entorno del servidor. Con el servidor integrado de PHP, por ejemplo:

```bash
export DB_HOST=localhost
export DB_USER=tu_usuario
export DB_PASS=tu_contraseña
export DB_NAME=bienesraices

php -d variables_order=EGPCS -S localhost:8000 -t public
```

La opción `variables_order=EGPCS` garantiza que `$_ENV` se rellene con las variables del entorno. La aplicación queda disponible en `http://localhost:8000`.

En Apache/Nginx, el *document root* debe apuntar a `public/` y las peticiones que no correspondan a un archivo estático deben reescribirse al front controller `public/index.php` conservando el `PATH_INFO`, que es lo que lee el router.

> **Correo de contacto:** la configuración SMTP de PHPMailer (host, usuario, contraseña, puerto 2525 con TLS) está definida directamente en `PaginasController::contacto()`. Antes de desplegar conviene mover esos valores a variables de entorno y no versionar credenciales reales.

## Rutas principales

### Públicas

| Método | Ruta | Descripción |
| --- | --- | --- |
| GET | `/` | Inicio con las 3 propiedades más recientes |
| GET | `/nosotros` | Página institucional |
| GET | `/propiedades` | Listado completo de propiedades |
| GET | `/propiedad?id={id}` | Detalle de una propiedad |
| GET | `/blog` | Blog |
| GET | `/entrada` | Entrada de blog (ver notas) |
| GET/POST | `/contacto` | Formulario de contacto y envío por email |
| GET/POST | `/login` | Inicio de sesión del administrador |
| GET | `/logout` | Cierre de sesión |

### Privadas (requieren sesión)

| Método | Ruta | Descripción |
| --- | --- | --- |
| GET | `/admin` | Panel con propiedades y vendedores |
| GET/POST | `/propiedades/crear` | Alta de propiedad con imagen |
| GET/POST | `/propiedades/actualizar?id={id}` | Edición de propiedad |
| POST | `/propiedades/eliminar` | Baja de propiedad |
| GET/POST | `/vendedores/crear` | Alta de vendedor |
| GET/POST | `/vendedores/actualizar?id={id}` | Edición de vendedor |
| POST | `/vendedores/eliminar` | Baja de vendedor |

## Notas y limitaciones conocidas

- No hay script de creación de la base de datos en el repositorio; el esquema de arriba se reconstruyó desde los modelos.
- La ruta `/entrada` está registrada en `public/index.php`, pero la vista `views/paginas/entrada.php` no está en el repositorio, por lo que esa página aún no está completa.
- La lista de rutas protegidas de `Router.php` solo incluye `/admin` con barra inicial; conviene revisar el resto de rutas privadas para que la comprobación de sesión las cubra a todas por igual.
- La configuración SMTP está en código (ver sección de configuración).
- Parte de la interfaz y de los mensajes de validación está en inglés.

## Autor

**Rafael Torretta** — Full Stack Developer

- Portafolio: https://torretta-portfolio.netlify.app/
- LinkedIn: https://www.linkedin.com/in/rafael-torretta/
- GitHub: https://github.com/DarkfireLycaon
