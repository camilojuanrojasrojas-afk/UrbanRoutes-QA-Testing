# Urban Routes - QA Testing Project 

## 📋 Descripción
Este proyecto consiste en el proceso de aseguramiento de calidad (QA) realizado para la aplicación **Urban Routes**, una plataforma de movilidad urbana. Durante este primer sprint, el enfoque principal fue validar la funcionalidad del mapa, la configuración de rutas (campos "Desde" y "Hasta") y la interfaz de usuario general para garantizar una experiencia de usuario fluida y sin errores críticos.

## 🛠️ Herramientas Utilizadas
* **Gestión de Pruebas:** Excel / CSV (Exportado para documentación).
* **Reporte de Errores:** Jira (Simulado en la estructura del informe).
* **Entorno de Pruebas:** Web / Google Chrome.
* **Metodología:** Pruebas de caja negra (Black Box Testing).

## 🗂️ Contenido del Repositorio
* `Casos de prueba.csv`: Contiene 24 casos de prueba detallados que cubren desde el desplazamiento del mapa y zoom, hasta la activación del modo Street View y la interacción con logotipos.
* `Informes de errores.csv`: Listado de bugs encontrados, clasificados por severidad (Crítico, Menor, Trivial), incluyendo pasos de reproducción y resultados esperados vs. actuales.

## 🧪 Cobertura de Pruebas
Se realizaron pruebas en las siguientes áreas clave:
1.  **Interactividad del Mapa:** Zoom (+/-), desplazamiento y visualización de objetos.
2.  **Búsqueda y Direcciones:** Validación de los campos de entrada, eliminación de direcciones y precisión del pin en el mapa.
3.  **Funcionalidades Especiales:** Activación y navegación en modo Street View (360°).
4.  **UI/UX:** Verificación de logotipos, leyendas de áreas y comportamiento de la interfaz al interactuar con elementos estáticos.

## 🐛 Hallazgos Relevantes (Bugs)
Se reportaron varios errores, destacando:
* **Críticos:** Fallos en el zoom automático al introducir direcciones y errores en la limpieza de campos (X) que no eliminaban las marcas en el mapa.
* **Menores/Triviales:** Falta de interacción en el logotipo de la aplicación y posibilidad de interactuar con encabezados de mapa que deberían ser estáticos.

## 🚀 Cómo revisar este proyecto
1.  Puedes consultar la carpeta `tests` para ver la lógica detrás de los **Casos de Prueba**.
2.  Revisa el archivo de **Informes de Errores** para entender el análisis de severidad y prioridad aplicado.
