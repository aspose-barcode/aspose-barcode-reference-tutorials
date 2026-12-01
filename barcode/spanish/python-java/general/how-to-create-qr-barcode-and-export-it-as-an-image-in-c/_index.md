---
category: general
date: 2026-11-30
description: Aprende a crear códigos de barras QR, generar imágenes de códigos QR
  y habilitar la codificación ECI en C#. Guía paso a paso con el código fuente completo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: es
lastmod: 2026-11-30
og_description: Crea código de barras QR en C# con este tutorial completo. Aprende
  a generar una imagen de código QR, habilitar la codificación ECI y exportar el resultado.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Crear código QR en C# – guía completa para generar y exportar imágenes
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Cómo crear un código QR y exportarlo como imagen en C#
url: /es/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo crear un código de barras QR y exportarlo como una imagen en C#

Si necesitas **create QR barcode** para una campaña de marketing, un sistema de inventario o un flujo de autenticación, esta guía te muestra exactamente cómo hacerlo. Recorreremos la generación de una imagen de código QR, la habilitación de ECI para caracteres UTF‑8 y la exportación del resultado a un archivo PNG, todo con la clase **BarcodeGenerator** de la biblioteca Aspose.BarCode.

Terminarás el tutorial con un programa C# listo para ejecutar que produce una imagen QR nítida que puedes incrustar en una página web, imprimir en una etiqueta o enviar por correo electrónico. Los pasos también cubren **how to enable ECI**, un requisito común cuando la carga útil del QR contiene texto no ASCII.

## Requisitos previos

* .NET 6.0 o posterior (el código también funciona con .NET Framework 4.7+)
* Visual Studio 2022 o cualquier IDE de C#
* El paquete NuGet **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

No se requiere configuración adicional; la biblioteca maneja la codificación QR de forma predeterminada.

## Paso 1: Crear el generador de código de barras QR – el núcleo de **create qr barcode**

La primera operación es instanciar `BarcodeGenerator` con el tipo `EncodeTypes.QR` y el texto que deseas codificar.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*¿Por qué este paso?*  
`BarcodeGenerator` es el punto de entrada para todas las tareas de creación de códigos de barras. Al pasar `EncodeTypes.QR`, le indicas a la biblioteca que construya una matriz QR, y el segundo argumento suministra la carga útil. Esta es la parte esencial de **create QR barcode**.

## Paso 2: Establecer el tamaño del módulo – mejora la legibilidad cuando **generate QR code image**

Un código QR está compuesto por pequeños cuadrados llamados módulos. Ajustar la dimensión de píxeles (`XDimension.Pixels`) controla cuán grande aparece cada módulo en la imagen final.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Un valor de `4` píxeles por módulo produce una imagen de 200 × 200 píxeles para una carga útil corta típica, lo que equilibra el tamaño del archivo y la fiabilidad del escaneo. Puedes aumentar el valor para impresiones más grandes o disminuirlo para una visualización compacta en pantalla.

## Paso 3: Habilitar la codificación ECI – la respuesta a **how to enable eci**

ECI (Extended Channel Interpretation) indica a un escáner QR que los datos utilizan un conjunto de caracteres específico, como UTF‑8. Esto es crucial cuando tu carga útil incluye caracteres acentuados, emojis o cualquier símbolo no ASCII.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*¿Por qué habilitar ECI?*  
Sin ECI, el lector QR asume ISO‑8859‑1, lo que puede corromper el texto multilingüe. Configurar `QrEncodeMode` a `ECIEncoding` y seleccionar `UTF8` garantiza que los bytes codificados coincidan con la cadena original.

## Paso 4: Guardar la imagen del código QR – la pieza final para **how to export qr**

Después de configurar el generador, simplemente llamas a `Save`. El método acepta una ruta de archivo y un enum de formato de imagen.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

El formato PNG conserva los bordes nítidos, que los escáneres prefieren. El archivo `QrEncodeModeECIEncoding.png` aparecerá en la carpeta de salida del proyecto (usualmente `bin\Debug\net6.0`).

## Ejemplo completo – de **create qr barcode** a una imagen lista para usar

Juntando todas las piezas, aquí está el programa completo y autónomo:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Salida esperada

Ejecutar el programa crea `UnicodeQr.png`. Abrir el archivo muestra una matriz QR estándar que, al escanearse con un smartphone, se decodifica a:

```
Пример текста с Unicode 🚀
```

Porque **enabled ECI**, el escáner muestra correctamente los caracteres cirílicos y el emoji de cohete.

## Cómo generar una imagen de código QR en diferentes formatos

Si necesitas un JPEG, BMP o SVG en lugar de PNG, simplemente cambia el argumento `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Todos los formatos conservan la misma configuración de codificación, por lo que **how to generate QR** sigue siendo consistente entre los tipos de imagen.

## Cómo exportar QR para aplicaciones web

Las APIs web a menudo devuelven la imagen QR como un arreglo de bytes. Puedes adaptar el código anterior de la siguiente manera:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Este fragmento responde **how to export QR** desde un endpoint del lado del servidor sin tocar el sistema de archivos.

## Errores comunes y mejores prácticas

| Problema | Por qué ocurre | Solución |
|----------|----------------|----------|
| Los escáneres devuelven texto distorsionado | ECI no habilitado cuando la carga útil contiene Unicode | Establecer `QrEncodeMode = ECIEncoding` y `QrECIEncoding = UTF8` |
| La imagen se ve borrosa después de escalar | Valor bajo de `XDimension.Pixels` | Incrementar la dimensión de píxeles (p.ej., `6` o `8`) antes de guardar |
| La ruta del archivo lanza `UnauthorizedAccessException` | Intentar escribir fuera del directorio escribible de la aplicación | Usar una ruta relativa o la carpeta `%TEMP%` |
| El tamaño del archivo PNG es grande | Tamaño de módulo alto + sin compresión | Usar `BarCodeImageFormat.Jpeg` para compresión con pérdida, o reducir `XDimension` |

### Consejo profesional

Cuando **create QR barcode** para imprimir en medios físicos, genera un formato vectorial (`Svg`) y permite que la impresora maneje la rasterización. Las imágenes vectoriales escalan sin perder nitidez, asegurando que el QR siga siendo escaneable a cualquier tamaño.

## Próximos pasos

* **Generate QR code image** con colores personalizados (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Agregar un logotipo en el centro del QR usando `generator.Parameters.Barcode.QR.QrLogo`.
* Explorar otros tipos de códigos de barras (DataMatrix, PDF417) usando la misma clase `BarcodeGenerator`.

Al dominar **create QR barcode**, **generate QR code image**, **how to enable ECI**, y **how to export QR**, puedes incrustar códigos QR robustos y multilingües en cualquier aplicación .NET.

---

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [How to generate QR code java using Aspose.BarCode library](/barcode/english/java/barcode-rendering-techniques/)
- [How to create PDF417 barcode image in C# – complete guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}