# Primera conexión con JDBC

Programa en Java que se conecta a MySQL, lista una tabla de videojuegos y borra un registro. Es una práctica de Acceso a Datos, de 2.º de DAM (noviembre de 2023).

## Qué hace

- Lee la tabla `videojuegos` y escribe el nombre, el género, la fecha, la compañía y el precio de cada juego.
- Borra el juego que tiene el `id` 7.
- Deja preparada, como comentario, la consulta para añadir uno.

## Cómo probarlo

1. Crea en MySQL una base de datos llamada `jcvd` e importa el fichero `jcvd.sql` de [ProyectoConexionBD-MySQL_JAMR](https://github.com/Juaanmr/ProyectoConexionBD-MySQL_JAMR), que usa la misma tabla.
2. Pon tu usuario y tu contraseña de MySQL al principio de `ProyectoBD1.java`.
3. Abre la carpeta `ProyectoBD1` en NetBeans y ejecuta el proyecto. Pide Java 21, y Maven baja el conector de MySQL.

## Cómo sigue

[ProyectoConexionBD-MySQL_JAMR](https://github.com/Juaanmr/ProyectoConexionBD-MySQL_JAMR) separa cada operación en su propio método, y [Practica2.1.SentenciasPreparadasYPool_JAMR](https://github.com/Juaanmr/Practica2.1.SentenciasPreparadasYPool_JAMR) añade sentencias preparadas y un pool de conexiones.
