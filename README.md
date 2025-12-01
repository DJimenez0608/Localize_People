# 📍 Location Tracker App

Aplicación móvil multiplataforma desarrollada en **Flutter** para el seguimiento y compartimiento de ubicación en tiempo real entre usuarios. Implementa una arquitectura robusta basada en **Firebase** con notificaciones push, sincronización en tiempo real y gestión de estado reactiva.

## 🎯 Descripción del Proyecto

Esta aplicación permite a los usuarios compartir su ubicación en tiempo real con otros usuarios, recibir notificaciones cuando alguien se pone disponible, y realizar seguimiento visual en un mapa interactivo. La solución está diseñada con una arquitectura escalable que combina servicios de Firebase con Flutter para ofrecer una experiencia de usuario fluida y en tiempo real.

## ✨ Características Principales

### 🔔 Sistema de Notificaciones Push Avanzado
- **Notificaciones en tiempo real** mediante Firebase Cloud Messaging (FCM)
- **Cloud Functions** que detectan automáticamente cuando un usuario se pone disponible
- **Navegación contextual** - Al hacer clic en una notificación, la app navega automáticamente al mapa y comienza a seguir al usuario
- **Notificaciones locales** para dispositivos Android cuando la app está en primer plano
- **Manejo de estados** - Funciona correctamente cuando la app está en primer plano, segundo plano o cerrada
- **Integración con GlobalKey** para navegación desde contextos no-widget

### 🔥 Servicios Firebase Implementados

#### Firebase Authentication
- Autenticación segura con email y contraseña
- Persistencia de sesión automática
- Recuperación de contraseña mediante email
- Gestión de tokens de autenticación

#### Cloud Firestore
- Almacenamiento de datos de usuario (nombre, apellido, email, foto de perfil)
- Gestión de tokens FCM por usuario
- Consultas optimizadas para obtener usuarios disponibles
- Sincronización offline automática

#### Firebase Realtime Database
- **Sincronización en tiempo real** de ubicaciones GPS
- Actualización continua de coordenadas (latitud/longitud)
- Estado de compartimiento (`shareWith`) con triggers en Cloud Functions
- Escucha de cambios en tiempo real mediante `StreamSubscription`

#### Firebase Storage
- Almacenamiento seguro de imágenes de perfil
- Compresión automática de imágenes antes de subir
- URLs de descarga optimizadas
- Gestión de permisos y seguridad

#### Firebase Cloud Messaging (FCM)
- Envío de notificaciones push a múltiples dispositivos
- Manejo de mensajes en primer plano y segundo plano
- Background message handler para procesamiento cuando la app está cerrada
- Gestión de tokens FCM y actualización automática

#### Firebase Cloud Functions
- **Función serverless** que se activa automáticamente cuando cambia `shareWith`
- Detección inteligente de transiciones de estado (no disponible → disponible)
- Envío masivo de notificaciones usando `sendEachForMulticast`
- Manejo de errores y logging completo
- Inclusión de `userId` en el payload para navegación contextual

### 📍 Seguimiento de Ubicación en Tiempo Real
- **Tracking continuo** de la ubicación del usuario mediante el paquete `location`
- Actualización automática en Realtime Database cada vez que cambia la ubicación
- **Visualización en mapa interactivo** usando OpenStreetMap (OSMFlutter)
- Marcadores dinámicos que se actualizan en tiempo real
- Cálculo de distancia en tiempo real entre usuarios
- Ajuste automático de cámara para mostrar todos los marcadores relevantes
- Marcadores estáticos para ubicaciones de interés predefinidas

### 👥 Gestión de Usuarios
- Lista dinámica de usuarios disponibles que están compartiendo ubicación
- Selección de usuario para hacer seguimiento en el mapa
- Información de perfil con foto y nombre completo
- Actualización de perfil con foto de perfil comprimida
- Integración entre Firestore (datos de usuario) y Realtime Database (ubicaciones)

### 🗺️ Funcionalidades del Mapa
- Mapa interactivo con OpenStreetMap
- Tracking automático de la ubicación del usuario
- Marcadores personalizados para cada usuario
- Líneas de distancia entre usuarios
- Ajuste automático de cámara para mostrar todos los marcadores
- Animaciones suaves al cambiar de ubicación
- Gestión de estado del mapa con `onMapIsReady` callback

## 🛠️ Stack Tecnológico

### Frontend (Flutter/Dart)
- **Flutter 3.7.2+** - Framework multiplataforma para desarrollo móvil
- **Dart** - Lenguaje de programación
- **Provider 6.1.5+** - Gestión de estado reactiva y reactiva
- **flutter_osm_plugin 1.4.3** - Integración de mapas OpenStreetMap
- **location 8.0.1** - Servicios de geolocalización y tracking GPS
- **permission_handler 12.0.1** - Manejo de permisos de ubicación y almacenamiento

