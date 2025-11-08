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

### _**-->PARA VER MEJOR LOS DIAGRAMAS ES MEJOR ABRIR EN PESTAÑA NUEVA<--**_

### 1.2.1. Modelo de Contexto
<img width="610" height="260" alt="contexto" src="https://github.com/user-attachments/assets/4dbf4897-e4f6-4640-a7ba-44db502d982a" />

### 1.2.2. Modelo de Datos
<img width="1575" height="617" alt="image" src="https://github.com/user-attachments/assets/c7220f82-d55c-428b-9eb7-a216655719d5" />

### 1.2.3. Modelo de Componentes
<img width="1200" height="650" alt="m_comp_it1" src="https://github.com/user-attachments/assets/a699024f-b99e-467b-9e00-96b45d29b249" />

### 1.2.4. Modelo de Dominio
<img width="380" height="311" alt="image" src="https://github.com/user-attachments/assets/93f26388-28f2-4bbc-bda1-0eab00ffd0ee" />

### 1.2.5. Modelo de Clases
<img width="1900" height="700" alt="image" src="https://github.com/user-attachments/assets/7750407e-9212-4de0-a8ea-82ce69e078b6" />

### 1.2.6. Diagrama de Paquetes
<img width="1750" height="700" alt="image" src="https://github.com/user-attachments/assets/071c473c-9d02-4e3d-a626-693e2e7f22e3" />


# 2. Contexto de la Estrategia de Pruebas
### 2.1. Objetivos:

|Objetivo N°|Desccripción|
|--|--|
|O1|Asegurar que las historias priorizadas de la iteración 1 cumplen criterios de aceptación funcionales con ≥ 95% de pasos exitosos en pruebas E2E manuales|
|O2|Automatizar al menos 1 caso crítico por historia con Jetpack Compose testing API, ejecutándose en un emulador/API 36 y un dispositivo físico/API más reciente.|
|O3|Contener defectos de regresión: cero bloqueantes y ≤2 defectos Mayor abiertos al cierre del sprint.|
|O4|Evidenciar en el repositorio una pila de pruebas coherente (piramide: 60% unitarias, 20% manuales, 20% E2E)|
|O5|Reportar resultados y lecciones en la Wiki (inventario de pruebas manuales, reportes de instrumentación Jetpack Compose testing API, issues de defectos y acta de retrospectiva).|

### 2.2 Duracion de la iteración de Pruebas
- D1–D2: Afinar historias, riesgos y datos de prueba.

- D3–D6: Diseño/ejecución de pruebas manuales + unitarias.

- D7–D10: Automatización Jetpack Compose testing API.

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
- **Recomendado**: **AVD/API 35 o 36** y, si es posible, **1 dispositivo físico** Android 15+ para evidenciar compatibilidad.  
- Android Studio (última versión), Gradle wrapper.  
- Repositorio con GitFlow; CI opcional (GitHub Actions) para `assembleDebug`, `testDebugUnitTest`, `connectedDebugAndroidTest`.  
- Almacenamiento de artefactos para **APK release** etiquetado.

### 2.4 TNT (Técnicas, Niveles y Tipos)
| Nivel | Tipo | Técnica | Historias/Áreas | Objetivo |
|---|---|---|---|---|
| Sistema/UI | E2E manual | Casos de prueba paso a paso (precondiciones, datos, oráculo, evidencia) | HU01 catálogo de álbumes, HU03 lista de artistas | O1 |
| Sistema/UI | E2E automatizada | Jetpack Compose testing API (Page Object + IdlingResources) con MockWebServer y fixtures deterministas | Flujo lista de álbumes y lista de artistas | O2, O3 |

### 2.5 Distribución de esfuerzo (pirámide + mini‑plan)
- 60% unidad, 20% manuales, 20% E2E.
- Plan resumido:
  - Diseño/actualización de casos manuales (1 día).
  - Unitarias por historia al construir la funcionalidad (flujo continuo).
  - Automatización Jetpack Compose testing API de casos críticos (2–3 días acumulados).
  - Ejecución cruzada (emulador + 1 físico) y consolidación de evidencias (1 día).


## 3) Artefactos de Pruebas (entregables)
1. Inventario de pruebas E2E manuales para HU01 y HU03.

