# Proyecto Ionic + Angular con Autenticación y Roles

## Descripción General

Este es un proyecto de demostración que implementa un sistema de autenticación con gestión de roles utilizando **Ionic Framework** y **Angular**. El proyecto muestra cómo crear una aplicación móvil/web moderna con dashboards diferenciados según el rol del usuario.

## Tecnologías Utilizadas

### Ionic Framework
- **Framework híbrido** para desarrollo de aplicaciones móviles y web
- Utiliza componentes web nativos que se adaptan a iOS, Android y web
- Proporciona una biblioteca completa de componentes UI prediseñados
- Soporte para temas claro/oscuro automático

### Angular
- **Framework de aplicaciones web** desarrollado por Google
- Arquitectura basada en componentes standalone (sin módulos)
- Sistema de routing con lazy loading para optimizar rendimiento
- Reactive Forms para manejo de formularios
- RxJS para programación reactiva

## Estructura del Proyecto

```
pruebaionic/
├── src/
│   ├── app/
│   │   ├── core/                    # Funcionalidades centrales
│   │   │   ├── guards/              # Guards de protección de rutas
│   │   │   │   ├── auth.guard.ts    # Verifica autenticación
│   │   │   │   └── role.guard.ts    # Verifica roles de usuario
│   │   │   ├── models/              # Modelos de datos
│   │   │   │   ├── user.model.ts    # Interface de usuario
│   │   │   │   └── role.enum.ts     # Enumeración de roles
│   │   │   └── services/            # Servicios globales
│   │   │       ├── auth.service.ts  # Lógica de autenticación
│   │   │       └── storage.service.ts # Gestión de almacenamiento
│   │   │
│   │   ├── features/                # Características/Módulos
│   │   │   ├── auth/                # Módulo de autenticación
│   │   │   │   └── login/
│   │   │   │       ├── login.page.ts
│   │   │   │       ├── login.page.html
│   │   │   │       └── login.page.scss
│   │   │   │
│   │   │   └── dashboard/           # Módulo de dashboards
│   │   │       ├── user-dashboard/  # Dashboard para usuarios
│   │   │       │   ├── user-dashboard.page.ts
│   │   │       │   ├── user-dashboard.page.html
│   │   │       │   └── user-dashboard.page.scss
│   │   │       │
│   │   │       └── admin-dashboard/ # Dashboard para admin
│   │   │           ├── admin-dashboard.page.ts
│   │   │           ├── admin-dashboard.page.html
│   │   │           └── admin-dashboard.page.scss
│   │   │
│   │   ├── app.component.ts         # Componente raíz
│   │   ├── app.component.html       # Template principal
│   │   └── app.routes.ts            # Configuración de rutas
│   │
│   ├── theme/                       # Temas y estilos
│   │   └── variables.scss           # Variables CSS de Ionic
│   ├── global.scss                  # Estilos globales
│   ├── index.html                   # HTML principal
│   └── main.ts                      # Punto de entrada
│
├── angular.json                     # Configuración de Angular
├── package.json                     # Dependencias del proyecto
└── README.md                        # Este archivo
```

## Características Implementadas

### 1. Sistema de Autenticación
- Login con validación de credenciales
- Almacenamiento seguro de sesión (Capacitor Preferences)
- Protección de rutas mediante Guards
- Auto-logout y redirección

### 2. Gestión de Roles
- **USER**: Usuario normal con acceso limitado
- **ADMIN**: Administrador con acceso completo
- Dashboards diferenciados según rol
- Validación de permisos en cada ruta

### 3. Componentes UI Ionic
- **IonHeader/IonToolbar**: Barra de navegación
- **IonContent**: Área principal de contenido
- **IonCard**: Tarjetas para agrupar información
- **IonButton**: Botones estilizados
- **IonInput**: Campos de entrada
- **IonIcon**: Iconos de Ionicons
- **IonToast**: Notificaciones temporales
- **IonGrid/IonRow/IonCol**: Sistema de grid responsive

### 4. Reactive Forms
- Validación de formularios en tiempo real
- Feedback visual de errores
- Validadores personalizados

## Instalación y Ejecución

### Requisitos Previos
- Node.js (v16 o superior)
- npm (v8 o superior)

### Instalación
```bash
# Instalar dependencias
npm install
```

### Ejecutar en Desarrollo
```bash
# Modo desarrollo web
npm start

# La aplicación estará disponible en:
# http://localhost:4200
```

### Compilar para Producción
```bash
# Build optimizado
npm run build

# Los archivos compilados estarán en www/
```

## Credenciales de Prueba

El sistema incluye usuarios de prueba predefinidos:

### Usuario Normal
- **Username**: `user`
- **Password**: `user123`
- **Rol**: USER
- **Acceso**: Dashboard de usuario

### Administrador
- **Username**: `admin`
- **Password**: `admin123`
- **Rol**: ADMIN
- **Acceso**: Dashboard de administrador

## Arquitectura y Patrones

### Componentes Standalone
Este proyecto utiliza la nueva arquitectura de Angular con componentes standalone, eliminando la necesidad de módulos NgModule. Beneficios:
- Menos código boilerplate
- Mejor tree-shaking
- Imports más explícitos y claros
- Carga más rápida

### Lazy Loading
Las rutas utilizan lazy loading para cargar componentes bajo demanda:
```typescript
{
  path: 'login',
  loadComponent: () => import('./features/auth/login/login.page')
    .then(m => m.LoginPage)
}
```

### Guards de Navegación

