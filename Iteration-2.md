
## Estrategia de Pruebas
- Nombre de la Aplicación:
- Versión:
- Descripción: 
#### Contexto de la Estrategia de Pruebas
- Objetivos:

|Objetivo N°|Desccripción|
|--|--|
|||
|||
|||
|||
|||
- Duracion de la iteración de Pruebas
- Presupuesto de Pruebas
  - Recursos Humanos
  - Recursos Computacionales
- TNT (Técnicas, Niveles y Tipos)

|Nivel|Tipo|Técnica|Objetivo|
|--|--|--|--|
||||||||
||||||||
||||||||
||||||||
||||||||

- Distribución de Esfuerzo
## Artefactos de Pruebas
## Arquitectura
### Modelo de Contexto
<img width="610" height="260" alt="image" src="https://github.com/user-attachments/assets/4575d107-2254-42eb-be29-2c69939ec08a" />

### Modelo de Datos
<img width="1200" height="400" alt="datos_iteration2" src="https://github.com/user-attachments/assets/a32f9257-61b0-4cd2-a7ef-d6588a319709" />


### Modelo de Componentes
<img width="1382" height="800" alt="components_iteration2" src="https://github.com/user-attachments/assets/5da5f463-c3d3-4611-b098-87d8c05bac64" />


### Modelo de Dominio
<img width="1200" height="500" alt="dominio_iteration2" src="https://github.com/user-attachments/assets/79c37b43-46f4-4acf-8304-0eae095ed526" />


## Diseño
### Protitopo
## -->[Link al Prototipo en Figma](https://www.figma.com/design/yzCLyTvHnWCQbdrf6LGhtH/Vinilos?node-id=7-1827&t=bngfYY70R2j1EHYr-1)<--

- Para esta iteración hicimos un ajuste en la lista de Coleccionistas

## Reporte de Perfilamiento

https://github.com/user-attachments/assets/796b16a9-388d-4bd7-bf1d-85770d4a5e4b

## Micro Optimizaciones




## Co-rutinas

### Lista de Álbumes

#### Capa de UI - `LaunchedEffect`

**Ubicación:** `MainActivity.kt:109-113`

```kotlin
LaunchedEffect(Unit) {
    if (state is AlbumViewModel.UiState.Idle) {
        vm.loadAlbums()
    }
}
```

**Tipo de corutina:** `LaunchedEffect` (Compose coroutine builder)

**Qué hace:**
- Crea una corutina que se ejecuta cuando el composable entra en composición
- Se cancela automáticamente cuando el usuario sale de la pantalla de álbumes
- Ejecuta `loadAlbums()` solo una vez (key = `Unit`)

**Beneficio:** Evita cargar datos múltiples veces y previene memory leaks

---

#### Capa de ViewModel - `viewModelScope.launch`

**Ubicación:** `AlbumViewModel.kt:34-40`

```kotlin
fun loadAlbums() {
    viewModelScope.launch {
        _state.value = UiState.Loading
        when (val result = repository.getAlbums()) {
            is NetworkResult.Success -> _state.value = UiState.Success(result.data)
            is NetworkResult.Error -> _state.value = UiState.Error(result.message)
        }
    }
}
```

**Tipo de corutina:** `viewModelScope.launch` (Lifecycle-aware coroutine scope)

**Qué hace:**
- Lanza una corutina que se ejecuta de forma asíncrona
- Se suspende en `repository.getAlbums()` sin bloquear el UI thread
- Se cancela automáticamente cuando el ViewModel es destruido

**Beneficio:** La UI no se congela mientras se cargan los datos, y no hay memory leaks

---

#### Capa de Repository - `suspend fun`

**Ubicación:** `AlbumRepository.kt:15-17`

```kotlin
suspend fun getAlbums(): NetworkResult<List<AlbumDto>> {
    return serviceAdapter.getAlbums()
}
```

**Tipo de corutina:** `suspend function` (función que puede suspenderse)

**Qué hace:**
- Marca la función como "suspendable" (puede pausarse y reanudarse)
- Solo puede ser llamada desde otra corutina o suspend function
- Propaga la suspensión hacia la capa de red

**Beneficio:** Permite encadenar operaciones asíncronas de forma limpia

---

#### Capa de Network Adapter - `suspend fun`

**Ubicación:** `NetworkServiceAdapterAlbums.kt:21-28`

```kotlin
suspend fun getAlbums(): NetworkResult<List<AlbumDto>> {
    return try {
        val dtos: List<AlbumDto> = api.getAlbums()
        NetworkResult.Success(dtos)
    } catch (e: Exception) {
        NetworkResult.Error("Unknown network error", e)
    }
}
```

**Tipo de corutina:** `suspend function` con manejo de excepciones

**Qué hace:**
- Ejecuta la llamada de red de forma suspendible
- Captura excepciones de red y las convierte en `NetworkResult.Error`
- Se suspende mientras espera la respuesta HTTP

**Beneficio:** Manejo de errores limpio y centralizado

---

#### Capa de Retrofit API - `suspend fun`

**Ubicación:** `AlbumApi.kt` (interfaz Retrofit)

```kotlin
@GET("albums")
suspend fun getAlbums(): List<AlbumDto>
```

**Tipo de corutina:** `suspend function` en interfaz Retrofit

