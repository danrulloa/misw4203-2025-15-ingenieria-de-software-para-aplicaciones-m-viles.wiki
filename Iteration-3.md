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
<img width="1517" height="963" alt="ZPHDJjn048NtVOeAAr0oU94TYmW7a4840vfXMB4fsiLGed-i_Z51KQJS8KV94NAJd2HTziJ211IaMNYglrT-hxhR-p5XIDaQbJWPWbFVaF7G41nub-XByl3x-m-esnOksR7nIhrfw8OTmV71sNorE87RbDguLrK1xtVNd6xpTOuKjCXTsjNULYcts8JtLMlGoRjcN5PdDuMOnJPmebXPZ8c2KgYJ3x2A6GDxm0WvIZcGJkZM" src="https://github.com/user-attachments/assets/44564ced-f270-41a4-887a-5a36e8efd255" />

### Modelo de Datos
<img width="1107" height="1243" alt="nLR1ZY8t4BttLvIuB2I2kQycaqKDKaY0HipidkRYTjSmLhhjbkqcMi58-O6SyWLxp25VmP_aIr90OxSN6Ys7A1nMwsVNytlbgfh-O2pJjYhoo0gR8ynKXhc23674h3Bmp-z_mh0iuPEGWl3kw2any3qibIfwKVGEVg0Vp9BHU9h0Cabcq8s7yKzZc2RnSDexR4SHIYB_39rXdbR5-BZe7YWwm0mSu2Li8e3lG6Jm7gPAhk3-" src="https://github.com/user-attachments/assets/841de05f-23d0-4560-ab02-8fc25388bf99" />

### Modelo de Componentes
<img width="1978" height="1459" alt="fLRDJkCm4BxxAKQzb3qWxeX5f0qIaUYFMefMOZcuYK4MQHpPBeX5bVOTzZdsj8_0c-oJREpKISO9GUhsb7xVvvblHfDnBfIcKcytAT5Sfmmc8c6fW8J1M6noaR5CCmL_V_w28CyXo18fU0AtFEEf86G8Nm_v5UV6i-dDvRUR6SmNqNGSpOFhWuCH6ciXOR1IMogv601Li59C4f8LnS0Wv2eNYcl-B5m1LXEoPnupU2C0TnFA" src="https://github.com/user-attachments/assets/edf758c8-863c-4773-aa30-8023f6b1450a" />

### Modelo de Dominio
<img width="887" height="1339" alt="lLHTQjj047xVKonwARGuq5VHEX6AeGB5CP6RKiZBMXexI_T7NQrIIWdq3Zr5pz6Rz2ILfLt90vlOK8YUD3FVp7ppCtlHM6PiAmMnt0gWLxe2eMa5z59BhhYcVt_-eabTqzjE4fgGL_JzqrzdJVEaM1HqTPCjqsoLv8lYY0if1MiQceXDA-aFGkaRogkOvbhjUa4n2J4jhE5EKUe7C1-DyChpNcj006lWajaEVRtTDc3t_sik" src="https://github.com/user-attachments/assets/50568a31-87fc-4642-8949-c7ee708e734a" />


## Diseño
### Protitopo
## -->[Link al Prototipo en Figma](https://www.figma.com/design/yzCLyTvHnWCQbdrf6LGhtH/Vinilos?node-id=7-1827&t=bngfYY70R2j1EHYr-1)<--

https://github.com/user-attachments/assets/b4e55fab-200c-4fee-bd4e-de5b95a90aa7

## Micro Optimizaciones
En la iteración 2 habíamos quedado con un reporte de 9 codesmells. Actualmente con los nuevos desarrollos realizados durante la iteración 3, se evidenciaron nuevos, dándonos un total de 18, de los cuales 10 fueron resueltos, quedando con un total de 8. 
Las micro-optimizaciones se basaron en remover imports sin usar, mejorar el código y eliminación de variables que tampoco estaban siendo usadas.
Evidencias: 

- iteracion 2: 

<img width="1084" height="712" alt="image" src="https://github.com/user-attachments/assets/13660b43-14ea-4f0e-8944-4ae0f3ea7cd6" />

- iteracion 3 (codeSmells sin resolver):  

<img width="1192" height="630" alt="image" src="https://github.com/user-attachments/assets/c09b53a5-3891-4d41-b648-561334f44f1d" />

Solucion: 
- musicianApi.kt: 

<img width="1012" height="118" alt="image" src="https://github.com/user-attachments/assets/8877e28d-64e1-4e5e-b08b-769d32db2b88" />

<img width="750" height="603" alt="image" src="https://github.com/user-attachments/assets/7f10372d-e67c-4b1a-9427-844c45cd76b6" />

<img width="793" height="630" alt="image" src="https://github.com/user-attachments/assets/227f51a9-b02e-4358-ad4a-b55ada4f311d" />

- CollectorDto.kt:

<img width="1004" height="102" alt="image" src="https://github.com/user-attachments/assets/d290fc1d-2729-41b8-9659-b0d48bea4f65" />

<img width="607" height="541" alt="image" src="https://github.com/user-attachments/assets/653dc9c8-0768-4bc5-924f-8aa3287ad9ab" />

