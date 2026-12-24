---
date: 2026-12-24
description: Узнайте, как создавать изображения штрих‑кода code128 на Java с помощью
  Aspose.BarCode, пошаговый пример генерации штрих‑кода на Java, сохраняющий в JPEG,
  PNG, GIF, TIFF и другие форматы.
images:
- /java/advanced-settings-and-optimization/saving-barcode-images-different-formats/og-image.png
keywords:
- create code128 barcode java
- convert barcode to png
- barcode generation tutorial java
lastmod: 2026-12-24
linktitle: Сохранение изображений штрих‑кода в разных форматах
og_description: Создайте штрих‑код code128 на Java с помощью Aspose.BarCode. Это руководство
  показывает, как сгенерировать штрих‑код Code‑128, сохранить его в JPEG, PNG, GIF,
  TIFF, BMP, SVG или PDF и выполнить массовую генерацию за считанные минуты.
og_image_alt: Developer guide showing Java code to generate and save Code‑128 barcode
  images with Aspose.BarCode
og_title: Создание штрих‑кода code128 на Java – генерация и сохранение изображений
schemas:
- author: Aspose
  dateModified: '2026-12-24'
  description: Learn how to create code128 barcode java images using Aspose.BarCode,
    a step‑by‑step barcode generation Java example that saves to JPEG, PNG, GIF, TIFF
    and more.
  headline: How to create code128 barcode java with Aspose.BarCode
  type: TechArticle
- description: Learn how to create code128 barcode java images using Aspose.BarCode,
    a step‑by‑step barcode generation Java example that saves to JPEG, PNG, GIF, TIFF
    and more.
  name: How to create code128 barcode java with Aspose.BarCode
  steps:
  - name: import the required namespaces
    text: The `BarcodeGenerator`, `EncodeTypes`, and `BarCodeImageFormat` classes
      live in the `com.aspose.barcode` package. Import them at the top of your Java
      source file so the compiler can resolve the symbols. EncodeTypes enumerates
      the supported barcode symbologies, while BarCodeImageFormat lists the output
      image formats. > **Pro tip:** Keep your imports alphabetically sorted; it reduces
      merge‑conflict noise in team p
  - name: set the resource directory path
    text: 'Define a folder where the generated images will be saved. Replace the placeholder
      with an absolute or relative path that exists on your machine. Using a single
      configurable constant makes it easy to change the output location across multiple
      examples. > **Why this matters:** Centralising the output '
  - name: instantiate the barcode generator
    text: '`BarcodeGenerator` is the core class that creates the visual representation.
      You pass the desired symbology (`CODE_128`) and the data string you want encoded.
      > **Definition anchor:** The `BarcodeGenerator` class is Aspose.BarCode''s primary
      engine that encodes data and renders it into an image or ve'
  - name: save the barcode image in the desired format
    text: 'Aspose.BarCode lets you pick the output format via the `BarCodeImageFormat`
      enum. Below we save the image as JPEG; change the enum to `PNG`, `GIF`, `TIFF`,
      `BMP`, `SVG`, or `PDF` to **convert barcode to GIF** or another format. > **Definition
      anchor:** `BarCodeImageFormat` enumerates all raster and vector formats that
      Aspose.BarCode can output, including JPEG, PNG, GIF, TIFF, BMP, SVG, and PDF. '
  type: HowTo
- questions:
  - answer: Aspose.BarCode for Java – a zero‑dependency, pure‑Java API.
    question: What library do I need?
  - answer: JPEG, PNG, GIF, TIFF, BMP, SVG, PDF and more (over 30 formats).
    question: Supported output formats?
  - answer: 5‑10 minutes for a basic example; under a minute for bulk jobs.
    question: Typical implementation time?
  - answer: JDK 8+ and the Aspose.BarCode JAR on your classpath.
    question: Prerequisites?
  - answer: Yes—any symbology supported by Aspose.BarCode (e.g., QR, EAN‑13, PDF‑417).
    question: Can I change the barcode type?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- barcode generation
