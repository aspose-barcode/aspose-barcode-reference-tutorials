---
date: 2026-12-13
description: Узнайте, как установить пользовательский размер barcode Java и генерировать
  изображения barcode с помощью Aspose.BarCode for Java за несколько простых шагов.
images:
- /java/advanced-settings-and-optimization/configuring-custom-size-barcode/og-image.png
keywords:
- custom barcode size java
- barcode size for printing
- custom barcode for labels
- how to set barcode size
lastmod: 2026-12-13
linktitle: Настройка пользовательского размера barcode
og_description: Узнайте, как установить пользовательский размер barcode Java с помощью
  Aspose.BarCode for Java. Это руководство показывает пошаговый код для управления
  размерами barcode при печати и интеграции в пользовательский интерфейс.
og_image_alt: Guide showing Java code to configure exact barcode dimensions with Aspose.BarCode
og_title: Как установить пользовательский размер barcode Java с Aspose.BarCode
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to set custom barcode size java and generate barcode images
    using Aspose.BarCode for Java in a few simple steps.
  headline: How to set custom barcode size java with Aspose.BarCode
  type: TechArticle
- questions:
  - answer: Yes, Aspose.BarCode for Java supports a wide range of symbologies. Replace
      `EncodeTypes.CODE_39_STANDARD` with the desired type, such as `EncodeTypes.QR`
      or `EncodeTypes.DATA_MATRIX`.
    question: Can I customize the symbology type for my barcode?
  - answer: Yes, you can explore the capabilities of Aspose.BarCode by obtaining a
      free trial **[from the Aspose releases page](https://releases.aspose.com/)**.
    question: Is there a trial version available?
  - answer: Refer to the comprehensive documentation **[Aspose.BarCode Java reference](https://reference.aspose.com/barcode/java/)**
    question: Where can I find detailed documentation?
  - answer: Visit the Aspose.BarCode forum **[Aspose.BarCode community forum](https://forum.aspose.com/c/barcode/13)**
    question: How can I get support for any issues or queries?
  - answer: Yes, you can acquire a temporary license **[on the temporary license page](https://purchase.aspose.com/temporary-license/)**
    question: Is there a temporary license option available?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- custom barcode size
- Aspose.BarCode
- Java barcode
- barcode for printing
- custom barcode for labels
title: Как установить пользовательский размер barcode Java с Aspose.BarCode
url: /ru/java/advanced-settings-and-optimization/configuring-custom-size-barcode/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как установить пользовательский размер штрихкода java с Aspose.BarCode

## Введение

Если вы разработчик Java, которому нужен **custom barcode size java**, Aspose.BarCode for Java делает это простым. В этом руководстве вы узнаете, как создать изображение штрихкода в Java с точными шириной и высотой, которые вам нужны, получая полный контроль над макетом, печатью и интеграцией в пользовательский интерфейс.

## Быстрые ответы
- **Какую библиотеку мне нужно?** Aspose.BarCode for Java (доступна бесплатная пробная версия).  
- **Могу ли я задать точную ширину и высоту?** Да — используйте свойства `ImageWidth` и `ImageHeight` в миллиметрах.  
- **Нужна ли лицензия для разработки?** Временная или пробная лицензия подходит для тестирования; для продакшн требуется полная лицензия.  
- **Какие символьные наборы штрихкодов поддерживают пользовательский размер?** Большинство 1‑D и 2‑D символогий, включая Code 39, QR и DataMatrix.  
- **Сколько времени занимает реализация?** Обычно менее 10 минут для базового штрихкода с пользовательским размером.

## Что такое custom barcode size java?

Custom barcode size java позволяет задавать физические размеры генерируемого изображения вместо использования алгоритма автоматического масштабирования библиотеки. Это важно, когда точный размер в миллиметрах имеет значение для этикеток, чеков или встроенных PDF, поскольку гарантирует, что печатный штрихкод соответствует спецификациям дизайна и остаётся считываемым на различных устройствах.

## Почему настраивать пользовательские размеры штрихкода?

Вы настраиваете пользовательские размеры, чтобы гарантировать, что печатный штрихкод соответствует требованиям сканеров, идеально вписывается в окружающие элементы интерфейса и соответствует отраслевым нормативам по размерам. Точный контроль также уменьшает размер файла и предотвращает сдвиги макета в адаптивных дизайнах, экономя вас от дорогостоящей перепечати.

## Предварительные требования

- Базовые знания программирования на Java.  
- Среда разработки Java (IDE, JDK 8+).  
- Библиотека Aspose.BarCode for Java установлена — скачайте её **[со страницы загрузки Aspose.BarCode Java](https://releases.aspose.com/barcode/java/)**.  

## Импорт пространств имён

Пакет `com.aspose.barcode` предоставляет все необходимые классы для работы со штрихкодами. Импортируйте следующие классы в начале вашего Java‑файла:

```java
import com.aspose.barcode.generation.AutoSizeMode;
import com.aspose.barcode.generation.BarcodeGenerator;
```

## Шаг 1: установить путь к каталогу ресурсов

Определите, куда будет сохранено сгенерированное изображение штрихкода. Использование отдельной папки `dataDir` помогает поддерживать порядок в проекте и избегать `FileNotFoundException`.

```java
// The path to the resource directory.
String dataDir = "Your Document Directory";
```

> **Pro tip:** Используйте абсолютный путь или путь, относительный к папке `resources` вашего проекта, чтобы избежать `FileNotFoundException`.

## Шаг 2: создать объект штрихкода

Класс `BarcodeGenerator` создаёт и настраивает изображения штрихкодов. **`BarcodeGenerator` — это основной класс, представляющий изображение штрихкода и предоставляющий свойства для размера, символогии и формата вывода.** Создайте экземпляр `BarcodeGenerator`, укажите символогию (например, Code 39) и данные для кодирования. `EncodeTypes` — это перечисление, перечисляющее все поддерживаемые символогии штрихкодов.

```java
// Instantiate barcode object, Set the Code text for the barcode and the
// symbology type to Code39Standard
BarcodeGenerator generator = new BarcodeGenerator(com.aspose.barcode.EncodeTypes.CODE_39_STANDARD,
        "1234567890");
```

Вы можете заменить `EncodeTypes.CODE_39_STANDARD` любой другой поддерживаемой символогией, такой как `EncodeTypes.QR` или `EncodeTypes.DATA_MATRIX`.

## Шаг 3: отключить автоматический размер

Отключите автоматическое масштабирование, чтобы применить собственные размеры:

```java
// Set auto size false
generator.getParameters().setAutoSizeMode(AutoSizeMode.NEAREST);
```

Режим `NEAREST` отключает авто‑размер, сохраняя при этом читаемость штрихкода.

## Шаг 4: задать высоту

Укажите желаемую высоту в миллиметрах. Здесь мы задаём **50 mm**. Свойство `ImageHeight` задаёт высоту изображения штрихкода в миллиметрах.

```java
// Set height
generator.getParameters().getImageHeight().setMillimeters(50);
```

## Шаг 5: задать ширину

Определите ширину в миллиметрах — в этом примере **120 mm**. Свойство `ImageWidth` задаёт ширину изображения штрихкода в миллиметрах.

```java
// Set width
generator.getParameters().getImageWidth().setMillimeters(120);
```

> **Почему миллиметры?** Использование физических единиц гарантирует, что штрихкод будет печататься точного размера независимо от DPI экрана.

## Шаг 6: сохранить изображение

Наконец, сгенерируйте и сохраните изображение штрихкода в ранее определённый каталог:

```java
// Save the image
generator.save(dataDir + "barcode-custom-size.jpg");
```

Метод `save` автоматически создаёт JPEG высокого качества (вы также можете выбрать PNG, BMP и т.д.).

## Что происходит под капотом?

Когда вы вызываете `save`, Aspose.BarCode рендерит штрихкод, используя точно заданные ширину и высоту, кодирует данные и записывает файл изображения в выбранном формате. Поскольку авто‑размер отключён, библиотека соблюдает указанные вами размеры, создавая штрихкод, который идеально вписывается в ваш макет.

## Распространённые проблемы и решения

| Проблема | Причина | Решение |
|----------|---------|----------|
| Штрихкод выглядит растянутым | Соотношение ширины/высоты несовместимо с символогией | Сохраняйте рекомендованное соотношение сторон для выбранной символогии (см. документацию Aspose). |
| Сканер не может считать штрихкод | Размеры слишком малы | Убедитесь, что размер соответствует минимуму по спецификации штрихкода (например, высота 15 mm для Code 39). |
| Изображение не сохраняется | Неверный путь `dataDir` | Используйте `new File(dataDir).mkdirs();` перед сохранением или укажите абсолютный путь. |

## Часто задаваемые вопросы

**Q: Могу ли я настроить тип символогии для моего штрихкода?**  
A: Да, Aspose.BarCode for Java поддерживает широкий набор символогий. Замените `EncodeTypes.CODE_39_STANDARD` на нужный тип, например `EncodeTypes.QR` или `EncodeTypes.DATA_MATRIX`.

**Q: Доступна ли пробная версия?**  
A: Да, вы можете изучить возможности Aspose.BarCode, получив бесплатную пробную версию **[со страницы релизов Aspose](https://releases.aspose.com/)**.

**Q: Где можно найти подробную документацию?**  
A: Обратитесь к обширной документации **[Aspose.BarCode Java reference](https://reference.aspose.com/barcode/java/)** для получения подробной информации о Aspose.BarCode for Java.

**Q: Как получить поддержку по вопросам или проблемам?**  
A: Посетите форум Aspose.BarCode **[Aspose.BarCode community forum](https://forum.aspose.com/c/barcode/13)**, чтобы получить помощь и связаться с сообществом.

**Q: Есть ли возможность получить временную лицензию?**  
A: Да, вы можете приобрести временную лицензию **[на странице временной лицензии](https://purchase.aspose.com/temporary-license/)** для тестирования.

**Q: Могу ли я генерировать изображение штрихкода java в формате PNG вместо JPEG?**  
A: Конечно. Используйте `generator.save(dataDir + "barcode.png", com.aspose.barcode.BarCodeImageFormat.PNG);` для вывода PNG.

**Q: Что если позже понадобится встроить штрихкод в PDF?**  
A: После генерации изображения вы можете загрузить его в любую PDF‑библиотеку (например, Aspose.PDF) и разместить на странице с помощью API вставки изображений библиотеки.

**Q: Обрабатывает ли Aspose.BarCode крупные пакетные операции?**  
A: Да, API обрабатывает тысячи штрихкодов в минуту на стандартном серверном оборудовании благодаря потоковой архитектуре, которая избегает загрузки полного изображения в память.

## Заключение

Следуя этим семи простым шагам, вы сможете контролировать точную ширину и высоту любого штрихкода, сгенерированного с помощью Aspose.BarCode for Java. Такой уровень точности помогает соответствовать стандартам печати, поддерживать аккуратный UI‑макет и соблюдать отраслевые нормативы — без потери надёжности сканирования.

---

**Last Updated:** 2026-12-13  
**Tested With:** Aspose.BarCode for Java 24.11  
**Author:** Aspose

## Связанные руководства

- [Создать штрихкод с Aspose — установить размеры X и Y в Java](/barcode/java/barcode-configuration/managing-x-y-dimension-barcode/)
- [Как сгенерировать штрихкод в Java: создание и установка размера для полного изображения](/barcode/java/barcode-basics/creating-setting-size-whole-picture-barcode/)
- [Как создать небольшие этикетки со штрихкодом в Java с помощью Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/getting-minimum-barcode-size/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}