# Simple Shop Fullstack 🚀

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)

Proyecto e-commerce fullstack desarrollado con una interfaz responsiva en **React + Bootstrap** y una API RESTful robusta en **Spring Boot + JWT**, completamente dockerizado para un despliegue rápido.

---

## 📸 Vista Previa

https://simpleshop-mock.netlify.app/

<!-- 
<p align="center">
  <img src="url-a-tu-imagen.png" alt="Simple Shop Preview" width="800">
</p>
-->

---

## 🛠️ Tecnologías Principales

- **Frontend:** React, React Router, Bootstrap, Context API / Redux.
- **Backend:** Java, Spring Boot, Spring Security (JWT), Spring Data JPA.
- **Base de Datos:** MySQL.
- **Contenedores y DevOps:** Docker, Docker Compose, Bash Scripting.

---

## ✨ Funcionalidades Principales

### ⚙️ Backend (Spring Boot)
- Sistema de Roles y Permisos.
- Autenticación segura basada en **JWT** y Cookies.
- Encriptación de IDs.
- CRUD completo (Productos, Usuarios, Listados).
- Subida, gestión y eliminación de imágenes.
- Paginación implementada en todas las entidades.
- Base de datos relacional MySQL.

### 💻 Frontend (React + Bootstrap)
- Dashboard administrativo con métricas.
- Formularios CRUD dinámicos.
- Carrito de compras, proceso de Checkout e Historial de pedidos.
- Perfil de usuario y gestión de favoritos (Wishlist).
- Panel de administración avanzado (bloqueo/baneo de usuarios, gestión de permisos).
- Sistema de autenticación (Login y Registro).
- Búsqueda avanzada con filtros múltiples.
- Interfaz 100% responsiva.

---

## 📁 Estructura del Proyecto

```text
simpleshop-fullstack/
├── frontend/             # Aplicación cliente (Submódulo)
├── backend/              # API y lógica de negocio (Submódulo)
├── .config/              # Dockerfiles y configuraciones
├── docker-compose.yml    # Orquestación de contenedores
└── start.sh              # Script de automatización para despliegue
```

### ⚙️ Instalación y Configuración

__Requisitos Previos__.<br>

Asegúrate de tener instalado en tu sistema:
* [Docker Desktop](https://www.docker.com/products/docker-desktop)
* [Git](https://git-scm.com/) (configurado preferiblemente con SSH).

<br>

**1. Clonar el repositorio**

Como el proyecto utiliza submódulos, se debe clonar el repositorio padre e inicializar los hijos:

> **Nota**: Si necesitas actualizar los submódulos en el futuro para traer las últimas versiones del frontend y backend, utiliza:
> ```bash
> git clone --recursive  git@github.com:dmydna/simpleshop-fullstack.git
> cd simpleshop-fullstack
> git submodule update --init --recursive
> ```

<br>


**2. Configuración de Variables de Entorno (.env)**

El proyecto utiliza un archivo de configuración de entorno para definir credenciales y parámetros de Docker.
Asegúrate de revisar o configurar las siguientes variables principales:

Principales variables:
1. `COMPOSE_FILE`: indica el docker file en `.config`
2. `DB_NAME, DB_PASSWORD, DB_ROOT_USER`: Credenciales de la base de datos MySQL.
3. `APP_ADMIN_USERNAME, APP_ADMIN_PASSWORD`: Credenciales del usuario administrador inicial.

<br>


**3. Automatización con `start.sh` (Recomendado)**

Se incluye un script para simplificar la construcción y levantamiento de los servicios.

- Otorga permisos de ejecución al script:
```bash
chmod +x start.sh
```
- Modo de uso:
1. **Levantar proyecto:** `./start.sh`. 
2. **Ver todos los comandos disponibles:** `./start.sh --help`.

<br>


## 🐳 Uso Manual de Docker

Para ejecutar los comandos de Docker manualmente usar:

0. Primera ejecución (Construir y levantar por primera vez):

```bash
cd simpleshop-fullstack
docker compose up --build
```

1. Iniciar contenedores (Ejecuciones posteriores):

```bash
cd simpleshop-fullstack
docker compose start
```
<br>


## 🌐 Endpoints y Accesos

Una vez levantados los servicios, podrás acceder a ellos en los siguientes puertos locales:

- **Frontend (React):**: `http://localhost:3000`
- **Backend API (Spring Boot):**: `http://localhost:8080`