**Qué hace:**
- Retrofit ejecuta la petición HTTP en un thread de IO (background)
- Parsea el JSON a objetos Kotlin con Moshi
- Retorna el control al hilo original (Main) cuando termina

**Beneficio:** Integración nativa de Retrofit con corutinas (sin callbacks)

---

### Lista de Coleccionistas

#### Capa de UI - `LaunchedEffect`

**Ubicación:** `MainActivity.kt:161-165`

```kotlin
LaunchedEffect(Unit) {
    if (state is CollectorViewModel.UiState.Idle) {
        vm.loadCollectors()
    }
}
```

**Tipo de corutina:** `LaunchedEffect` (Compose coroutine builder)

**Función:** Inicia la carga de coleccionistas una sola vez cuando se entra a la pantalla

---

#### Capa de ViewModel - `viewModelScope.launch`

**Ubicación:** `CollectorViewModel.kt:31-37`

```kotlin
fun loadCollectors() {
    viewModelScope.launch {
        _state.value = UiState.Loading
        when (val result = repository.getCollectors()) {
            is NetworkResult.Success -> _state.value = UiState.Success(result.data)
            is NetworkResult.Error -> _state.value = UiState.Error(result.message)
        }
    }
}
```

**Tipo de corutina:** `viewModelScope.launch`

**Función:** Coordina la carga de coleccionistas de forma asíncrona y lifecycle-aware

---

#### Capa de Repository - `suspend fun`

**Ubicación:** `CollectorRepository.kt:15-17`

```kotlin
suspend fun getCollectors(): NetworkResult<List<CollectorDto>> {
    return serviceAdapter.getCollectors()
}
```

**Tipo de corutina:** `suspend function`

**Función:** Delega la carga de datos al network adapter de forma suspendible

---

#### Capa de Network Adapter - `suspend fun`

**Ubicación:** `NetworkServiceAdapterCollectors.kt:21-28`

```kotlin
suspend fun getCollectors(): NetworkResult<List<CollectorDto>> {
    return try {
        val dtos: List<CollectorDto> = api.getCollectors()
        NetworkResult.Success(dtos)
    } catch (e: Exception) {
        NetworkResult.Error("Unknown network error", e)
    }
}
```

**Tipo de corutina:** `suspend function` con error handling

**Función:** Ejecuta la llamada HTTP y maneja errores de red

---

#### Capa de Retrofit API - `suspend fun`

**Ubicación:** `CollectorApi.kt:8`

```kotlin
@GET("collectors")
suspend fun getCollectors(): List<CollectorDto>
```

**Tipo de corutina:** `suspend function` en Retrofit

**Función:** Define el endpoint HTTP con soporte nativo de corutinas


## Seguimiento

### Reflexión de la estimación de la Iteración 1

#### Logros

Durante esta iteración, el equipo logró:

* **Bases técnicas sólidas** - Comprensión de MVVM, Kotlin y configuración de infraestructura de pruebas
* **Entrega iterativa** - Integración continua y validación temprana de incrementos de valor
* **Calidad desde el inicio** - Código con buenas prácticas y cobertura de pruebas

La gráfica muestra entrega gradual y sostenida (línea verde) con gestión controlada del trabajo en progreso (línea morada).

---

#### Contexto

El equipo trabaja con **múltiples compromisos simultáneos**:
- Desarrollo de este proyecto
- Compromisos académicos de otra materia
- Responsabilidades laborales

Esto requirió coordinación de horarios y priorización constante. A pesar de ello, el equipo mantuvo el compromiso de entregar valor funcional e iterativo.

---

#### Aprendizajes

Las dos historias completadas representaron una **inversión en capacidad técnica**:
- Curva de aprendizaje de tecnologías nuevas (Kotlin, MVVM, Jetpack Compose)
- Establecimiento de patrones reutilizables
- Estimaciones realistas considerando disponibilidad y contexto del equipo

---

#### Proyección para Iteración 2

##### Mantener
Estimaciones conservadoras y realistas, sin inflar velocity artificialmente

##### Ampliar
Alcance técnico por historia:
- Desarrollo de funcionalidad
- Identificación y resolución de issues
- Testing comprehensivo (unitarias, integrales, E2E)
- Análisis técnico y optimizaciones

##### Incrementar
De 2 HU a 3 HU (incremento del 50%)

**Resultado esperado:** Mayor valor entregado manteniendo estimaciones realistas y asegurando calidad.

### Gráfica de la velocidad Iteración 1

<img width="800" height="550" alt="image" src="https://github.com/user-attachments/assets/a7c50996-0d22-4309-8c23-802e0fb019fc" />

### Reunión 1
> [OJO: Este video unifica la Retrospective de Iteración 1 y Reunión de semana 5/Reunión 1 de Iteración 2. Inicia en el minuto 50 de la grabación de Retrospective](https://github.com/danrulloa/misw4203-2025-15-ingenieria-de-software-para-aplicaciones-m-viles/wiki/Iteration-1#6-retrospectiva)

https://github.com/user-attachments/assets/1580225e-8a87-4b07-a4ca-6ce1f8ff32d5

### Reunión 2

https://github.com/user-attachments/assets/5a53d0ca-dbf8-4828-82c1-7466be71bd13




