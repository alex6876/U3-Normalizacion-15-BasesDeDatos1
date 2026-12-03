# Normalizacion de Bases de Datos Relacionales (0FN a 3FN)

Este repositorio documenta el proceso de normalizacion relacional aplicado a modelos entidad-relacion desde **Forma Normal 0 (0FN)** hasta **Tercera Forma Normal (3FN)**, con definicion explicita de claves primarias (`PK`) y foraneas (`FK`).

## Criterios de Normalizacion

- **0FN:** Estructura inicial con atributos compuestos, valores multiples o grupos repetitivos sin separar en entidades independientes.
- **1FN:** Eliminacion de grupos repetitivos y valores multiples; cada columna almacena un dato atomico y cada fila representa una ocurrencia unica.
- **2FN:** Eliminacion de dependencias funcionales parciales; los atributos dependen de la clave primaria completa de su relacion.
- **3FN:** Eliminacion de dependencias transitivas; los atributos no clave dependen unicamente de la clave primaria y no de otros atributos no clave.

## Dominios Modelados

- **Redes Sociales:** Gestion de usuarios, relaciones de seguimiento, publicaciones, etiquetas, reacciones, comentarios y respuestas.
- **Alquiler de Vehiculos:** Administracion de sucursales, vehiculos, clientes, contratos de alquiler (retiro y devolucion) y registro de siniestros.
- **Curso de Cocina:** Organizacion de miembros, recetas, pasos de elaboracion, ingredientes, cantidades por receta y resenas.
- **Torneo de Videojuegos:** Control de videojuegos, torneos, equipos, jugadores, inscripciones, plantillas, partidos y estadisticas por jugador.










<img width="5317" height="2492" alt="Normalizacion 15 drawio" src="https://github.com/user-attachments/assets/3cfb0e6e-3c6e-4828-9db8-dbb9e8334825" />
