LiterAlura

Aplicación de consola desarrollada con Java 17 y Spring Boot, que consume la API pública Gutendex para buscar libros y almacenarlos en una base de datos PostgreSQL.

Funcionalidades

La aplicación cuenta con las siguientes funcionalidades:

Buscar libro por título

Consulta la API Gutendex.

Registra el libro en la base de datos.

Registra el autor (sin duplicarlo).

Evita insertar el mismo libro más de una vez.

Muestra mensaje si el libro no es encontrado.

Listar libros registrados

Muestra todos los libros almacenados en la base de datos.

Listar autores registrados

Muestra todos los autores almacenados (sin duplicados).

Listar autores vivos en un determinado año

Permite ingresar un año.

Muestra autores registrados que estaban vivos en ese año.

Listar libros por idioma

Permite filtrar libros por idioma (EN, ES, FR, PT).

Arquitectura del Proyecto

El proyecto está estructurado en capas siguiendo buenas prácticas:

com.alura.literalura
 ├── api         (Cliente Gutendex + DTOs)
 ├── console     (Menú e interacción con usuario)
 ├── domain      (Entidades JPA)
 ├── repository  (Interfaces JPA)
 ├── service     (Lógica de negocio)

 Tecnologías utilizadas

Java 17

Spring Boot

Spring Data JPA

PostgreSQL

Maven

API Gutendex (https://gutendex.com)

Base de Datos

La aplicación utiliza PostgreSQL.

Ejemplo de uso
=== LiterAlura ===
1) Buscar libro por título
2) Listar libros registrados
3) Listar autores registrados
4) Listar autores vivos en un año
5) Listar libros por idioma
0) Salir

Validaciones implementadas

No permite insertar el mismo libro dos veces.

No duplica autores.

Muestra mensaje cuando el libro no es encontrado.

Maneja entradas inválidas del usuario.

Autor

Desarrollado por: David Soto
Challenge Literalura - Alura Latam
