# EatyFy - Proyecto Principal

EatyFy es una aplicación web completa para descubrir restaurantes en Colombia que se ajusten al presupuesto del usuario. El proyecto está dividido en varios módulos para una mejor organización y mantenimiento.

## Estructura del Proyecto

```
EatyFy/
├── EatyFy_main/          # Documentación y configuración general
│   ├── README.md         # Este archivo
│   ├── docs/             # Documentación adicional
│   │   ├── historias-usuario.md
│   │   └── requerimientos.md
├── EatyFy_database/      # Configuración de base de datos
├── EatyFy-Backend/       # API REST con Spring Boot
└── Fronted-Eatyfy_/      # Frontend con Next.js
```

## Tecnologías Utilizadas

### Backend
- **Framework**: Spring Boot 3.5.7
- **Lenguaje**: Java 17
- **Base de datos**: PostgreSQL (Railway)
- **Autenticación**: JWT
- **ORM**: Hibernate/JPA
- **Seguridad**: Spring Security

### Frontend
- **Framework**: Next.js 16 (App Router)
- **Lenguaje**: TypeScript
- **UI**: React 19, Tailwind CSS
- **Mapas**: Leaflet + OpenStreetMap
- **Estado**: React Hooks

### Base de Datos
- **Proveedor**: Railway (PostgreSQL en la nube)
- **Características**: Persistente, escalable, con backup automático

## Funcionalidades Principales

- 🔐 **Autenticación**: Registro y login de usuarios
- 🍽️ **Descubrimiento de restaurantes**: Búsqueda por ciudad, presupuesto y tipo de cocina
- 🗺️ **Mapas interactivos**: Visualización de restaurantes en mapas
- 👤 **Perfiles de usuario**: Gestión de información personal y preferencias
- ⭐ **Reseñas**: Sistema de calificaciones y comentarios
- 🔔 **Notificaciones**: Alertas sobre promociones y recomendaciones
- 🎁 **Promociones**: Ofertas especiales de restaurantes
- 📱 **Responsive**: Funciona en desktop y móvil

## Instalación y Ejecución

### Prerrequisitos
- Java 17
- Node.js 18+
- Maven
- PostgreSQL (o acceso a Railway)

### Backend
```bash
cd EatyFy-Backend
mvn spring-boot:run
```
El backend estará disponible en `http://localhost:8084`

### Frontend
```bash
cd Fronted-Eatyfy_
npm install --legacy-peer-deps
npm run dev
```
El frontend estará disponible en `http://localhost:3000`

## API Endpoints

### Autenticación
- `POST /api/auth/register` - Registro de usuario
- `POST /api/auth/login` - Login de usuario

### Restaurantes
- `GET /api/restaurants/search` - Buscar restaurantes
- `GET /api/restaurants/{id}` - Detalles de restaurante
- `POST /api/restaurants` - Crear restaurante (dueños)
- `PUT /api/restaurants/{id}` - Actualizar restaurante

### Usuarios
- `GET /api/users/profile` - Perfil del usuario actual
- `PUT /api/users/profile` - Actualizar perfil

### Reseñas
- `GET /api/reviews/restaurant/{id}` - Reseñas de un restaurante
- `POST /api/reviews` - Crear reseña

## Base de Datos

La aplicación utiliza PostgreSQL con las siguientes tablas principales:
- `app_users` - Usuarios de la aplicación
- `restaurant` - Restaurantes registrados
- `menu_item` - Ítems del menú
- `review` - Reseñas de usuarios
- `notification` - Notificaciones
- `promotion` - Promociones

## Desarrollo

### Scripts Disponibles
- `npm run dev` (frontend) - Inicia servidor de desarrollo
- `mvn spring-boot:run` (backend) - Inicia aplicación Spring Boot
- `mvn test` (backend) - Ejecuta tests

### Variables de Entorno
- `NEXT_PUBLIC_API_URL` - URL del backend (default: http://localhost:8084/api)

## Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo LICENSE para más detalles.

## Contacto

Para preguntas o soporte, por favor contacta al equipo de desarrollo.