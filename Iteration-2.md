## Estrategia de Pruebas
- Nombre de la Aplicación: Vinilos
- Versión: 1.0
- Descripción: Estrategia de pruebas basada en pirámide para la aplicación Android Vinilos.

#### Contexto de la Estrategia de Pruebas
- Objetivos:

|Objetivo N°|Desccripción|
|--|--|
|1|Garantizar calidad mediante modelo pirámide|
|2|Validar lógica con pruebas unitarias JUnit|
|3|Asegurar integración datos/API|
|4|Validar flujos E2E con Espresso|
|5|Medir desempeño de la app|

- Duracion de la iteración de Pruebas: 2 semanas
- Presupuesto de Pruebas
  - Recursos Humanos: 3 devs + 1 QA
  - Recursos Computacionales: Emuladores Android + laptops

---

## TNT (Técnicas, Niveles y Tipos)

|Nivel|Tipo|Técnica|Objetivo|
|--|--|--|--|
|Unitarias|Lógica|JUnit + MockK|Validar ViewModels y reglas|
|Integración|Datos/API|Room in-memory + MockWebServer|Validar flujo datos|
|E2E|UI|Espresso|Validar flujos críticos|
|Performance|Desempeño|Android Profiler|Tiempo carga y uso recursos|

- **Distribución de Esfuerzo:**  
  - **Unitarias:** 70%  
  - **Integración:** 20%  
  - **E2E:** 10%  
  - **Performance:** Actividad continua  

---

## Artefactos de Pruebas
- **Casos de prueba unitarios:** Pruebas JUnit cubriendo ViewModels, mapeadores y lógica de negocio.  
- **Casos de integración:** Scripts de verificación de repositorios, Room y MockWebServer.  
- **Casos E2E con Espresso:** Escenarios de navegación, carga de listas, detalles y manejo de errores.  
- **Reportes automáticos CI:**  
  - Logs JUnit  
  - Reportes HTML de pruebas instrumentadas  
  - Métricas de ejecución  
- **Evidencias de pruebas manuales:** Capturas, videos y observaciones de pruebas exploratorias.  
- **Resultados de desempeño:** Capturas de Android Profiler (CPU, memoria, red).  
- **Checklist de criterios de aceptación:** Validación de flujos críticos y performance.  
## Arquitectura
### Modelo de Contexto
<img width="610" height="260" alt="image" src="https://github.com/user-attachments/assets/4575d107-2254-42eb-be29-2c69939ec08a" />

### Modelo de Datos
<img width="1200" height="400" alt="datos_iteration2" src="https://github.com/user-attachments/assets/a32f9257-61b0-4cd2-a7ef-d6588a319709" />


### Modelo de Componentes
<img width="1382" height="800" alt="components_iteration2" src="https://github.com/user-attachments/assets/5da5f463-c3d3-4611-b098-87d8c05bac64" />


### Modelo de Dominio
<img width="1200" height="500" alt="dominio_iteration2" src="https://github.com/user-attachments/assets/79c37b43-46f4-4acf-8304-0eae095ed526" />

### Diagrama de Paquetes
<img width="1200" height="400" alt="packs_iteration2" src="https://github.com/user-attachments/assets/185fafd0-d5f5-4a79-aa4d-c1a9ad9dd570" />


## Diseño
### Protitopo
## -->[Link al Prototipo en Figma](https://www.figma.com/design/yzCLyTvHnWCQbdrf6LGhtH/Vinilos?node-id=7-1827&t=bngfYY70R2j1EHYr-1)<--

- Para esta iteración hicimos un ajuste en la lista de Coleccionistas

## Reporte de Perfilamiento

https://github.com/user-attachments/assets/796b16a9-388d-4bd7-bf1d-85770d4a5e4b

## Micro Optimizaciones
Para esta sección, se utilizo la herramienta de analisis de codigo SonarQube, donde nos arrojo el reporte sobre el estatus del codigo de la aplicacion de Android Studio. Para cuando se genero el reporte, este habia identificado 11 code-smells, donde se solucionaron 3 criticos, dejando 9 code-smells aun por corregir. 
<img width="1348" height="373" alt="image" src="https://github.com/user-attachments/assets/127c2e3a-7cce-4cac-b35b-416f0a5247b8" />

MainActivity.kt:

antes:

<img width="971" height="783" alt="image" src="https://github.com/user-attachments/assets/7934ffa1-dac7-4aa5-8b72-d9a239c9aa6a" />

despues:

