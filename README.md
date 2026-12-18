# ATE2-BajaAlert

Actualmente las inundaciones repentinas y el aumento de accidentes viales en Baja California provocados por un drenaje pluvial insuficiente ante lluvias intensas de corta duración.
La falta de monitoreo en tiempo real impide advertir a las personas sobre qué zonas y vialidades pueden colapsar por el agua. Debido a que instalar y mantener sensores físicos en cada calle resulta poco práctico, costoso y complejo de implementar de manera eficiente, en este proyecto aprovecharemos los reportes que los propios ciudadanos publican durante las lluvias, convirtiendo esos datos dispersos en una solución de monitoreo inmediata y sin necesidad de instalar hardware en las calles, creando **BajaAlert**.

**Para analizar estos datos nos apoyamos en cuatro tecnologías:**
 * Procesamiento de Lenguaje Natural (NLP): Para interpretar publicaciones informales y extraer calles y niveles de riesgo.
 * Sistemas de Información Geográfica (GIS): Para ubicar los incidentes en un mapa y calcular rutas alternas.
 * Mapas de calor (Heat Maps): Basados en densidad espacial para visualizar las zonas más críticas.

**Funciones principales:**
 * Registro e inicio de sesión, con consulta del mapa sin tener registrada una cuenta.
 * Reporte ciudadano con lenguaje natural con ubicación GPS y foto opcional.
 * Interpretación automática con IA del reporte (como nivel de inundación o tipo de riesgo).
 * Mapa de calor de riesgo en tiempo real de los puntos críticos de la ciudad.
 * Ruteo preventivo que evita zonas de alto riesgo
 * Validación y nivel de confianza de los reportes, donde por medio de los incidentes reportados se verifica si es cierto o no y se confirma.
 * Panel para las autoridades con puntos críticos, gestión de reportes y estadísticas.

**Stack tecnológico**

React + Vite + Tailwind (PWA) · Leaflet · Python + FastAPI ·
PostgreSQL + PostGIS · Supabase Auth · API de modelo de lenguaje ·
Nominatim · OpenRouteService · Open-Meteo · Figma · GitHub

**Arquitectura del sistema**

Arquitectura cliente-servidor en capas: PWA (React) → API REST (FastAPI)
→ base de datos geoespacial y servicios externos (IA, geocodificación,
ruteo, clima). ser con java

**Integrantes**
- Lara Duran Rogelio - @rogelioLD06
- Ramirez Delgado Axel Andres - @elkidd7
- Reyes Ramirez Abril Alin - @abrey97

**Enlace al prototipo de alta fidelidad**
https://www.figma.com/design/k2RQ5QuPTdYVYHv8sj6mCx/Untitled?node-id=0-1&t=HAOnybDTbhl2BLOD-1 

