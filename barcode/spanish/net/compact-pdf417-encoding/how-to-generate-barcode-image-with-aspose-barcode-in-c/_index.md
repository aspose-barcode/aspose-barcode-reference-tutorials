---
category: general
date: 2026-12-22
description: Cómo generar una imagen de código de barras usando Aspose.BarCode para
  .NET. Aprende a crear un código de barras PDF417 con campos MacroPdf417 y guardarlo
  como PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: es
lastmod: 2026-12-22
og_description: Cómo generar una imagen de código de barras y crear un PNG MacroPdf417
  usando Aspose.BarCode para .NET. Sigue este tutorial completo, paso a paso.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Cómo generar una imagen de código de barras con Aspose.BarCode – Guía de
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Cómo generar una imagen de código de barras con Aspose.BarCode en C#
url: /es/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo generar una imagen de código de barras con Aspose.BarCode en C#

Si necesitas **cómo generar una imagen de código de barras** para un flujo de trabajo de automatización de documentos, esta guía te muestra los pasos exactos. También aprenderás **cómo crear datos de código de barras pdf417** que cumplan con la especificación MacroPdf417, todo con un único programa C# autónomo.

Generar una imagen de código de barras es un requisito común cuando creas etiquetas de envío, sistemas de inventario o documentos seguros. Al final de este tutorial tendrás una aplicación de consola ejecutable que produce un archivo PNG con un símbolo MacroPdf417 totalmente configurado.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* SDK de .NET 6.0 o posterior instalado  
* Visual Studio 2022 (o cualquier IDE que admita .NET)  
* Una licencia activa de **Aspose.BarCode for .NET** (una prueba gratuita funciona para desarrollo)

Agrega el paquete NuGet Aspose.BarCode a tu proyecto:

```bash
dotnet add package Aspose.BarCode
```

El paquete proporciona la clase `BarcodeGenerator` utilizada a lo largo de este tutorial.

## Visión general de MacroPdf417

MacroPdf417 es una extensión del código de barras 2‑D PDF417 estándar. Permite dividir una carga útil grande en varios símbolos de código de barras y luego volver a ensamblarlos más tarde. Los campos macro que configuras—ID de archivo, ID de segmento, recuento total de segmentos, etc.—permiten que un escáner reconozca la relación entre los símbolos.

Aspose.BarCode expone estos campos a través del grupo de propiedades `Parameters.Barcode.Pdf417`, por lo que solo necesitas asignar valores; la biblioteca se encarga de la codificación y del cálculo del checksum.

## Paso 1: Cómo generar una imagen de código de barras – crear el generador

El primer paso es crear una instancia de `BarcodeGenerator` para la simbología **MacroPdf417** y proporcionar el texto que deseas codificar. El texto puede contener caracteres Unicode, los cuales la biblioteca soporta de forma nativa.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Why this matters:** Instanciar el generador con el `EncodeTypes` correcto indica al motor que trate los datos como un símbolo MacroPdf417. La cadena Unicode demuestra que la biblioteca puede manejar caracteres no ASCII sin pasos adicionales.

## Paso 2: Cómo generar una imagen de código de barras – definir la apariencia básica

Un código de barras legible necesita un tamaño de módulo y un recuento de columnas apropiados. La propiedad `XDimension` controla el ancho de un solo módulo (la barra o espacio más pequeño). Ajustar `Columns` influye en la forma general y la capacidad de datos.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Pro tip:** Un `XDimension` de 2 puntos funciona bien para PNGs mostrados en pantalla. Incrementa el valor para salidas de impresión de alta resolución.

## Paso 3: Cómo crear un código de barras pdf417 – establecer los campos específicos de MacroPdf417

MacroPdf417 requiere varios campos auxiliares. Estos campos son opcionales en un PDF417 regular pero obligatorios para un símbolo habilitado para macro cuando pretendes dividir los datos en varios códigos de barras.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Why each field is important:**  
> * `MacroPdf417FileID` identifica de forma única todo el conjunto de datos a través de todos los segmentos.  
> * `MacroPdf417SegmentID` indica al decodificador qué parte de la secuencia representa este símbolo.  
> * `MacroPdf417SegmentsCount` permite al escáner saber cuándo ha recopilado el conjunto completo.  
> * `MacroPdf417Checksum` añade capacidad de detección de errores, especialmente útil para archivos grandes.

Si omites alguno de estos campos, el código de barras generado seguirá siendo un PDF417 válido, pero no será reconocido como un símbolo macro por los lectores compatibles.

## Paso 4: Cómo generar una imagen de código de barras – guardar el archivo PNG

Finalmente, escribe el código de barras en un archivo de imagen. Aspose.BarCode admite PNG, JPEG, BMP, GIF y TIFF. PNG es sin pérdida y ideal para procesamiento posterior.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

El archivo resultante, **MacroPdf417.png**, contiene un símbolo MacroPdf417 claro y de alto contraste listo para imprimir o incrustar en PDFs.

## Ejemplo completo y ejecutable

Copia el código a continuación en un nuevo proyecto de consola (`dotnet new console`) y ejecútalo. El programa crea el PNG en la carpeta de salida del proyecto.



## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo generar una imagen de código de barras PDF417 con Aspose.BarCode en .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Cómo generar una imagen de código de barras con MacroPdf417 en C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Cómo crear un código de barras micro pdf417 y generar PNG en C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}