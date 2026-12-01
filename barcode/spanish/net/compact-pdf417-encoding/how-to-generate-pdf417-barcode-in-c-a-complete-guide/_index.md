---
category: general
date: 2026-11-30
description: Aprende cómo generar códigos de barras PDF417 en C# y reducir el tamaño
  del código de barras. Este tutorial paso a paso muestra cómo establecer el tamaño
  del código de barras y guardar la imagen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: es
lastmod: 2026-11-30
og_description: Genera códigos de barras PDF417 en C# rápidamente. Sigue esta guía
  para aprender cómo generar la imagen del código de barras, reducir su tamaño y establecer
  el tamaño del código de barras para obtener resultados óptimos.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Generar código de barras PDF417 en C# – guía completa paso a paso
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Cómo generar código de barras PDF417 en C# – una guía completa
url: /es/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo generar código de barras PDF417 en C# – una guía completa

Si necesitas **generar código de barras PDF417** para un ticket móvil, una tarjeta de identificación o una etiqueta de inventario, este tutorial te muestra exactamente cómo hacerlo. Verás cómo generar una imagen de código de barras, reducir su tamaño y establecer las dimensiones exactas del código de barras con solo unas pocas líneas de código C#.

En las secciones siguientes aprenderás a configurar el generador de códigos de barras, ajustar las dimensiones del módulo, elegir la cantidad de columnas, habilitar el modo compacto y, finalmente, guardar el resultado como un archivo PNG. No se requieren herramientas externas, solo la biblioteca Aspose.BarCode for .NET (o cualquier API compatible) y un entorno de desarrollo .NET.

---

## Lo que necesitarás

Antes de comenzar, asegúrate de tener:

* .NET 6.0 o posterior (el código funciona con .NET Core y .NET Framework)
* Una referencia al paquete NuGet **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Familiaridad básica con la sintaxis de C# y Visual Studio (o tu IDE preferido)

Estos requisitos previos garantizan que el código se compile sin configuración adicional.

---

## Generar código de barras PDF417 con C# (paso principal)

El primer paso es crear una instancia de `BarcodeGenerator` y especificar el tipo `EncodeTypes.Pdf417`. Esto indica a la biblioteca qué simbología usar.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*Por qué es importante*: Instanciar el generador con `EncodeTypes.Pdf417` selecciona automáticamente las reglas de codificación correctas para PDF417, que es un código de barras lineal apilado capaz de almacenar grandes cantidades de datos.

---

## Cómo establecer el tamaño del código de barras – ajustando dimensiones del módulo

El tamaño visual de un código de barras está determinado por la **dimensión del módulo (X)**, que define el ancho del elemento más pequeño. Puedes controlarlo en píxeles:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Establecer `XDimension.Pixels` en **2** produce un código de barras compacto pero legible. Valores mayores aumentan el ancho total, mientras que valores menores hacen el código de barras más estrecho. Ajusta este valor para que coincida con la DPI de la impresora o la resolución de la pantalla.

---

## Cómo generar la imagen del código de barras – eligiendo columnas y formato

PDF417 permite especificar el número de columnas, lo que influye en el equilibrio entre la altura y el ancho del código de barras. Menos columnas generan un código de barras más alto; más columnas lo hacen más ancho.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Después de configurar las columnas, puedes generar la imagen en cualquier formato compatible (PNG, JPEG, BMP, etc.). PNG es sin pérdida y funciona bien para la mayoría de los escenarios de UI.

---

## Cómo reducir el tamaño del código de barras – habilitando el modo compacto

Cuando necesitas una huella más pequeña, habilita el **modo compacto** truncando el código de barras. Esto elimina el relleno innecesario y reduce el tamaño final de la imagen sin comprometer la integridad de los datos.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*Consejo*: El modo compacto es especialmente útil para aplicaciones móviles donde el espacio en pantalla es limitado.

---

