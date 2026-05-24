Documentación técnica de Zona Gamer

-Librerías Backend

El backend ha sido desarrollado con Laravel siguiendo una arquitectura API REST.

Tecnologías principales utilizadas:

-Laravel
-Laravel Sanctum para autenticación mediante tokens
-Eloquent ORM para acceso a base de datos
-MySQL como base de datos relacional
-Middleware para control de acceso por roles
-Sistema de validación de formularios de Laravel

-Librerías Frontend

El frontend ha sido desarrollado con React.

Tecnologías principales utilizadas:

-React
-React Router DOM para navegación entre páginas.
-Axios para comunicación con la API.
-CSS para diseño y responsive.
-LocalStorage para persistencia de sesión.
-Hooks de React (useState, useEffect, useNavigate, useParams).

-Arquitectura de ficheros:

El proyecto está dividido en dos carpetas principales dentro del repositorio:

-`/frontend` para la aplicación React
-`/backend` para la API desarrollada con Laravel

-Arquitectura Backend:

La estructura sigue el patrón MVC de Laravel:

-Controllers: contienen la lógica de negocio.
-Models: representan las tablas de la base de datos.
-Middleware: controlan autenticación y permisos.
-Routes: centralizan todos los endpoints de la API.
-Database: contiene migraciones y seeders.

-Arquitectura Frontend:

La aplicación React está organizada por funcionalidades:

-Pages: vistas de la aplicación.
-Layouts: estructuras generales de navegación.
-Components: componentes reutilizables.
-API: configuración de Axios y llamadas al backend.
-App.jsx: gestión de rutas mediante React Router.

-Escalabilidad y reutilización del código:

-Componentes reutilizables:

Se han creado layouts y formularios reutilizables para mantener una apariencia consistente en toda la aplicación y evitar duplicar código.

-Centralización de la API:

Toda la comunicación con el backend se realiza desde una configuración centralizada de Axios, facilitando cambios futuros y mantenimiento.

-Variables de entorno:

Las URLs y configuraciones de desarrollo y producción se gestionan mediante variables de entorno, evitando modificar el código al desplegar la aplicación.

-Sistema de autenticación:

La autenticación se realiza mediante Laravel Sanctum y tokens almacenados en localStorage, permitiendo proteger rutas y funcionalidades según el rol del usuario.

-Arquitectura preparada para crecer:

La estructura actual permite añadir fácilmente nuevas funcionalidades como notificaciones, chat en tiempo real, logros o integración con aplicaciones móviles sin modificar la base del proyecto.
