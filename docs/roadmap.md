# Plan de desarrollo — Edson Style

## 1. Objetivo del proyecto

Desarrollar una plataforma web de reservaciones para una barbería que permita a los clientes consultar servicios, revisar disponibilidad y solicitar citas mediante un calendario integrado con Google Calendar.

El proyecto busca ofrecer una experiencia sencilla, adaptable a dispositivos móviles y respaldada por una arquitectura segura.

## 2. Fases de desarrollo

### Preparación — Organización del proyecto

- Revisar y organizar los archivos existentes.
- Eliminar archivos innecesarios y temporales.
- Separar la configuración privada del código público.
- Preparar el repositorio de GitHub.
- Establecer la documentación inicial.

### Fase 1 — Estructura y documentación base

- Establecer la estructura del proyecto.
- Documentar la arquitectura de la aplicación.
- Definir los objetivos y las etapas de desarrollo.

### Fase 2 — Página principal

- Implementar la página principal de la barbería.
- Integrar la identidad visual y los recursos gráficos.
- Presentar los servicios y la información del negocio.

### Fase 3 — Interactividad y diseño adaptable

- Implementar el comportamiento de navegación.
- Incorporar interacciones mediante JavaScript.
- Adaptar la interfaz a dispositivos móviles y computadoras.

### Fase 4 — Calendario de reservaciones

- Implementar el calendario interactivo.
- Mostrar los horarios disponibles y no disponibles.
- Mantener visibles los horarios ocupados con indicadores visuales.
- Validar la selección de fechas y horarios.

### Fase 5 — Backend e integración con Google Calendar

- Implementar los endpoints de disponibilidad en PHP.
- Integrar la consulta de eventos de Google Calendar.
- Conectar las solicitudes del frontend con el backend.

### Fase 6 — Autenticación OAuth

- Implementar el proceso de autorización de Google.
- Gestionar las respuestas de autenticación.
- Administrar los tokens de acceso de forma segura.

### Fase 7 — Seguridad

- Proteger los archivos de configuración privada.
- Mejorar la protección de los endpoints de la API.
- Excluir credenciales y datos sensibles del repositorio.
- Revisar la estructura de seguridad del proyecto.

### Fase 8 — Documentación y publicación

- Completar la documentación técnica.
- Documentar la configuración de Google Calendar.
- Documentar el proceso de despliegue.
- Preparar la primera versión pública del proyecto.

## 3. Objetivo de la versión 1.0.0

Publicar una plataforma funcional de reservaciones que incluya:

- Interfaz adaptable a dispositivos móviles y computadoras.
- Presentación de servicios de la barbería.
- Calendario interactivo de citas.
- Consulta de disponibilidad mediante PHP.
- Integración con Google Calendar.
- Autenticación OAuth 2.0.
- Protección de credenciales y archivos privados.
- Documentación técnica del proyecto.

---

# Development Roadmap — Edson Style

## 1. Project Objective

Develop a web-based appointment booking platform for a barber shop, allowing customers to explore services, check availability, and request appointments through a calendar integrated with Google Calendar.

The project aims to provide a simple, responsive user experience supported by a secure application architecture.

## 2. Development Phases

### Preparation — Project Organization

- Review and organize existing project files.
- Remove unnecessary and temporary files.
- Separate private configuration from public source code.
- Prepare the GitHub repository.
- Establish initial project documentation.

### Phase 1 — Project Structure and Foundation

- Establish the project structure.
- Document the application architecture.
- Define development objectives and project phases.

### Phase 2 — Landing Page

- Implement the barber shop landing page.
- Integrate branding and visual assets.
- Present business information and available services.

### Phase 3 — Interactivity and Responsive Design

- Implement navigation behavior.
- Add JavaScript-based interactions.
- Adapt the interface for mobile devices and desktop screens.

### Phase 4 — Appointment Booking Calendar

- Implement the interactive calendar.
- Display available and unavailable time slots.
- Keep occupied time slots visible with visual indicators.
- Validate date and appointment selection.

### Phase 5 — Backend and Google Calendar Integration

- Implement PHP availability endpoints.
- Integrate Google Calendar event retrieval.
- Connect frontend requests to the backend.

### Phase 6 — OAuth Authentication

- Implement Google's authorization process.
- Handle authentication callbacks.
- Manage access tokens securely.

### Phase 7 — Security

- Protect private configuration files.
- Improve API endpoint protection.
- Exclude credentials and sensitive information from the repository.
- Review the project's security structure.

### Phase 8 — Documentation and Release

- Complete technical documentation.
- Document Google Calendar configuration.
- Document the deployment process.
- Prepare the first public project release.

## 3. Version 1.0.0 Goal

Release a functional appointment booking platform featuring:

- Responsive interface for mobile and desktop devices.
- Barber shop service presentation.
- Interactive appointment calendar.
- PHP-based availability retrieval.
- Google Calendar integration.
- OAuth 2.0 authentication.
- Private credential and configuration protection.
- Technical project documentation.