#### Auth Guard (`auth.guard.ts`)
Protege rutas que requieren autenticación:
```typescript
canActivate: [authGuard]
```

#### Role Guard (`role.guard.ts`)
Verifica que el usuario tenga el rol adecuado:
```typescript
canActivate: [roleGuard],
data: { role: UserRole.ADMIN }
```

### Servicios

#### AuthService
- `login()`: Autenticación de usuarios
- `logout()`: Cierre de sesión
- `isAuthenticated()`: Verifica estado de sesión
- `getCurrentUser()`: Obtiene usuario actual

#### StorageService
- `set()`: Guarda datos en almacenamiento persistente
- `get()`: Recupera datos almacenados
- `remove()`: Elimina datos específicos
- `clear()`: Limpia todo el almacenamiento

Utiliza **Capacitor Preferences** para almacenamiento multiplataforma compatible con web, iOS y Android.

## Rutas de la Aplicación

```typescript
/                    → Redirección a /login
/login               → Página de inicio de sesión
/dashboard           → Redirección según rol
  /dashboard/user    → Dashboard de usuario (requiere rol USER)
  /dashboard/admin   → Dashboard de admin (requiere rol ADMIN)
/**                  → Redirección a /login (404)
```

## Flujo de Navegación

1. **Usuario no autenticado** → Redirigido a `/login`
2. **Login exitoso como USER** → Redirigido a `/dashboard/user`
3. **Login exitoso como ADMIN** → Redirigido a `/dashboard/admin`
4. **Intento de acceso no autorizado** → Redirigido a `/login` con mensaje
5. **Logout** → Redirigido a `/login`

## Estilos y Temas

### Variables CSS
El archivo `src/theme/variables.scss` define:
- Colores primarios, secundarios y de estado
- Temas claro y oscuro
- Variables específicas para iOS y Material Design

### Modo Oscuro
El proyecto incluye soporte automático para modo oscuro basado en preferencias del sistema:
```scss
@media (prefers-color-scheme: dark) {
  // Estilos para modo oscuro
}
```

## Componentes Ionic Utilizados

### Navegación
- `ion-router-outlet`: Router outlet de Ionic con animaciones

### Estructura
- `ion-app`: Contenedor raíz de la aplicación
- `ion-header`: Cabecera de página
- `ion-toolbar`: Barra de herramientas
- `ion-content`: Contenido scrolleable

### Formularios
- `ion-input`: Campo de entrada
- `ion-item`: Contenedor de elementos de formulario
- `ion-button`: Botón interactivo

### Visualización
- `ion-card`: Tarjeta de contenido
- `ion-icon`: Iconos vectoriales
- `ion-chip`: Etiqueta pequeña
- `ion-avatar`: Avatar circular
- `ion-list`: Lista de elementos
- `ion-grid/row/col`: Sistema de rejilla responsive

### Feedback
- `ion-spinner`: Indicador de carga
- `ion-text`: Texto con color semántico
- `ToastController`: Notificaciones toast

## Ventajas de Ionic + Angular

### 1. **Desarrollo Multiplataforma**
- Una sola base de código para web, iOS y Android
- Acceso a APIs nativas mediante Capacitor
- UI consistente en todas las plataformas

### 2. **Componentes Preconstruidos**
- Biblioteca extensa de componentes UI
- Diseño adaptativo automático (iOS/Material)
- Temas personalizables con CSS Variables

### 3. **Performance**
- Lazy loading de rutas
- Componentes web optimizados
- Tree-shaking automático

### 4. **Desarrollo Rápido**
- CLI poderoso (`ionic` y `ng`)
- Hot reload en desarrollo
- Generadores de código

### 5. **Comunidad y Ecosistema**
- Documentación extensa
- Plugins de Capacitor para funcionalidades nativas
- Gran comunidad de desarrolladores

## Próximos Pasos Sugeridos

### Funcionalidades Adicionales
- [ ] Registro de nuevos usuarios
- [ ] Recuperación de contraseña
- [ ] Perfil de usuario editable
- [ ] Integración con backend real (API REST)
- [ ] Notificaciones push
- [ ] Cámara y galería de fotos
- [ ] Geolocalización
- [ ] Almacenamiento offline con SQLite

### Mejoras de Seguridad
- [ ] JWT tokens
- [ ] Refresh tokens
- [ ] Encriptación de datos sensibles
- [ ] Rate limiting en login
- [ ] Autenticación de dos factores (2FA)

### Testing
- [ ] Unit tests con Jest
- [ ] E2E tests con Cypress
- [ ] Tests de componentes con Testing Library

### DevOps
- [ ] CI/CD con GitHub Actions
- [ ] Builds automáticos para iOS/Android
- [ ] Deploy automático a App Stores

## Recursos Adicionales

### Documentación Oficial
- [Ionic Framework](https://ionicframework.com/docs)
- [Angular](https://angular.io/docs)
- [Capacitor](https://capacitorjs.com/docs)
- [Ionicons](https://ionic.io/ionicons)

### Tutoriales Recomendados
- [Ionic Angular Tutorial](https://ionicframework.com/docs/angular/your-first-app)
- [Angular Router](https://angular.io/guide/router)
- [Reactive Forms](https://angular.io/guide/reactive-forms)

## Licencia

Este es un proyecto de demostración con fines educativos.

## Autor

Desarrollado como ejemplo de integración Ionic + Angular con sistema de autenticación y roles.

---

**Versión**: 1.0.0
**Última actualización**: Octubre 2025
**Stack**: Ionic 8 + Angular 18 + Capacitor 6
