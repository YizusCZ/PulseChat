<div align="center">

# 📼 PulseChat — Retro Cassette Messenger

**Aplicación web de mensajería en tiempo real multi-sala con radio colaborativa sincronizada y estética Windows 95 / Cassette Retro.**

[![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL / MariaDB](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-InnoDB-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mariadb.org/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/es/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Win95%20Theme-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/es/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![JWT](https://img.shields.io/badge/JWT-HMAC--SHA256-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![YouTube API](https://img.shields.io/badge/YouTube-IFrame%20Radio-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://developers.google.com/youtube/iframe_api_reference)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

</div>

---

## 📖 Acerca del Proyecto

**PulseChat** es una plataforma web full-stack construida desde cero con **PHP puro, MySQL/MariaDB (PDO) y JavaScript Vanilla**, sin frameworks ni bundlers pesados. Combina una interfaz nostálgica inspirada en los cuadros de diálogo de **Windows 95** y reproductores de **cassette retro** con funcionalidades modernas de comunicación en tiempo real, subida de archivos multimedia, sistema de `@menciones` y una estación de radio compartida sincronizada por servidor (**PulseWave Radio**).

---

## 📸 Capturas de Pantalla

### 1. Inicio de Sesión y Registro (Diálogo Windows 95)
<p align="center">
  <img src="screenshots/login.png" alt="Pantalla de inicio de sesión estilo Windows 95 en PulseChat" width="800">
</p>

### 2. Sala de Chat en Tiempo Real, Formato Enriquecido y Emojis Retro
<p align="center">
  <img src="screenshots/chat.png" alt="Interfaz principal del chat multi-sala con emojis retro" width="800">
</p>

### 3. PulseWave Radio: Búsqueda en YouTube y Cola Compartida Sincronizada
<p align="center">
  <img src="screenshots/radio.png" alt="Panel expandido de PulseWave Radio con cola de reproducción en YouTube" width="800">
</p>

---

## ✨ Funcionalidades Principales

- **🔐 Autenticación Segura y JWT Propio (`jwt_helper.php`)**
  - Registro e inicio de sesión con contraseñas cifradas mediante `PASSWORD_BCRYPT`.
  - Implementación propia de **JWT (HS256)** en PHP puro con codificación Base64URL, expiración configurable (24 h) y verificación de firma en tiempo constante (`hash_equals`).
  - Avatares con 8 paletas de color determinísticas (`crc32`) y persistencia de sesión en `localStorage`.

- **💬 Mensajería Multi-Sala y Presencia en Tiempo Real**
  - 5 canales preconfigurados (`General`, `Tecnología`, `Random`, `Música`, `Gaming`) con ordenamiento dinámico por actividad reciente y navegación rápida estilo Win95 (`◄` / `►` / `▼`).
  - Polling incremental por ID de mensaje (`nuevos_mensajes.php`) cada 2 segundos y al recuperar el foco de la pestaña, evitando duplicados.
  - Sistema de *heartbeat* cada 10 segundos (`heartbeat.php`) para calcular usuarios activos por sala en una ventana de 30 segundos.
  - Renderizado seguro anti-XSS (`escapeHtml`) con soporte para enlaces, **negritas**, *cursivas*, `código en línea`, `@menciones` y emojis retro.

- **🔔 Sistema de `@Menciones`**
  - Autocompletado en tiempo real al escribir `@` (`menciones.php?search=...`) con navegación por teclado (`↑`, `↓`, `Enter`, `Tab`, `Esc`).
  - Detección automática en backend mediante expresiones regulares (excluyendo auto-menciones), badge por sala y panel de notificaciones no leídas.

- **🖼️ Multimedia y Emojis Retro**
  - Subida de imágenes (`JPG`, `PNG`, `GIF`, `WEBP` hasta `10 MB`) y videos (`MP4`, `WEBM` hasta `50 MB`) validados en servidor por MIME real con `finfo_file`.
  - Vista previa previa al envío, reproductor de video integrado, visor *lightbox* para imágenes y selector de emojis retro (`.ico` y `.gif`).

- **📻 PulseWave Radio (YouTube Radio Sincronizada)**
  - Búsqueda de canciones o pegado directo de URLs de YouTube mediante `yt-dlp --dump-json --flat-playlist`.
  - Cola compartida persistida en `radio_queue` y avance automático de pistas controlado por el servidor (`checkRadioState`).
  - Sincronización continua cada 3 segundos mediante la **API IFrame de YouTube** con ajuste automático (`seekTo`) cuando el desfase supera 3 segundos, control de volumen persistido, ecualizador animado y visualizador de frecuencias con Web Audio API.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología | Uso en PulseChat |
| :--- | :--- | :--- |
| **Backend** | ![PHP](https://img.shields.io/badge/PHP_8.3-777BB4?style=flat-square&logo=php&logoColor=white) | Endpoints REST modulares, PDO, carga de `.env`, CORS y JWT HS256 |
| **Base de Datos** | ![MySQL](https://img.shields.io/badge/MySQL_/_MariaDB-4479A1?style=flat-square&logo=mysql&logoColor=white) | Esquema `utf8mb4` con 5 tablas relacionales (`ON DELETE CASCADE`) e índices |
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JS](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | Interfaz estilo Windows 95 responsiva, polling AJAX, lightbox y Web Audio API |
| **Radio / Audio** | ![YouTube](https://img.shields.io/badge/YouTube_IFrame_API-FF0000?style=flat-square&logo=youtube&logoColor=white) `yt-dlp` | Búsqueda de pistas, extracción de duración/título y reproducción sincronizada |

---

## 📁 Estructura del Proyecto

```text
PulseChat/
├── index.html              # Interfaz principal (Login Win95, Salas, Chat y Radio)
├── style.css               # Tema retro Windows 95 / Cassette y diseño responsivo
├── app.js                  # Cliente principal (Auth, polling, @menciones, uploads, emojis)
├── radio_player.js         # Reproductor sincronizado con YouTube IFrame API
├── radio_visualizer.js     # Visualizador de frecuencias en canvas (Web Audio API)
├── config.php              # Carga de .env, constantes y conexión Singleton PDO
├── jwt_helper.php          # Generación, validación HMAC-SHA256 y authMiddleware()
├── login.php               # POST - Inicio de sesión y emisión de token JWT
├── registro.php            # POST - Registro de nuevos usuarios
├── listar_salas.php        # GET  - Listado de salas, usuarios activos y menciones
├── enviar_mensaje.php      # POST - Envío de mensajes y detección de @menciones
├── nuevos_mensajes.php     # GET  - Polling incremental de mensajes por ID (?desde=)
├── heartbeat.php           # POST - Actualización de presencia y sala activa
├── menciones.php           # GET/POST - Autocompletado, listado y lectura de menciones
├── subir_archivo.php       # POST - Subida y validación MIME de imágenes y videos
├── radio_api.php           # GET/POST - Estado de radio, búsqueda yt-dlp y cola
├── database.sql            # Esquema MySQL/MariaDB y salas iniciales
├── iconos/                 # Íconos retro de salas, reproductor y emojis (.ico / .gif)
├── uploads/                # Almacenamiento de imágenes y videos subidos
└── screenshots/            # Capturas de pantalla para documentación
```

---

## 🗄️ Modelo de Base de Datos (`database.sql`)

- **`usuarios`**: credenciales (`password_hash`), color de avatar, `ultima_actividad` y `sala_actual`.
- **`salas`**: canales (`general`, `tecnologia`, `random`, `musica`, `gaming`), descripción y `ultimo_mensaje`.
- **`mensajes`**: historial por `sala_id` y `usuario_id`, tipo (`text`, `image`, `video`) y `archivo_url`.
- **`menciones`**: relación entre mensajes y usuarios mencionados con estado `leido`.
- **`radio_queue`**: cola compartida de YouTube (`youtube_id`, `title`, `duration`, `requester`, `status`, `start_time`).

---

## 🚀 Instalación y Ejecución Local

### Opción 1: Servidor PHP + MySQL / MariaDB

1. Clona el repositorio:
   ```bash
   git clone https://github.com/YizusCZ/PulseChat.git
   cd PulseChat
   ```
2. Importa la base de datos asegurando soporte completo para emojis (`utf8mb4`):
   ```bash
   mysql --default-character-set=utf8mb4 -u root -p < database.sql
   ```
3. Crea un archivo `.env` en la raíz del proyecto:
   ```env
   DB_HOST=localhost
   DB_PORT=3306
   DB_NAME=pulsechat
   DB_USER=root
   DB_PASS=tu_password
   JWT_SECRET=cambia_esta_clave_secreta
   MAX_IMAGE_SIZE=10485760
   MAX_VIDEO_SIZE=52428800
   ```
4. Asegúrate de tener `yt-dlp` instalado en el sistema si deseas usar la búsqueda de YouTube en PulseWave Radio y permisos de escritura en `uploads/`.
5. Inicia el servidor PHP (por ejemplo, con Apache o el servidor integrado de PHP):
   ```bash
   php -S localhost:8081
   ```
6. Abre `http://localhost:8081` en tu navegador.