### Backend (Firebase)
- **Firebase Core 4.2.1** - SDK principal de Firebase
- **Firebase Authentication 6.1.2** - Autenticación de usuarios
- **Cloud Firestore 6.1.0** - Base de datos NoSQL para datos de usuario
- **Firebase Realtime Database 12.0.4** - Base de datos en tiempo real para ubicaciones
- **Firebase Storage 13.0.4** - Almacenamiento de imágenes de perfil
- **Firebase Cloud Messaging 16.0.4** - Notificaciones push
- **Firebase Cloud Functions v2** - Funciones serverless para lógica de negocio

### Servicios y Utilidades
- **flutter_local_notifications 18.0.1** - Notificaciones locales para Android/iOS
- **image_picker 1.1.2** - Selección de imágenes desde galería/cámara
- **flutter_image_compress 2.4.0** - Compresión de imágenes antes de subir
- **flutter_dotenv 5.1.0** - Variables de entorno para configuración segura
- **path 1.9.0** - Utilidades para manejo de rutas de archivos

### Desarrollo
- **flutter_lints 5.0.0** - Linter para mantener calidad de código
- **Node.js** - Runtime para Cloud Functions
- **Firebase CLI** - Herramientas de línea de comandos para Firebase

## 🏗️ Arquitectura del Proyecto

### Patrón de Diseño
- **Provider Pattern** - Gestión de estado reactiva con `ChangeNotifier`
- **Service Layer** - Separación de lógica de negocio en servicios dedicados
- **Repository Pattern** - Abstracción de acceso a datos de Firebase

### Estructura de Carpetas

```
mini_flutter_proyect/
├── lib/
│   ├── config/
│   │   └── firebase_config.dart          # Configuración de Firebase desde variables de entorno
│   ├── model/
│   │   ├── shared_location.dart          # Modelo de datos para ubicaciones compartidas
│   │   └── user.dart                      # Modelo de datos de usuario
│   ├── navigation/
│   │   ├── app_routes.dart                # Definición de rutas de la aplicación
│   │   └── routes.dart                    # Constantes de rutas
│   ├── provider/
│   │   ├── location_provider.dart         # Provider para ubicación del usuario actual
│   │   ├── shared_location_provider.dart  # Provider para ubicaciones compartidas de otros usuarios
│   │   └── user_provider.dart             # Provider para datos de usuario autenticado
│   ├── screen/
│   │   ├── available_users_screen.dart    # Lista de usuarios disponibles
│   │   ├── forgot_password_screen.dart    # Recuperación de contraseña
│   │   ├── home_screen.dart               # Pantalla principal con mapa interactivo
│   │   ├── login_screen.dart             # Inicio de sesión
│   │   ├── register_screen.dart          # Registro de usuarios
│   │   └── splash_screen.dart            # Pantalla de carga inicial
│   ├── services/
│   │   ├── available_users_service.dart   # Servicio para obtener usuarios disponibles
│   │   ├── notification_service.dart      # Servicio completo de notificaciones push
│   │   ├── realtime_database_service.dart # Servicio de Realtime Database
│   │   └── storage_service.dart          # Servicio de Firebase Storage
│   ├── utils/
│   │   ├── app_colors.dart                # Paleta de colores de la aplicación
│   │   ├── distance_utils.dart            # Utilidades para cálculo de distancias
│   │   └── image_utils.dart               # Utilidades para manejo de imágenes
│   └── main.dart                          # Punto de entrada de la aplicación
├── functions/
│   └── index.js                           # Cloud Functions para notificaciones push
├── assets/
│   └── locations - Copy (5).json          # Marcadores estáticos del mapa
├── .env.example                           # Plantilla de variables de entorno
├── .gitignore                             # Archivos ignorados por Git
└── pubspec.yaml                           # Dependencias del proyecto
```

### Flujo de Datos

1. **Autenticación**: Usuario se autentica con Firebase Auth
2. **Inicialización**: Se obtiene token FCM y se guarda en Firestore
3. **Tracking**: `LocationProvider` actualiza ubicación en Realtime Database
4. **Compartir**: Al activar `shareWith`, Cloud Function detecta el cambio
5. **Notificación**: Cloud Function envía notificaciones push a todos los usuarios
6. **Navegación**: Al tocar notificación, app navega al mapa y comienza tracking
7. **Sincronización**: `SharedLocationProvider` escucha cambios en Realtime Database
8. **Visualización**: Mapa se actualiza automáticamente con nuevos marcadores

## 📋 Requisitos Previos

- **Flutter SDK** 3.7.2 o superior
- **Dart SDK** compatible con Flutter 3.7.2+
- **Cuenta de Firebase** con proyecto configurado
- **Android Studio** / **Xcode** (para desarrollo móvil)
- **Node.js** 16+ (para Cloud Functions)
- **Firebase CLI** instalado globalmente
- **Git** para control de versiones

## 🔧 Configuración e Instalación

### 1. Clonar el Repositorio

```bash
git clone https://github.com/DJimenez0608/FirebaseUsages.git
cd FirebaseUsages/mini_flutter_proyect
```

### 2. Instalar Dependencias de Flutter

```bash
flutter pub get
```

### 3. Configurar Variables de Entorno

