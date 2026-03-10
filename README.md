# Sistema de Logística de Tai Loy

**Sistema de Logística de Tai Loy** es un prototipo orientado a optimizar el control de recepción de mercancías, la gestión de incidencias y la actualización del inventario en tiempo real. El sistema fue desarrollado con arquitectura MVC usando Java Servlets para la lógica de negocio, JSP/HTML/CSS/JavaScript en la capa de presentación y MySQL como sistema de persistencia. Se documenta la estructura del código (repositorio en GitHub), el despliegue del frontend estático en GitHub Pages y las limitaciones y alternativas para desplegar el backend Java, además de la actualización del documento de arquitectura con los patrones aplicados (DAO, Facade, Observer, Strategy).El objetivo del MVP es validar los flujos críticos (login por roles, recepción, escaneo, generación de incidencias y dashboard) y demostrar la viabilidad técnica del sistema.


## Features

-**Dashboard**: En la cual se visualiza el porcentaje de eficiencia,los proveedores activos, las incidencias, total de recepciones y el tiempo promedio.

-**Recepción**: Se visualiza el historial de recepciones registradas.

-**Nueva Recepción**: permite registrar una recepción ingresando el id y el nombre del proveedor y la lista de productos que se reciben de este.

-**Escanear**: Sirve para registrar los productos ingresando el código de barras y la cantidad.

-**Ver productos validados**: muestra la lista de productos registrados.

-**Incidencias**: Permite registrar las incidencias con nivel de prioridad, responsable y fecha.



## Tech Stack

**Frontend:** JSP, JavaScript

**Almacenamiento:** MYSQL


## Documentation

[Repositorio](https://github.com/AndreTECertusDSS/Tai-Loy)


## Installation

Instalar Librerias

-jakarta.servlet.jsp.jstl-api-3.0.0

-jakarta.servlet.jsp.jstl-3.0.1

Instalar Server

-apache-tomcat-9.0.1

```
