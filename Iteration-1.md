# 1. Estrategia de Pruebas

### Aplicación Bajo Pruebas
- Nombre de la Aplicación: Vinilos
- Versión: 1.0.0 (Iteracion 1)
- Descripción:

    Vinilos es una aplicación móvil Android para la gestión y consulta de catálogos de música en formato vinilo. Desarrollada con Kotlin y Jetpack Compose, permite a usuarios visitantes explorar álbumes y artistas, mientras que coleccionistas pueden crear álbumes, agregar tracks, comentar, y gestionar sus colecciones personales.

    La app implementa arquitectura MVVM (Model-View-ViewModel) siguiendo principios de Clean Architecture, con capas claramente separadas: UI (Compose), ViewModels (StateFlow), y Model (Repositories + Retrofit). Se conecta al backend BackVynils API para obtener datos de álbumes, músicos y  coleccionistas en formato JSON
## 1.1 Funcionalidades core (iteración 1)
### Alcance confirmado por planificación: HU01 y HU03.

### 1.1.1. HU01 – Consultar catálogo de álbumes
  - Consumir endpoint de álbumes.
  - Renderizar lista (imagen, nombre, artista/año si aplica).
  - Soportar scroll/recarga.
  - Manejo de estados: cargando / vacío / error de red.

### 1.1.2. HU03 – Consultar listado de artistas
  - Consumir endpoint de artistas.
  - Renderizar lista (foto/nombre).
  - Soportar scroll/recarga.
  - Manejo de estados: cargando / vacío / error de red.

## 1.2 Arquitectura
### 1.2.1. Modelo de Contexto
### 1.2.2. Modelo de Datos
### 1.2.3. Modelo de Componentes
<img width="1871" height="550" alt="m_comp_it1" src="https://github.com/user-attachments/assets/a699024f-b99e-467b-9e00-96b45d29b249" />

### 1.2.4. Modelo de Dominio

# 2. Contexto de la Estrategia de Pruebas
### 2.1. Objetivos:

|Objetivo N°|Desccripción|
|--|--|
|O1|Asegurar que las historias priorizadas de la iteración 1 cumplen criterios de aceptación funcionales con ≥ 95% de pasos exitosos en pruebas E2E manuales|
|O2|Automatizar al menos 1 caso crítico por historia con Espresso, ejecutándose en un emulador/API 21 y un dispositivo físico/API más reciente.|
|O3|Contener defectos de regresión: cero bloqueantes y ≤2 defectos Mayor abiertos al cierre del sprint.|
|O4|Evidenciar en el repositorio una pila de pruebas coherente (piramide: 60% unitarias, 25% integración, 15% E2E) y un README reproducible para correrlas local/CI.|
|O5|Reportar resultados y lecciones en la Wiki (inventario de pruebas manuales, reportes de instrumentación Espresso, issues de defectos y acta de retrospectiva).|

### 2.2 Duracion de la iteración de Pruebas
- D1–D2: Afinar historias, riesgos y datos de prueba.

- D3–D6: Diseño/ejecución de pruebas manuales + unitarias.

- D7–D10: Automatización Espresso + pruebas de integración.

- D11–D12: Consolidar evidencias, cierre de issues y release tag.
### 2.3 Presupuesto de Pruebas
#### Recursos humanos (equipo Vinilos – Iteración 1)
> Disponibilidad declarada: **6 h/semana para pruebas** + **6 h/semana para capacitación/planificación** por integrante. Los roles se asignan para cumplir la rúbrica (participación del equipo, GitFlow, evidencia de reuniones) y los entregables del sprint.

- Daniel R. Ulloa O. –  Facilitador Agile / Mobile Developer / ingeniero de Automatización. 8+ años en Agile.
- David Cruz – Tech Lead / Mobile Developer / ingeniero de Automatización, 15+ años dev.
- Nicolás G. Infante R. – backend developer / Mobile Developer / ingeniero de Automatización., 4+ años dev.
- Frans Taboada – Tech Lead / Mobile Developer / ingeniero de Automatización

