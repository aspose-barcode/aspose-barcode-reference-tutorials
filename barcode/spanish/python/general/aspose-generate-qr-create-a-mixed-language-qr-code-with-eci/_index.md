---
category: general
date: 2026-12-03
description: Aspose genera códigos QR con soporte ECI en Python – aprende cómo agregar
  ECI y crear un código de barras QR a partir de una cadena que contiene texto en
  varios idiomas.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: es
lastmod: 2026-12-03
og_description: Aspose genera códigos QR con ECI en Python. Esta guía muestra cómo
  agregar ECI, crear un código de barras QR a partir de una cadena y manejar datos
  en varios idiomas.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose genera QR – QR multilingüe con ECI en Python
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose generar QR: crear un código QR multilingüe con ECI en Python'
url: /es/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: crear un código QR multilingüe con ECI en Python

Si necesitas **aspose generate qr** imágenes que contengan más de un idioma, esta guía te muestra cómo hacerlo en solo unas pocas líneas de Python. Aprenderás cómo agregar segmentos ECI (Extended Channel Identifier), combinar texto plano y codificado, y finalmente generar un código de barras QR a partir de una cadena que muestre tanto caracteres en inglés como en ruso.

Generar códigos QR con datos multilingües es un requisito común para etiquetas de envío internacionales, material de marketing multilingüe, o cualquier aplicación que deba incrustar texto Unicode en un solo símbolo. Al final de este tutorial tendrás un script completamente funcional que crea un código QR con soporte ECI, y comprenderás por qué cada paso es importante.

## Prerrequisitos

- Python 3.8 o superior instalado.
- Una licencia activa de **Aspose.BarCode for Python via .NET** (la evaluación gratuita funciona para aprendizaje).
- `pip install aspose.barcode` ejecutado en tu entorno virtual.
- Familiaridad básica con los estándares de códigos QR (opcional pero útil).

> **Consejo profesional:** Mantén tu versión de Aspose actualizada; la última versión (a diciembre 2026) incluye correcciones de errores para el manejo de ECI.

## Paso 1: Importar los espacios de nombres de Aspose requeridos

Lo primero que haces cuando **aspose generate qr** es importar las clases de generación de códigos de barras. Importar solo lo que necesitas mantiene el script ligero.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` proporciona la clase `BarcodeGenerator` que realmente renderiza el símbolo.
- `ExtCodetextBuilder` te permite construir segmentos **qr code with eci**, lo cual es esencial para datos multilingües.

## Paso 2: Construir el codetext extendido

Un **qr barcode from string** puede contener texto plano, texto codificado con ECI, o una combinación de ambos. El `ExtCodetextBuilder` abstrae la sintaxis de bajo nivel requerida por la especificación QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### ¿Por qué usar `add_eci_codetext`?

El paso **how to add eci** es crucial porque los códigos QR usan por defecto la codificación ISO‑8859‑1. Al especificar ECI 26 le indicas al decodificador que los bytes siguientes son UTF‑8, lo que permite que caracteres como “Привет” se interpreten correctamente. Omitir este paso resultaría en una salida distorsionada en la mayoría de los escáneres.

## Paso 3: Recuperar el codetext extendido combinado

Una vez que el constructor tiene tanto los segmentos planos como los de ECI, extraes una única cadena que el generador puede consumir.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

El valor impreso se parece a:

```
Extended codetext: HELLO[ECI26] – Привет
```

La parte entre corchetes es la representación interna del segmento ECI; nunca necesitarás manipularla manualmente nuevamente.

## Paso 4: Generar el código QR usando Aspose

Ahora que tienes el **qr barcode from string**, pásalo a `BarcodeGenerator`. También especificas el tipo de codificación (`QR`) y, opcionalmente, estableces las dimensiones de la imagen o el nivel de corrección de errores.

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### Qué hace el código

- `EncodeTypes.QR` indica a Aspose que use la simbología QR.
- `error_correction = H` maximiza la redundancia, lo cual es útil cuando el QR contiene datos multilingües.
- El método `save` escribe un archivo PNG que puedes abrir en cualquier visor de imágenes.

## Paso 5: Verificar el resultado

Abre `qr_extended.png` con un escáner de smartphone o un decodificador QR en línea que soporte ECI (p. ej., la demo en línea de ZXing). Deberías ver:

```
HELLO – Привет
```

Tanto la palabra en inglés **HELLO** como el saludo ruso **Привет** aparecen correctamente, confirmando que el **qr code with eci** se generó con éxito.

## Problemas comunes y cómo evitarlos

| Problema | Causa | Solución |
|----------|-------|----------|
| Texto ruso distorsionado | Valor ECI faltante o incorrecto | Usa `add_eci_codetext(26, ...)` para UTF‑8 |
| El escáner no puede leer el código | Nivel bajo de corrección de errores | Establece `error_correction` a `Q` o `H` |
| Archivo no guardado | El directorio no existe | Crea la carpeta de destino (`os.makedirs("output", exist_ok=True)`) antes de guardar |
| Error al importar Aspose | Versión del paquete incorrecta | Actualiza con `pip install --upgrade aspose.barcode` |

## Ampliando el ejemplo

Puedes agregar más segmentos de idioma llamando a `add_eci_codetext` repetidamente:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Cada llamada agrega otro segmento ECI, permitiéndote crear un verdadero **mixed language qr** que contiene inglés, ruso, japonés y chino en un solo símbolo.

## Script completo para copiar y pegar rápidamente

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

Ejecuta el script con `python generate_qr.py`. La imagen de salida se encontrará en la carpeta `output`.

## Conclusión

Ahora sabes cómo **aspose generate qr** códigos que combinan segmentos planos y codificados con ECI, habilitando un **qr barcode from string** que contiene contenido multilingüe. Usando `ExtCodetextBuilder` y el método `add_eci_codetext`, puedes crear de forma fiable un **qr code with eci** para cualquier texto Unicode que necesites.

A continuación, explora otras funcionalidades de Aspose como colores personalizados, incrustación de logotipos, o generación por lotes de códigos QR a partir de datos CSV. esos temas amplían naturalmente los conceptos cubiertos aquí y te permiten crear soluciones de códigos de barras robustas y multilingües para entornos de producción.

---

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo generar una imagen de código QR en Python con Aspose.Barcode – Guía completa](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [usar extcodetextbuilder aspose: Generar códigos QR con texto ECI mixto](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Cómo generar un código de barras con ECI usando Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}