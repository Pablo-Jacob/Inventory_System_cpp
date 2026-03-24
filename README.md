# Sistema de Gestión de Inventario en C++

## Descripción

Este proyecto es un sencillo sistema de gestión de inventario desarrollado en C++ mediante el manejo de archivos.

Permite al usuario gestionar productos a través de una interfaz de consola.

El sistema almacena los datos en un archivo binario (`productos.dat`) y proporciona operaciones básicas como añadir, visualizar y modificar registros de productos.

## Funcionalidades

- Agregar nuevos productos
- Visualizar todos los productos almacenados
- Modificar la información de los productos existentes
- Almacenamiento persistente mediante archivos binarios

## Tecnologías utilizadas

- C++
- Manejo de archivos (fopen, fread, fwrite)
- Estructuras para la organización de datos

## Estructura de datos

Cada producto contiene:

- Código del producto
- Nombre
- Fecha de entrada
- Fecha de caducidad
- Descripción
- Cantidad
- Precio

## Funcionamiento

El programa utiliza una interfaz basada en menús:

1. Agregar producto: Guarda los datos en un archivo binario
2. Mostrar productos: Lee y muestra los datos almacenados
3. Modificar producto: Actualiza los registros existentes mediante la ubicación del archivo

## Objetivos de aprendizaje

- Practicar el manejo de archivos en C++
- Comprender el almacenamiento binario
- Implementar operaciones CRUD
- Trabajar con datos estructurados (structs)

## Autor

Pablo Jacob
Estudiante de Ingeniería de Sistemas de Información y Ciencias de la Computación