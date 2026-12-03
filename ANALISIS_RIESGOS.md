# Análisis de Riesgos — QueJuego

- **Proyecto:** QueJuego
- **Autores:** Carlos e Isaac

---

## 1. Cómo valoramos los riesgos (P × I)

A cada riesgo le damos una **probabilidad** (1 a 5) y un **impacto** (1 a 5) y los multiplicamos.

| Probabilidad | Impacto |
|---|---|
| 1 Muy baja | 1 Insignificante |
| 2 Baja | 2 Menor |
| 3 Media | 3 Moderado |
| 4 Alta | 4 Grave |
| 5 Muy alta | 5 Catastrófico |

- **Bajo (1–4):** lo vigilamos sin más.
- **Medio (5–9):** hay que tomar medidas durante el desarrollo.
- **Alto (10–15):** es prioritario, con plan de contingencia preparado.
- **Crítico (16–25):** hay que resolverlo antes de pasar a la siguiente fase.

---

## 2. Registro de riesgos

| ID | Fase | Qué puede pasar | P | I | Nivel | Cómo lo evitamos | Qué hacemos si pasa | Quién |
|---|---|---|:-:|:-:|:-:|---|---|---|
| **R-01** | 4. Pruebas | Nginx no se comunica con los contenedores o no resuelve el dominio. | 3 | 4 | 🟠 **12** | Preparar la red en `docker-compose.yml` desde el diseño y probar pronto el dominio en el archivo `hosts`. | Mirar los registros con `docker compose logs` y revisar el certificado. | Carlos |
| **R-02** | 4. Pruebas | Se pierden los datos de MySQL al reiniciar o reconstruir los contenedores. | 3 | 4 | 🟠 **12** | Guardar los datos en un volumen y tener en el repositorio scripts con datos de prueba. | Restaurar el esquema y los datos de prueba con los scripts. | Carlos |
| **R-03** | 3. Implementación | IGDB o RAWG se caen, llegan al límite de peticiones o cambian su respuesta. | 3 | 4 | 🟠 **12** | Hacer todas las llamadas desde un solo sitio, con tiempo máximo de espera, comprobando lo que devuelven y guardando copias de lo ya pedido. | Mostrar un aviso sin bloquear la página y usar las copias guardadas. | Carlos |
| **R-04** | 4. Pruebas | Un usuario accede a algo que no le corresponde (entre roles o a datos de otro usuario). | 3 | 4 | 🟠 **12** | Comprobar quién es el usuario y qué rol tiene en cada acción, y pedir siempre solo los datos de ese usuario. | Probar con los 3 roles antes de cerrar la Fase 4 y corregir cada fallo con un Pull Request. | Isaac |
| **R-05** | 3. Implementación | La sesión caduca mal o se pierde al reiniciar la aplicación. | 3 | 3 | 🟡 **9** | Guardar la sesión en una cookie firmada y comprobar si ha caducado en cada acción. | Revisar cómo se configura la cookie. | Isaac |
| **R-06** | 3. Implementación | Se sube el archivo `.env` con las claves a GitHub. | 2 | 5 | 🟠 **10** | Poner `.env` en `.gitignore` desde el primer commit y subir solo `.env.example`. | Cambiar las claves enseguida y limpiar el historial. | Carlos |
| **R-07** | 3. Implementación | El proyecto es demasiado grande para las 230 horas. | 4 | 4 | 🔴 **16** | Dejar fuera Steam y revisar el tablero y el sprint cada semana. | Recortar el Replay y «¿Qué juego?» y quedarnos con lo esencial. | Carlos e Isaac |
| **R-08** | 3. Implementación | Nos cuesta aprender Reflex (estado, eventos y componentes). | 3 | 3 | 🟡 **9** | Hacer un prototipo pronto y montar la base antes de febrero. | Pedir ayuda al tutor y simplificar la interfaz. | Carlos e Isaac |
| **R-09** | 5. Documentación | Nos retrasamos y falta tiempo para los manuales. | 3 | 4 | 🟠 **12** | Controlar los hitos con Milestones y escribir la documentación poco a poco. | Parar de añadir funciones al acabar la Fase 3 y escribir los manuales durante las pruebas. | Carlos e Isaac |
| **R-10** | 4. Pruebas | No da tiempo a optimizar (carga de imágenes, compresión, caché). | 3 | 3 | 🟡 **9** | Cargar las imágenes solo cuando hacen falta, desde el principio. | Pasar la herramienta Lighthouse y activar la compresión en Nginx. | Isaac |
| **R-11** | 4. Pruebas | Guardamos datos de más o no se puede borrar una cuenta (RGPD). | 2 | 4 | 🟡 **8** | Guardar solo lo necesario y prever el borrado de cuenta. | Borrar los datos afectados y corregir el formulario. | Isaac |
| **R-12** | Todas | Uno de los dos no puede trabajar por otras asignaturas. | 3 | 3 | 🟡 **9** | Repartir tareas pequeñas con responsable y trabajar con ramas y Pull Requests. | Reasignar tareas en la revisión semanal. | Carlos e Isaac |
| **R-13** | 4. Pruebas | El navegador no acepta el certificado SSL local. | 3 | 2 | 🟡 **6** | Crear el certificado con mkcert o OpenSSL y decirle al navegador que confíe en él. | Usar HTTP solo en pruebas en local y apuntarlo en el manual. | Carlos |
| **R-14** | 1. Planificación | Pérdida de acceso al código: el repositorio está en la cuenta de uno solo y los permisos del otro pueden fallar. | 2 | 4 | 🟡 **8** | Dar a Isaac permiso de escritura desde el principio, subir cambios a menudo y tener copias locales. | Recuperar desde una copia local o pasar el repositorio a una organización de GitHub. | Carlos |

---

## 3. Matriz de riesgos

| Probabilidad \ Impacto | 1 | 2 | 3 | 4 | 5 |
|---|:-:|:-:|:-:|:-:|:-:|
| **5 Muy alta** | 🟡 5 | 🟠 10 | 🟠 15 | 🔴 20 | 🔴 25 |
| **4 Alta** | 🟢 4 | 🟡 8 | 🟠 12 | 🔴 **16** *(R-07)* | 🔴 20 |
| **3 Media** | 🟢 3 | 🟡 **6** *(R-13)* | 🟡 **9** *(R-05, R-08, R-10, R-12)* | 🟠 **12** *(R-01, R-02, R-03, R-04, R-09)* | 🟠 15 |
| **2 Baja** | 🟢 2 | 🟢 4 | 🟡 6 | 🟡 **8** *(R-11, R-14)* | 🟠 **10** *(R-06)* |
| **1 Muy baja** | 🟢 1 | 🟢 2 | 🟢 3 | 🟢 4 | 🟡 5 |

🟢 Bajo · 🟡 Medio · 🟠 Alto · 🔴 Crítico

---

## 4. Seguimiento

Revisamos los riesgos cada semana en el tablero, al cerrar cada sprint y al cerrar cada fase. Si aparece un problema, abrimos un **Issue en GitHub** con la etiqueta `riesgo`, lo ligamos a su **Milestone** y lo cerramos con un **Pull Request**.

Señales de alerta:

- Una tarea lleva más de 3 días en «En progreso» o «Bloqueado».
- Se acerca un Milestone y queda más de la mitad de sus Issues pendientes.
- Una API externa da errores una y otra vez.
- La aplicación no arranca con `docker compose up` en el ordenador de alguno de los dos.

---

**Uso de IA:** hemos usado Claude (Anthropic) como ayuda para redactar estos 3 documentos.
