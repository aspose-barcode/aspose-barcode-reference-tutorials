---
category: general
date: 2026-12-22
description: Aprende a leer códigos de barras a partir de una imagen en C# usando
  un ejemplo completo de lector de códigos de barras que maneja campos Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: es
lastmod: 2026-12-22
og_description: Lee códigos de barras de una imagen con C# usando un ejemplo completo
  de lector de códigos de barras. Sigue la guía paso a paso para decodificar Macro
  PDF417 y acceder a campos extendidos.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Leer códigos de barras de una imagen en C# – ejemplo completo de lector
  de códigos de barras
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Cómo leer códigos de barras de una imagen con un ejemplo de lector de códigos
  de barras en C#
url: /es/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo leer códigos de barras desde una imagen con un ejemplo de lector de códigos de barras en C#

Si necesita **leer códigos de barras desde una imagen** en una aplicación .NET, esta guía le muestra un ejemplo listo para ejecutar de lector de códigos de barras en C#. Al final del tutorial tendrá un programa de consola que decodifica un código de barras Macro PDF417, imprime los datos básicos y extrae los campos extendidos de Macro PDF417.

Leer códigos de barras desde una imagen es un requisito común para sistemas de inventario, digitalización de documentos y aplicaciones móviles de escaneo. El enfoque demostrado aquí funciona con cualquier archivo de imagen compatible con la biblioteca de códigos de barras y puede adaptarse a otras simbologías de códigos de barras.

## Requisitos previos

Antes de comenzar, asegúrese de tener:

* .NET 6 SDK o posterior instalado (el código también compila con .NET Framework 4.7.2+)
* Un entorno de desarrollo C# como Visual Studio 2022, Visual Studio Code o Rider
* El paquete NuGet **Aspose.BarCode for .NET** (provee las clases `BarCodeReader`, `DecodeType` y `BarCodeResult`)
* Un archivo de imagen que contenga un código de barras Macro PDF417 (p. ej., `MacroPdf417.png`)

Agregue la biblioteca a su proyecto con el siguiente comando:

```bash
dotnet add package Aspose.BarCode
```

## Leer códigos de barras desde una imagen – configurar el lector

Cree un nuevo proyecto de consola y haga referencia a la biblioteca de códigos de barras.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Abra `Program.cs` y agregue las directivas `using` requeridas:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Estos espacios de nombres exponen las clases `BarCodeReader`, `DecodeType` y de resultados que utilizará.

## Paso 1: Inicializar el lector de códigos de barras C# para una imagen Macro PDF417

Cree una instancia de `BarCodeReader` que apunte al archivo de imagen y le indique a la biblioteca qué simbología buscar.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Por qué es importante*: Especificar `DecodeType.MacroPdf417` limita el escaneo al formato Macro PDF417, lo que mejora el rendimiento y evita falsos positivos de otros tipos de códigos de barras.

## Paso 2: Decodificar todos los códigos de barras presentes en la imagen

Una sola imagen puede contener múltiples símbolos Macro PDF417. Itere a través de la colección devuelta por `ReadBarCodes()` para manejar cada uno.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` devuelve un `IEnumerable<BarCodeResult>` que puede enumerarse de forma segura dentro del bloque `using`.

## Paso 3: Mostrar información básica del código de barras

Dentro del bucle, imprima los campos más comunes: el nombre del tipo y el texto decodificado.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` le indica la simbología exacta (p. ej., “MacroPdf417”), mientras que `CodeText` contiene los datos sin procesar codificados en el código de barras.

## Paso 4: Acceder a los campos extendidos específicos de Macro PDF417

Macro PDF417 agrega metadatos que ayudan a reconstruir documentos multi‑segmento. El SDK Aspose.BarCode expone estos campos a través de la propiedad `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Por qué estos campos son útiles*  

* **MacroPdf417FileID** identifica de forma única el archivo lógico a través de todos los segmentos.  
* **MacroPdf417SegmentID** indica el número de secuencia del segmento actual.  
* **MacroPdf417SegmentCount** revela cuántos segmentos pertenecen al archivo.  
* **MacroPdf417FileName** almacena el nombre de archivo original, que puede usarse para la reconstrucción.

## Ejemplo completo ejecutable

A continuación se muestra el archivo completo `Program.cs` que combina todos los pasos. Reemplace `YOUR_DIRECTORY` con la ruta real a su imagen.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## ¿Qué deberías aprender a continuación?


Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarle a dominar características adicionales de la API y explorar enfoques de implementación alternativos en sus propios proyectos.

- [tutorial de lector de códigos de barras c# – leer códigos de barras Macro PDF417 paso a paso usando GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Cómo leer códigos de barras macro PDF417 en C# con Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Cómo decodificar códigos de barras PDF417 en C# y leer la imagen del código de barras C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}