<img width="660" height="587" alt="image" src="https://github.com/user-attachments/assets/e6db03e0-05c0-4481-96c9-3043c4dbc47e" />

- viewModel.kt:

<img width="1023" height="104" alt="image" src="https://github.com/user-attachments/assets/0c805bd9-326c-433d-b514-d758b3b9cbfd" />

<img width="778" height="502" alt="image" src="https://github.com/user-attachments/assets/e94e9cef-52b7-4235-ba0e-b024fd5e1893" />

<img width="776" height="398" alt="image" src="https://github.com/user-attachments/assets/dee4a64e-3e27-4cb2-8d9e-cab9396adb62" />

- collectorDetailScreen.kt: 

<img width="1014" height="105" alt="image" src="https://github.com/user-attachments/assets/3c996911-ccfc-4f40-981d-2eb17e5f7f0b" />

<img width="879" height="720" alt="image" src="https://github.com/user-attachments/assets/886fe3e5-fd96-42d5-8651-864fc5bb17b2" />

<img width="777" height="745" alt="image" src="https://github.com/user-attachments/assets/d72cf058-01ff-46e6-9e5d-2b742f3bfd76" />

- MusicianScreen.kt:

<img width="998" height="114" alt="image" src="https://github.com/user-attachments/assets/2505ef0c-9b35-466c-8408-1c8326c049c7" />

<img width="1137" height="727" alt="image" src="https://github.com/user-attachments/assets/9c88bdb1-4495-4477-a32c-4b9eec8efb00" />

<img width="1149" height="736" alt="image" src="https://github.com/user-attachments/assets/675203f6-b887-429e-892a-87b965405bdc" />

- data_extraction_rules.xml:

<img width="1005" height="104" alt="image" src="https://github.com/user-attachments/assets/94d13f5d-535c-4178-bcf6-82a6bfc2df33" />

<img width="752" height="515" alt="image" src="https://github.com/user-attachments/assets/ae00e64f-7601-4693-bfa1-4cb1c1df6fc2" />

<img width="816" height="553" alt="image" src="https://github.com/user-attachments/assets/8f548379-6ce7-49dc-b6b3-b7d8a172131e" />

- color.xml:

<img width="1180" height="517" alt="image" src="https://github.com/user-attachments/assets/1ba835c4-ae2c-44d4-a997-e66db80cbb6c" />

<img width="613" height="437" alt="image" src="https://github.com/user-attachments/assets/25f21d02-6e7e-4938-9e8e-0bb3cf777f80" />

<img width="513" height="384" alt="image" src="https://github.com/user-attachments/assets/06c38063-b6ba-44c5-a291-f731ebd56725" />


- Reporte iteración 3 (codesmells solucionados):

<img width="1358" height="867" alt="image" src="https://github.com/user-attachments/assets/9acb79d4-6df5-4813-8bb1-dcea69303fb9" />


## Análisis de Desempeño

## 1. Objetivo del Perfilamiento

Evaluar el rendimiento de la aplicación Vinilos en tres dispositivos Android (Pixel 2, Pixel 8a y Pixel 9 Pro XL), midiendo consumo de CPU, memoria, actividad de hilos y fluidez de renderizado mientras se recorre el flujo completo de uso de la aplicación (navegación por listas de álbumes, detalle, coleccionistas y músicos).

---

## 2. Procedimiento

1. Se utilizó el **Profiler de Android Studio (Electric Eel / Hedgehog)** para capturar telemetría en tiempo real.  
2. Se seleccionó la herramienta **View Live Telemetry**, adecuada para medir CPU, memoria, threads y actividad de renderizado durante la ejecución.  
3. La captura se inició con la opción **Now (attach to selected process)**, permitiendo monitorear el proceso en ejecución sin reiniciar la aplicación.  
4. Se recorrió el flujo completo de uso de la aplicación, incluyendo:  
   - Inicio de la aplicación  
   - Navegación por **álbumes** (lista y detalle)  
   - Navegación por **coleccionistas**  
   - Navegación por **músicos**  
   - Interacciones básicas dentro de cada módulo  
5. Durante la ejecución se registraron los gráficos de:  
   - **CPU**  
   - **Hilos (Threads)**  
   - **Memoria** (Java/Kotlin, Native, Code, Graphics y Others)  
   - **Actividad del RenderThread** y recomposición de UI en Jetpack Compose  
6. Finalmente, se compararon los resultados obtenidos entre los tres dispositivos, manteniendo condiciones similares de flujo y duración.

---

# 3. Perfilamiento por Dispositivo

---

## 3.1 Pixel 2 – Resultados
<img width="1437" height="501" alt="pixel2" src="https://github.com/user-attachments/assets/145b8ee6-ee65-4da9-ba14-01ef2cd5ef7d" />

### CPU
- CPU promedio: **1% – 3%**  
- Picos moderados durante la carga inicial.  
- Threads activos: **~68**

### Memoria
- Uso total: **150–165 MB**  
- GC visible alrededor del minuto 5.  
- No se observa crecimiento progresivo → **sin leaks**.