#### Recursos computacionales
Con respecto a los recursos computacionales usaremos las máquinas personales de cada miembro del equipo 
automatizador. Por lo que no se hará una inversión económica en la adquisición de equipos o máquinas para realizar 
pruebas. En este momento contamos con las siguientes máquinas.
- PC. Windows 11 PRO, Inter Core Ultra 9 2.50 GHz, 32 RAM. 64bits. 
- PC. Windows 11 PRO, Intel Core I7 2.3GHz, 40 GB RAM. 64 bits
- PC. Windows 10 PRO, AMD Ryzen 5 3600, 16 RAM, 64bits
- PC. Windows 11 Enterprise, 12th Gen Intel(R) Core(TM) i7-1270P 2.20 GHz, 32 GB RAM, 64 bits

Cada equipo debera tener instalado: 
- **Android Lollipop (API 21) o superior**:  
  - **Obligatorio**: **Emulador API 21 (Lollipop)** para cumplir el requerimiento del documento.  
  - **Recomendado**: **AVD/API 33 o 34** y, si es posible, **1 dispositivo físico** Android 8+ para evidenciar compatibilidad.  
- Android Studio (última versión), Gradle wrapper.  
- Repositorio con GitFlow; CI opcional (GitHub Actions) para `assembleDebug`, `testDebugUnitTest`, `connectedDebugAndroidTest`.  
- Almacenamiento de artefactos para **APK release** etiquetado.

### 2.4 TNT (Técnicas, Niveles y Tipos)
| Nivel | Tipo | Técnica | Historias/Áreas | Objetivo |
|---|---|---|---|---|
| **Unidad** | Funcional | *Classic unit tests* (JUnit, corutinas, ViewModel) | ViewModels HU01/HU03, Mappers | O4 |
| **Integración** | Contrato/Servicio | **MockWebServer** para API, fakes de Repository | Repository + Service Adapter (álbumes, artistas) | O2, O4 |
| **Sistema/UI** | E2E funcional | **Espresso** + *IdlingResources* + Page Object | Flujos de lista de álbumes y lista de artistas | O1, O2 |
| **No funcional** | Usabilidad básica | Heurísticas, checklist UI | Consistencia visual de listas y estados | O1 |
| **Regresión** | Funcional | Suite de humo (smoke) | Arranque app y navegación a cada lista | O3 |

### 2.5 Distribución de esfuerzo (pirámide + mini‑plan)
- 60% unidad, 25% integración, 15% E2E/UI.
- Plan resumido:
  - Diseño/actualización de casos manuales (1 día).
  - Unitarias/Integración por historia al construir la funcionalidad (flujo continuo).
  - Automatización Espresso de casos críticos (2–3 días acumulados).
  - Ejecución cruzada (emulador + 1 físico) y consolidación de evidencias (1 día).


## 3) Artefactos de Pruebas (entregables)
1. Inventario de pruebas E2E manuales (tabla en Wiki) para HU01 y HU03.
2. Casos automatizados Espresso (suites Smoke + HU01 + HU03) con reporte.
3. Pruebas unitarias (ViewModel y mappers de ambas HU) y de integración (Repository + MockWebServer) con cobertura básica.
4. Datos de prueba (*fixtures*): `albums_list.json`, `artists_list.json`, `empty_list.json`, `error_500.json`.
5. Reporte de defectos (issues con plantilla y severidad) y evidencia en screenshots.
6. APK listo para instalar (tag **release** en `main`).
7. README con pasos para AVD API 21 y 33/34 y ejecución de suites.

## 4. Diseño
### 4.1. Protitopo
## -->[Link al Prototipo en Figma](https://www.figma.com/design/yzCLyTvHnWCQbdrf6LGhtH/Vinilos?node-id=7-1827&t=bngfYY70R2j1EHYr-1)<--

https://github.com/user-attachments/assets/b4e55fab-200c-4fee-bd4e-de5b95a90aa7

## 5. Seguimiento

### 5.1. Planeación y Reunión 1

https://github.com/user-attachments/assets/8f9cc6b4-96af-4440-8b35-e72cae3163f0

### 5.2. Reunión 2

## 6. Retrospectiva