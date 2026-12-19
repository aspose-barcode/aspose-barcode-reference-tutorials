---
date: 2026-12-19
description: Узнайте, как создать QR code java и генерировать несколько barcodes на
  одном изображении с помощью Aspose.BarCode for Java. Включает настройку, код и устранение
  неполадок.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Генерация нескольких barcodes на одном изображении
og_description: Создайте QR code java и объедините несколько типов barcode в одно
  изображение с помощью Aspose.BarCode for Java. Это пошаговое руководство показывает
  фрагменты кода, советы по настройке и рекомендации по устранению неполадок для надёжной
  генерации barcode.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Создать QR code java – генерировать несколько barcodes на изображении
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
title: Создать QR code java – генерировать несколько barcodes на одном изображении
url: /ru/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создать QR‑код java – создать несколько штрихкодов на одном изображении

## Введение

В этом руководстве вы узнаете **как создать QR‑код java** и объединить несколько разных типов штрихкодов на едином холсте с помощью **Aspose.BarCode for Java**. Независимо от того, нужен ли вам компактный QR‑ярлык, штрихкод продукта или комбинация 2‑D и линейных символогий, это руководство проведёт вас через каждый шаг — от настройки проекта до сохранения итогового комбинированного изображения — чтобы вы могли сразу начать интегрировать генерацию штрихкодов в свои Java‑приложения. Подход работает на Java 8 и новее, и тот же код можно использовать в настольных, серверных или Android‑средах.

## Быстрые ответы
- **Какую библиотеку использовать?** Aspose.BarCode for Java предоставляет самый полный набор символогий.  
- **Можно ли генерировать разные типы штрихкодов вместе?** Да, вы можете смешивать CODE_39, QR, AZTEC и другие на одном холсте.  
- **Нужна ли лицензия для разработки?** Бесплатная пробная версия подходит для тестирования; для продакшна требуется коммерческая лицензия.  
- **Какая версия Java поддерживается?** Java 8 и новее полностью совместимы.  
- **Можно ли настроить формат вывода?** Вы можете экспортировать комбинированное изображение в PNG, JPEG, BMP или TIFF.

## Что такое create QR code java?

`create QR code java` — процесс преобразования текстовой строки в двумерную матрицу, которую могут считывать смартфоны или сканеры штрихкодов. В Java эта матрица отображается как файл изображения, который можно показывать, печатать или встраивать в другие документы. Aspose.BarCode for Java занимается кодированием, уровнем коррекции ошибок и рендерингом пикселей, поэтому вам не нужно управлять низкоуровневой обработкой изображений вручную.

## Почему стоит использовать Aspose.BarCode Java для generate barcodes java?

Aspose.BarCode поддерживает более 50 символогий — включая QR, Data Matrix, Code 128, AZTEC и традиционные линейные коды — что делает её универсальной Java‑библиотекой для штрихкодов. Она рендерит сглаженные изображения до 1200 dpi и может генерировать растровые файлы размером до 2000 × 2000 пикселей. Чистый Java‑API работает на любой JVM, от локальных серверов до облачных контейнеров.

Дополнительные преимущества включают вывод высокого разрешения, обширные возможности настройки и простой API, который работает на всех основных платформах.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть:

- Твёрдое понимание основ Java.  
- Установленный JDK 8 или новее, добавленный в `PATH`.  
- JAR‑файл Aspose.BarCode for Java (скачайте со страницы официального скачивания Aspose.BarCode for Java).  
- IDE, например IntelliJ IDEA или Eclipse, для редактирования и запуска примера.  
- (Опционально) Файл пробной лицензии, если хотите оценить полный набор функций без ограничений.

## Импорт пространств имён

Операторы импорта позволяют использовать классы Aspose.BarCode без указания полностью квалифицированных имён.  

- `BarcodeGenerator` — основной класс, создающий изображения штрихкодов из строк данных.  
- `EncodeTypes` — перечисление, указывающее, какую символогию штрихкода генерировать.  
- `BarCodeImageFormat` определяет формат выходного изображения для созданного штрихкода.

## Шаг 1: задать каталог ресурсов

**Каталог ресурсов** — это папка в вашей файловой системе, куда будут записываться все сгенерированные изображения штрихкодов. Определив его один раз, вы упорядочите проект и упростите очистку старых файлов.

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

## Шаг 2: создать коллекцию штрихкодов

`HashMap<String, EncodeTypes>` хранит строку данных каждого штрихкода вместе с выбранной символогией. `HashMap` — это коллекция Java, сопоставляющая ключи со значениями. Эта коллекция управляет циклом генерации, который следует далее.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Шаг 3: генерировать изображения штрихкодов

Цикл генерации проходит по `HashMap`, создаёт `BarcodeGenerator` для каждой записи и вызывает `generateBarCodeImage()`, получая `BufferedImage`.  

`BarcodeGenerator` — основной класс в Aspose.BarCode for Java, создающий изображения штрихкодов из строк данных.  