### Renderizado
- RenderThread tuvo actividad intermitente normal.  
- UI fluida con pequeñas recomposiciones iniciales.

### Conclusión Pixel 2
El dispositivo maneja adecuadamente la carga, aunque se notan más picos de CPU y GC por su hardware limitado. El flujo sigue siendo estable y usable.

---

## 3.2 Pixel 8a – Resultados
<img width="1437" height="575" alt="pixel8a" src="https://github.com/user-attachments/assets/06bb8fa4-5d7e-4a99-b122-121d54d568bb" />

### CPU
- CPU promedio: **0% – 3%**  
- Picos muy pequeños.  
- Threads: **~65**

### Memoria
- Total aproximado: **149 MB**  
- GC casi imperceptible.  
- Estabilidad sólida → sin incrementos de memoria.

### Renderizado
- Composición fluida y sin bloqueos.  
- Mejor respuesta que Pixel 2 por hardware moderno.

### Conclusión Pixel 8a
Excelente rendimiento. La app usa muy pocos recursos y mantiene completa estabilidad.

---

## 3.3 Pixel 9 Pro XL – Resultados
<img width="1437" height="625" alt="pixel9proXL" src="https://github.com/user-attachments/assets/32236411-c027-40a5-bebe-81f549513645" />


### CPU
- CPU promedio: **0% – 2%**  
- Picos mínimos, los más bajos entre los dispositivos.  
- Threads: **65–72**

### Memoria
- Total aproximado: **148 MB**  
- Distribución estable entre Java, Native y Code.  
- Sin indicios de fugas.

### Renderizado
- RenderThread casi sin carga visible.  
- La UI es instantánea.

### Conclusión Pixel 9 Pro XL
Es el mejor rendimiento general: mínima CPU, memoria estable y renderizado perfecto.

---

# 4. Comparación Global entre Dispositivos

| Métrica | Pixel 2 | Pixel 8a | Pixel 9 Pro XL |
|--------|---------|-----------|----------------|
| **CPU Promedio** | 1–3% | 0–3% | **0–2%** |
| **Picos de CPU** | Moderados | Bajos | Muy bajos |
| **Memoria Total** | 150–165 MB | ~149 MB | ~148 MB |
| **GC Visible** | Sí | Casi no | No |
| **Hilos Activos** | ~68 | ~65 | ~65–72 |
| **Fluidez UI** | Buena | Muy buena | Excelente |

---

# 5. Conclusiones Generales

- La aplicación *Vinilos* es eficiente y estable en los tres dispositivos.
- No se detectaron **fugas de memoria** ni bloqueos del RenderThread.
- El flujo “Listar álbumes” mantiene un consumo mínimo de CPU y un uso constante de memoria.
- El rendimiento escala correctamente según el hardware:
  - **Pixel 2:** estable y usable en gama baja/media.  
  - **Pixel 8a:** ejecución óptima y fluida.  
  - **Pixel 9 Pro XL:** rendimiento sobresaliente.

En términos de desempeño, la aplicación está bien optimizada y apta para funcionar en dispositivos variados, incluyendo hardware antiguo.

## Reporte de Accesibilidad

### Análisi estático de Código

A continuación encontrará los code smells detectados con el análisis estático de código usando sonar:

<img width="947" height="730" alt="image (1)" src="https://github.com/user-attachments/assets/78c3a314-ffbf-4c58-b12a-4f27bffc38a8" />


### Uso de Test de accesibilidad de Google

<img width="240" height="535" alt="Screenshot_20251124-073946" src="https://github.com/user-attachments/assets/9117429d-ec75-4ef7-a1cb-0bec9ed58000" />

Esta imagen es solo un hallazgo de los mutiples encontrados con la herramienta, si quiere hacer la revisión de todo el reporte por favor descarguelo de la siguiente ubicación: [ReporteAccesibilidad.pdf](https://github.com/user-attachments/files/23726542/ReporteAccesibilidad.pdf)

### Uso del lector de pantalla para encontrar errores

https://github.com/user-attachments/assets/08d5cca2-d4d9-42ee-b1e8-2facfb19cca5

Esta es una pequeña grabación y muestra pero para ver el video completo, lo invitamos a acceder a la siguiente ubicación: [Reporte del lector de pantalla](https://uniandes-my.sharepoint.com/:v:/g/personal/d_ulloa_uniandes_edu_co/IQBUpRTLFwt-S7N6kAok2pRcAVp1PDVV02DqZk2tGCM7OPg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=bMY5rP)

### Defectos reportados

* https://github.com/danrulloa/misw4203-2025-15-ingenieria-de-software-para-aplicaciones-m-viles/issues/140
* https://github.com/danrulloa/misw4203-2025-15-ingenieria-de-software-para-aplicaciones-m-viles/issues/141
* https://github.com/danrulloa/misw4203-2025-15-ingenieria-de-software-para-aplicaciones-m-viles/issues/142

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

https://github.com/user-attachments/assets/f7921edc-d6c4-4d66-b995-08196852c5c0


## Retrospectiva

https://github.com/user-attachments/assets/3812ab2e-20fe-491f-bfcc-0546b088841b