<img width="800" height="793" alt="image" src="https://github.com/user-attachments/assets/8e1c9a42-a827-4cc2-8369-4cc75fb4625a" />


ic_launcher_round.xml:

Antes:

<img width="1210" height="417" alt="image" src="https://github.com/user-attachments/assets/45e076d5-c501-48ed-b309-36b780970f09" />

Despues: 

<img width="1102" height="392" alt="image" src="https://github.com/user-attachments/assets/eab5c98b-2b55-4636-9c80-e3b3472109b9" />

ic_launcher.xml:

Antes:
<img width="1438" height="358" alt="image" src="https://github.com/user-attachments/assets/47ad513f-8757-4dce-a887-149dc87d1ab0" />

Despues: 

<img width="1362" height="460" alt="image" src="https://github.com/user-attachments/assets/aed3cf7b-36f4-43ea-8eda-14cda99f9d27" />

Reporte final:

<img width="1493" height="800" alt="image" src="https://github.com/user-attachments/assets/bbdd67f0-da94-414b-97bf-9aaaa96b5267" />







## Co-rutinas

Las corutinas de Kotlin permiten ejecutar operaciones asíncronas sin bloquear el hilo principal. En esta aplicación, se utilizan para realizar llamadas de red, actualizar estados de UI y manejar el ciclo de vida de componentes de forma automática mediante structured concurrency.

## Feature: Lista de Álbumes

### LaunchedEffect

**Ubicación:** `MainActivity.kt:109-113`

```kotlin
LaunchedEffect(Unit) {
    if (state is AlbumViewModel.UiState.Idle) {
        vm.loadAlbums()
    }
}
```

**Tipo:** Compose coroutine builder

**Beneficio:** Se ejecuta al entrar en composición y se cancela automáticamente al salir, evitando memory leaks

---

### viewModelScope.launch

**Ubicación:** `AlbumViewModel.kt:33-41`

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

**Tipo:** ViewModel coroutine scope

**Beneficio:** Se cancela automáticamente cuando el ViewModel se destruye, lifecycle-aware

---

### suspend fun (Repository)

**Ubicación:** `AlbumRepository.kt:15-17`

```kotlin
suspend fun getAlbums(): NetworkResult<List<AlbumDto>> {
    return serviceAdapter.getAlbums()
}
```

**Tipo:** Suspend function

**Beneficio:** Propaga la suspensión sin crear scopes propios, permite encadenar operaciones asíncronas

---

### suspend fun + withContext (Network Adapter)

**Ubicación:** `NetworkServiceAdapterAlbums.kt:19-38`

```kotlin
class NetworkServiceAdapterAlbums(
    private val api: AlbumApi,
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    suspend fun getAlbums(): NetworkResult<List<AlbumDto>> {
        return try {
            val dtos: List<AlbumDto> = withContext(ioDispatcher) {
                api.getAlbums()
            }
            NetworkResult.Success(dtos)
        } catch (e: Exception) {
            NetworkResult.Error("Unknown network error", e)
        }
    }
}
```

**Tipo:** Suspend function con cambio de contexto explícito

**Beneficio:** Dispatcher inyectado como parámetro permite testing con TestDispatcher. Ejecución explícita en IO thread para operaciones de red

---

### suspend fun (Retrofit)

**Ubicación:** `AlbumApi.kt:8`

```kotlin
@GET("albums")
suspend fun getAlbums(): List<AlbumDto>
```

**Tipo:** Retrofit suspend function

**Beneficio:** Integración nativa con corutinas, Retrofit maneja el threading internamente

---

## Feature: Detalle de Álbum

### LaunchedEffect

**Ubicación:** `AlbumDetailScreen.kt:52-54`

```kotlin
LaunchedEffect(key1 = albumId) {
    viewModel.loadAlbum(albumId)
}
```

**Tipo:** Compose coroutine builder con key

**Beneficio:** Se re-ejecuta cuando el albumId cambia, permite recarga dinámica

---

### viewModelScope.launch

**Ubicación:** `AlbumViewModel.kt:43-51`

```kotlin
fun loadAlbum(id: Long) {
    viewModelScope.launch {
        _albumDetailState.value = AlbumDetailUiState.Loading
        when (val result = repository.getAlbum(id)) {
            is NetworkResult.Success -> _albumDetailState.value = AlbumDetailUiState.Success(result.data)
            is NetworkResult.Error -> _albumDetailState.value = AlbumDetailUiState.Error(result.message)
        }
    }
}
```