## Guardar el código de barras generado – paso final

Finalmente, escribe el código de barras en un archivo. El método `Save` acepta una ruta de archivo y un enum de formato de imagen.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Cuando ejecutes el programa, `CompactPdf417.png` contendrá un código de barras PDF417 nítido que respeta los ajustes de tamaño que definiste.

---

## Ejemplo completo y ejecutable

Unir todas las piezas produce un programa autocontenido que puedes copiar, pegar y ejecutar:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Salida esperada**: La consola imprime la ruta del archivo, y la imagen PNG muestra un código de barras PDF417 compacto que codifica la cadena `"Åspóse.Barcóde©"`.

---

## Preguntas comunes y manejo de casos límite

| Pregunta | Respuesta |
|----------|-----------|
| *¿Qué pasa si los datos contienen más caracteres de los que un solo símbolo PDF417 puede contener?* | PDF417 divide automáticamente los datos en varias filas. Puedes aumentar `Columns` o dejar que la biblioteca maneje el desbordamiento de filas. |
| *¿Puedo cambiar el nivel de corrección de errores?* | Sí. Usa `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Los niveles más altos aumentan la redundancia pero también el tamaño. |
| *¿Cómo generar un código de barras con fondo transparente?* | Establece `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` antes de llamar a `Save`. |
| *¿Se admite Unicode?* | Absolutamente. El ejemplo usa caracteres como `Å` y `©`. La biblioteca los codifica usando UTF‑8 internamente. |
| *¿Qué pasa si necesito un JPEG en lugar de PNG?* | Reemplaza `BarCodeImageFormat.Png` por `BarCodeImageFormat.Jpeg`. Ajusta la calidad mediante `barcodeGenerator.Parameters.Image.JpegQuality`. |

---

## Mejores prácticas y consejos de rendimiento

* **Reutiliza el generador** si necesitas crear muchos códigos de barras en un bucle—solo cambia la propiedad `CodeText` en lugar de recrear el objeto.
* **Cachea los valores de XDimension** al generar códigos de barras para la misma DPI de impresora para evitar recalcular el tamaño.
* **Valida los datos de entrada** antes de codificar; PDF417 lanza una excepción para cadenas nulas o vacías.
* **Descarta los objetos** cuando termines (por ejemplo, envuelve el generador en un bloque `using`) para liberar los recursos nativos rápidamente.

---

## Próximos pasos

Ahora que sabes **cómo generar la imagen del código de barras**, **cómo reducir el tamaño del código de barras** y **cómo establecer el tamaño del código de barras**, puedes explorar temas relacionados:

* **Incrustar el código de barras en un PDF** – usa Aspose.PDF para colocar el PNG directamente en una página del documento.
* **Escanear códigos de barras PDF417** – integra `BarcodeReader` de Aspose.BarCode para decodificar la imagen que acabas de crear.
* **Generación dinámica de códigos de barras en ASP.NET Core** – devuelve el PNG como respuesta HTTP para renderizado en tiempo real.

Cada una de estas extensiones se basa en los conceptos cubiertos en esta guía y amplía la utilidad de tu flujo de trabajo con códigos de barras.

---

## Conclusión

Ahora tienes un método completo y listo para producción para **generar código de barras PDF417** en C#. Al configurar las dimensiones del módulo, la cantidad de columnas y el modo compacto controlas **cómo establecer el tamaño del código de barras** y **cómo reducir el tamaño del código de barras**, mientras que la llamada `Save` muestra **cómo generar la imagen del código de barras** en formato PNG. Experimenta con diferentes configuraciones, integra el código en tus propios servicios y disfruta de una generación de códigos de barras fiable sin herramientas externas.

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo generar código de barras PDF417 en C# y establecer el tamaño del código de barras](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Cómo generar código de barras PDF417 en C# – guía paso a paso](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Cómo generar código de barras micro PDF417 en C# – guía paso a paso](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}