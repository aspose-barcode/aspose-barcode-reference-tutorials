---
category: general
date: 2026-12-30
description: El tutorial del generador de códigos de barras en Python muestra cómo
  generar un código de barras Planet, crear barras vacías y guardar la imagen del
  código de barras como PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator python
- how to generate planet barcode
- create planet barcode
- barcode image save
- how to create empty barcode
language: es
lastmod: 2026-12-30
og_description: El generador de códigos de barras en Python te permite crear un código
  de barras Planet, configurar barras vacías y guardar la imagen del código de barras.
  Sigue este tutorial paso a paso para dominar la creación de códigos de barras en
  Python.
og_image_alt: barcode generator python example output showing empty Planet barcode
  PNG
og_title: Generador de códigos de barras Python – guía completa para crear un código
  de barras Planet
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Barcode generator python tutorial shows how to generate a Planet barcode,
    create empty bars, and save the barcode image as PNG.
  headline: 'Barcode generator python: generate a Planet barcode'
  type: TechArticle
tags:
- barcode
- python
- imaging
title: 'Generador de códigos de barras Python: generar un código de barras Planet'
url: /es/python-java/general/barcode-generator-python-generate-a-planet-barcode/
---

# Generador de códigos de barras python: generar un código de barras Planet

Si necesitas **generar un código de barras Planet** desde código Python, **barcode generator python** lo hace sencillo. Este tutorial muestra exactamente **cómo generar un código de barras planet** con barras vacías y cómo **barcode image save** el resultado como un archivo PNG.

Aprenderás a:

* Instalar la biblioteca Aspose.BarCode para Python.
* Crear un **código de barras planet** usando el generador.
* Ajustar el ancho de la barra y cambiar a barras vacías (no rellenadas).
* Guardar la imagen del código de barras con el método **barcode image save**.
* Extender el ejemplo para diferentes tamaños, formatos o datos personalizados.

La guía asume conocimientos básicos de Python y un entorno de desarrollo funcional (se recomienda Python 3.8+).

---

## Requisitos previos

| Requisito | Por qué es importante |
|-----------|-----------------------|
| Python 3.8 o superior | El paquete Aspose.BarCode para Python está dirigido a Python 3.8+. |
| `pip` (administrador de paquetes de Python) | Necesario para instalar la biblioteca de códigos de barras. |
| Permiso de escritura en una carpeta donde se almacenará el PNG | El paso **barcode image save** escribe un archivo en disco. |

Si cumples con estos requisitos, estás listo para comenzar.

---

## Paso 1 – instalar la biblioteca de códigos de barras

La forma más fiable de obtener **barcode generator python** es a través de PyPI. Ejecuta el siguiente comando en tu terminal:

```bash
pip install aspose-barcode
```

El paquete `aspose-barcode` incluye la clase `BarcodeGenerator` que se usa a lo largo de este tutorial. Después de la instalación, puedes importar los símbolos necesarios:

```python
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
```

> **Consejo profesional:** Usa un entorno virtual (`python -m venv venv`) para mantener las dependencias aisladas de otros proyectos.

---

## Paso 2 – crear código de barras planet con barcode generator python

Ahora que la biblioteca está disponible, instancia el generador con el formato **planet barcode** y los datos que deseas codificar:

