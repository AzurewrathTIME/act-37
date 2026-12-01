# 🔐 Sistema CRUD con Autenticación - C++ & Web

¡Bienvenido al sistema de administración de usuarios! Este proyecto implementa un **CRUD completo** con un frontend en **HTML, CSS y JavaScript**, y un backend en **C++** utilizando **Programación Orientada a Objetos (POO)**, **SQLite** y un sistema de **Autenticación (Login)**.

Este repositorio corresponde a la **Actividad 37: Autenticación**, donde se agrega una capa de seguridad al sistema mediante una página de inicio de sesión y un endpoint dedicado para validar las credenciales de los usuarios contra la base de datos.

---

## 🚀 Características Principales

* **Autenticación Segura:** Endpoint `POST /api/login` que valida el usuario y la contraseña contra la base de datos SQLite.
* **Control de Acceso:** El frontend redirige al usuario a su panel correspondiente basándose en su rol (`alumno`, `maestro`, `admin`).
* **Prevención de Enumeración:** El servidor devuelve un mensaje genérico ("Credenciales inválidas") tanto si el usuario no existe como si la contraseña es incorrecta, evitando filtrar información.
* **Manejo de Estados HTTP:** Uso correcto de `200 OK` para éxito y `401 Unauthorized` para credenciales inválidas.
* **Frontend Interactivo:** Mensajes de error/éxito dinámicos y bloqueo del botón de envío mientras se procesa la petición.

---

## 🏗️ Arquitectura de la Autenticación

### Flujo del Login

1. **Cliente (`login.html`):** El usuario ingresa su usuario y contraseña. El formulario se envía mediante `fetch` a la ruta `/api/login`.
2. **Servidor (`servidor.cpp`):** 
   * Recibe la petición `POST`.
   * Parsea el cuerpo JSON.
   * Utiliza `baseDatos.buscarUsuario()` para consultar SQLite.
   * Compara la contraseña recibida con la almacenada.
3. **Respuesta:**
   * **Éxito (`200 OK`):** Devuelve un JSON con el nombre y el rol del usuario.
   * **Error (`401 Unauthorized`):** Devuelve un JSON con un mensaje de error genérico.
4. **Redirección (JS):** Si el login es exitoso, el frontend redirige automáticamente a `index.html`.

---

## 📂 Estructura del Proyecto

```text
Mi-Proyecto/
│
├── servidor.cpp       # Código fuente del servidor C++ (Backend)
├── servidor           # Ejecutable compilado
├── data/
│   └── sistema.db     # Base de datos SQLite
│
├── index.html         # Panel de administración (CRUD)
├── login.html         # Página de inicio de sesión
├── styless.css        # Estilos y diseño
├── app.js             # Lógica del cliente (Fetch API)
│
├── mi.png             # Logo del sistema
└── fondo.gif          # Imagen de fondo
