# FlowDeck

Plataforma ligera para gestionar equipos, tareas y notificaciones en tiempo real con frontend Angular y microservicios Spring Boot.

## Funcionalidades
- Autenticación y registro con OAuth de Google.
- Gestion de equipos y miembros (codigos de invitacion).
- Tareas con checklist, asignaciones y flujo de aprobación.
- Notificaciones entre servicios y sincronización opcional con Google Calendar.
- Infra local con Docker Compose para bases de datos.

## Estructura rapida
- `workhub/frontend`: Angular + Tailwind
- `workhub/backend/services/*`: microservicios (auth, team, task, notification)
- `workhub/deploy/docker-compose.yml`: bases de datos para desarrollo

## Arranque rapido
1) Crea `.env` a partir de los `.env.example` donde aplique (especialmente `auth-user-service`) y completa credenciales de Google, DB y CORS.
2) Levanta dependencias de base de datos:
   docker compose -f workhub/deploy/docker-compose.yml up -d

3) Backend (ejemplo auth):  
  
   cd workhub/backend/services/auth-user-service
   ./mvnw spring-boot:run

   Repetir para los demas servicios

4) Frontend:  
   
   cd workhub/frontend
   npm install
   npm start
   
5) Abre http://localhost:4200.

## Produccion

- Ajusta `workhub/frontend/src/app/services/api-config.ts` para apuntar a tus endpoints.
- Ajustar CORS en cada 'application.yml'.
- Ajustar secret keys y de clientes de google.
