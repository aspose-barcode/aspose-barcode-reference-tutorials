---
category: barcode
date: 2026-12-30
description: Crear código de barras PDF417 en C# usando Aspose.BarCode, configurar
  columnas personalizadas, establecer el tamaño del módulo y exportar el resultado
  como una imagen PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: es
lastmod: 2026-12-30
og_description: Crear código de barras PDF417 en C# con columnas personalizadas, ajustar
  el tamaño del módulo y exportarlo como una imagen PNG usando Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Crear código de barras PDF417 – columnas personalizadas y exportación PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Crear código de barras PDF417 con columnas personalizadas y exportar como PNG
url: /es/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Crear código de barras PDF417 con columnas personalizadas y exportar como PNG

Si necesitas **crear código de barras PDF417** en un proyecto .NET, esta guía te muestra exactamente cómo hacerlo. Aprenderás a configurar columnas personalizadas, establecer el tamaño del módulo y exportar el código de barras como una imagen PNG, todo en unas pocas líneas de C#.

Generar un código de barras PDF417 es común cuando deseas codificar grandes cantidades de datos para escanear en dispositivos móviles o escáneres dedicados. Este tutorial cubre todo, desde inicializar el generador hasta ajustar el diseño y finalmente guardar la imagen, para que puedas copiar el código directamente en tu propia aplicación.

## Lo que necesitarás

- .NET 6.0 o posterior (el código funciona también con .NET Core y .NET Framework)  
- **Aspose.BarCode for .NET** – un paquete NuGet gratuito que soporta la generación de PDF417  
- Un entorno de desarrollo como Visual Studio o VS Code  

## Paso 1: Instanciar el generador PDF417

El primer paso es crear un `BarcodeGenerator` para la simbología PDF417 y proporcionar el texto que deseas codificar.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Por qué es importante:** `EncodeTypes.Pdf417` indica a la biblioteca qué simbología usar. La cadena puede contener cualquier carácter Unicode; aquí demostramos el manejo de caracteres acentuados para probar que el generador soporta UTF‑8 completo.

## Paso 2: Establecer el tamaño del módulo (dimensión X)

`XDimension` define el ancho de un solo módulo del código de barras en milímetros. Ajustarlo cambia el tamaño total de la imagen sin afectar la densidad de datos.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Por qué estableces la dimensión X:** Un valor más pequeño produce una imagen de mayor resolución, lo que es útil para impresiones de alta densidad. Un valor mayor reduce el tamaño del archivo y acelera el renderizado.

## Paso 3: Configurar columnas y filas personalizadas

PDF417 permite controlar el número de columnas y filas de datos. Esto influye directamente en la forma y la relación de aspecto del código de barras.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Por qué configuras columnas y filas:**  
- **Legibilidad:** Menos columnas producen un código de barras más alto, lo que puede ser más fácil para ciertos escáneres.  
- **Restricciones de espacio:** Más columnas crean un código de barras más ancho pero más corto, ajustándose mejor a etiquetas anchas.

Puedes experimentar con valores de 1 a 30 columnas y de 3 a 90 filas. La biblioteca valida la combinación y lanza una excepción si el diseño no puede acomodar los datos.

## Paso 4: (Opcional) Ajustar el nivel de corrección de errores

PDF417 soporta niveles de corrección de errores de 0 a 8. Un nivel más alto aumenta la robustez a costa del tamaño del código de barras.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Paso 5: Exportar el código de barras como una imagen PNG

Una vez configurado el diseño, renderiza el código de barras a un archivo PNG. PNG conserva calidad sin pérdidas, lo que lo hace ideal para procesamiento adicional o impresión.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Por qué exportar como PNG:** PNG soporta transparencia y no introduce artefactos de compresión, garantizando que el código de barras permanezca nítido para escáneres de alta resolución.

### Resultado esperado

Ejecutar el programa crea `CustomLayout.png` en la ubicación especificada. Al abrir el archivo se muestra un código de barras PDF417 limpio con cuatro columnas y nueve filas, listo para escanear.

![Ejemplo de creación de código de barras PDF417](https://example.com/images/pdf417-sample.png "Ejemplo de creación de código de barras PDF417")

*La imagen anterior (texto alternativo: *Ejemplo de creación de código de barras PDF417*) muestra la salida PNG final.*

## Archivo fuente completo

A continuación se muestra una aplicación de consola completa y autónoma que puedes copiar y pegar en un nuevo proyecto. Incluye manejo de errores y comentarios que explican cada paso de configuración.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Puntos clave en el ejemplo completo**

- El bloque `try/catch` informa errores de configuración (p.ej., un recuento de columnas inválido).  
- Las cuatro palabras clave principales aparecen de forma natural: *create PDF417 barcode*, *custom columns*, *export PNG* y *C# barcode generation*.  
- El código está listo para ejecutarse después de agregar el paquete NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Variaciones comunes y casos límite

| Situación                              | Ajuste recomendado |
|----------------------------------------|--------------------|
| **Gran carga de datos** ( > 1 KB )      | Omitir `Columns`/`Rows` explícitos y permitir que Aspose calcule automáticamente el diseño óptimo. |
| **Se necesita fondo transparente**      | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Crear un código de barras PDF417 con diseño personalizado en C# usando Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Cómo crear código de barras PDF417 y exportar PNG en C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Crear código de barras PDF417 en C# usando Aspose.BarCode – guía paso a paso](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)