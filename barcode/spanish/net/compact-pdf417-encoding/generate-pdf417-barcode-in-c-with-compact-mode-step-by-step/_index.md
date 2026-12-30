---
category: barcode
date: 2026-12-30
description: Genera códigos de barras PDF417 en C# rápidamente. Aprende cómo habilitar
  el modo compacto, establecer el número de columnas y guardar el resultado como una
  imagen PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: es
lastmod: 2026-12-30
og_description: Generar código de barras PDF417 en C# usando Aspose.BarCode. Esta
  guía muestra cómo habilitar el modo compacto, establecer columnas y generar una
  imagen PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Generar código de barras PDF417 en C# – tutorial de modo compacto
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Generar código de barras PDF417 en C# con modo compacto – guía paso a paso
url: /es/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Generar código de barras PDF417 en C# con modo compacto – guía paso a paso

Si necesitas **generar un código de barras PDF417 en C#**, esta guía te lleva paso a paso por una solución completa y lista para ejecutar. Verás cómo la biblioteca Aspose.BarCode crea un símbolo PDF417 compacto, personaliza el tamaño del módulo y guarda el resultado como un archivo PNG.

Generar un código de barras PDF417 es común cuando tienes que codificar grandes cantidades de datos para boletos, tarjetas de embarque o etiquetas de inventario. Al final de este tutorial tendrás un programa de consola independiente que produce una imagen de código de barras PDF417 compacto con solo unas pocas líneas de código.

## Qué cubre este tutorial

* Instalar el paquete NuGet **Aspose.BarCode**.  
* Configurar la X‑dimensión (tamaño del módulo) y el número de columnas.  
* Habilitar el modo compacto truncando el símbolo.  
* Guardar el código de barras como una imagen PNG y verificar la salida.  

**Requisitos previos**: SDK .NET 6+ , un IDE compatible con C# (Visual Studio, VS Code, Rider) y una conexión a Internet para instalar el paquete NuGet. No se requiere experiencia previa con códigos de barras.

## Paso 1: Instalar la biblioteca Aspose.BarCode

Abre una terminal en la carpeta de tu proyecto y ejecuta:

```bash
dotnet add package Aspose.BarCode
```

El paquete `Aspose.BarCode` proporciona `BarcodeGenerator`, `EncodeTypes` y el enum `BarCodeImageFormat` utilizado en el ejemplo.

## Paso 2: Crear la estructura de una aplicación de consola

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Por qué cada línea es importante

* **Inicializar el generador** – `EncodeTypes.Pdf417` selecciona la simbología PDF417. El texto de ejemplo muestra el soporte Unicode; PDF417 puede codificar cualquier conjunto de caracteres de 8 bits.  
* **X‑dimensión** – Controla el tamaño físico de cada módulo (el cuadrado negro o blanco más pequeño). Un valor de `2` píxeles produce una imagen nítida adecuada para la mayoría de pantallas.  
* **Columnas** – Ajusta el ancho del código de barras. Menos columnas hacen el símbolo más estrecho pero aumentan el número de filas.  
* **Modo compacto** – Establecer `Truncate = true` elimina filas de relleno innecesarias, produciendo un símbolo más compacto.  
* **Guardar** – El método `Save` escribe la imagen en disco. `BarCodeImageFormat.Png` ofrece compresión sin pérdida, ideal para procesamiento posterior o impresión.

## Configuraciones adicionales de PDF417 que pueden ser útiles

| Configuración | Descripción | Valor típico |
|---------------|-------------|--------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Máximo de filas; `0` permite que la biblioteca calcule automáticamente. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Nivel de corrección de errores (0‑8). Valores más altos aumentan la redundancia. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Número de palabras de corrección de errores. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Margen blanco alrededor del código de barras (píxeles). | `10` |

Experimenta con estos valores para cumplir requisitos específicos del escáner o restricciones visuales.

## Cómo funciona el modo compacto – análisis profundo

El modo compacto funciona truncando el símbolo después de la última fila de datos. La biblioteca determina el número mínimo de filas necesario para almacenar tu carga útil y descarta cualquier fila de relleno vacía. Esto reduce la altura total, lo cual es especialmente útil para la emisión de boletos móviles donde el espacio de pantalla es limitado.

> **Consejo profesional:** Cuando habilites `Truncate`, siempre prueba el código de barras con el escáner objetivo. Algunos escáneres heredados esperan el símbolo de tamaño completo y pueden rechazar versiones truncadas. Los escáneres modernos, sin embargo, manejan PDF417 compacto sin problemas.

## Cálculo dinámico del número de columnas

Si necesitas un código de barras que se ajuste a un ancho específico, calcula el número de columnas basándote en el tamaño de módulo deseado:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Ajustar el número de columnas en tiempo de ejecución te permite generar códigos de barras que se adaptan a diferentes tamaños de etiquetas o componentes de UI.

## Salida esperada

Ejecutar el programa crea un archivo llamado **CompactPdf417.png** en la carpeta del proyecto. La imagen se parece a la ilustración a continuación:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Código de barras PDF417 compacto renderizado como una imagen PNG"}

El código de barras contiene la cadena Unicode `"Åspóse.Barcóde©"` y se renderiza en modo compacto, por lo que ocupa menos filas que un símbolo PDF417 estándar.

## Errores comunes y cómo evitarlos

1. **Los caracteres Unicode no se renderizan** – Asegúrate de que la cadena fuente esté codificada como UTF‑8. El constructor `BarcodeGenerator` lo maneja automáticamente, pero si lees el texto de un archivo, ábrelo con `Encoding.UTF8`.  
2. **X‑dimensión demasiado pequeña** – Valores por debajo de `1` píxel pueden producir una salida borrosa en impresoras de alta resolución. Mantén `1` px o más.  
3. **Incompatibilidad del escáner con el modo compacto** – Prueba con el hardware real. Si un escáner falla, establece `Truncate = false` como alternativa.  
4. **Problemas con la ruta del archivo** – Usa una ruta absoluta o `Path.Combine(Environment.CurrentDirectory, "output.png")` para evitar errores de permisos.

## Recapitulación del código fuente completo



## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Generar códigos de barras PDF417 con Aspose.BarCode para .NET – Codificación PDF417 compacta](/barcode/english/net/compact-pdf417-encoding/)
- [Generar código de barras PDF417 como PNG en C# – guía paso a paso](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [Cómo generar código de barras micro PDF417 en C# – guía paso a paso](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)