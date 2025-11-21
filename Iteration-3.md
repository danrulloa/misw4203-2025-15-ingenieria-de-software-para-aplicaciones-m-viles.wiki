## Checklist Iteración
- [ ] APK Listo para Instalar
- [ ] 8 HUs Implementadas
  - [ ] HU01 - Consultar catálogo de álbumes|Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan
  - [ ] HU03 - Consultar el listado de artistas|Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan
  - [ ] HU02 - Consultar la información detallada de un álbum|Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él
  - [ ] HU04 - Consultar la información detallada de un artista|Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él
  - [ ] HU05 - Consultar listado de coleccionistas|Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese
  - [ ] HU06 - Consultar la información detallada de coleccionista|Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales
  - [ ] HU09 - Comentar un álbum|Como coleccionista quiero comentar un álbum para dar a conocer mi opinión
  - [ ] HU15 - Agregar un álbum a un artista|Como coleccionista quiero agregar un álbum a un artista para actualizar su información
  - [ ] Diseño Arquitectónico
  - [ ] Estrategia de Pruebas  
  - Artefactos de Pruebas
    - [ ] Inventario
    - [ ] Script
    - [ ] Casos de Prueba en Espresso
    - [ ] Revisión de Accesibilidad
    - [ ] Reportes de Defectos
    - [ ] Análisis de desempeño
  - [ ] Código de la app con las historias de usuario seleccionadas por el equipo para la itertación
- [ ] Retrospectiva
## Estrategia de Pruebas

### Aplicación Bajo Pruebas
- **Nombre de la Aplicación:** Vinilos
- **Versión:** Iteración 3.0.0
- **Descripción:**
    Vinilos es una aplicación móvil Android para la gestión y consulta de catálogos de música en formato vinilo. En esta tercera iteración, se completa el MVP con funcionalidades avanzadas de interacción (comentarios, asociación de álbumes a artistas) y se refuerza la calidad con una estrategia de pruebas integral.

---

### 1. Contexto de la Estrategia de Pruebas

#### 1.1. Objetivos de Pruebas
| Objetivo N° | Descripción |
|---|---|
| **O1** | Asegurar la funcionalidad correcta de las 8 Historias de Usuario del MVP mediante pruebas E2E manuales y automatizadas. |
| **O2** | Garantizar la compatibilidad de la aplicación desde Android 5.0 (Lollipop, API 21) en adelante. |
| **O3** | Validar la accesibilidad de la aplicación cumpliendo con los estándares básicos (tamaño de toque, contraste, etiquetas) verificados con Accessibility Scanner. |
| **O4** | Analizar y optimizar el desempeño de la aplicación (CPU, Memoria, Red) en los flujos críticos de las 8 HUs. |
| **O5** | Detectar fallos no previstos y validar la experiencia de usuario mediante pruebas exploratorias. |
| **O6** | Mantener una pirámide de pruebas saludable: Unitarias (Lógica), Integración (Datos) y E2E (UI). |

#### 1.2. Duración y Presupuesto
- **Duración:** 2 semanas (Iteración 3).
- **Recursos Humanos:** 4 desarrolladores/QA (2h/semana dedicadas a pruebas).
- **Recursos Computacionales:**
    - Emuladores Android API 21 (Lollipop) a API 36.
    - Dispositivos físicos disponibles del equipo.
    - Herramientas: Android Studio, Profiler, Accessibility Scanner, JUnit, Compose UI Test.

#### 1.3. TNT (Técnicas, Niveles y Tipos)
| Nivel | Tipo | Técnica | Herramienta | Objetivo |
|---|---|---|---|---|
| **Unitarias** | Caja Blanca | Pruebas de Lógica | JUnit 4 + MockK | Validar ViewModels y Repositories aislados. |
| **Integración** | Caja Gris | Pruebas de Componentes | MockWebServer | Validar comunicación con API y parsing de datos. |
| **Sistema (E2E)** | Caja Negra | Pruebas de UI Automatizadas | Compose UI Test | Validar flujos completos (Happy Paths) de las HUs. |
| **Sistema** | Caja Negra | Pruebas Manuales | Ejecución de Escenarios | Validar usabilidad y casos borde. |
| **Sistema** | Exploratoria | Pruebas Exploratorias | Sesiones Ad-hoc | Detectar comportamientos inesperados y validar UX. |
| **No Funcional** | Desempeño | Profiling | Android Profiler | Medir consumo de recursos (Memoria, CPU). |
| **No Funcional** | Accesibilidad | Auditoría Estática/Dinámica | Accessibility Scanner | Garantizar inclusión y usabilidad. |

---

### 2. Alcance: Historias de Usuario del MVP
La estrategia cubre las siguientes 8 Historias de Usuario fundamentales:

1.  **HU01:** Listar Álbumes
2.  **HU02:** Detalle de Álbum
3.  **HU03:** Listar Artistas
4.  **HU04:** Detalle de Artista
5.  **HU05:** Listar Coleccionistas
6.  **HU06:** Detalle de Coleccionista
7.  **HU09:** Comentar Álbum
8.  **HU15:** Agregar Álbum a un Artista

---

### 3. Artefactos de Pruebas

#### 3.1. Escenarios de Prueba Automatizados (E2E)
Los escenarios automatizados cubren los flujos principales de las HUs implementadas. Se ejecutan exitosamente utilizando **Compose UI Test** y **JUnit**.