**Tipo:** ViewModel coroutine scope

**Beneficio:** Manejo independiente de estado para detalle vs lista

---

### suspend fun (Repository)

**Ubicación:** `AlbumRepository.kt:19-21`

```kotlin
suspend fun getAlbum(id: Long): NetworkResult<AlbumDto> {
    return serviceAdapter.getAlbum(id)
}
```

**Tipo:** Suspend function

**Beneficio:** Delegación simple al adapter, mantiene arquitectura en capas

---

### suspend fun + withContext (Network Adapter)

**Ubicación:** `NetworkServiceAdapterAlbums.kt:42-52`

```kotlin
suspend fun getAlbum(id: Long): NetworkResult<AlbumDto> {
    return try {
        val dto = withContext(ioDispatcher) {
            api.getAlbum(id)
        }
        NetworkResult.Success(dto)
    } catch (e: Exception) {
        NetworkResult.Error("Unknown network error", e)
    }
}
```

**Tipo:** Suspend function con cambio de contexto explícito

**Beneficio:** Consistencia con getAlbums(), dispatcher inyectado testeable

---

### suspend fun (Retrofit)

**Ubicación:** `AlbumApi.kt:11-12`

```kotlin
@GET("albums/{id}")
suspend fun getAlbum(@Path("id") id: Long): AlbumDto
```

**Tipo:** Retrofit suspend function

**Beneficio:** Soporte nativo de parámetros path con corutinas

---

## Feature: Lista de Músicos

### LaunchedEffect

**Ubicación:** `MainActivity.kt` (musicians section)

```kotlin
LaunchedEffect(Unit) {
    if (state is MusicianViewModel.UiState.Idle) {
        vm.loadMusicians()
    }
}
```

**Tipo:** Compose coroutine builder

**Beneficio:** Carga única al entrar en composición

---

### viewModelScope.launch

**Ubicación:** `MusicianViewModel.kt:30-38`

```kotlin
fun loadMusicians() {
    viewModelScope.launch {
        _state.value = UiState.Loading
        when (val result = repository.getMusicians()) {
            is NetworkResult.Success -> _state.value = UiState.Success(result.data)
            is NetworkResult.Error -> _state.value = UiState.Error(result.message)
        }
    }
}
```

**Tipo:** ViewModel coroutine scope

**Beneficio:** Cancelación automática lifecycle-aware

---

### suspend fun (Repository)

**Ubicación:** `MusicianRepository.kt:15-17`

```kotlin
suspend fun getMusicians(): NetworkResult<List<MusicianDto>> {
    return serviceAdapter.getMusicians()
}
```

**Tipo:** Suspend function

**Beneficio:** Delegación simple sin crear scopes adicionales

---

### suspend fun + withContext (Network Adapter)

**Ubicación:** `NetworkServiceAdapterMusicians.kt:27-46`

```kotlin
class NetworkServiceAdapterMusicians(
    private val api: MusicianApi,
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    suspend fun getMusicians(): NetworkResult<List<MusicianDto>> {
        return try {
            val dtos: List<MusicianDto> = withContext(ioDispatcher) {
                api.getMusicians()
            }
            NetworkResult.Success(dtos)
        } catch (e: Exception) {
            NetworkResult.Error("Unknown network error", e)
        }
    }
}
```

**Tipo:** Suspend function con cambio de contexto explícito

**Beneficio:** Dispatcher inyectado como parámetro permite inyectar TestDispatcher en tests

---

### suspend fun (Retrofit)

**Ubicación:** `MusicianApi.kt:8`

```kotlin
@GET("musicians")
suspend fun getMusicians(): List<MusicianDto>
```

**Tipo:** Retrofit suspend function

**Beneficio:** Integración nativa sin callbacks

---

## Feature: Lista de Coleccionistas

### LaunchedEffect

**Ubicación:** `MainActivity.kt:161-165`

```kotlin
LaunchedEffect(Unit) {
    if (state is CollectorViewModel.UiState.Idle) {
        vm.loadCollectors()
    }
}
```

**Tipo:** Compose coroutine builder

**Beneficio:** Ejecución única al renderizar, cancelación automática

---

### viewModelScope.launch

**Ubicación:** `CollectorViewModel.kt:30-38`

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

**Tipo:** ViewModel coroutine scope

**Beneficio:** Atado al ciclo de vida del ViewModel

---

### suspend fun (Repository)

**Ubicación:** `CollectorRepository.kt:15-17`

