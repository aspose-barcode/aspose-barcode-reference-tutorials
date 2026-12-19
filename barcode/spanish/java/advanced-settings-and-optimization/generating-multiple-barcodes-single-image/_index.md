---
date: 2026-12-19
description: Aprenda cómo crear QR code java y generar varios códigos de barras en
  una sola imagen usando Aspose.BarCode for Java. Incluye configuración, código y
  solución de problemas.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Generar varios códigos de barras en una sola imagen
og_description: Crear QR code java y combinar varios tipos de códigos de barras en
  una sola imagen usando Aspose.BarCode for Java. Esta guía paso a paso muestra fragmentos
  de código, consejos de configuración y recomendaciones para la solución de problemas
  para una generación de códigos de barras fiable.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Crear QR code java – generar varios códigos de barras en una imagen
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: Crear QR code java – generar varios códigos de barras en una imagen
url: /es/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crear código QR java – generar varios códigos de barras en una sola imagen

## Introducción

En este tutorial aprenderás **cómo crear QR code java** y combinar varios tipos de códigos de barras diferentes en un solo lienzo usando **Aspose.BarCode for Java**. Ya sea que necesites una etiqueta QR compacta, un código de barras de producto, o una combinación de simbologías 2‑D y lineales, esta guía te lleva paso a paso—desde la configuración del proyecto hasta guardar la imagen combinada final—para que puedas comenzar a integrar la generación de códigos de barras en tus aplicaciones Java de inmediato. El enfoque funciona en Java 8 y versiones posteriores, y el mismo código puede reutilizarse en entornos de escritorio, servidor o Android.

## Respuestas rápidas
- **¿Qué biblioteca debo usar?** Aspose.BarCode for Java provides the most complete set of symbologies.  
- **¿Puedo generar diferentes tipos de códigos de barras juntos?** Yes, you can mix CODE_39, QR, AZTEC, and more on a single canvas.  
- **¿Necesito una licencia para desarrollo?** A free trial works for testing; a commercial license is required for production.  
- **¿Qué versión de Java es compatible?** Java 8 and newer are fully compatible.  
- **¿Es configurable el formato de salida?** You can export the combined image as PNG, JPEG, BMP, or TIFF.

## ¿Qué es create QR code java?

`create QR code java` es el proceso de convertir una cadena de texto en una matriz bidimensional que los smartphones o escáneres de códigos de barras pueden leer. En Java, esta matriz se renderiza como un archivo de imagen que puede mostrarse, imprimirse o incrustarse en otros documentos. Aspose.BarCode for Java se encarga de la codificación, el nivel de corrección de errores y el renderizado de píxeles, por lo que no necesitas gestionar la manipulación de imágenes a bajo nivel tú mismo.

## ¿Por qué usar Aspose.BarCode Java para generar códigos de barras java?

Aspose.BarCode admite más de 50 simbologías—incluyendo QR, Data Matrix, Code 128, AZTEC y códigos lineales tradicionales—lo que lo convierte en una biblioteca de códigos de barras Java versátil. Renderiza imágenes anti‑alias hasta 1200 dpi y puede generar archivos raster de hasta 2000 × 2000 píxeles. La API pure‑Java se ejecuta en cualquier JVM, desde servidores locales hasta contenedores en la nube.

Los beneficios adicionales incluyen salida de alta resolución, amplias opciones de personalización y una API sencilla que funciona en todas las plataformas principales.

## Requisitos previos

- Un sólido dominio de los fundamentos de Java.  
- JDK 8 o superior instalado y configurado en tu `PATH`.  
- El JAR de Aspose.BarCode for Java (descárgalo desde la página oficial de descarga de Aspose.BarCode for Java).  
- Un IDE como IntelliJ IDEA o Eclipse para editar y ejecutar el ejemplo.  
- (Opcional) Un archivo de licencia de prueba si deseas evaluar el conjunto completo de funciones sin restricciones.

## Importar espacios de nombres

Las declaraciones de importación introducen las clases de Aspose.BarCode en el alcance, permitiéndote referenciarlas sin nombres totalmente calificados.  

- `BarcodeGenerator` es la clase principal que crea imágenes de códigos de barras a partir de cadenas de datos.  
- `EncodeTypes` es un enum que especifica qué simbología de código de barras generar.  
- `BarCodeImageFormat` define el formato de imagen de salida para el código de barras generado.

## Paso 1: establecer el directorio de recursos

El **directorio de recursos** es la carpeta en tu sistema de archivos donde se escribirán todas las imágenes de códigos de barras generadas. Definirlo una sola vez mantiene tu proyecto organizado y facilita la limpieza de archivos antiguos.

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## Paso 2: crear una colección de códigos de barras

Un `HashMap<String, EncodeTypes>` almacena la cadena de datos de cada código de barras junto con la simbología que deseas usar. `HashMap` es una colección de Java que asigna claves a valores. Esta colección impulsa el bucle de generación que sigue.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Paso 3: generar imágenes de códigos de barras

El bucle de generación itera sobre el `HashMap`, crea un `BarcodeGenerator` para cada entrada y llama a `generateBarCodeImage()` para obtener un `BufferedImage`.  

