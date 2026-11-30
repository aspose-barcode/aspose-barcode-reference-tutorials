---
category: general
date: 2026-11-30
description: El tutorial del generador de códigos de barras QR bytes muestra cómo
  codificar datos de bytes sin procesar y personalizar el tamaño del código QR usando
  Aspose.BarCode en C#. Aprende paso a paso.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: es
lastmod: 2026-11-30
og_description: El tutorial del generador de códigos de barras QR bytes explica la
  codificación de bytes sin procesar y la personalización del tamaño del código QR
  con Aspose.BarCode. Sigue el ejemplo completo en C#.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Generador de códigos de barras QR en bytes en C# – guía completa
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Cómo usar los bytes QR del generador de códigos de barras en C#
url: /es/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo usar barcode generator QR bytes en C#

Si necesitas trabajar con datos de bytes sin procesar en un código QR, el enfoque **barcode generator QR bytes** te permite codificar exactamente lo que proporcionas. Este tutorial te guía paso a paso para crear un código QR a partir de una matriz de bytes y **personalizar el tamaño del código QR** en C#.

Aprenderás a preparar la carga útil de bytes, configurar el generador, ajustar las dimensiones de los módulos y guardar el resultado como una imagen. La guía asume que tienes la biblioteca Aspose.BarCode para .NET instalada y una comprensión básica de la sintaxis de C#.

## Qué necesitarás

- .NET 6.0 o posterior (el código también funciona con .NET Framework 4.6+)
- Aspose.BarCode para .NET (paquete NuGet `Aspose.BarCode`)
- Cualquier IDE que soporte C# (Visual Studio, Rider, VS Code, etc.)

Tener estos requisitos previos garantiza que el ejemplo se compile sin configuración adicional.

## Cómo usar barcode generator QR bytes en C#

A continuación se muestra un programa completo y ejecutable que demuestra el flujo de trabajo **barcode generator QR bytes** y muestra cómo **personalizar el tamaño del código QR**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Explicación de cada paso

1. **Definir bytes sin procesar** – La matriz `rawBytes` contiene los valores exactos de byte que deseas que el código QR represente. Usar el modo *bytes* garantiza que ninguna conversión de conjunto de caracteres altere los datos.

2. **Convertir a una cadena** – Aspose.BarCode espera una entrada de tipo `string`. El bucle `StringBuilder` convierte cada byte a un `char` y construye la cadena sin cambiar los valores subyacentes.

3. **Instanciar `BarcodeGenerator`** – El constructor recibe `EncodeTypes.QR` para indicar un código de barras QR y la cadena `dataToEncode`.

4. **Personalizar el tamaño del código QR** – `XDimension.Pixels` controla cuántos píxeles ocupa cada módulo QR. Incrementar este valor hace que el código QR sea más grande y más fácil de escanear en pantallas de baja resolución. El valor predeterminado es 2 píxeles; establecerlo en 4 píxeles duplica el tamaño total.

5. **Establecer el modo de codificación a Bytes** – `QrEncodeMode.Bytes` indica al generador que trate la entrada como bytes sin procesar en lugar de intentar interpretarla como texto o datos numéricos.

6. **Agregar una etiqueta** – `TwoDDisplayText` coloca un texto legible por humanos debajo del símbolo QR, lo cual puede ser útil para depuración o interfaces de usuario.

7. **Guardar como PNG** – El método `Save` escribe el código QR en un archivo. Puedes cambiar el formato a `Jpeg`, `Bmp` o `Svg` usando un valor diferente de `BarCodeImageFormat`.

#### Resultado esperado

Al ejecutar el programa se crea un archivo llamado **QrEncodeModeBytes.png** en la carpeta de salida del proyecto. La imagen contiene un código QR que, al escanearse, devuelve la secuencia de bytes original. El subtítulo “Bytes mode” aparece debajo del símbolo.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="ejemplo de barcode generator QR bytes"}

## Personalizar el tamaño del código QR con XDimension

El tamaño de un código QR está determinado por dos factores:

| Factor                         | Cómo ajustarlo                                                                 |
|--------------------------------|---------------------------------------------------------------------------------|
| **Tamaño de píxel del módulo** | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>`                    |
| **Dimensiones generales de la imagen** | Usa `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (opcional) |

Incrementar `Pixels` del valor predeterminado **2** a **4** (como se muestra en el ejemplo) duplica el ancho y la altura de la matriz QR. Si necesitas un código QR que se ajuste a un área de impresión específica, experimenta con valores entre **2** y **10**. Valores mayores mejoran la legibilidad en pantallas pero aumentan el tamaño del archivo.

**Consejo profesional:** Cuando planees incrustar el código QR en un PDF o imprimirlo en una etiqueta, establece `Pixels` a un valor que coincida con el DPI objetivo. Para impresión a 300 DPI, un tamaño de píxel de **6** o **8** suele producir resultados nítidos.

## Manejar casos límite y preguntas frecuentes

- **¿Qué ocurre si la matriz de bytes está vacía?**  
  El generador producirá un código QR que codifica una cadena vacía. Los escáneres no devolverán datos, lo cual es un resultado válido. Es posible que desees validar la entrada antes de crear el código de barras.

- **¿Puedo combinar bytes con texto?**  
  Los códigos QR admiten modos mixtos, pero cuando estableces `QrEncodeMode.Bytes`, la biblioteca trata toda la carga útil como bytes sin procesar. Para mezclar, mantén el modo en `Auto` y permite que la biblioteca decida.

- **¿Cómo cambio el nivel de corrección de errores?**  
  Usa `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (o `Medium`, `Quartile`, `Low`). Niveles de corrección más altos aumentan la resistencia a daños pero reducen la capacidad de datos.

- **¿Es obligatorio el formato PNG?**  
  No. Reemplaza `BarCodeImageFormat.Png` por `Jpeg`, `Bmp` o `Svg` según los requisitos posteriores.

## Listado completo del código fuente

Para mayor comodidad, aquí tienes todo el programa en un solo bloque. Cópialo en un nuevo proyecto de consola, agrega el paquete NuGet Aspose.BarCode y ejecútalo.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Conclusión

Ahora dispones de una solución completa **barcode generator QR bytes** que codifica datos de bytes sin procesar y te permite **personalizar el tamaño del código QR** mediante la propiedad `XDimension.Pixels`. Ajustando el tamaño de píxel y, opcionalmente, el nivel de corrección de errores, puedes generar códigos QR que cumplan con los requisitos visuales y

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [How to Encode Aztec Bytes Using Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [How to use Aspose barcode generation to customize barcode size in C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Barcode generator tutorial: create and customize barcodes](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}