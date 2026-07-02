# Generador de Etiquetas

Esta es una aplicación web de una sola página (SPA) desarrollada en HTML, CSS y JavaScript para la automatización, personalización e impresión masiva de etiquetas de productos con códigos de barras para **Mundo de Uñas**. El sistema procesa hojas de cálculo de inventario en formato Excel y renderiza layouts de impresión optimizados en tiempo real.

## Características Principales

- **Carga de Datos mediante Drag & Drop:** Interfaz interactiva para arrastrar y soltar archivos Excel (`.xlsx`, `.xls`) o seleccionarlos manualmente.
- **Tabla de Edición Interactiva:** Permite revisar, buscar, filtrar y modificar los datos importados (como claves de producto, precios y cantidades de etiquetas a imprimir) directamente en la interfaz antes de proceder a la impresión.
- **Códigos de Barras Automatizados:** Generación dinámica y precisa de códigos de barras en formato vectorial SVG a partir de la clave del producto.
- **Sistema Inteligente de Ajuste de Texto:** Detección automática de nombres largos de productos, aplicando reducción de fuente o truncamiento con puntos suspensivos para garantizar que el diseño visual de la etiqueta nunca se rompa.
- **Vista Previa de Impresión y Zoom:** Incluye un modal de inspección individual (zoom al 400%) y una vista previa interactiva completa estructurada por hojas en la pantalla.
- **Optimización Multipage para Impresión Estándar:** Estilos de impresión CSS (`@media print`) configurados específicamente para hojas tamaño **Carta (Letter)** con líneas de corte punteadas (`.7pt dashed`) y un diseño de filas eficiente (alto fijo de 13 mm y ancho dinámico ajustable).

## Tecnologías y Dependencias

El proyecto se ejecuta por completo en el lado del cliente (Client-Side) sin necesidad de un servidor backend o bases de datos locales. Utiliza las siguientes librerías distribuidas mediante redes de entrega de contenido (CDN):

1. **[SheetJS (xlsx.full.min.js)](https://sheetjs.com/):** Para la lectura, análisis y extracción rápida de datos de los archivos Excel cargados.
2. **[JsBarcode (JsBarcode.all.min.js)](https://lindell.me/JsBarcode/):** Para renderizar las claves de los productos en formato de código de barras legible por lectores ópticos.

*Nota: Se requiere una conexión a Internet al abrir el archivo por primera vez para permitir que el navegador descargue las librerías desde sus respectivos servidores CDN.*

## Requisitos del Archivo Excel

Para una carga correcta de datos, asegúrese de que la hoja de cálculo contenga columnas con encabezados claros que representen:
- **Clave:** Código de identificación único del producto (utilizado para crear el código de barras).
- **Nombre/Descripción:** Título del producto que aparecerá en la etiqueta.
- **Precio:** Valor de venta al público.
- **Cantidad (Opcional):** Número de etiquetas a imprimir para dicho ítem (puede modificarse en la interfaz).

## Instrucciones de Uso

1. **Abrir la aplicación:** Haga doble clic sobre el archivo `generador_etiquetas1.1.html` para abrirlo en cualquier navegador web moderno (Google Chrome, Mozilla Firefox, Microsoft Edge o Safari).
2. **Cargar el Inventario:** Arrastre su archivo de Excel dentro de la zona discontinua gris ("Zona de carga") o haga clic en ella para buscar el archivo en su computadora.
3. **Revisar y Editar:** Verifique los datos en la tabla. Puede modificar los valores directamente haciendo clic sobre las celdas de cantidad o precio si requiere hacer ajustes de último minuto.
4. **Verificar Alertas:** Si hay algún producto cuyo texto sea excesivamente largo, la aplicación mostrará una sección de advertencias en la parte superior.
5. **Inspección Individual (Opcional):** Haga clic sobre cualquier registro para abrir un modal con la vista ampliada de cómo lucirá la etiqueta física.
6. **Imprimir:** Presione el botón **"Imprimir Hojas"**. Se desplegará la ventana nativa de impresión de su sistema operativo.
   - **Configuración de impresión recomendada:**
     - **Destino:** Guardar como PDF o seleccionar su impresora física de etiquetas.
     - **Tamaño de papel:** Carta (Letter).
     - **Márgenes:** Ninguno (o Mínimo).
     - **Opciones adicionales:** Asegúrese de activar la casilla **"Gráficos de fondo"** para mantener los estilos visuales correctos de los bordes e imágenes.

---
*Desarrollado para la optimización logística y etiquetado de Mundo de Uñas.*
