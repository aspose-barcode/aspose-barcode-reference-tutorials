---
category: barcode
date: 2026-12-22
description: Genera un código de barras PDF417 en C# y aprende cómo crear una imagen
  PNG con diseño personalizado—guía rápida para la generación de códigos de barras.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: es
lastmod: 2026-12-22
og_description: Genera un código de barras PDF417 en C# y aprende cómo crear una imagen
  PNG con diseño personalizado. Sigue el ejemplo completo para obtener un archivo
  de código de barras listo‑para‑usar.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Generar código de barras PDF417 y crear PNG de código de barras en C# –
  guía paso a paso
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Generar código de barras PDF417 y crear PNG del código de barras en C#
url: /es/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Generar código de barras PDF417 y crear PNG del código de barras en C#

Si necesitas **generar un código de barras PDF417** para una tarjeta de embarque, boleto o etiqueta de inventario, esta guía te muestra exactamente cómo hacerlo en C#. En las primeras líneas verás un ejemplo completo y ejecutable que crea un código de barras PDF417 y lo guarda como una imagen PNG. También aprenderás **cómo crear PDF417** con un diseño personalizado para que el código de barras se ajuste al tamaño exacto que requieras.

Este tutorial cubre todo lo que necesitas:

* El paquete NuGet necesario y los espacios de nombres.  
* Código paso a paso que inicializa el generador, configura columnas, filas y corrección de errores, y escribe el archivo PNG.  
* Consejos para manejar cadenas de datos grandes, ajustar la resolución de la imagen e incrustar el código de barras en un documento PDF.

No se requiere experiencia previa con bibliotecas de códigos de barras; solo un entorno básico de desarrollo .NET.

## Requisitos previos

* .NET 6.0 SDK o posterior (el código también funciona con .NET Core 3.1+).  
* Visual Studio 2022, VS Code o cualquier IDE compatible con C#.  
* El paquete NuGet **Aspose.BarCode for .NET** (o cualquier biblioteca que exponga un `BarcodeGenerator` con `EncodeTypes.Pdf417`). Instálalo con:

```bash
dotnet add package Aspose.BarCode
```

## Paso 1: Inicializar el generador de código de barras PDF417

La primera línea crea una instancia de `BarcodeGenerator`, indica a la biblioteca que use la simbología PDF417 y suministra los datos que deseas codificar.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Por qué es importante** – `EncodeTypes.Pdf417` selecciona el estándar 2‑D PDF417, que puede almacenar hasta 1 800 caracteres. El constructor también valida la longitud de los datos, de modo que obtienes una excepción temprano si la cadena es demasiado larga.

## Paso 2: Configurar un diseño personalizado (columnas, filas y corrección de errores)

PDF417 te permite controlar el número de columnas y filas, lo que influye directamente en el ancho y la altura del código de barras. Ajustar estos valores te ayuda a encajar el código de barras en un tamaño de etiqueta predefinido.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Por qué podrías cambiar estos ajustes**  

* **Columns** afecta el tamaño horizontal; menos columnas hacen el código de barras más estrecho.  
* **Rows** afecta el tamaño vertical; más filas aumentan la altura pero mejoran la legibilidad en escáneres de baja resolución.  
* **ErrorLevel** agrega datos redundantes, útil cuando el código de barras puede dañarse o imprimirse en un medio de baja calidad.

## Paso 3: Guardar el código de barras como imagen PNG

PNG es sin pérdida, lo que lo hace ideal para impresión y visualización en pantalla. El método `Save` escribe la imagen generada en disco.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Lo que verás** – Aparecerá un archivo llamado `CustomPdf417.png` en la carpeta de tu proyecto. Al abrirlo se muestra un código de barras PDF417 limpio que codifica la URL que proporcionaste.

## Ejemplo completo y ejecutable

Crea un nuevo proyecto de consola (`dotnet new console`), reemplaza el `Program.cs` generado con el código a continuación y ejecútalo. El programa crea el archivo PNG en la misma carpeta que el ejecutable.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Salida esperada en la consola**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Abre el archivo PNG con cualquier visor de imágenes para verificar que el código de barras se haya generado correctamente.

## Manejo de cadenas de datos grandes

PDF417 puede codificar hasta 1 800 caracteres, pero la configuración predeterminada de columnas/filas puede no ser suficiente para cadenas muy largas. Si recibes una `ArgumentException` por filas insuficientes, permite que la biblioteca calcule el tamaño óptimo:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Establecer `AutoSize` en `true` permite que Aspose elija automáticamente la combinación de columnas/filas que se ajuste a los datos, eliminando la necesidad de ajustes manuales.

## Incrustar el código de barras en un PDF (opcional)

Si necesitas el código de barras dentro de un informe PDF, puedes guardarlo en un `MemoryStream` y añadirlo a un documento Aspose.PDF sin escribir un archivo intermedio:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Este enfoque mantiene todo en memoria, lo que es más rápido para servicios web que generan PDFs al vuelo.

## Problemas comunes y cómo evitarlos

| Problema                             | Causa                                   | Solución |
|--------------------------------------|----------------------------------------|----------|
| El código de barras aparece borroso al imprimir | PNG guardado con DPI bajo               | Establece `generator.Parameters.ImageResolution = 300;` antes de `Save`. |
| El escáner no puede leer el código de barras | Corrección de errores insuficiente      | Incrementa `ErrorLevel` (0‑8). |
| Excepción de archivo no encontrado   | Ruta de salida inválida                 | Usa `Path.Combine(Directory.GetCurrentDirectory(), ...)` o proporciona una ruta absoluta. |
| Datos truncados                      | Los datos superan los 1 800 caracteres  | Divide los datos en varios códigos de barras o cambia a una simbología de mayor capacidad (p. ej., QR). |

## Consejo profesional: Añadir texto legible por humanos

Si deseas que el valor codificado aparezca debajo del código de barras, habilita la leyenda:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

El texto se renderizará automáticamente al guardar la imagen.

## Conclusión

Ahora sabes cómo **generar un código de barras PDF417** en C# y **crear archivos PNG de códigos de barras** con un diseño personalizado. El ejemplo completo cubre la inicialización, configuración del diseño, ajuste de corrección de errores, resolución de imagen y guardado del archivo. Secciones opcionales


## ¿Qué deberías aprender a continuación?


Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo generar código de barras PDF417 con Aspose – Guía completa](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Crear un código de barras PDF417 con diseño personalizado en C# usando Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Cómo generar código de barras PDF417 en C# – ejemplo compacto](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}