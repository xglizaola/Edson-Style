# Arquitectura del proyecto — Edson Style

## 1. Descripción general

Edson Style es una plataforma web de reservaciones para una barbería. Su objetivo es permitir que los clientes conozcan los servicios disponibles, consulten horarios y soliciten citas de manera sencilla.

La aplicación combina una interfaz web adaptable a dispositivos móviles con un backend desarrollado en PHP y una integración con Google Calendar para consultar la disponibilidad de citas.

## 2. Tecnologías utilizadas

- **HTML5:** estructura y contenido de la aplicación.
- **CSS3:** diseño visual, estilos y adaptación a diferentes pantallas.
- **JavaScript:** interactividad de la interfaz y funcionamiento del calendario.
- **PHP:** procesamiento del servidor y lógica del backend.
- **Google Calendar API:** integración con el calendario para consultar la disponibilidad.
- **OAuth 2.0:** autorización segura para acceder a Google Calendar.

## 3. Componentes principales

### Interfaz frontend

Es la parte visible de la aplicación. Presenta la información de la barbería, sus servicios, navegación y sistema de reservaciones.

### Backend

Desarrollado en PHP, se encarga de procesar las solicitudes del frontend y gestionar la comunicación con Google Calendar.

### Autenticación

La integración utiliza OAuth 2.0 de Google para autorizar el acceso al calendario sin exponer directamente las credenciales privadas.

### Sistema de reservaciones

El calendario permite consultar fechas y horarios disponibles. Los horarios ocupados se mantienen visibles y se identifican visualmente como no disponibles para evitar que el usuario los seleccione.

## 4. Seguridad

La aplicación debe mantener protegida la información sensible mediante las siguientes medidas:

- Mantener las credenciales privadas fuera del repositorio público.
- Evitar la exposición de tokens de autenticación OAuth.
- Proteger los archivos de configuración contra el acceso directo desde internet.
- Validar las solicitudes recibidas por los endpoints de la API.
- Excluir archivos temporales y datos privados del control de versiones.

## 5. Despliegue

La aplicación está diseñada para funcionar en un servidor de alojamiento compatible con PHP.

El entorno de producción debe mantener separadas las credenciales privadas y los archivos públicos del proyecto. La configuración local de desarrollo no debe comprometer la instalación que se encuentra en producción.

---

# Project Architecture — Edson Style

## 1. Overview

Edson Style is a web-based appointment booking platform for a barber shop. Its purpose is to allow customers to explore available services, check appointment availability, and request bookings through a simple interface.

The application combines a responsive frontend with a PHP backend and Google Calendar integration to retrieve appointment availability.

## 2. Technology Stack

- **HTML5:** application structure and content.
- **CSS3:** visual design, styling, and responsive layouts.
- **JavaScript:** frontend interactions and calendar functionality.
- **PHP:** server-side processing and backend logic.
- **Google Calendar API:** calendar integration and appointment availability.
- **OAuth 2.0:** secure authorization for Google Calendar access.

## 3. Main Components

### Frontend

The frontend is the visible part of the application. It presents the barber shop information, services, navigation, and appointment booking interface.

### Backend

Developed in PHP, the backend processes frontend requests and manages communication with Google Calendar.

### Authentication

The integration uses Google's OAuth 2.0 authorization to access the calendar without directly exposing private credentials.

### Appointment Booking System

The calendar allows customers to check available dates and time slots. Occupied time slots remain visible and are visually identified as unavailable to prevent users from selecting them.

## 4. Security

The application must protect sensitive information through the following measures:

- Keep private credentials outside the public repository.
- Prevent OAuth authentication tokens from being exposed.
- Protect configuration files against direct access from the internet.
- Validate incoming requests to API endpoints.
- Exclude temporary files and private data from version control.

## 5. Deployment

The application is designed to run on PHP-compatible web hosting.

The production environment must keep private credentials separate from public project files. Local development configuration must not compromise the production installation.