`BufferedImage` — класс Java, представляющий изображение в памяти, которое позже можно нарисовать на другом холсте. Все изображения добавляются в `ArrayList<BufferedImage>` для последующего композитинга. `ArrayList` — реализует изменяемый список в Java.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Шаг 4: создать комбинированное изображение

Сначала алгоритм вычисляет **максимальную ширину** среди всех изображений штрихкодов и **общую высоту**, необходимую для вертикального размещения их с возможным отступом. Затем создаётся `BufferedImage` нужного размера, и каждый штрихкод рисуется на холсте с помощью объекта `Graphics2D`.  

`Graphics2D` — класс Java, предоставляющий возможности 2‑D рендеринга для рисования фигур и изображений. Переиспользуя один экземпляр `Graphics2D`, вы минимизируете накладные расходы на создание объектов и повышаете производительность при обработке десятков штрихкодов.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Шаг 5: сохранить результат

Наконец, составное изображение записывается на диск с помощью `ImageIO.write`, используя указанный вами формат (PNG, JPEG, BMP или TIFF). `ImageIO.write` сохраняет `BufferedImage` в файл выбранного формата. Путь к файлу относителен ранее заданному каталогу ресурсов, что упрощает поиск вывода из среды разработки.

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

## Типичные сценарии использования генерации нескольких штрихкодов

- **Этикетки упаковки** — объединяйте коды продукта, партии и доставки на одной этикетке, чтобы сократить расходы на печать.  
- **Билеты на мероприятия** — встраивайте QR, Data Matrix и идентификаторы Code 128 для разных пунктов сканирования на площадке.  
- **Управление запасами** — отображайте SKU, данные RFID‑метки и серийные номера вместе для быстрой проверки и прослеживаемости.  
- **Торговые ценники** — показывайте штрихкод UPC рядом с QR‑кодом, ведущим к онлайн‑описанию продукта, всё на одном печатном листе.

## Устранение неполадок и советы

- **Проблемы с размером изображения** — отрегулируйте переменную `offset`, чтобы увеличить или уменьшить расстояние между штрихкодами.  
- **Неподдерживаемая симвология** — проверьте, поддерживает ли ваша версия Aspose.BarCode требуемый тип штрихкода; новые релизы добавляют дополнительные 2‑D коды.  
- **Производительность** — переиспользуйте один объект `Graphics2D` при генерации множества изображений в цикле, чтобы снизить накладные расходы на создание объектов.  
- **Потребление памяти** — при очень больших партиях рассматривайте запись каждого штрихкода во временный файл и композитинг через потоковые API, чтобы не держать все `BufferedImage` в памяти одновременно.

## Часто задаваемые вопросы

**В: Можно ли настроить внешний вид отдельных штрихкодов в сгенерированном изображении?**  
О: Да. Используйте свойства `BarcodeGenerator`, такие как `setBarColor`, `setBackgroundColor` и `setXDimension`, чтобы стилизовать каждый штрихкод независимо перед добавлением его на холст.

**В: Совместима ли Aspose.BarCode с различными символогиями штрихкодов?**  
О: Абсолютно. Библиотека поддерживает более 50 символогий, включая CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13 и AZTEC, как показано в этом руководстве.

**В: Как интегрировать Aspose.BarCode в мой Java‑проект?**  
О: Скачайте JAR со страницы загрузки библиотеки Aspose.BarCode for Java, добавьте его в classpath проекта и импортируйте необходимые пространства имён, как показано в разделе «Импорт пространств имён».

**В: Можно ли использовать Aspose.BarCode в коммерческих приложениях?**  
О: Да. Приобретите лицензию на странице покупки лицензий Aspose.BarCode, чтобы снять ограничения пробной версии и получить полную поддержку в продакшн‑среде.

**В: Есть ли пробные варианты для Aspose.BarCode?**  
О: Конечно. Бесплатная пробная лицензия доступна на странице бесплатного пробного скачивания Aspose.BarCode, предоставляя полный доступ к API для оценки.

**В: Как сгенерировать QR‑код высокого разрешения для печати?**  
О: Установите свойство `setResolutionDpi` у `BarcodeGenerator` перед вызовом `generateBarCodeImage()`, затем сохраните результат в без потерь формат, например PNG.

**В: Что делать, если комбинированное изображение выглядит обрезанным?**  
О: Убедитесь, что расчёты `offset` и размеров холста правильно учитывают высоту всех штрихкодов; увеличение высоты холста или уменьшение размеров отдельных штрихкодов решает большинство проблем с обрезкой.

## Смежные статьи

- [Как создать изображение штрихкода Java – добавить границу с Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Как генерировать штрихкод Java: сохранять в потоки с Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Как генерировать штрихкод Java и печатать штрихкод с Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Последнее обновление:** 2026-12-19  
**Тестировано с:** Aspose.BarCode for Java 24.11  
**Автор:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}