| ID | HU | Escenario | Herramienta | Estado |
|---|---|---|---|---|
| E2E-HU01 | HU01 | Carga exitosa de lista de álbumes y verificación de elementos. | Compose Test | Implementado |
| E2E-HU02 | HU02 | Navegación a detalle de álbum y verificación de tracks/info. | Compose Test | Implementado |
| E2E-HU03 | HU03 | Carga de lista de artistas y scroll. | Compose Test | Implementado |
| E2E-HU04 | HU04 | Navegación a detalle de artista y verificación de datos. | Compose Test | Implementado |
| E2E-HU05 | HU05 | Carga de lista de coleccionistas. | Compose Test | Implementado |
| E2E-HU06 | HU06 | Navegación a detalle de coleccionista. | Compose Test | Implementado |
| E2E-HU09 | HU09 | Flujo de agregar un comentario a un álbum. | Compose Test | Implementado |
| E2E-HU15 | HU15 | Flujo de asociación de un álbum a un artista. | Compose Test | Implementado |

#### 3.2. Pruebas Manuales y Exploratorias
Se mantiene un inventario de pruebas manuales para validar aspectos visuales y de experiencia de usuario que la automatización no captura fácilmente.

| Tipo | Descripción | Cobertura |
|---|---|---|
| **Manual E2E** | Ejecución paso a paso de los flujos en dispositivos reales. | Todas las HUs. |
| **Exploratoria** | Sesiones de navegación libre buscando inconsistencias, validando UX y probando flujos no contemplados. | Flujos cruzados (ej: ir de Artista a Álbum y volver), navegación entre secciones, rotación de pantalla. |

#### 3.3. Revisión de Accesibilidad
Se utiliza **Accessibility Scanner** en cada pantalla principal.
- **Objetivo:** Identificar contrastes bajos, áreas táctiles pequeñas (<48dp) y falta de etiquetas (contentDescription).
- **Estado:** Se han corregido los hallazgos críticos en las vistas de Listados y Detalles.

#### 3.4. Análisis de Desempeño
Se realiza perfilamiento con **Android Studio Profiler** para cada HU.
- **Métricas Monitoreadas:**
    - **CPU:** Verificar que no haya picos sostenidos que congelen la UI.
    - **Memoria:** Detectar fugas (Memory Leaks) al rotar pantalla o navegar.
    - **Red:** Verificar tamaño de payloads y tiempos de respuesta.
- **Resultado:** La aplicación mantiene un consumo estable y libera recursos correctamente al destruir actividades/fragmentos.

### 4. Compatibilidad y Soporte
- **Soporte Legacy:** La aplicación ha sido verificada para funcionar sin errores desde **Android 5.0 (Lollipop, API 21)**.
- **Consideraciones:** Se han manejado excepciones específicas de SSL/TLS en versiones antiguas (API 21-23) para garantizar la carga de imágenes y conexión a la API.


---
## Arquitectura
### Modelo de Contexto
### Modelo de Datos
### Modelo de Componentes
### Modelo de Dominio

## Diseño
### Protitopo
## -->[Link al Prototipo en Figma](https://www.figma.com/design/yzCLyTvHnWCQbdrf6LGhtH/Vinilos?node-id=7-1827&t=bngfYY70R2j1EHYr-1)<--

https://github.com/user-attachments/assets/b4e55fab-200c-4fee-bd4e-de5b95a90aa7

## Seguimiento

### Reflexión Velocidad Iteración 2

#### Burndown - Burnup
<img width="900" height="604" alt="Burn_down_up_iteration2" src="https://github.com/user-attachments/assets/b9c8f7a8-3fba-4b5b-86ab-303f8b596635" />

Al analizar el comportamiento del Burndown Chart para la Iteración 2, es importante contextualizar los datos visualizados frente a la ejecución real del sprint.

#### Estimaciones y Capacidad
Para esta iteración, decidimos mantener las estimaciones originales sin realizar ajustes. Aunque nuestra capacidad técnica y velocidad de desarrollo mejoraron notablemente, no reflejamos esto reduciendo los tiempos estimados. En su lugar, aprovechamos esta mayor eficiencia para abarcar un alcance más amplio que no estaba inicialmente contemplado en la velocidad base.

Este alcance adicional incluyó:
*   Resolución de *issues* identificados durante el desarrollo.
*   Aumento en los artefactos de la estrategia de pruebas.
*   Implementación de corrutinas para mejor manejo de asincronía.
*   Micro-optimizaciones en el código.

#### Cierre del Sprint
En la gráfica se puede observar que el trabajo restante no llega a cero al final del periodo. Esto no se debe a que el trabajo haya quedado incompleto, sino a un tema administrativo en la actualización de los ítems en la herramienta de gestión. Como discutimos en la Retrospectiva, el sprint se completó satisfactoriamente, cubriendo los objetivos planteados.

#### Proyección para la Iteración 3

Siguiendo la misma línea de pensamiento, para la próxima iteración **no ajustaremos las estimaciones**. Nuestra estrategia será nuevamente utilizar nuestra capacidad mejorada para absorber un incremento en la complejidad y calidad del entregable, en lugar de simplemente hacer "más rápido" lo mismo.

El enfoque estará en:
1.  Implementar la estrategia de pruebas actualizada con mayor cobertura.
2.  Desarrollar más historias de usuario cumpliendo con todo el alcance definido.
3.  Solucionar dos *issues* adicionales ya identificados.

Esta decisión nos permite mantener un ritmo de trabajo sostenible mientras elevamos la calidad técnica y funcional del producto.


### Reunión 1

https://github.com/user-attachments/assets/3e349720-ead8-4fe3-af83-e062f749b8ff


### Reunión 2

## Retrospectiva

https://github.com/user-attachments/assets/3812ab2e-20fe-491f-bfcc-0546b088841b