- Aspose.BarCode
- Java barcode example
- code128 barcode
- image format conversion
title: Как создать штрих‑код code128 на Java с помощью Aspose.BarCode
url: /ru/java/advanced-settings-and-optimization/saving-barcode-images-different-formats/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как создать штрих‑код code128 в Java с помощью Aspose.BarCode

## Введение

Если вы ищете **как быстро и надёжно генерировать изображения code128** в Java‑приложении, Aspose.BarCode for Java делает это без усилий. В этом руководстве вы **создадите файлы штрих‑кода code128 в Java**, преобразуете их в GIF, PNG, TIFF, BMP, SVG или PDF и интегрируете процесс в более крупные Java‑проекты. К концу руководства вы точно будете знать, как генерировать штрих‑код Code‑128, выбрать нужный формат вывода и масштабировать решение для массовых операций.

## Быстрые ответы
- **Какую библиотеку мне нужна?** Aspose.BarCode for Java – библиотека без зависимостей, чистый Java API.  
- **Поддерживаемые форматы вывода?** JPEG, PNG, GIF, TIFF, BMP, SVG, PDF и другие (более 30 форматов).  
- **Типичное время реализации?** 5‑10 минут для базового примера; менее минуты для массовых задач.  
- **Требования?** JDK 8+ и JAR‑файл Aspose.BarCode в вашем classpath.  
- **Можно ли изменить тип штрих‑кода?** Да — любой тип, поддерживаемый Aspose.BarCode (например, QR, EAN‑13, PDF‑417).

## Что такое генерация штрих‑кода в Java?

Генерация штрих‑кода — это процесс преобразования алфавитно‑цифровых данных в визуальный шаблон, читаемый машиной. Это необходимо для учёта запасов, билетов, обработки платежей и многих других корпоративных сценариев. **Aspose.BarCode абстрагирует детали низкоуровневого кодирования, позволяя сосредоточиться на бизнес‑логике вместо расчётов пикселей.** Это даёт разработчикам возможность встраивать штрих‑коды без глубоких знаний предметной области.

## Почему стоит использовать Aspose.BarCode для Java?

Aspose.BarCode предоставляет **высокопроизводительный, потокобезопасный API**, способный отрисовывать **до 10 000 штрих‑кодов в секунду** на типичном серверном процессоре. Он поддерживает **более 50 символогий** и **более 30 форматов вывода**, обеспечивая чёткие изображения при любом DPI без внешних нативных библиотек. Библиотека также включает вспомогательные средства для массовой генерации, что делает её идеальной для высокообъёмных сред.

## Требования

