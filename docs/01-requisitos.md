# Requisitos de QueJuego

## Requisitos funcionales

### RF-01 — Registro de usuario

El sistema permitirá que un nuevo usuario cree una cuenta.

### RF-02 — Inicio de sesión

El sistema permitirá que un usuario registrado inicie sesión con sus credenciales.

### RF-03 — Cierre de sesión

El usuario podrá cerrar su sesión.

### RF-04 — Roles y permisos

El sistema distinguirá entre invitado, usuario registrado y administrador.

### RF-05 — Consultar colección

El usuario podrá consultar los videojuegos de su biblioteca personal.

### RF-06 — Añadir videojuegos

El usuario podrá añadir videojuegos a su colección.

### RF-07 — Editar videojuegos

El usuario podrá modificar la información personal asociada a sus juegos.

### RF-08 — Eliminar videojuegos

El usuario podrá eliminar videojuegos de su colección.

### RF-09 — Estados

El usuario podrá marcar sus juegos como:

- Pendiente
- Jugando
- Completado
- Abandonado
- Dominado

### RF-10 — Progreso

El usuario podrá registrar el progreso de un videojuego.

### RF-11 — Favoritos

El usuario podrá marcar videojuegos como favoritos.

### RF-12 — Valoración y notas

El usuario podrá valorar videojuegos y guardar notas personales.

### RF-13 — Buscar juegos

El usuario podrá buscar videojuegos utilizando el catálogo de RAWG.

### RF-14 — Descubrir

El usuario podrá consultar videojuegos para descubrir nuevos títulos.

### RF-15 — Vincular Steam

El usuario podrá vincular su cuenta de Steam.

### RF-16 — Importar biblioteca de Steam

El sistema podrá importar la biblioteca del usuario desde Steam cuando sea posible.

### RF-17 — Horas jugadas

El sistema podrá obtener las horas jugadas desde Steam.

### RF-18 — Logros

El sistema podrá obtener y mostrar logros de Steam cuando estén disponibles.

### RF-19 — Juegos dominados

El sistema permitirá identificar los videojuegos completados al 100 %.

### RF-20 — Perfil

El usuario podrá consultar su perfil de jugador.

### RF-21 — Estadísticas

El sistema mostrará estadísticas como:

- horas jugadas;
- juegos terminados;
- juegos dominados;
- platinos;
- favoritos;
- juegos más jugados.

### RF-22 — Replay anual

El usuario podrá consultar un resumen anual de su actividad.

### RF-23 — ¿Qué juego?

El sistema podrá recomendar al usuario un videojuego de su biblioteca según su tiempo y preferencias.

---

## Requisitos no funcionales

### RNF-01 — Responsive

QueJuego deberá funcionar correctamente en ordenador, tablet y móvil.

### RNF-02 — Accesibilidad

La interfaz deberá mantener una navegación clara, contraste adecuado y textos legibles.

### RNF-03 — Seguridad

Las contraseñas deberán almacenarse de forma segura y un usuario no podrá consultar datos privados de otro usuario.

### RNF-04 — Rendimiento

Las páginas y acciones principales deberán responder en un tiempo razonable.

### RNF-05 — Compatibilidad

La aplicación deberá funcionar correctamente en los navegadores principales.

### RNF-06 — Validación

Los datos introducidos por el usuario deberán validarse antes de almacenarse.

### RNF-07 — APIs externas

Los errores producidos por RAWG o Steam deberán gestionarse sin bloquear completamente la aplicación.

### RNF-08 — Usabilidad

Las funciones principales deberán poder utilizarse de forma sencilla y sin conocimientos técnicos.

### RNF-09 — Mantenibilidad

El código deberá organizarse en módulos y componentes para facilitar futuras modificaciones.