```python
# Step 2: Initialise a Planet barcode with the data "123456"
barcode_generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*`EncodeTypes.Planet`* indica al generador que use la simbología Planet, que se utiliza comúnmente en servicios postales. El segundo argumento es la cadena de datos sin procesar; puedes reemplazar `"123456"` por cualquier cadena numérica que cumpla con las especificaciones de Planet.

---

## Paso 3 – cómo crear un código de barras vacío – configurar barras vacías (no rellenadas)

Un código de barras Planet típico imprime barras sólidas, pero muchos sistemas postales requieren **barras vacías** (barras que no están rellenas). La siguiente línea alterna ese comportamiento:

```python
# Step 3: Configure the barcode to use empty (unfilled) bars
barcode_generator.parameters.barcode.filled_bars = False
```

Establecer `filled_bars` a `False` indica al renderizador que dibuje solo los contornos de cada barra, dejando el interior transparente. Este es el núcleo de **cómo crear un código de barras vacío** en el formato Planet.

---

## Paso 4 – establecer el ancho de la barra (píxeles) para mejor legibilidad

Puedes controlar el peso visual de cada barra usando la propiedad `x_dimension`. Un valor de `4` píxeles funciona bien para la mayoría de pantallas:

```python
# Step 4: Set the width of each bar (in pixels)
barcode_generator.parameters.barcode.x_dimension.pixels = 4
```

Si necesitas una apariencia más fina o más gruesa, ajusta el valor entero en consecuencia. Los números mayores producen barras más gruesas, lo que puede ser útil al imprimir en impresoras de baja resolución.

---

## Paso 5 – barcode image save – exportar el código de barras a PNG

Finalmente, escribe la imagen generada en disco. El método **barcode image save** acepta la ruta de destino y el formato de imagen deseado:

```python
# Step 5: Save the barcode image as a PNG file
output_path = "output/PostalPlanetEmptyBars.png"
barcode_generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode saved to {output_path}")
```

Asegúrate de que el directorio `output` exista antes de ejecutar el script, o Python lanzará un `FileNotFoundError`. Puedes crear la carpeta programáticamente:

```python
import os
os.makedirs(os.path.dirname(output_path), exist_ok=True)
```

El archivo PNG resultante contiene un código de barras Planet de barras vacías que se ve así (solo a modo ilustrativo):

![barcode generator python example output showing empty Planet barcode PNG](https://example.com/planet-empty.png "Empty Planet barcode generated by barcode generator python")

*Texto alternativo: ejemplo de salida del generador de códigos de barras python que muestra un PNG de código de barras Planet vacío.*

---

## Ejemplo completo y funcional

Juntando todo, aquí tienes un script completo y ejecutable que demuestra **cómo generar un código de barras planet**, **crear un código de barras planet** con barras vacías y **barcode image save** el resultado:

```python
# full_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_file: str, bar_width: int = 4,
                            filled: bool = False) -> None:
    """
    Generates a Planet barcode with the given data and saves it as a PNG.

    Args:
        data: Numeric string to encode (e.g., "123456").
        output_file: Full path where the PNG will be stored.
        bar_width: Width of each bar in pixels (default 4).
        filled: When False, creates an empty (unfilled) barcode.
    """
    # Initialise the generator with Planet symbology
    generator = BarcodeGenerator(EncodeTypes.Planet, data)

    # Configure bar width
    generator.parameters.barcode.x_dimension.pixels = bar_width

    # Choose filled or empty bars
    generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_file), exist_ok=True)

    # Save the image as PNG
    generator.save(output_file, BarCodeImageFormat.PNG)
    print(f"Barcode saved to {output_file}")

if __name__ == "__main__":
    # Example usage
    generate_planet_barcode(
        data="123456",
        output_file="output/PostalPlanetEmptyBars.png",
        bar_width=4,
        filled=False  # This creates an empty barcode
    )
```

Ejecutar `python full_example.py` crea `output/PostalPlanetEmptyBars.png`. Abre el archivo con cualquier visor de imágenes para verificar que el código de barras se haya renderizado correctamente.

---

## Preguntas frecuentes y manejo de casos límite

| Pregunta | Respuesta |
|----------|-----------|
| **¿Puedo generar un código de barras Planet relleno?** | Establece `filled=True` (o omite la línea) para usar barras sólidas. |
| **¿Qué formatos son compatibles para `barcode image save`?** | Aspose.BarCode admite PNG, JPEG, BMP, GIF, TIFF y SVG. Cambia `BarCodeImageFormat.PNG` por otro valor del enum. |
| **¿Qué ocurre si mis datos contienen caracteres no numéricos?** | El código de barras Planet solo acepta datos numéricos. Proveer letras generará un error de validación. |
| **¿Cómo cambio el tamaño de la imagen sin afectar el ancho de la barra?** | Ajusta las propiedades `generator.parameters.image.width` y `height`; las barras se escalarán proporcionalmente. |
| **¿Hay forma de añadir una leyenda legible por humanos?** | Usa `generator.parameters.caption.visible = True` y establece `generator.parameters.caption.text = "Tu texto"` antes de guardar. |

---

## Consejos para uso en producción

* **Cachea el generador** si necesitas crear muchos códigos de barras con la misma configuración; reutilizar la instancia reduce la sobrecarga.
* **Valida la entrada** antes de llamar a `generate_planet_barcode` para evitar excepciones en tiempo de ejecución.
* **Procesamiento por lotes**: recorre una lista de cadenas de datos y escribe cada PNG en un archivo con nombre único.
* **Rendimiento**: para lotes grandes, considera
## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Tutorial completo del generador de códigos de barras para crear un código de barras Planet en Python](/barcode/english/python-java/general/complete-barcode-generator-tutorial-for-creating-a-planet-ba/)
- [Cómo guardar PNG desde un ejemplo de generador de códigos de barras en Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Cómo crear un código de barras con texto usando el formato Planet en Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)