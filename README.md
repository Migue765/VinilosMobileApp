# VinilosMobileApp 🎵

Una aplicación móvil Android para navegar y gestionar catálogos de vinilos, desarrollada en Kotlin.

## 📱 Características

- **Navegación de álbumes**: Explora una amplia colección de vinilos
- **Gestión de artistas**: Visualiza información detallada de artistas
- **Creación de contenido**: Añade nuevos álbumes y artistas
- **Interfaz intuitiva**: Diseño moderno con Material Design
- **Arquitectura MVVM**: Implementación con ViewModels y LiveData

## 🛠️ Tecnologías Utilizadas

- **Kotlin** - Lenguaje de programación principal
- **Android SDK** - Plataforma de desarrollo
- **Retrofit** - Cliente HTTP para APIs REST
- **Navigation Component** - Navegación entre fragmentos
- **ViewBinding** - Vinculación de vistas
- **Material Design** - Componentes de UI
- **Coil** - Carga de imágenes
- **Gson** - Serialización JSON

## 📋 Requisitos

- Android Studio Arctic Fox o superior
- SDK mínimo: API 24 (Android 7.0)
- SDK objetivo: API 35 (Android 15)
- Kotlin 1.9.0+

## 🚀 Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/Migue765/VinilosMobileApp.git
```

2. Abre el proyecto en Android Studio

3. Sincroniza las dependencias de Gradle

4. Ejecuta la aplicación en un dispositivo o emulador

## 📱 Capturas de Pantalla

La aplicación incluye las siguientes pantallas principales:
- **Home**: Lista de álbumes disponibles
- **Artistas**: Catálogo de artistas musicales
- **Detalles**: Información completa de álbumes y artistas
- **Creación**: Formularios para añadir nuevo contenido

## 🏗️ Arquitectura

El proyecto sigue el patrón de arquitectura MVVM (Model-View-ViewModel):

```
app/
├── datasource/          # Fuentes de datos (local/remoto)
├── model/              # Modelos de datos y DTOs
├── repository/         # Repositorios para acceso a datos
├── ui/                 # Interfaz de usuario
│   ├── album/         # Pantallas de álbumes
│   ├── artist/        # Pantallas de artistas
│   ├── home/          # Pantalla principal
│   └── profile/       # Pantalla de perfil
└── utils/             # Utilidades y helpers
```

## 🧪 Testing

El proyecto incluye pruebas instrumentadas para verificar la funcionalidad:

```bash
./gradlew connectedAndroidTest
```

## 📄 Licencia

Este proyecto fue desarrollado como parte de un proyecto académico.

## 👨‍💻 Autor

**Miguel Alejandro Gómez Alarcón**
- GitHub: [@Migue765](https://github.com/Migue765)
- LinkedIn: [miguel-gomez-alarcon](https://www.linkedin.com/in/miguel-gomez-alarcon/)
