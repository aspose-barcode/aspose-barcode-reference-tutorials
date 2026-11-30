---
category: general
date: 2026-11-30
description: Guardar imagen QR en C# configurando el modo QR, personalizando el código
  de barras y creando un código QR extendido con texto UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: es
lastmod: 2026-11-30
og_description: Guardar imagen QR en C# configurando el modo QR, personalizando el
  código de barras y añadiendo texto UTF‑8 para crear un código QR extendido.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Guardar imagen QR con modo personalizado en C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Guardar imagen QR con modo personalizado y texto extendido en C#
url: /es/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Guardar imagen QR con modo personalizado y texto extendido en C#

Si necesitas **guardar imagen QR** mientras controlas el modo de codificación, esta guía te muestra exactamente cómo hacerlo. Aprenderás a establecer el modo QR, personalizar la apariencia del código de barras y crear un código QR extendido que combina varios conjuntos de caracteres, incluido texto UTF‑8.

Generar un código QR que contenga diferentes codificaciones es útil cuando deseas incrustar datos multilingües en un solo símbolo. El ejemplo a continuación utiliza la biblioteca Aspose.BarCode para .NET, pero los conceptos se aplican a cualquier API de generación de QR que admita texto extendido.

## Guardar imagen QR – guía paso a paso

Las siguientes secciones te guiarán a través de cada acción requerida. Cada fragmento de código está completo y listo para ejecutarse.

### Requisitos previos

- .NET 6.0 o posterior (el ejemplo está dirigido a .NET 6)
- Paquete NuGet Aspose.BarCode para .NET (`Install-Package Aspose.BarCode`)
- Un IDE o editor de tu elección (Visual Studio, VS Code, Rider, etc.)

### Código fuente completo

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Qué hace el programa**

1. **Crear un constructor para texto de código QR extendido** – el `QrExtCodetextBuilder` te permite concatenar múltiples segmentos ECI (Interpretaciones de Canal Extendidas).
2. **Agregar ECIs** para Windows‑1251, UTF‑8 y UTF‑16BE, mostrando exactamente **cómo agregar texto UTF8** junto a otras codificaciones.
3. **Añadir texto plano** (`"!!!"`) que no necesita un marcador ECI.
4. **Instanciar `BarcodeGenerator`** con `EncodeTypes.QR` y el texto de código combinado.
5. **Establecer el modo de codificación QR** a `ExtendedCodetext`, respondiendo **cómo establecer el modo QR**.
6. **Personalizar el código de barras** – el tamaño de píxel y el texto visible ilustran **cómo personalizar QR**.
7. **Guardar la imagen QR** como archivo PNG, cumpliendo el objetivo principal de **guardar imagen QR**.

### Cómo establecer el modo QR para texto extendido

La especificación QR define varios modos de codificación (Numérico, Alfanumérico, Byte, Kanji). Cuando necesitas mezclar conjuntos de caracteres, debes habilitar el modo **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Establecer esta propiedad indica al generador que respete los marcadores ECI que agregaste con `QrExtCodetextBuilder`. Sin este modo, la biblioteca trataría toda la cadena como una única secuencia de bytes, perdiendo el diseño multilingüe previsto.

### Cómo personalizar la apariencia del QR

Personalizar un código QR es más que simplemente cambiar su tamaño. Puedes controlar:

| Propiedad                              | Efecto |
|----------------------------------------|--------|
| `XDimension.Pixels`                    | Ancho de un solo módulo QR (píxel) |
| `CodeTextParameters.TwoDDisplayText`  | Texto mostrado bajo el símbolo QR |
| `BarCodeColor` (opcional)              | Color de primer plano de las barras |
| `BackgroundColor` (opcional)           | Color de relleno del fondo |

Ejemplo del código:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Estas configuraciones te dan un código QR que es tanto escaneable como estéticamente alineado con tu interfaz.

### Crear código QR extendido con múltiples codificaciones

El `QrExtCodetextBuilder` abstrae la sintaxis ECI de bajo nivel. Cada llamada a `AddECICodetext` crea un segmento:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – útil para scripts cirílicos.
- **UTF‑8** – cubre la mayoría de los idiomas modernos, por lo que a menudo se pregunta **cómo agregar UTF8**.
- **UTF‑16BE** – requerido para ciertos caracteres de Asia Oriental.

Cuando se llama a `GetExtendedCodetext()`, el constructor devuelve una única cadena que contiene los marcadores ECI apropiados. El generador QR entonces inserta cada segmento exactamente como lo definiste.

### Cómo agregar texto UTF‑8 a un código QR

Agregar UTF‑8 es una sola línea:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Debido a que el generador QR ya está en modo **ExtendedCodetext**, el segmento UTF‑8 se codifica usando el identificador ECI correcto (26). Esto garantiza que los escáneres que comprendan ECIs decodifiquen el texto correctamente.

### Verificar que la imagen se guardó

Después de ejecutar el programa, deberías ver un archivo llamado `QrEncodeModeExtendedCodetext.png` en el directorio de ejecución. Al abrir el archivo se revela un símbolo QR con tres bloques de texto distintos codificados dentro. Escanear el código con un lector QR moderno muestra:

```
Aspose
常に先
を行く!!!
```

Si el archivo falta, verifica que la aplicación tenga permiso de escritura en la carpeta de destino.

## Errores comunes y consejos profesionales

- **No olvides establecer `QrEncodeMode`** – sin esto, los marcadores ECI se ignoran y el QR se convierte en una secuencia de bytes simple.
- **El tamaño de píxel importa** – un valor inferior a 2 px puede hacer que el símbolo sea ilegible en pantallas de baja resolución.
- **UTF‑8 vs UTF‑16** – elige UTF‑8 a menos que tengas un requisito específico para UTF‑16, porque UTF‑8 produce un símbolo QR más pequeño.
- **Pruebas** – siempre prueba el código QR generado con al menos dos aplicaciones de escáner diferentes (p. ej., Cámara Android, ZXing) para confirmar que todos los segmentos ECI se interpretan correctamente.

## Conclusión

Ahora sabes cómo **guardar imagen QR** mientras controlas el modo QR, personalizas las propiedades visuales y construyes un **código QR extendido** que combina varias codificaciones de caracteres, incluido **cómo agregar texto UTF8**. El ejemplo completo demuestra cada paso, desde construir el texto de código extendido hasta guardar el archivo PNG final.

Desde aquí puedes explorar:

- Agregar niveles de corrección de errores (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Incrustar logotipos o imágenes dentro del símbolo QR
- Generar otros códigos de barras 2‑D (DataMatrix, Aztec) con técnicas de texto extendido similares

¡Siéntete libre de experimentar con diferentes ECIs, tamaños de módulo y colores para que coincidan con la identidad de tu aplicación. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo guardar código de barras como imagen – guía completa en C#](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Crear imagen de código de barras y guardar en formato PNG en C# con Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Cómo generar imagen de código QR en Python con Aspose.Barcode – Guía completa](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}