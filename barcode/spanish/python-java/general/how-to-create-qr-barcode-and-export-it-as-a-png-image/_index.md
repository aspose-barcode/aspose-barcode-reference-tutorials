---
category: general
date: 2026-11-30
description: Crear código de barras QR en C# y guardarlo como una imagen PNG. Aprende
  cómo generar QR, generar micro QR y crear una imagen QR con Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: es
lastmod: 2026-11-30
og_description: Crear código QR en C# y guardarlo como una imagen PNG. Sigue esta
  guía paso a paso para aprender cómo generar QR, generar micro QR y crear una imagen
  QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Cómo crear un código QR y exportarlo como imagen PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Cómo crear un código QR y exportarlo como imagen PNG
url: /es/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo crear un código de barras QR y exportarlo como imagen PNG

Si necesitas **crear un código de barras QR** en una aplicación .NET, esta guía te muestra exactamente **cómo generar códigos QR**, configurar una versión **Micro QR**, y **crear archivos de imagen QR** que pueden usarse en informes, aplicaciones móviles o materiales impresos. La solución funciona con la última versión de Aspose.BarCode para .NET (v23.9) y requiere solo unas pocas líneas de código C#.

Terminarás este tutorial con un archivo PNG listo para usar que contiene un Micro QR (M4) que codifica el texto “ASPOSE”. El mismo enfoque funciona para cualquier cadena, cualquier versión QR y cualquier formato de imagen compatible.

## Requisitos previos

Antes de escribir código, asegúrate de tener:

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 SDK o posterior | Proporciona el runtime para proyectos C#. |
| Visual Studio 2022 (o cualquier IDE que soporte .NET) | Facilita la creación y depuración del proyecto. |
| Paquete NuGet Aspose.BarCode para .NET | Suministra la clase `BarcodeGenerator` usada en el ejemplo. |
| Permiso de escritura en la carpeta de destino | Necesario para que `qrGenerator.Save(...)` tenga éxito. |

Puedes añadir el paquete NuGet con el siguiente comando CLI:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** Si trabajas en una canalización CI/CD, fija la versión del paquete para evitar cambios inesperados que rompan el código.

## Paso 1: Inicializar el generador de códigos de barras QR