```kotlin
suspend fun getCollectors(): NetworkResult<List<CollectorDto>> {
    return serviceAdapter.getCollectors()
}
```

**Tipo:** Suspend function

**Beneficio:** Mantiene arquitectura en capas sin complejidad adicional

---

### suspend fun + withContext (Network Adapter)

**Ubicación:** `NetworkServiceAdapterCollectors.kt:19-38`

```kotlin
class NetworkServiceAdapterCollectors(
    private val api: CollectorApi,
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    suspend fun getCollectors(): NetworkResult<List<CollectorDto>> {
        return try {
            val dtos: List<CollectorDto> = withContext(ioDispatcher) {
                api.getCollectors()
            }
            NetworkResult.Success(dtos)
        } catch (e: Exception) {
            NetworkResult.Error("Unknown network error", e)
        }
    }
}
```

**Tipo:** Suspend function con cambio de contexto explícito

**Beneficio:** Ejecución explícita en IO thread, dispatcher inyectado testeable

---

### suspend fun (Retrofit)

**Ubicación:** `CollectorApi.kt:8`

```kotlin
@GET("collectors")
suspend fun getCollectors(): List<CollectorDto>
```

**Tipo:** Retrofit suspend function

**Beneficio:** Manejo interno de threading por Retrofit

---

## Tabla Resumen

| Feature | Capa | Tipo de Corutina | Dispatcher | Ubicación |
|---------|------|------------------|------------|-----------|
| Lista Álbumes | UI | LaunchedEffect | Main | MainActivity.kt:109 |
| Lista Álbumes | ViewModel | viewModelScope.launch | Main | AlbumViewModel.kt:33 |
| Lista Álbumes | Repository | suspend fun | Heredado | AlbumRepository.kt:15 |
| Lista Álbumes | Network Adapter | suspend fun + withContext | IO (inyectado) | NetworkServiceAdapterAlbums.kt:28 |
| Lista Álbumes | Retrofit API | suspend fun | IO (interno) | AlbumApi.kt:8 |
| Detalle Álbum | UI | LaunchedEffect | Main | AlbumDetailScreen.kt:52 |
| Detalle Álbum | ViewModel | viewModelScope.launch | Main | AlbumViewModel.kt:43 |
| Detalle Álbum | Repository | suspend fun | Heredado | AlbumRepository.kt:19 |
| Detalle Álbum | Network Adapter | suspend fun + withContext | IO (inyectado) | NetworkServiceAdapterAlbums.kt:42 |
| Detalle Álbum | Retrofit API | suspend fun | IO (interno) | AlbumApi.kt:11 |
| Lista Músicos | UI | LaunchedEffect | Main | MainActivity.kt |
| Lista Músicos | ViewModel | viewModelScope.launch | Main | MusicianViewModel.kt:30 |
| Lista Músicos | Repository | suspend fun | Heredado | MusicianRepository.kt:15 |
| Lista Músicos | Network Adapter | suspend fun + withContext | IO (inyectado) | NetworkServiceAdapterMusicians.kt:37 |
| Lista Músicos | Retrofit API | suspend fun | IO (interno) | MusicianApi.kt:8 |
| Lista Coleccionistas | UI | LaunchedEffect | Main | MainActivity.kt:161 |
| Lista Coleccionistas | ViewModel | viewModelScope.launch | Main | CollectorViewModel.kt:30 |
| Lista Coleccionistas | Repository | suspend fun | Heredado | CollectorRepository.kt:15 |
| Lista Coleccionistas | Network Adapter | suspend fun + withContext | IO (inyectado) | NetworkServiceAdapterCollectors.kt:29 |
| Lista Coleccionistas | Retrofit API | suspend fun | IO (interno) | CollectorApi.kt:8 |

---

## Dispatchers Utilizados

**Dispatchers.Main:** Usado implícitamente en viewModelScope y LaunchedEffect para operaciones de UI

**Dispatchers.IO:** Inyectado explícitamente en Network Adapters mediante constructor para operaciones de red. Permite inyección de TestDispatcher en tests unitarios

---

## Cancelación

**Automática:** LaunchedEffect se cancela al salir de composición. viewModelScope se cancela en ViewModel.onCleared()

**Cooperativa:** suspend functions respetan la cancelación del scope padre a través de checkpoints de suspensión
---

## Uso de Room dentro de la aplicación


https://github.com/user-attachments/assets/fb7adbb8-56b8-48fc-ac8b-6695bf70c059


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