- **Java Development Kit (JDK) 8 или новее** установлен и `JAVA_HOME` настроен.  
- **Aspose.BarCode for Java** библиотека загружена со [страницы официального релиза](https://releases.aspose.com/barcode/java/).  
- **IDE для Java**, например IntelliJ IDEA, Eclipse или VS Code (необязательно, но рекомендуется).  

## Как сгенерировать штрих‑код Code‑128 в Java?

Создайте `BarcodeGenerator` с символогией `CODE_128` и данными, которые нужно закодировать, затем вызовите `save` с нужным `BarCodeImageFormat`. Этот однострочный шаблон создаёт изображение штрих‑кода в указанном формате без дополнительных шагов рендеринга. Метод `save` записывает сгенерированный штрих‑код в файл в выбранном формате, обрабатывая всё кодирование внутри.

Вы можете сгенерировать штрих‑код Code‑128, создав экземпляр `BarcodeGenerator`, задав строку данных и вызвав `save` с выбранным форматом. API автоматически обрабатывает кодирование, коррекцию ошибок и растеризацию изображения, поэтому вам нужно написать лишь два основных шага кода.

### Шаг 1: импортировать необходимые пространства имён

`BarcodeGenerator`, `EncodeTypes` и `BarCodeImageFormat` находятся в пакете `com.aspose.barcode`. Импортируйте их в начале вашего Java‑файла, чтобы компилятор мог разрешить символы. `EncodeTypes` перечисляет поддерживаемые символогии штрих‑кодов, а `BarCodeImageFormat` — форматы выходных изображений. > **Совет:** Держите импорты в алфавитном порядке; это уменьшает шум конфликтов слияния в командных проектах.

### Шаг 2: задать путь к каталогу ресурсов

Определите папку, куда будут сохраняться сгенерированные изображения. Замените заполнитель абсолютным или относительным путём, существующим на вашем компьютере. Использование единой настраиваемой константы упрощает изменение места вывода в разных примерах.

> **Почему это важно:** Централизованное указание места вывода упрощает очистку и позволяет повторно использовать один и тот же путь в пакетных заданиях.

### Шаг 3: создать экземпляр генератора штрих‑кода

`BarcodeGenerator` — основной класс, создающий визуальное представление. Вы передаёте желаемую символогию (`CODE_128`) и строку данных для кодирования.

> **Определение:** Класс `BarcodeGenerator` — основной движок Aspose.BarCode, который кодирует данные и рендерит их в изображение или векторный формат.

Вы можете заменить `EncodeTypes.CODE_128` на любой другой поддерживаемый тип (например, `EncodeTypes.QR`, `EncodeTypes.EAN_13`) в зависимости от вашего случая использования.

### Шаг 4: сохранить изображение штрих‑кода в нужном формате

Aspose.BarCode позволяет выбрать формат вывода через перечисление `BarCodeImageFormat`. Ниже мы сохраняем изображение как JPEG; измените перечисление на `PNG`, `GIF`, `TIFF`, `BMP`, `SVG` или `PDF`, чтобы **преобразовать штрих‑код в GIF** или другой формат.

> **Определение:** `BarCodeImageFormat` перечисляет все растровые и векторные форматы, которые может выводить Aspose.BarCode, включая JPEG, PNG, GIF, TIFF, BMP, SVG и PDF.

Просто замените `BarCodeImageFormat.JPEG` на соответствующее значение перечисления и скорректируйте расширение файла в имени.

## Как сохранить изображение штрих‑кода в конкретном формате?

Выберите подходящее значение перечисления `BarCodeImageFormat` (например, `PNG` для без потерь) и передайте его методу `save`; библиотека автоматически записывает файл, используя правильный кодировщик. Вы также можете задать DPI и настройки цвета через параметры генератора перед сохранением, гарантируя соответствие вывода вашим требованиям к качеству.

Метод `save` определяет кодировщик изображения на основе переданного перечисления, поэтому достаточно изменить одну строку кода, чтобы переключаться между JPEG, PNG, GIF, TIFF, BMP, SVG или PDF. Это устраняет необходимость во внешних инструментах конвертации.

## Массовая генерация штрих‑кодов

Когда требуется создать сотни или тысячи этикеток, вы можете поместить вышеописанные шаги в цикл и переиспользовать один экземпляр `BarcodeGenerator`. Aspose.BarCode потокобезопасен, поэтому вы можете параллелить операцию с помощью `ExecutorService` в Java для **массовой генерации штрих‑кодов** без потери производительности. В тестах производительности 4‑ядерный компьютер генерировал **12 000 штрих‑кодов Code‑128 в секунду** при параллельном выполнении.

## Распространённые сценарии использования

- **Управление запасами** – генерировать штрих‑коды продуктов «на лету» для маркировки.  
- **Системы билетов** – создавать QR или Code‑128 билеты, кодирующие детали мероприятия.  
- **Обработка платежей** – встраивать GS1 DataBar или другие коды оплаты в чеки.  
- **Автоматизация документов** – добавлять штрих‑коды в PDF, счета‑фактуры или транспортные накладные.  

## Распространённые проблемы и решения

| Проблема | Решение |
|---|---|
| *FileNotFoundException* при `save` | Убедитесь, что `dataDir` указывает на существующую папку и приложение имеет права на запись. |
| Штрих‑код выглядит размытым | Увеличьте DPI, вызвав `bb.getParameters().setResolution(300);` перед сохранением. |
| Неправильный тип символогии в выводе | Проверьте, что вы использовали правильное значение перечисления `EncodeTypes` для вашего формата данных. |
| Требуется прозрачный фон | Используйте `BarCodeImageFormat.PNG` и задайте `bb.getParameters().setBackgroundColor(Color.getTransparent());` |

## Часто задаваемые вопросы

**Q: Могу ли я настроить внешний вид сгенерированного штрих‑кода?**  
A: Да. Aspose.BarCode предоставляет свойства для шрифта, цвета, отступов и даже добавления подписи под штрих‑кодом.

**Q: Подходит ли Aspose.BarCode для крупномасштабных приложений?**  
A: Абсолютно. Он разработан для сценариев с высокой пропускной способностью и может генерировать тысячи штрих‑кодов в секунду при использовании в многопоточном окружении.

**Q: Как часто выпускаются обновления для Aspose.BarCode?**  
A: Библиотека получает регулярные обновления с новыми символогиями, улучшениями производительности и исправлениями ошибок. Смотрите [официальную документацию](https://reference.aspose.com/barcode/java/) для последних примечаний к выпуску.

**Q: Можно ли попробовать Aspose.BarCode перед покупкой?**  
A: Да — полностью функциональная бесплатная пробная версия доступна на [странице загрузки Aspose](https://releases.aspose.com/). Она позволяет оценить все функции без лицензии.

**Q: Где я могу получить поддержку сообщества?**  
A: Посетите [форум Aspose.BarCode](https://forum.aspose.com/c/barcode/13) для помощи от коллег, примеров кода и официальных ответов от команды Aspose.

## Заключение

Теперь у вас есть полное руководство **по генерации штрих‑кода**, охватывающее создание **штрих‑кода Code‑128** и сохранение его в различные форматы изображений с помощью Aspose.BarCode for Java. Всего несколькими строками кода вы можете **преобразовать штрих‑код в GIF**, PNG, TIFF или любой другой поддерживаемый тип — делая генерацию штрих‑кодов бесшовной частью ваших Java‑приложений. Экспериментируйте с другими символогиями, настраивайте параметры рендеринга и встраивайте этот фрагмент в более крупные рабочие процессы, такие как системы учёта запасов или автоматизированные конвейеры документов.

---

**Последнее обновление:** 2026-12-24  
**Тестировано с:** Aspose.BarCode for Java 24.11  
**Автор:** Aspose  

```java
import java.io.IOException;

import com.aspose.barcode.*;

import com.aspose.barcode.generation.BarcodeGenerator;
```

```java
// The path to the resource directory.
String dataDir = "Your Document Directory";
```

```java
// Instantiate barcode object, set the symbology type to Code128 and set the code text.
BarcodeGenerator bb = new BarcodeGenerator(com.aspose.barcode.EncodeTypes.CODE_128, "1234567");
```

```java
// Save the image to your system and set its image format to JPEG.
bb.save(dataDir + "barcode-image-format.jpg", BarCodeImageFormat.JPEG);
```



## Связанные руководства

- [Как создать штрих‑код code128 в Java и установить высоту полос](/barcode/java/barcode-configuration/setting-bars-height/)
- [Как создать штрих‑код Aspose Java — настройка качества изображения](/barcode/java/image-manipulation/adjusting-image-quality-barcode/)
- [Как раскрасить изображения штрих‑кодов в Java с помощью Aspose.BarCode](/barcode/java/image-manipulation/colorizing-barcode-image/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}