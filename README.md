<h1 align="center">🎧 Phantom Beats</h1>

<p align="center">
  App de música nativa para Android, pensada para seguir sonando aunque la red falle.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Media3-ExoPlayer-FF6F00?style=flat-square" alt="Media3 ExoPlayer" />
  <img src="https://img.shields.io/badge/estado-en_desarrollo-d7ba7d?style=flat-square" alt="En desarrollo" />
</p>

---

## ✨ Qué hace

- 🔎 **Busca música** en fuentes remotas directamente desde el teléfono, con respaldo en la base local cuando no hay conexión.
- ▶️ **Reproduce en segundo plano** con controles en la pantalla de bloqueo, Android Auto y Wear OS.
- 💾 **Funciona offline-first**: caché de reproducción, descargas en segundo plano y canciones locales.
- ❤️ **Guarda tu historial, favoritos y playlists** en el dispositivo.

**Pantallas:** Inicio · Explorar · Perfil de artista · Perfil de álbum · Canciones locales · Offline · Playlists · Reproductor completo.

## 🏗️ Arquitectura

En el flujo principal de Android la app funciona como **cliente grueso**: busca, resuelve y reproduce sin depender de un backend propio.

```
UI (Jetpack Compose)
   └── ViewModels ── Repositorios ── Room (historial, favoritos, playlists)
                          └── Fuentes remotas (búsqueda desde el cliente)
Reproductor
   └── MediaLibraryService ── Media3 ExoPlayer
          └── ResolvingDataSource ── CacheDataSource
              (la URL real del audio se resuelve al momento de reproducir)
```

- **Resolución diferida:** las pistas usan esquemas propios (`phantom-yt`, `phantom-search`) y la URL real del audio se obtiene recién al reproducir.
- **Caché:** el audio pasa por `CacheDataSource`, así lo que ya sonó se reproduce sin red.
- **Descargas:** WorkManager las gestiona en segundo plano.

## 🛠️ Stack

| Área | Tecnologías |
|---|---|
| Lenguaje y UI | Kotlin, Jetpack Compose |
| Arquitectura | MVVM, Hilt (inyección de dependencias) |
| Datos locales | Room |
| Reproducción | Media3 ExoPlayer, MediaLibraryService |
| Trabajo en segundo plano | WorkManager |
| Backend (legado) | Go; ya no forma parte del flujo principal de Android |

## 🚀 Cómo ejecutarlo

Requisitos: Android Studio reciente, JDK 17 y un dispositivo o emulador con Android 8.0 (API 26) o superior.

```bash
git clone https://github.com/joaoelian204/PhantomBeats.git
cd PhantomBeats/android-native
./gradlew installDebug
```

## 📁 Estructura

```
android-native/   App Android (Kotlin + Compose)
backend/          API en Go (legado)
```

---

<p align="center">
  Hecho por <a href="https://github.com/joaoelian204">Joao Elian Moreira</a> ·
  <a href="https://portafolioweb-joao.netlify.app/">Portafolio</a>
</p>
