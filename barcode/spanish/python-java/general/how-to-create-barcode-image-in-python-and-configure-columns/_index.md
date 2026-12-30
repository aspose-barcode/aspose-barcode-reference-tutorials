---
category: general
date: 2026-12-30
description: Crea una imagen de código de barras en Python rápidamente—genera un código
  de barras Databar Expanded Stacked con columnas personalizadas, agrega texto y aprende
  cómo guardar el código de barras como PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: es
lastmod: 2026-12-30
og_description: Crea una imagen de código de barras en Python con este tutorial. Aprende
  a generar códigos de barras con texto, configurar columnas y guardar el código de
  barras como PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Crear imagen de código de barras en Python – guía paso a paso
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Cómo crear una imagen de código de barras en Python y configurar columnas
url: /es/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Cómo crear una imagen de código de barras en Python y configurar columnas

Si necesitas **crear imágenes de código de barras** desde código Python, esta guía te muestra exactamente cómo. Generaremos un código de barras Databar Expanded Stacked que incluye texto personalizado, configuraremos el número de columnas y luego guardaremos el resultado como un archivo PNG.  

Muchos desarrolladores se preguntan cómo **generar códigos de barras con texto** mientras controlan detalles de diseño como la cantidad de columnas. Este tutorial responde a esa pregunta y proporciona un ejemplo listo para ejecutar.

Recorrerás cada paso, desde la instalación de la biblioteca requerida hasta la personalización de los parámetros del código de barras y, finalmente, la escritura de la imagen en disco. No se necesita documentación externa: solo copia el código, ejecútalo y tendrás una imagen de código de barras que puedes incrustar en informes, etiquetas o páginas web.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* Python 3.8+ instalado.  
* Acceso al paquete `python-barcode` o a cualquier SDK de códigos de barras que exponga una clase `BarcodeGenerator` (el ejemplo usa una API estilo `aspose.barcode` hipotética, pero los conceptos se aplican a la mayoría de las bibliotecas).  
* Permiso de escritura en el directorio donde planeas guardar la imagen.

Si aún no has instalado la biblioteca, ejecuta:

```bash
pip install aspose-barcode
```

> **Consejo:** Usa un entorno virtual (`python -m venv venv`) para mantener las dependencias aisladas.

## Paso 1: Importar las clases de código de barras y crear el generador

Lo primero que debes hacer para **crear imágenes de código de barras** es instanciar un objeto generador con la simbología deseada y el texto que deseas codificar.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Por qué es importante este paso*: El `BarcodeGenerator` une el tipo de código de barras (`EncodeTypes.DatabarExpandedStacked`) con el texto legible por humanos. Si omites el argumento de texto, la imagen generada quedará vacía o contendrá datos predeterminados, lo que anula el objetivo de **generar códigos de barras con texto**.

## Paso 2: Cómo configurar columnas para el código de barras

De forma predeterminada, el formato Databar Expanded Stacked usa una sola columna. Para ajustar la densidad visual, puedes establecer la propiedad `columns` en el grupo de parámetros `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Entendiendo la configuración de columnas

* **Qué hace:** Incrementar el número de columnas distribuye los datos codificados en más franjas verticales, haciendo el código de barras más ancho pero más fácil de leer para los escáneres cuando se imprime en tamaños mayores.  
* **Cuándo usarlo:** Si tu etiqueta dispone de amplio espacio horizontal o necesitas mayor fiabilidad de escaneo, se recomienda configurar columnas.  
* **Caso límite:** Establecer `columns` a un valor fuera del rango permitido (normalmente 1‑4) genera una excepción. Siempre valida el valor si proviene de la entrada del usuario.

## Paso 3: Cómo guardar el código de barras como archivo de imagen

Ahora que el generador está completamente configurado, puedes **guardar el código de barras** en un archivo PNG (o cualquier formato admitido). El método `save` recibe la ruta de destino y la enumeración del formato de imagen.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Por qué es importante*: La operación `save` escribe la representación rasterizada en disco, permitiéndote incrustar el archivo en PDFs, páginas HTML o imprimirlo directamente. Usar `BarCodeImageFormat.PNG` garantiza compresión sin pérdida y amplia compatibilidad.

### Salida esperada

Ejecutar los tres pasos anteriores produce un archivo llamado `DatabarExpandedCols4.png`. Al abrir el archivo se muestra una **imagen de código de barras** similar a la ilustración a continuación:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Código de barras Databar Expanded Stacked generado con Python con 4 columnas guardado como PNG"}

La imagen contiene el texto codificado “Databar Expanded Stacked long” bajo las barras, confirmando que **generamos correctamente un código de barras con texto**.

## Ejemplo completo y ejecutable

Juntando todo, aquí tienes un script autocontenido que puedes copiar‑pegar en `create_barcode.py` y ejecutar:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

Ejecutar este script produce el mismo archivo PNG descrito anteriormente. Si lo deseas, cambia el valor de `columns`, el enum `EncodeTypes` o la cadena de texto para adaptarlo a tu caso de uso.

## Preguntas frecuentes y solución de problemas

| Pregunta | Respuesta |
|----------|-----------|
| **¿Puedo generar otros tipos de código de barras?** | Sí. Reemplaza `EncodeTypes.DatabarExpandedStacked` con cualquier valor de enumeración admitido, como `EncodeTypes.Code128` o `EncodeTypes.QR`. |
| **¿Qué pasa si el directorio no existe?** | El método `save` lanza un `FileNotFoundError`. Crea el directorio primero (`os.makedirs(output_dir, exist_ok=True)`). |
| **¿Cómo cambio el formato de la imagen?** | Pasa un valor diferente de `BarCodeImageFormat`, por ejemplo, `BarCodeImageFormat.JPEG` o `BarCodeImageFormat.BMP`. |
| **¿Hay una forma de establecer la resolución de la imagen?** | Sí. Ajusta `generator.parameters.image.resolution` antes de llamar a `save`. |
| **¿Qué pasa si necesito incrustar el código de barras en un PDF?** | Genera primero el PNG, luego usa una biblioteca PDF (como `reportlab`) para insertar la imagen. |

## Consejos para uso en producción

* **Validar la entrada** – siempre sanitiza el texto que pasas al generador para evitar ataques de inyección si la fuente es controlada por el usuario.  
* **Cachear imágenes generadas** – si el mismo código de barras se solicita repetidamente, almacena el PNG y sírvelo desde disco o una CDN.  
* **Procesamiento por lotes** – envuelve la lógica de creación en un bucle para generar múltiples códigos de barras en una sola ejecución, reutilizando una única instancia de `BarcodeGenerator` para mejorar el rendimiento.

## Conclusión

Ahora sabes cómo **crear imágenes de código de barras** en Python, **generar códigos de barras con texto**, **configurar columnas** y **guardar el código de barras** como PNG. Siguiendo el proceso de tres pasos —inicializar el generador, ajustar el número de columnas y escribir la imagen— puedes incrustar códigos de barras en cualquier flujo de trabajo impulsado por Python, desde sistemas de inventario hasta generación automática de informes.

¿Listo para seguir explorando? Prueba a generar códigos QR, ajustar colores o integrar la salida directamente en un PDF usando `reportlab`. Cada una de estas extensiones se basa en los mismos fundamentos cubiertos aquí, garantizando una curva de aprendizaje fluida.

¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los tutoriales siguientes cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo crear una imagen de código de barras en Python con Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [Cómo crear un código QR y exportarlo como imagen PNG](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Cómo crear una imagen de código de barras postal con Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)