La primera línea crea una instancia de `BarcodeGenerator` que sabe que debe producir un código QR (`EncodeTypes.QR`) y que la carga útil codificada es la cadena `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Por qué es importante:**  
`EncodeTypes.QR` indica a la biblioteca que use la simbología QR. Si omites este argumento, el generador volverá al valor predeterminado (Code128), y la imagen resultante no será escaneable como código QR.

## Paso 2: Definir el tamaño del módulo (dimensión en píxeles)

Un código QR está formado por módulos cuadrados. La propiedad `XDimension` controla cuántos píxeles ocupa cada módulo. Establecerla en `4` produce un módulo de 4 × 4 píxeles, lo que equilibra la legibilidad en pantalla y el tamaño del archivo.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Por qué es importante:**  
Si el tamaño del módulo es demasiado pequeño (p. ej., 1 píxel), el código puede volverse ilegible en pantallas de baja resolución. Por el contrario, un módulo muy grande (p. ej., 10 píxeles) inflará el tamaño de la imagen sin aportar un beneficio práctico.

## Paso 3: Elegir la versión Micro QR que necesitas

Los códigos Micro QR vienen en cuatro versiones (M1‑M4). La versión M4 puede almacenar hasta 35 caracteres numéricos o 21 caracteres alfanuméricos, lo que la hace ideal para identificadores cortos. La siguiente línea obliga al generador a usar **la versión Micro QR M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Por qué es importante:**  
Sin especificar explícitamente la versión, la biblioteca elige la versión más pequeña que cabe los datos. Para diseños determinísticos—especialmente cuando necesitas un recuento de módulos conocido para alinearlo con otros gráficos—especificar `VersionM4` garantiza las mismas dimensiones cada vez.

## Paso 4: Guardar el código de barras como una imagen PNG

El paso final escribe el código QR generado en disco. PNG es sin pérdida, lo que preserva los bordes nítidos requeridos para un escaneo fiable.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Importante:** Reemplaza `YOUR_DIRECTORY` con una ruta absoluta o relativa que exista en la máquina donde se ejecuta el código. El método `Save` lanzará una `DirectoryNotFoundException` si la carpeta no existe.

### Resultado esperado

Después de ejecutar el programa, encontrarás un archivo llamado **QRVersionM4.png** en la carpeta de destino. Abrirlo en cualquier visor de imágenes muestra un Micro QR (M4) limpio que codifica la palabra “ASPOSE”. Escanear la imagen con un lector QR de smartphone devuelve el mismo texto.

![QR code generated by Aspose.BarCode showing the text “ASPOSE”. The image is saved as a PNG file.](/images/qr-version-m4.png){: .center width="250"}

*Texto alternativo de la imagen (para SEO y accesibilidad):* **Código de barras QR generado con Aspose.BarCode que muestra cómo crear un código de barras QR y guardarlo como una imagen PNG**.

## Ejemplo completo y ejecutable

A continuación tienes una aplicación de consola autónoma que reúne los cuatro pasos. Copia el código en un nuevo archivo `Program.cs`, restaura los paquetes NuGet y ejecútalo.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Explicación del ejemplo completo**

* Las sentencias `using` importan el espacio de nombres Aspose.BarCode.  
* Toda la configuración se realiza a través de la propiedad `Parameters`, que agrupa los ajustes específicos del código de barras.  
* El método `Save` recibe dos argumentos: el nombre del archivo (incluyendo la ruta) y el formato de imagen deseado (`BarCodeImageFormat.Png`).

Al ejecutar el programa se imprime:

```
QR barcode saved to QRVersionM4.png
```

y crea el archivo de imagen en la misma carpeta que el ejecutable.

## Manejo de variaciones comunes

| Situation | What to change | Reason |
|-----------|----------------|--------|
| **Different payload** | Replace `"ASPOSE"` with any UTF‑8 string (e.g., `"https://example.com"`). | QR codes can encode URLs, contact info, or any short text. |
| **Larger QR version** | Set `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (or any non‑Micro version). | Needed when the data exceeds the capacity of Micro QR. |
| **Higher resolution** | Increase `XDimension.Pixels` to `6` or `8`. | Useful for printing on large surfaces where each module must be clearly visible. |
| **Different image format** | Use `BarCodeImageFormat.Jpeg` or `BarCodeImageFormat.Bmp`. | JPEG reduces file size for web use, BMP may be required by legacy systems. |
| **Transparent background** | Set `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Allows the QR code to be placed over colored UI elements without a white box. |

### Consideraciones de casos límite

* **Permisos de directorio:** Si la aplicación se ejecuta bajo una cuenta de servicio restringida, asegúrate de que la carpeta de destino conceda acceso de escritura.  
* **Caracteres Unicode:** Aspose.BarCode soporta UTF‑8, pero algunos escáneres antiguos pueden no manejar ciertos scripts. Prueba con el hardware de escaneo previsto.  
* **Selección automática de versión:** Cuando omites la configuración `QrVersion`, la biblioteca elige la versión más pequeña que cabe. Esto es conveniente para datos dinámicos pero hace que el tamaño final de la imagen sea impredecible.

## Buenas prácticas para código en producción

1. **Validar la longitud de la entrada** antes de asignarla al generador. Si la cadena supera la capacidad de la versión elegida, la biblioteca lanzará una excepción.  
2. **Encerrar la generación en un bloque `try/catch`** para exponer errores significativos (p. ej., falta de memoria, ruta inválida).  
3. **Cachear el generador** si necesitas producir muchos códigos QR con la misma configuración; solo la cadena de carga útil debe cambiar.  
4. **Liberar el generador** cuando termines (implementa `IDisposable`) para liberar recursos nativos:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Conclusión

Ahora sabes cómo **crear un código de barras QR**, controlar su tamaño, seleccionar una versión **Micro QR** y **crear archivos de imagen QR** en C#. Siguiendo los cuatro pasos—inicialización, dimensionado del módulo, selección de versión y guardado—puedes incrustar códigos QR donde tu aplicación los necesite, desde adjuntos de correo electrónico hasta superposiciones en pantalla.

A continuación, explora temas relacionados como **cómo generar códigos QR** con diferentes niveles de corrección de errores, incrustar logotipos dentro de los símbolos QR, o generar en lote imágenes QR a partir de una lista CSV. Cada uno de estos se basa en los fundamentos cubiertos aquí y puede implementarse con la misma API de Aspose.BarCode.

Siéntete libre de experimentar con módulos más grandes, formatos alternativos o fuentes de datos dinámicas. Si tienes preguntas, la documentación de Aspose.BarCode y los foros de la comunidad ofrecen ejemplos detallados y consejos de solución de problemas. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo crear una imagen de código de barras con Aspose.Barcode – guía paso a paso](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Crear imagen de código de barras y guardar en formato PNG en C# con Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Cómo crear un código de barras micro pdf417 y generar PNG en C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}