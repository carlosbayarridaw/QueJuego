<img src="docs/imagenes/logo.png" alt="QueJuego" width="350">

# QueJuego — Proyecto Final DAW

Aplicación web para guardar tu biblioteca de videojuegos, seguir tu progreso y ver tu historia como jugador. Está hecha con **Python + Reflex**, **FastAPI** (el backend que Reflex usa por debajo) y **MySQL**, y se despliega con **Docker** detrás de **Nginx** con SSL.

- **Autores:** Carlos e Isaac
- **Dominio:** `https://ararou-bayarri-isarlos-proyecto-daw.iesabdera.local`
- **Gestión:** [Tablero en GitHub Projects](https://github.com/users/carlosbayarridaw/projects/2) · [Issues](https://github.com/carlosbayarridaw/QueJuego/issues) · [Milestones](https://github.com/carlosbayarridaw/QueJuego/milestones)

<img src="docs/imagenes/prototipo-general.png" alt="Vista general de QueJuego" width="850">

---

## 1. Alcance funcional

**Problema que resuelve.** Quien juega en varias plataformas acaba sin saber qué tiene, qué ha empezado y qué ha terminado. QueJuego lo reúne todo en una biblioteca personal y muestra horas, logros y un resumen del año.

**CRUD completo.** Sobre la **Partida** (un juego dentro de tu biblioteca): añadir, ver, editar y eliminar. Cada partida tiene un estado (Pendiente, Jugando, Completado, Abandonado o Dominado), plataforma, valoración, favorito, progreso y notas. También se registran **sesiones de juego** y **logros**. Los datos se validan en el cliente y en el servidor.

**3 roles.**

| Rol                     | Qué puede hacer                                                        |
| ----------------------- | ---------------------------------------------------------------------- |
| Invitado (sin registro) | Ver las páginas públicas, registrarse e iniciar sesión.                |
| Usuario registrado      | Gestionar su biblioteca, sesiones, logros y perfil. Solo ve sus datos. |
| Administrador           | Lo mismo que el usuario, y además listar y desactivar usuarios.        |

**API externa.** **IGDB** para buscar juegos y ver su ficha, y **RAWG** para logros y reseñas. Si fallan, la aplicación sigue funcionando.

**Fuera de esta versión:** importar desde Steam.

Más detalle: [requisitos](docs/01-requisitos.md) y [análisis y diseño](docs/P3_Analisis_y_Diseno.pdf) (historias de usuario, diagrama E/R y UML).

---

## 2. Stack tecnológico

| Capa          | Tecnología                                   |
| ------------- | -------------------------------------------- |
| Frontend      | Reflex (Python), HTML5 y CSS3 responsive     |
| Backend       | FastAPI                                      |
| Base de datos | MySQL con SQLAlchemy                         |
| Servidor      | Nginx con SSL                                |
| Despliegue    | Docker y Docker Compose                      |
| Gestión       | Git y GitHub (Projects, Issues y Milestones) |

---

## 3. Las 5 fases

| Fase                      | Qué se hace                                                                     | Entregables                                         |
| ------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------- |
| 1. Planificación          | Alcance, stack, documentación previa, repositorio y tablero                     | README, estudio de viabilidad y análisis de riesgos |
| 2. Análisis y diseño      | Requisitos, historias de usuario, roles, E/R, UML y wireframes                  | Requisitos, diagramas y wireframes                  |
| 3. Implementación         | Base de datos, cuentas, catálogo, biblioteca, sesiones, logros, perfil y Replay | Código de la aplicación                             |
| 4. Pruebas y validaciones | Pruebas, responsive, seguridad, Docker, Nginx y SSL                             | Pruebas superadas y despliegue con HTTPS            |
| 5. Documentación final    | Manual técnico, manual de usuario y defensa                                     | Manuales y presentación                             |

---

## 4. Calendario y dependencias

Del **20 de diciembre de 2026 al 14 de mayo de 2027**, con **4 sprints**: Sprint 1 (MVP, hasta el 28 feb), Sprint 2 (datos personales, hasta el 4 abr), Sprint 3 (extras y calidad, hasta el 2 may) y Sprint 4 (cierre, hasta el 14 may). Cada tarea tiene su sprint en el tablero.

```mermaid
gantt
    title Calendario del proyecto
    dateFormat YYYY-MM-DD
    section 1. Planificación
    Documentación previa y GitHub    :2026-12-20, 2027-01-03
    section 2. Análisis y diseño
    Requisitos, E/R y UML            :2026-12-27, 2027-01-17
    section 3. Implementación
    Base de datos y cuentas          :2027-01-11, 2027-02-07
    Catálogo y biblioteca            :2027-02-01, 2027-03-07
    Sesiones, logros y perfil        :2027-03-01, 2027-04-04
    section 4. Pruebas
    Pruebas, responsive y seguridad  :2027-03-29, 2027-05-02
    Docker, Nginx y SSL              :2027-04-26, 2027-05-08
    section 5. Documentación
    Manuales y defensa               :2027-04-26, 2027-05-14
```

### Actividades y dependencias

Las horas son una estimación del equipo (dos personas).

| ID  | Fase | Actividad                                         | Depende de | Horas |
| --- | :--: | ------------------------------------------------- | ---------- | :---: |
| A01 |  1   | Definir la idea y el alcance                      | —          |   4   |
| A02 |  1   | Crear el repositorio, el tablero y los Milestones | A01        |   6   |
| A03 |  1   | Escribir la documentación previa                  | A01, A02   |  10   |
| A04 |  2   | Requisitos y permisos de los 3 roles              | A03        |   6   |
| A05 |  2   | Historias de usuario                              | A04        |   8   |
| A06 |  2   | Diagrama E/R, grafo relacional y UML              | A05        |  10   |
| A07 |  2   | Wireframes y arquitectura Docker                  | A04        |   6   |
| A08 |  3   | Estructura de Reflex, MySQL y modelos             | A06        |  14   |
| A09 |  3   | Cuentas, roles y sesión                           | A08        |  18   |
| A10 |  3   | Catálogo con IGDB                                 | A08        |  16   |
| A11 |  3   | Biblioteca: CRUD de partidas                      | A09, A10   |  24   |
| A12 |  3   | Sesiones de juego y logros (RAWG)                 | A11        |  18   |
| A13 |  3   | Perfil, estadísticas y favoritos                  | A11        |  12   |
| A14 |  3   | Descubrir, «¿Qué juego?» y Replay                 | A12, A13   |   8   |
| A15 |  4   | Pruebas de validación, roles y sesión             | A14        |  14   |
| A16 |  4   | Corregir errores y responsive                     | A15        |   8   |
| A17 |  4   | Seguridad y rendimiento                           | A16        |   8   |
| A18 |  4   | Docker, Nginx y SSL                               | A11        |  16   |
| A19 |  5   | Manual técnico                                    | A18        |   8   |
| A20 |  5   | Manual de usuario                                 | A16        |   8   |
| A21 |  5   | Presentación y defensa            | todas      |   8   |

**Total: 230 horas (115 por persona).**

Orden lógico: primero los requisitos y el modelo de datos, luego las cuentas, después la biblioteca y lo que cuelga de ella, y al final las pruebas y el despliegue.

**Hitos de control (uno por fase):**

- **Hito 1 (fin de la Fase 1):** documentación previa entregada y tablero con Milestones funcionando.
- **Hito 2 (fin de la Fase 2):** requisitos, modelo de datos, wireframes y arquitectura Docker definidos.
- **Hito 3 (fin de la Fase 3):** aplicación completa funcionando.
- **Hito 4 (fin de la Fase 4):** pruebas superadas y aplicación desplegada con HTTPS.
- **Hito 5 (fin de la Fase 5):** manuales y presentación listos.

Además, en GitHub usamos 6 Milestones más pequeños con fechas orientativas: 17 ene análisis y diseño · 7 feb base y cuentas · 7 mar catálogo y biblioteca · 4 abr datos personales · 2 may replay y calidad · 14 may entrega.

---

## 5. Recursos y horas

Dos personas, **230 horas** en total (115 h cada una).

| Fase                      | Horas | Recursos                                                      |
| ------------------------- | :---: | ------------------------------------------------------------- |
| 1. Planificación          | 20 h  | Ordenador, navegador, GitHub Projects                         |
| 2. Análisis y diseño      | 30 h  | draw.io, Figma, Markdown                                      |
| 3. Implementación         | 110 h | VS Code, Python, Reflex, MySQL, Docker, claves de IGDB y RAWG |
| 4. Pruebas y validaciones | 46 h  | Navegadores, Lighthouse, Postman, Nginx, OpenSSL              |
| 5. Documentación final    | 24 h  | Editor Markdown y capturas                                    |

---

## 6. Arquitectura y despliegue con Docker

> **Estado:** previsto. Los archivos de Docker se crean en la Fase 4.

```text
Navegador (HTTPS)  →  ararou-bayarri-isarlos-proyecto-daw.iesabdera.local
        │
        ▼
 proxy (Nginx, puerto 443)
        └── todo → app (Reflex + FastAPI)
                       │
                       ├── db (MySQL con volumen persistente)
                       └── APIs externas: IGDB y RAWG (HTTPS saliente)
```

| Servicio | Qué hace                                             | Red               | Volumen                      |
| -------- | ---------------------------------------------------- | ----------------- | ---------------------------- |
| `proxy`  | Única entrada: HTTPS, certificado SSL y compresión   | pública e interna | Certificados (solo lectura)  |
| `app`    | Aplicación Reflex, FastAPI y clientes de IGDB y RAWG | interna           | —                            |
| `db`     | MySQL                                                | interna           | `db_data` (guarda los datos) |

**Variables de entorno (`.env`, no se sube a GitHub):**

```text
MYSQL_ROOT_PASSWORD=...
MYSQL_DATABASE=quejuego
MYSQL_USER=...
MYSQL_PASSWORD=...
SECRET_KEY=...            # firma la sesión
IGDB_CLIENT_ID=...
IGDB_CLIENT_SECRET=...
RAWG_API_KEY=...
```

Solo se sube `.env.example`, con datos ficticios.

**Para arrancarlo:**

1. Copiar `.env.example` a `.env` y rellenar las claves.
2. Añadir `127.0.0.1 ararou-bayarri-isarlos-proyecto-daw.iesabdera.local` al archivo `hosts`.
3. Crear el certificado SSL local con OpenSSL o mkcert en `docker/certs/`.
4. Ejecutar `docker compose up -d --build`.
5. Abrir el dominio por HTTPS.

---

## 7. Git, GitHub y documentación

- **Ramas:** `main` (estable), `develop` (integración) y `feature/*` o `fix/*` para cada cambio, con Pull Requests ligados a Issues.
- **Gestión:** tablero en GitHub Projects con sprints, Issues para tareas y bugs, y Milestones por hito.
- **Documentos:** [ESTUDIO_VIABILIDAD.md](ESTUDIO_VIABILIDAD.md) · [ANALISIS_RIESGOS.md](ANALISIS_RIESGOS.md) · en la Fase 5, `manual_tecnico.md` y `manual_usuario.md`.
- **Uso de IA:** hemos usado Claude (Anthropic) como ayuda para redactar estos 3 documentos.

---

## Estado del proyecto

QueJuego está en la **Fase 1: Planificación** y avanzando en la Fase 2.

| Parte                                     | Estado     |
| ----------------------------------------- | ---------- |
| Idea, repositorio y tablero               | Hecho      |
| Diseño inicial                            | Hecho      |
| Documentación previa                      | Hecho      |
| Requisitos, historias, E/R y UML (Fase 2) | En proceso |
| Implementación (Fase 3)                   | Pendiente  |
| Pruebas y despliegue (Fase 4)             | Pendiente  |
| Documentación final (Fase 5)              | Pendiente  |

---

<img src="docs/imagenes/firma.png" alt="Carlos e Isaac" width="280">

> Desarrollado por **Carlos e Isaac**
