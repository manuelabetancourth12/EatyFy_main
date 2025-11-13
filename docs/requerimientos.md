# Requerimientos Funcionales (RF) y No Funcionales (RNF) - EatyFy

## 1. Requerimientos Funcionales

### 1.1 Registro de Usuario
- **Objetivo**: Permitir que los usuarios se registren en la plataforma.
- **Campos requeridos**:
  - Nombre
  - Correo electrónico
  - Contraseña
  - Encuesta sobre gustos gastronómicos (tipo de comida preferida, restricciones dietéticas, etc.)
- **Acciones**:
  - Validación de datos del usuario.
  - Envío de confirmación de registro por correo electrónico.

### 1.2 Registro de Restaurantes
- **Objetivo**: Permitir que los restaurantes se registren en la plataforma con su información básica y menú.
- **Campos requeridos**:
  - Nombre del restaurante
  - Dirección
  - Tipo de cocina
  - Menú (con precios por plato)
  - Horarios de atención
  - Información de contacto
- **Acciones**:
  - Validación de datos del restaurante.
  - Edición y actualización de menú.
  - Posibilidad de eliminar restaurantes.

### 1.3 Gestión del Presupuesto del Cliente
- **Objetivo**: Permitir que los usuarios ingresen un presupuesto y obtener recomendaciones basadas en este presupuesto.
- **Campos requeridos**:
  - Presupuesto (rango de precios que el cliente desea gastar).
- **Acciones**:
  - La app recomienda restaurantes y platos dentro del presupuesto proporcionado.

### 1.4 Recomendaciones Personalizadas
- **Objetivo**: Ofrecer recomendaciones de restaurantes y platos basadas en el presupuesto y los gustos gastronómicos del usuario.
- **Acciones**:
  - Recomendación automática de restaurantes y platos.
  - Recomendaciones basadas en las respuestas de la encuesta de gustos gastronómicos.
  - Visualización de opciones dentro del presupuesto.

### 1.5 Reseñas y Calificaciones
- **Objetivo**: Permitir que los usuarios dejen reseñas y calificaciones de restaurantes y platos.
- **Acciones**:
  - Los usuarios pueden calificar restaurantes y platos con una puntuación (1 a 5 estrellas).
  - Los usuarios pueden escribir reseñas textuales sobre su experiencia.
  - Las reseñas influirán en las futuras recomendaciones.

### 1.6 Pantallas y Funcionalidades para Clientes
- **Inicio**:
  - Visualizar recomendaciones basadas en el presupuesto.
  - Mostrar restaurantes dentro del presupuesto y gustos gastronómicos.
- **Restaurantes recomendados**:
  - Visualización de lista de restaurantes.
  - Filtrar resultados según tipo de comida, ubicación y presupuesto.
- **Detalle del Restaurante**:
  - Ver detalles del restaurante (nombre, ubicación, menú, precios).
  - Ver reseñas y calificaciones.
- **Perfil del Usuario**:
  - Gestionar la encuesta de gustos gastronómicos.
  - Ver historial de reseñas y calificaciones.

### 1.7 Pantallas y Funcionalidades para Restaurantes
- **Panel de Administración**:
  - Gestionar la información del restaurante (nombre, dirección, tipo de cocina).
  - Gestionar el menú (añadir, modificar o eliminar platos).
  - Ver y responder reseñas de los usuarios.

### 1.8 Encuesta de Gustos Gastronómicos
- **Objetivo**: Realizar una encuesta al usuario sobre sus gustos para personalizar las recomendaciones.
- **Preguntas**:
  - Tipos de comida preferida (ej. italiana, japonesa, mexicana).
  - Restricciones alimentarias (ej. vegetariano, sin gluten).
  - Frecuencia con la que come fuera de casa.

## 2. Requerimientos No Funcionales

### 2.1 Escalabilidad
- El sistema debe ser capaz de manejar un número creciente de usuarios y restaurantes sin perder rendimiento.

### 2.2 Seguridad
- Implementar autenticación de usuarios con sistemas seguros (por ejemplo, JWT o OAuth).
- Almacenamiento seguro de contraseñas utilizando hash y salting.
- Protección de los datos sensibles (información personal de los usuarios).

### 2.3 Desempeño
- La aplicación debe cargarse rápidamente en dispositivos móviles y de escritorio.
- Optimización de consultas a la base de datos para un rendimiento eficiente.

### 2.4 Interfaz de Usuario (UI/UX)
- Diseño intuitivo y fácil de usar tanto para usuarios como para restaurantes.
- La experiencia de usuario debe ser fluida y adaptada a dispositivos móviles.