`BarcodeGenerator` es la clase principal en Aspose.BarCode for Java que crea imágenes de códigos de barras a partir de cadenas de datos.  

`BufferedImage` es una clase de Java que representa una imagen en memoria, la cual puedes dibujar posteriormente en otro lienzo. Todas las imágenes se añaden a un `ArrayList<BufferedImage>` para su composición posterior. `ArrayList` es una implementación de lista redimensionable en Java.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Paso 4: crear una imagen combinada

Primero, el algoritmo calcula el **ancho máximo** entre todas las imágenes de códigos de barras y la **altura total** necesaria para apilarlas verticalmente con espaciado opcional. Luego crea un `BufferedImage` de ese tamaño y dibuja cada código de barras en el lienzo usando un objeto `Graphics2D`.  

`Graphics2D` es una clase de Java que proporciona capacidades de renderizado 2D para dibujar formas e imágenes. Al reutilizar una única instancia de `Graphics2D` minimizas la sobrecarga de asignación de objetos y mejoras el rendimiento al procesar decenas de códigos de barras.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Paso 5: guardar el resultado

Finalmente, la imagen compuesta se escribe en disco con `ImageIO.write`, usando el formato que especificaste (PNG, JPEG, BMP o TIFF). `ImageIO.write` escribe un `BufferedImage` a un archivo en el formato elegido. La ruta del archivo es relativa al directorio de recursos definido anteriormente, lo que facilita localizar la salida desde tu entorno de desarrollo.

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## Casos de uso comunes para generar múltiples códigos de barras

- **Etiquetas de embalaje** – combina códigos de producto, lote y envío en una sola etiqueta para reducir costos de impresión.  
- **Entradas de eventos** – incrusta identificadores QR, Data Matrix y Code 128 para diferentes estaciones de escaneo en un recinto.  
- **Gestión de inventario** – muestra SKU, datos de etiquetas RFID y números de serie juntos para una auditoría rápida y trazabilidad.  
- **Etiquetas de precios minoristas** – muestra un código de barras UPC junto a un código QR que enlaza a los detalles del producto en línea, todo en una sola hoja imprimible.

## Solución de problemas y consejos

- **Problemas de tamaño de imagen** – ajusta la variable `offset` para aumentar o disminuir el espaciado entre códigos de barras.  
- **Simbología no soportada** – verifica que tu versión de Aspose.BarCode soporte el tipo de código de barras deseado; las versiones más recientes añaden códigos 2‑D adicionales.  
- **Rendimiento** – reutiliza un único objeto `Graphics2D` al generar muchas imágenes en un bucle para minimizar la sobrecarga de asignación de objetos.  
- **Consumo de memoria** – para lotes muy grandes, considera escribir cada código de barras a un archivo temporal y componer usando APIs de streaming para evitar mantener todos los objetos `BufferedImage` en memoria simultáneamente.

## Preguntas frecuentes

**Q: ¿Puedo personalizar la apariencia de códigos de barras individuales en la imagen generada?**  
A: Sí. Usa las propiedades de `BarcodeGenerator` como `setBarColor`, `setBackgroundColor` y `setXDimension` para estilizar cada código de barras de forma independiente antes de añadirlo al lienzo.

**Q: ¿Aspose.BarCode es compatible con diferentes simbologías de códigos de barras?**  
A: Absolutamente. La biblioteca soporta más de 50 simbologías, incluyendo CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13 y AZTEC, como se muestra en este tutorial.

**Q: ¿Cómo integro Aspose.BarCode en mi proyecto Java?**  
A: Descarga el JAR desde la página de descarga de la biblioteca Aspose.BarCode for Java, añádelo al classpath de tu proyecto e importa los espacios de nombres requeridos como se muestra en la sección “Importar espacios de nombres”.

**Q: ¿Puedo usar Aspose.BarCode para aplicaciones comerciales?**  
A: Sí. Compra una licencia en la página de compra de licencias de Aspose.BarCode para eliminar las limitaciones de prueba y obtener soporte completo en producción.

**Q: ¿Existen opciones de prueba disponibles para Aspose.BarCode?**  
A: Por supuesto. Una licencia de prueba gratuita está disponible en la página de descarga de prueba gratuita de Aspose.BarCode, brindándote acceso completo a la API para evaluación.

**Q: ¿Cómo genero un código QR de alta resolución para impresión?**  
A: Configura la propiedad `setResolutionDpi` en el `BarcodeGenerator` antes de llamar a `generateBarCodeImage()`, luego guarda el resultado en un formato sin pérdida como PNG.

**Q: ¿Qué debo hacer si la imagen combinada aparece truncada?**  
A: Verifica que los cálculos de `offset` y del tamaño del lienzo tengan en cuenta correctamente todas las alturas de los códigos de barras; aumentar la altura del lienzo o reducir los tamaños individuales de los códigos de barras resuelve la mayoría de los problemas de truncamiento.

## Artículos relacionados

- [Cómo crear imagen de código de barras Java – agregar borde con Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Cómo generar código de barras Java: guardar en streams con Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Cómo generar código de barras Java e imprimir código de barras con Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Última actualización:** 2026-12-19  
**Probado con:** Aspose.BarCode for Java 24.11  
**Autor:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}