| ID           | HU   | Prioridad | Precondiciones                 | Datos de prueba        | Pasos (resumen)                                  | Resultado esperado                                        | Evidencia (link) | Estado | Responsable |
|--------------|------|-----------|--------------------------------|------------------------|--------------------------------------------------|-----------------------------------------------------------|------------------|--------|-------------|
| E2E-HU01-01  | HU01 | Alta      | App instalada                  | —                      | Abrir app → esperar carga                        | Se lista ≥1 álbum con imagen y texto                      | [Video](https://github.com/user-attachments/assets/84d83f8b-1f2a-4f06-9fb5-233b5a4fa2be)    | Completada  | David Cruz |
| E2E-HU01-02  | HU01 | Media     | E2E-HU01-01 OK                 | —                      | Hacer scroll                                     | Aparecen más álbumes sin errores                          | [Video](https://github.com/user-attachments/assets/84d83f8b-1f2a-4f06-9fb5-233b5a4fa2be)   | Completada  | David Cruz      |
| E2E-HU03-01  | HU03 | Alta      | App instalada                  | —                      | Ir a **Artistas**                                | Lista de artistas visible (nombre/foto si aplica)         | [Video](https://github.com/user-attachments/assets/4c7bc557-3dc1-4eb3-9994-eb8f5d697bdc)   | Compeltada  | Nicolas Infante|
| E2E-HU03-02  | HU03 | Media     | E2E-HU03-01 OK                 | —                      | Hacer scroll                                     | Aparecen más artistas correctamente                       | [Video](https://github.com/user-attachments/assets/4c7bc557-3dc1-4eb3-9994-eb8f5d697bdc)   | Completada | Nicolas Infante|


2. Casos automatizados Jetpack Compose testing API (HU01 + HU03) con reporte.

| ID        | HU   | Page Objects                                                 | Dispositivo/AVD           | Framework | Evidencia (reporte)                      |
|-----------|------|--------------------------------------------------------------|---------------------------|-----------|------------------------------------------|
| E2E-HU01-01| HU01 | Navegación hasta la sección y verificar los datos  | AVD API 36 | Jetpack Compose testing API |[E2E Evidencia](https://github.com/user-attachments/assets/8a6577dd-21d3-4e78-8e23-9a300582dcdb)|
| E2E-HU01-01| HU01 | Navegación hasta la sección y verificar los datos  | AVD API 21 | Jetpack Compose testing API |[E2E Evidencia](https://github.com/user-attachments/assets/f4adb902-399e-46a0-aa9d-1d6f39253c25)|
| E2E-HU03-01| HU03 | Navegación hasta la sección y verificar los datos  | AVD API 36 | Jetpack Compose testing API |[E2E Evidencia](https://github.com/user-attachments/assets/8a6577dd-21d3-4e78-8e23-9a300582dcdb) |
| E2E-HU03-01| HU03 | Navegación hasta la sección y verificar los datos  | AVD API 21 | Jetpack Compose testing API |[E2E Evidencia](https://github.com/user-attachments/assets/f4adb902-399e-46a0-aa9d-1d6f39253c25) |

3. Reporte de defectos.

En esta iteración solo se reportó 1 solo defecto:
* [ISSUE1](https://github.com/danrulloa/misw4203-2025-15-ingenieria-de-software-para-aplicaciones-m-viles/issues/115)


## 4. Diseño
### 4.1. Protitopo
## -->[Link al Prototipo en Figma](https://www.figma.com/design/yzCLyTvHnWCQbdrf6LGhtH/Vinilos?node-id=7-1827&t=bngfYY70R2j1EHYr-1)<--

https://github.com/user-attachments/assets/b4e55fab-200c-4fee-bd4e-de5b95a90aa7

## 5. Seguimiento

### 5.1. Planeación y Reunión 1

https://github.com/user-attachments/assets/8f9cc6b4-96af-4440-8b35-e72cae3163f0

### 5.2. Reunión 2

https://github.com/user-attachments/assets/89100748-c6dc-4523-9d62-04581b8a17bd

## 6. Retrospectiva

> OJO: Este video unifica la Retrospective de la Iteración 1 y la primera sesión de trabajo de la Iteración 2 o de la semana 5

https://github.com/user-attachments/assets/e666f0c5-4c7a-40da-a260-cefc496c5741

