# Unscramble 🔤 — ViewModel y estado en Compose

App de la ruta de aprendizaje **"Componentes de la arquitectura"** (Android Basics with Compose · Unidad 4 · Ruta 1).

Ejercicio: **ViewModel y el estado en Compose**
https://developer.android.com/codelabs/basic-android-kotlin-compose-viewmodel-and-state

## ¿Qué hace la app?

Juego de palabras: se muestra una palabra desordenada y el usuario debe adivinarla.
El ejercicio implementa la arquitectura con **ViewModel** y **flujo unidireccional de datos**
para conservar el estado durante los cambios de configuracion (por ej. al rotar).

- `GameViewModel` (extiende `ViewModel`) contiene la logica y el estado del juego.
- El estado se expone como `StateFlow<GameUiState>` (`MutableStateFlow` privado +
  `asStateFlow()`), y la UI lo observa con `collectAsState()`.
- `GameUiState` es una `data class` inmutable con la palabra, el puntaje, el conteo
  de palabras y las banderas de error / fin de juego.
- `GameScreen` obtiene el ViewModel con `viewModel()` y actualiza la UI de forma reactiva.

## Cómo ejecutar

1. Abrir la carpeta del proyecto en **Android Studio**.
2. Dejar que Gradle sincronice.
3. Ejecutar en un emulador o dispositivo (minSdk 24).

## Estructura principal

```
app/src/main/java/com/example/unscramble/
├── MainActivity.kt
├── data/WordsData.kt        # lista de palabras y constantes
└── ui/
    ├── GameScreen.kt        # UI del juego (observa el estado)
    ├── GameViewModel.kt     # ViewModel + StateFlow (logica y estado)
    ├── GameUiState.kt       # data class del estado de la IU
    └── theme/               # Color, Theme, Type, Shape
```

---
Codigo base y assets: Android Open Source Project (Apache License 2.0). Ver `LICENSE`.
