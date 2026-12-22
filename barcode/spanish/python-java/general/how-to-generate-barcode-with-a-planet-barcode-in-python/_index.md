---
category: general
date: 2026-12-22
description: Aprende a generar códigos de barras en Python usando la simbología Planet.
  Esta guía paso a paso también muestra cómo crear códigos de barras Planet con barras
  vacías.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: es
lastmod: 2026-12-22
og_description: Cómo generar códigos de barras en Python usando la simbología Planet.
  Sigue esta guía para crear códigos de barras Planet con dimensiones personalizadas
  y barras vacías.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Cómo generar un código de barras con un código de barras Planet en Python
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Cómo generar un código de barras con un código de barras Planet en Python
url: /es/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo generar un código de barras con un código Planet en Python

Si necesitas saber **cómo generar códigos de barras** en Python, esta guía te acompaña paso a paso en todo el proceso. También te mostraremos cómo **crear un código Planet** con dimensiones personalizables y barras vacías, y luego guardar el resultado como una imagen PNG.

Generar códigos de barras de forma programática elimina el paso manual de usar un editor gráfico y garantiza que cada escaneo sea consistente. Al final de este tutorial podrás:

* Instalar la biblioteca requerida.
* Inicializar un generador de código Planet con tus propios datos.
* Ajustar la dimensión X para obtener más detalle.
* Renderizar el código de barras con barras vacías (sin rellenar).
* Guardar la imagen en disco y verificar el resultado.

El ejemplo utiliza la biblioteca **Aspose.BarCode for Python via .NET**, que soporta más de 150 simbologías de códigos de barras, incluido el formato Planet, poco utilizado.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

| Requisito | Razón |
|-------------|--------|
| Python 3.9 o superior | La biblioteca está dirigida a .NET 6+, que se expone a Python a través de `pythonnet`. |
| `pip` (gestor de paquetes de Python) | Para instalar el paquete Aspose.BarCode. |
| Un directorio con permisos de escritura para la imagen de salida | El script guarda un archivo PNG en esta ubicación. |

### Instalar el paquete Aspose.BarCode

```bash
pip install aspose-barcode
```

Si encuentras un `ImportError` acerca de la falta del runtime .NET, instala el SDK .NET 6 más reciente desde el sitio de Microsoft y asegúrate de que `dotnet` esté en tu PATH.

## Cómo generar un código de barras – ejemplo completo en Python

El siguiente script es un ejemplo autónomo y ejecutable que **crea un código Planet**, configura barras vacías y escribe la imagen como `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**Por qué cada paso es importante**

1. **Crear el generador** – La clase `BarcodeGenerator` es el punto de entrada para cualquier tipo de código de barras. Al pasar `EncodeTypes.PLANET` le indicas a la biblioteca que use la simbología Planet, que es ideal para servicios postales en algunos países.
2. **Establecer la dimensión X** – La propiedad `x_dimension.pixels` controla el ancho de un módulo único. Un valor de `4` produce un código de barras de mayor resolución que sigue siendo escaneable y brinda más detalle visual.
3. **Renderizado de barras vacías** – Configurar `filled_bars` a `False` indica al renderizador que dibuje solo los contornos de las barras. Esto es útil cuando necesitas una apariencia “hueca” para la marca o restricciones de diseño.
4. **Guardar como PNG** – `BarCodeImageFormat.PNG` genera una imagen sin pérdida, preservando los bordes nítidos necesarios para un escaneo fiable.

### Resultado esperado

Ejecutar el script crea un archivo similar al que se muestra a continuación (la imagen es un marcador de posición con fines ilustrativos).

![Código Planet con barras vacías generado por Python](/images/planet-empty-bars.png){: .align-center alt="Código Python que genera un código Planet guardado como PNG"}

Abre `output/PlanetEmptyBars.png` en cualquier visor de imágenes; deberías ver un patrón rectangular de barras sin rellenar que representa la cadena numérica `123456`. Escanear la imagen con un lector de códigos de barras que soporte Planet devolverá los datos originales.

## Pasos para crear un código Planet con opciones personalizadas

Si necesitas ajustar más el código de barras, la API de Aspose.BarCode ofrece muchos parámetros adicionales. A continuación se presentan variaciones comunes que podrías encontrar al **crear códigos Planet**.

### Ajustar el tamaño de la imagen y el color de fondo

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Cambiar el color de primer plano

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Exportar a otros formatos

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Manejar datos no numéricos

Los códigos Planet solo aceptan hasta seis caracteres numéricos. Intentar codificar `"ABC123"` genera una `ArgumentException`. Valida tu entrada antes de llamar a `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Errores comunes y consejos profesionales

| Problema | Cómo evitarlo |
|---------|-----------------|
| **Falta de runtime .NET** | Instala el SDK .NET 6 más reciente y verifica que `dotnet --info` se ejecute sin errores. |
| **Longitud de datos incorrecta** | Los códigos Planet aceptan un máximo de seis dígitos; trunca o rellena la cadena según sea necesario. |
| **Errores de permisos de archivo** | Asegúrate de que el directorio donde escribes exista y tengas permiso de escritura. Usa `os.makedirs(..., exist_ok=True)` como se muestra. |
| **Tamaño de imagen inesperado** | El tamaño de imagen predeterminado puede ser demasiado pequeño para imprimir; establece explícitamente `image.width` y `image.height`. |
| **Confusión con la bandera `filled_bars`** | `True` dibuja barras sólidas; `False` dibuja contornos. Verifica la bandera para el estilo visual que necesitas. |

**Consejo profesional:** Al generar muchos códigos de barras en lote, reutiliza una única instancia de `BarcodeGenerator` y solo actualiza la propiedad `code_text`. Esto reduce la sobrecarga de creación de objetos y acelera el procesamiento.

## Verificar que el código de barras funciona

Después de guardar el PNG, puedes usar cualquier aplicación gratuita de escáner de códigos de barras (p.ej., ZXing Companion) para confirmar los datos:

1. Abre la aplicación escáner en tu dispositivo móvil.
2. Apunta la cámara a `PlanetEmptyBars.png` mostrada en tu monitor.
3. La aplicación debería mostrar `123456` (o los datos que hayas codificado).

Si el escáner reporta un error, verifica que:

* La imagen no esté comprimida (usa PNG para calidad sin pérdida).
* La dimensión X no esté configurada demasiado baja (valores < 2 píxeles pueden volverse ilegibles).
* Los datos del código de barras respeten la regla de solo numéricos de Planet.

## Conclusión

En este tutorial aprendiste **cómo generar códigos de barras** en Python y, específicamente, cómo **crear un código Planet** con barras vacías, tamaño de módulo personalizado y salida PNG. El ejemplo completo y ejecutable muestra cada paso necesario, desde la instalación del paquete Aspose.BarCode hasta la verificación de la imagen final.

Ahora puedes ampliar esta base para:

* Generar otras simbologías (QR, Code128, DataMatrix) cambiando `EncodeTypes.PLANET`.
* Integrar la generación de códigos de barras en un servicio web o canal de procesamiento por lotes.
* Personalizar colores, tamaños y formatos de imagen para que coincidan con las directrices de tu marca.

¡Feliz codificación, y que tus escaneos siempre sean perfectos!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo crear un código Planet PNG con Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Cómo crear un código de barras con texto usando el formato Planet en Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [Cómo crear un código Planet con barras rellenas y vacías](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}