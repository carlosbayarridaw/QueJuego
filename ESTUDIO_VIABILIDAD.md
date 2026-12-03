# Estudio de Viabilidad — QueJuego

- **Proyecto:** QueJuego
- **Autores:** Carlos e Isaac
- **Dominio:** `https://ararou-bayarri-isarlos-proyecto-daw.iesabdera.local`

---

## 1. Objetivo y dictamen

Antes de programar, comprobamos si el proyecto se puede hacer con el tiempo y los recursos que tenemos.

**Dictamen: el proyecto es viable.** Se puede terminar entre el 20 de diciembre de 2026 y el 14 de mayo de 2027, dentro de las 5 fases, y sin gastar nada (0,00 €). Para que cuadre, dejamos fuera la importación desde Steam.

---

## 2. Viabilidad técnica: por qué este stack

| Parte         | Elegimos                                 | Otras opciones         | Por qué                                                                                                                                  |
| ------------- | ---------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Frontend      | **Reflex** (Python)                      | Angular + Bootstrap    | Todo el proyecto va en un solo lenguaje y tenemos poco tiempo para aprender otro. Reflex está autorizado.                                |
| Backend       | **FastAPI**                              | Django, Flask, Laravel | Ya viene dentro de Reflex, así que no hay que montar otro servicio.                                                                      |
| Base de datos | **MySQL** con SQLAlchemy                 | MariaDB, MongoDB       | Nuestros datos están muy relacionados (usuario, juego, partida, sesión, logro). MySQL lo maneja bien y SQLAlchemy evita inyecciones SQL. |
| Contenedores  | **Docker Compose**                       | Instalar todo a mano   | Los dos tenemos el mismo entorno y la base de datos no pierde los datos.                                                                 |
| Proxy y SSL   | **Nginx**                                | Apache                 | Es la única puerta de entrada, usa HTTPS y esconde los puertos internos.                                                                 |
| API externa   | **IGDB** y **RAWG**                      | Solo RAWG              | IGDB tiene mejor catálogo y portadas. RAWG es la que da logros y reseñas. Las dos devuelven JSON.                                        |
| Gestión       | **GitHub Projects, Issues y Milestones** | Hoja de cálculo        | Enlaza tareas, código y Pull Requests sin coste.                                                                                         |


### Límites de las APIs

| API | Límite y condiciones | Qué hacemos |
|---|---|---|
| IGDB | Gratuita con una cuenta de desarrollador de Twitch. Hay un límite de peticiones por segundo. | Guardamos las respuestas en caché y la clave solo la usa el servidor. |
| RAWG | Plan gratuito de hasta 20.000 peticiones al mes. Hay que enlazar a RAWG donde se usen sus datos. | Caché de lo ya consultado y enlace a RAWG en el pie y en las fichas. |

Por ejemplo, 100 usuarios con 30 búsquedas al mes serían unas 3.000 peticiones, muy por debajo del límite.

**Certificado SSL:** el dominio `.local` es interno y no admite certificados de una autoridad pública como Let's Encrypt. Usamos un certificado local con OpenSSL o mkcert, y el navegador pedirá confiar en él una vez.

---

## 3. Viabilidad operativa y temporal

Calculamos **230 horas** en total, 115 por persona. Con unas 21 semanas, salen unas 5 o 6 horas por persona a la semana, que es asumible con el resto de asignaturas.

| Fase                      | Horas | Fechas          |
| ------------------------- | :---: | --------------- |
| 1. Planificación          | 20 h  | 20 dic – 3 ene  |
| 2. Análisis y diseño      | 30 h  | 27 dic – 17 ene |
| 3. Implementación         | 110 h | 11 ene – 4 abr  |
| 4. Pruebas y validaciones | 46 h  | 29 mar – 8 may  |
| 5. Documentación final    | 24 h  | 26 abr – 14 may |

- La Fase 4 deja tiempo para optimizar (cargar imágenes solo cuando hacen falta, compresión y caché) y la Fase 5 para los manuales.
- Si vamos justos, lo primero que simplificamos es el Replay y «¿Qué juego?».
- Reflex es nuevo para nosotros. Lo reducimos haciendo un prototipo pronto y montando la base antes de febrero.
- Trabajamos con 4 sprints (el primero cubre el MVP) y revisamos el tablero cada semana. Las tareas son pequeñas, de 1 a 3 días.

---

## 4. Viabilidad económica

Todo es gratis, así que el coste es **0,00 €**.

| Qué                    | Con qué                              |   Coste    |
| ---------------------- | ------------------------------------ | :--------: |
| Contenedores           | Docker y Docker Compose              |   0,00 €   |
| Desarrollo             | Python, Reflex, FastAPI y SQLAlchemy |   0,00 €   |
| Base de datos          | MySQL Community                      |   0,00 €   |
| Servidor y certificado | Nginx y OpenSSL                      |   0,00 €   |
| Repositorio y gestión  | GitHub (plan gratuito)               |   0,00 €   |
| Catálogo               | IGDB (plan gratuito)                 |   0,00 €   |
| Logros y reseñas       | RAWG (plan gratuito)                 |   0,00 €   |
| Diseño                 | Figma y draw.io                      |   0,00 €   |
| **Total**              |                                      | **0,00 €** |

Usamos nuestros propios ordenadores y no contratamos hosting. La aplicación se enseña en local con el dominio `.local`, que solo admite certificados locales (OpenSSL o mkcert).

Las APIs gratuitas tienen un límite de peticiones. Lo evitamos guardando las respuestas en caché y pidiendo datos solo cuando el usuario los necesita.

---

## 5. Viabilidad legal y seguridad

- **Datos personales (RGPD y LOPDGDD):** guardamos solo lo necesario: nombre, correo, contraseña y los datos del perfil que el usuario escribe. No pedimos datos sensibles. El usuario podrá editar su perfil y borrar su cuenta.
- **Contraseñas y sesión:** la contraseña se guarda cifrada con `bcrypt`. La sesión caduca si no se usa, y tras varios intentos fallidos se bloquea el acceso unos minutos.
- **HTTPS y claves:** todo va por HTTPS a través de Nginx. Las claves de MySQL, IGDB y RAWG van en `.env`, que no se sube a GitHub. Solo se sube `.env.example`.
- **Acceso:** un usuario no puede ver los datos de otro, y solo el administrador gestiona usuarios.
- **Propiedad intelectual:** las portadas y las imágenes se muestran desde los datos que sirven las APIs. Las imágenes del prototipo son solo un ejemplo académico.
- **Licencias:** todo el software es libre o gratuito para uso académico. Pondremos en el pie de la web la atribución que piden IGDB y RAWG.
- **Uso de IA:** hemos usado Claude (Anthropic) como ayuda para redactar estos 3 documentos.

---

## Fuentes

- IGDB: <https://api-docs.igdb.com>
- RAWG: <https://rawg.io/apidocs>
- Reflex: <https://reflex.dev/docs>
- RAWG, términos de la API: <https://rawg.io/tos_api>

Las condiciones de las APIs pueden cambiar, así que conviene volver a mirarlas antes de publicar la aplicación.
