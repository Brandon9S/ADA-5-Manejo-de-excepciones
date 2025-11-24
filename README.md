# Sistema de Gestión de Préstamos de Biblioteca

Este proyecto implementa un sistema sencillo para gestionar préstamos de libros en una biblioteca universitaria.  
El enfoque principal es el manejo de excepciones, uso de aserciones y aplicación de Programación Orientada a Objetos en Java.

---

## 📘 Descripción del proyecto

El sistema permite:

- Registrar libros (ISBN, título, autor, copias disponibles).
- Registrar usuarios (clave, nombre, licenciatura, semestre).
- Realizar préstamos indicando nombre del usuario e ISBN del libro.
- Mostrar un resumen de libros disponibles.
- Manejar excepciones como:
  - `NullPointerException`
  - `NumberFormatException`
  - `IllegalArgumentException`
  - `LibroNoDisponible` (personalizada)
  - `LibroNoEncontrado` (personalizada)
- Utilizar aserciones para validar:
  - Número de copias de cada libro.
  - Semestre del usuario.

---

## ▶️ Instrucciones de compilación y ejecución

1. Abrir una terminal dentro de la carpeta del proyecto.
2. Compilar todos los archivos `.java`:

```
javac *.java
```

3. Ejecutar el programa:

```
java Main

```

## 👥 Integrantes del equipo

- Brandon López  
