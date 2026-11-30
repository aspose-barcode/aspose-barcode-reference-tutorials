---
category: general
date: 2026-11-30
description: Aprende a decodificar códigos de barras PDF417 en C# con Aspose.BarCode.
  Esta guía paso a paso también muestra cómo leer imágenes de códigos de barras y
  leer múltiples códigos de barras de manera eficiente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: es
lastmod: 2026-11-30
og_description: Cómo decodificar códigos de barras PDF417 en C# usando Aspose.BarCode.
  Sigue esta guía para aprender a leer imágenes de códigos de barras y leer varios
  códigos de barras en un solo paso.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Cómo decodificar códigos de barras PDF417 en C# – guía rápida y completa
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Cómo decodificar códigos de barras PDF417 en C# – guía completa
url: /es/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo decodificar códigos de barras PDF417 en C# – guía completa

Si necesitas saber **cómo decodificar PDF417** en una aplicación .NET, este tutorial te brinda una solución lista para ejecutar. Verás exactamente cómo leer imágenes de códigos de barras, extraer los metadatos extendidos de Macro PDF417 y **leer varios códigos de barras** de la misma imagen.

El ejemplo utiliza la biblioteca Aspose.BarCode .NET, que soporta la especificación completa de PDF417, incluidas las extensiones Macro PDF417 que transportan información a nivel de archivo. Al final de esta guía podrás insertar el código en cualquier proyecto C# y comenzar a decodificar códigos PDF417 de inmediato.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* .NET 6.0 o posterior (el código también funciona con .NET Framework 4.7+)
* Una versión reciente del paquete NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Un archivo de imagen que contenga un código de barras Macro PDF417 (por ejemplo `ExtPDF417Meta.png`)
* Familiaridad básica con aplicaciones de consola C#

No se requieren SDKs adicionales ni herramientas externas.

## Cómo decodificar códigos de barras PDF417 – paso a paso

Las siguientes secciones recorren cada parte del proceso. La palabra clave principal aparece en el encabezado para satisfacer SEO, mientras que las palabras clave secundarias se integran de forma natural a lo largo del texto.

### Paso 1: Crear un `BarCodeReader` para una imagen Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Por qué este paso es importante** – La clase `BarCodeReader` es el punto de entrada para **cómo leer códigos de barras**. Al pasar `DecodeType.MacroPdf417` le indicas al motor que busque el formato PDF417 **y** sus extensiones Macro, que transportan metadatos a nivel de archivo como IDs de segmento y marcas de tiempo.

### Paso 2: Leer todos los códigos de barras encontrados en la imagen

Macro PDF417 puede incrustar varios segmentos en una sola imagen, por lo que debes iterar sobre los resultados.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Cómo esto aborda “leer varios códigos de barras”** – `ReadBarCodes()` devuelve una colección, no solo un resultado único. Esta es la forma recomendada de **leer varios códigos de barras** cuando aparecen juntos (p. ej., símbolos PDF417 apilados).

### Paso 3: Mostrar información básica y metadatos Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Explicación** – Cada `BarCodeResult` contiene los campos genéricos (`CodeTypeName`, `CodeText`) más un objeto `Extended.Pdf417` que almacena los metadatos Macro PDF417. Estas propiedades te permiten reconstruir el archivo original que se dividió en varios segmentos PDF417.

#### Salida esperada en la consola

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Si la imagen contiene tres segmentos, el bucle imprimirá tres bloques similares, cada uno con un `MacroPdf417SegmentID` diferente.

### Paso 4: Manejar casos límite y errores comunes

| Situación | Qué observar | Corrección recomendada |
|-----------|--------------|------------------------|
| **No se encontró código de barras** | `ReadBarCodes()` devuelve una colección vacía. | Verifica `if (!barcodeReader.ReadBarCodes().Any())` y registra un mensaje amigable. |
| **Segmento corrupto** | Algunos campos (p. ej., `MacroPdf417Checksum`) pueden ser `null`. | Protege cada propiedad con el operador de fusión nula (`?? "N/A"`). |
| **Imágenes grandes** | La decodificación puede ser más lenta en PNGs de alta resolución. | Redimensiona la imagen a un ancho máximo de 1500 px antes de pasarla al lector. |
| **Múltiples tipos de códigos de barras** | La imagen también podría contener códigos QR. | Inicializa el lector con `DecodeType.AllSupported` y filtra los resultados por `CodeTypeName`. |

Estos consejos mejoran la fiabilidad al implementar la lógica de **cómo leer códigos de barras** en sistemas de producción.

### Paso 5: Ensamblar el programa completo

A continuación se muestra la aplicación de consola completa y autónoma. Cópiala en un nuevo `.csproj` y ejecútala; decodificará la imagen PDF417 e imprimirá cada pieza de metadatos.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Por qué este es el enfoque recomendado** – El programa sigue la secuencia exacta necesaria para **cómo decodificar PDF417**: crear el lector, llamar a `ReadBarCodes()`, iterar sobre los resultados y acceder de forma segura a los campos extendidos. Todas las directivas `using` requeridas están presentes, y el código compila con una única referencia NuGet.

## Cómo leer imágenes de códigos de barras de forma eficiente

Cuando solo necesitas detectar un tipo de código de barras, reemplaza `DecodeType.MacroPdf417` por `DecodeType.Pdf417`. Si deseas un escáner universal que elija automáticamente el mejor algoritmo, usa `DecodeType.AllSupported`. Esta flexibilidad te permite responder la pregunta más amplia **cómo leer códigos de barras** en muchos escenarios sin cambiar la lógica principal.

## Lectura de varios códigos de barras desde una sola imagen

El método `ReadBarCodes()` devuelve una `BarCodeResultCollection`. Incluso si la imagen contiene solo un símbolo PDF417, la colección sigue funcionando, lo que significa que siempre puedes escribir código que **lea varios códigos de barras** sin condicionales adicionales. Para imágenes que combinan diferentes simbologías (p. ej., PDF417 + QR), el mismo bucle mostrará cada una, y puedes filtrarlas por `result.CodeTypeName`.

### Filtro de ejemplo para

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}