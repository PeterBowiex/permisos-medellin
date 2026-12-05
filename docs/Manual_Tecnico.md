Manual Técnico (Arquitectura, Despliegue y Mantenimiento) 
1. Requisitos de entorno
- Backend: Java JDK 17 o superior, Apache Maven 3.9+ (o uso del wrapper mvnw incluido en el repositorio).   
- Frontend: Node.js 18+ y gestor de paquetes npm.   
- Base de Datos: MySQL Server 8.0+ (gestionable desde MySQL Workbench).

2. Arquitectura del Sistema
- Cliente (frontend/): Aplicación web SPA desarrollada con React, TypeScript y Vite (src/), encargada de la interacción con el usuario y el envío de peticiones HTTP/JSON.
- Servidor (backend/): API REST en Java con Spring Boot (com.permisos.backend), estructurada en controller (endpoints), service (reglas de negocio), model (entidades y enumeraciones), repository (persistencia JPA), dto y security.
- Persistencia y Archivos: Base de datos relacional en MySQL y almacenamiento local de documentos PDF en backend/uploads/solicitudes/.

3. Instrucciones de Compilación y Ejecución desde Cero
- Clonar el repositorio git clone https://github.com/PeterBowiex/permisos-medellin.git
- Configurar la base de datos: Crear la base de datos en MySQL y verificar las credenciales en backend/src/main/resources/application.properties.
- Ejecutar el Backend: Entrar a backend/ y ejecutar ./mvnw spring-boot:run (en Windows: mvnw.cmd spring-boot:run) El servidor quedará activo en http://localhost:8080
- Ejecutar el Frontend: En otra terminal, entrar a frontend/, ejecutar npm install y luego npm run dev. La interfaz quedará disponible en http://localhost:5173

4. Guía de Extensibilidad (Diseño Orientado a Objetos)
- Para agregar nuevos tipos de usuario, basta con extender de la clase abstracta Usuario (como Propietario y Funcionario) sin alterar el flujo de autenticación.
- Nuevos estados de trámite se gestionan ampliando la enumeración EstadoSolicitud y las transiciones en SolicitudService