1. Copia el archivo de ejemplo:
```bash
cp .env.example .env
```

2. Edita `.env` y agrega tus credenciales de Firebase:
```env
FIREBASE_API_KEY=tu_api_key_aqui
FIREBASE_APP_ID=tu_app_id_aqui
FIREBASE_MESSAGING_SENDER_ID=tu_sender_id_aqui
FIREBASE_PROJECT_ID=tu_project_id_aqui
FIREBASE_STORAGE_BUCKET=tu_storage_bucket_aqui
```

**⚠️ IMPORTANTE**: El archivo `.env` está en `.gitignore` y nunca debe subirse al repositorio.

### 4. Configurar Firebase para Android

1. Descarga `google-services.json` desde la consola de Firebase
2. Colócalo en `android/app/google-services.json`
3. **IMPORTANTE**: Este archivo también está en `.gitignore` y no debe subirse

### 5. Configurar Cloud Functions

```bash
cd functions
npm install
```

Asegúrate de tener configurado Firebase CLI:
```bash
npm install -g firebase-tools
firebase login
firebase use --add  # Selecciona tu proyecto
```

Para desplegar las funciones:
```bash
firebase deploy --only functions
```

## 🚀 Ejecutar la Aplicación

### Modo Desarrollo

```bash
flutter run
```

### Build para Android (Release)

```bash
flutter build apk --release
```

### Build para Android (App Bundle)

```bash
flutter build appbundle --release
```

## 🔐 Seguridad

### Medidas Implementadas

- ✅ **Variables de entorno** para API keys (no hardcodeadas en el código)
- ✅ **`.gitignore`** configurado para excluir archivos sensibles:
  - `.env` y variantes
  - `firebase_options.dart`
  - `google-services.json`
  - `GoogleService-Info.plist`
- ✅ **Firebase Security Rules** recomendadas para producción
- ✅ **Autenticación segura** con Firebase Auth
- ✅ **Validación de permisos** antes de acceder a ubicación
- ✅ **Compresión de imágenes** para optimizar almacenamiento

### Recomendaciones para Producción

1. Configura **Firebase Security Rules** estrictas en Firestore y Realtime Database
2. Implementa **rate limiting** en Cloud Functions
3. Valida todos los inputs del usuario
4. Usa **Firebase App Check** para prevenir abuso
5. Implementa **monitoreo y logging** con Firebase Crashlytics

**⚠️ ADVERTENCIA**: Nunca subas archivos con credenciales reales al repositorio. Usa siempre variables de entorno.

## 📱 Funcionalidades Detalladas

### Sistema de Notificaciones

El sistema de notificaciones es uno de los aspectos más destacados de la aplicación:

1. **Detección Automática**: Cloud Function se activa cuando `shareWith` cambia de `false` a `true`
2. **Obtención de Tokens**: Se obtienen todos los tokens FCM de usuarios excepto el que cambió
3. **Envío Masivo**: Se envían notificaciones usando `sendEachForMulticast` para eficiencia
4. **Payload Contextual**: Cada notificación incluye `userId` para navegación directa
5. **Navegación Inteligente**: Al tocar la notificación, la app:
   - Obtiene la ubicación inicial del usuario desde Realtime Database
   - Navega al mapa si no está ya ahí
   - Inicia el tracking automático del usuario
   - Muestra el marcador y calcula la distancia

### Compartir Ubicación

Cuando un usuario activa el toggle de compartir ubicación:

1. Se actualiza `shareWith: true` en Realtime Database
2. Cloud Function detecta el cambio automáticamente
3. Se envían notificaciones push a todos los demás usuarios
4. El usuario aparece en la lista de usuarios disponibles
5. Su ubicación se actualiza en tiempo real mientras se mueve

### Seguimiento de Usuarios

Desde la pantalla de usuarios disponibles o desde una notificación:

1. Se selecciona un usuario para seguir
2. El mapa navega automáticamente a su ubicación
3. Se calcula y muestra la distancia en tiempo real
4. Los marcadores se actualizan automáticamente cuando cambia la ubicación
5. La cámara se ajusta para mantener ambos usuarios visibles

### Gestión de Estado

La aplicación usa Provider para gestión de estado reactiva:

- **LocationProvider**: Maneja la ubicación del usuario actual y el tracking
- **SharedLocationProvider**: Gestiona las ubicaciones de otros usuarios y el seguimiento
- **UserProvider**: Almacena datos del usuario autenticado

Todos los providers notifican cambios automáticamente a los widgets suscritos.

## 🧪 Testing

Para ejecutar los tests:

```bash
flutter test
```

## 📝 Licencia

Este proyecto es privado y está destinado únicamente para uso educativo.

## 👤 Autor

**Djimenez06**
- 📧 Email: dicajino06@gmail.com
- 🐙 GitHub: [@DJimenez0608](https://github.com/DJimenez0608)

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📞 Soporte

Si tienes preguntas o encuentras algún problema, por favor abre un issue en el repositorio.

---

**Desarrollado con ❤️ usando Flutter y Firebase**
