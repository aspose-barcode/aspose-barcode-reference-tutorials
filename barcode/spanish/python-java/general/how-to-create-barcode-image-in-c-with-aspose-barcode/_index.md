---
category: general
date: 2026-12-19
description: Aprenda cómo crear una imagen de código de barras en C# — genere un código
  de barras, establezca columnas, establezca filas y guarde archivos PNG usando Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: es
lastmod: 2026-12-19
og_description: Crea una imagen de código de barras en C# rápidamente. Este tutorial
  muestra cómo generar un código de barras, establecer columnas, establecer filas
  y guardar archivos PNG con Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Crear imagen de código de barras en C# – guía paso a paso
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Cómo crear una imagen de código de barras en C# con Aspose.BarCode
url: /es/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo crear una imagen de código de barras en C# con Aspose.BarCode

Si necesitas **crear una imagen de código de barras** en una aplicación .NET, esta guía te muestra una solución completa, lista‑para‑ejecutar. Verás cómo **generar un código de barras**, ajustar su número de columnas, cambiar el número de filas y guardar los resultados como archivos PNG, todo con la biblioteca Aspose.BarCode para C#.

Generar códigos de barras es un requisito común para sistemas de inventario, plataformas de tickets y terminales de punto de venta. Al final de este tutorial tendrás dos archivos PNG (`DatabarCols4.png` y `DatabarRows3.png`) que ilustran cómo controlar el diseño de un código de barras DataBar Expanded Stacked.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* .NET 6.0 SDK o posterior (el código también funciona con .NET Framework 4.6+)
* Visual Studio 2022 o cualquier IDE compatible con C#
* Una referencia NuGet a **Aspose.BarCode** (la prueba gratuita funciona para desarrollo)

Puedes agregar el paquete desde la línea de comandos:

```bash
dotnet add package Aspose.BarCode
```

> **Consejo profesional:** Si planeas generar muchos códigos de barras en lote, reutiliza una única instancia de `BarcodeGenerator` y solo cambia los parámetros que difieran. Esto reduce las asignaciones de memoria.

## Paso 1: Configurar la carpeta de salida

Primero, decide dónde se escribirán los archivos PNG. El código a continuación crea el directorio si no existe.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Paso 2: Crear un generador de códigos de barras y generar el código de barras base

El paso **cómo generar código de barras** utiliza `EncodeTypes.DatabarExpandedStacked`. Este tipo admite configuración de columnas y filas, que modificaremos más adelante.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Paso 3: Cómo establecer columnas – configurar 4 columnas

Un código de barras DataBar puede dividirse en varias columnas. El valor predeterminado es 1 columna, pero puedes cambiarlo con la propiedad `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Por qué importan las columnas:** Más columnas distribuyen los datos horizontalmente, lo que puede ser útil cuando el código de barras debe ajustarse a una etiqueta ancha o cuando los dispositivos de escaneo esperan un diseño específico.

## Paso 4: Cómo establecer filas – configurar 3 filas

Después de guardar la imagen ajustada por columnas, puedes cambiar el número de filas. El paso **cómo establecer filas** lo demuestra.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Por qué importan las filas:** Añadir filas apila el código de barras verticalmente, lo que puede reducir el ancho total de la imagen y mejorar la legibilidad en superficies estrechas.

## Paso 5: Código fuente completo para copiar y pegar rápidamente

A continuación tienes el programa completo y autónomo. Cópialo en un nuevo proyecto de consola (`dotnet new console`) y ejecútalo. Los dos archivos PNG aparecerán en la carpeta `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Salida esperada

Ejecutar el programa muestra mensajes en la consola similares a:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Abre los dos archivos PNG para ver la diferencia visual:

* **DatabarCols4.png** – una sola fila dividida en cuatro columnas horizontales.  
* **DatabarRows3.png** – los mismos datos apilados en tres filas verticales.

Ambas imágenes son **imágenes de código de barras** válidas que pueden ser escaneadas por cualquier lector estándar de DataBar.

## Preguntas frecuentes y casos límite

| Pregunta | Respuesta |
|----------|-----------|
| *¿Puedo usar un tipo de código de barras diferente?* | Sí. Reemplaza `EncodeTypes.DatabarExpandedStacked` por cualquier tipo compatible (p. ej., `EncodeTypes.Code128`). Los ajustes de columna/fila solo se aplican a las familias DataBar. |
| *¿Qué pasa si necesito un formato de imagen distinto?* | Cambia `BarCodeImageFormat.Png` a `Jpeg`, `Bmp` o `Gif`. El método `Save` maneja automáticamente la conversión. |
| *¿Necesito disponer del generador?* | `BarcodeGenerator` implementa `IDisposable`. En un servicio de larga duración, envuélvelo en un bloque `using` o llama a `Dispose()` cuando termines. |
| *¿Cómo establecer el tamaño de la imagen?* | Usa `barcodeGenerator.Parameters.Image.Width` y `Height` antes de llamar a `Save`. |
| *¿Es la prueba gratuita suficiente para producción?* | La prueba desactiva la marca de agua y es adecuada para desarrollo. Compra una licencia para uso en producción. |

## Conclusión

Ahora sabes cómo **crear archivos de imagen de código de barras** en C# usando Aspose.BarCode, cómo **generar un código de barras**, cómo **establecer columnas** y cómo **establecer filas**. El ejemplo completo muestra todo el flujo de trabajo, desde la configuración del proyecto hasta los archivos PNG guardados.

A continuación, podrías explorar:

* Añadir **colores personalizados al código de barras** (`Parameters.Barcode.ForeColor` / `BackColor`)
* Incrustar el código de barras en un PDF con Aspose.PDF
* Generar múltiples códigos de barras en un bucle para etiquetado masivo de inventario

¡Feliz codificación y siéntete libre de experimentar con otras simbologías de códigos de barras y configuraciones de imagen!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo establecer columnas y filas de código de barras con C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [Cómo generar un código de barras con tamaño personalizado y guardar la imagen en C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [Cómo crear una imagen de código de barras con Aspose.Barcode en C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}