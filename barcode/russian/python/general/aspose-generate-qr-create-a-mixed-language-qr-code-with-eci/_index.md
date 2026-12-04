---
category: general
date: 2026-12-03
description: Aspose генерирует QR‑код с поддержкой ECI в Python — узнайте, как добавить
  ECI и создать QR‑штрихкод из строки, содержащей текст на нескольких языках.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: ru
lastmod: 2026-12-03
og_description: Aspose генерирует QR‑код с ECI на Python. Это руководство показывает,
  как добавить ECI, создать QR‑штрихкод из строки и работать с данными на разных языках.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose генерирует QR – QR с несколькими языками и ECI в Python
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
title: 'Aspose generate QR: создать QR‑код с несколькими языками и ECI в Python'
url: /ru/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: создать QR‑код с несколькими языками с ECI в Python

Если вам нужно **aspose generate qr** изображения, содержащие более одного языка, это руководство покажет, как сделать это всего за несколько строк кода на Python. Вы узнаете, как добавить сегменты ECI (Extended Channel Identifier), объединить обычный и закодированный текст и, наконец, создать QR‑штрихкод из строки, отображающий как английские, так и русские символы.

Создание QR‑кодов с данными на разных языках часто требуется для международных транспортных этикеток, многоязычных маркетинговых материалов или любых приложений, которым необходимо внедрить Unicode‑текст в один символ. К концу этого урока у вас будет полностью рабочий скрипт, создающий QR‑код с поддержкой ECI, и вы поймёте, почему каждый шаг важен.

## Предварительные требования

- Установлен Python 3.8 или новее.
- Активная лицензия **Aspose.BarCode for Python via .NET** (бесплатная оценочная версия подходит для обучения).
- Выполнена команда `pip install aspose.barcode` в вашем виртуальном окружении.
- Базовое знакомство со стандартами QR‑кодов (необязательно, но полезно).

> **Pro tip:** Держите вашу версию Aspose в актуальном состоянии; последняя версия (по состоянию на декабрь 2026) содержит исправления ошибок обработки ECI.

## Шаг 1: Импортировать необходимые пространства имён Aspose

Первое, что вы делаете при **aspose generate qr**, — импортируете классы генерации штрихкодов. Импортируя только то, что нужно, вы делаете скрипт легче.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` предоставляет класс `BarcodeGenerator`, который действительно рендерит символ.
- `ExtCodetextBuilder` позволяет создавать сегменты **qr code with eci**, что необходимо для данных на нескольких языках.

## Шаг 2: Построить расширенный codetext

**qr barcode from string** может содержать обычный текст, текст, закодированный с помощью ECI, или их комбинацию. `ExtCodetextBuilder` абстрагирует низкоуровневый синтаксис, требуемый спецификацией QR.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Зачем использовать `add_eci_codetext`?

Шаг **how to add eci** критичен, потому что QR‑коды по умолчанию используют кодировку ISO‑8859‑1. Указав ECI 26, вы сообщаете декодеру, что последующие байты — это UTF‑8, что позволяет правильно интерпретировать такие символы, как «Привет». Пропуск этого шага приведёт к искажённому выводу на большинстве сканеров.

## Шаг 3: Получить объединённый расширенный codetext

После того как билдер имеет как обычный, так и ECI‑сегменты, вы извлекаете одну строку, которую может потреблять генератор.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Напечатанное значение выглядит примерно так:

```
Extended codetext: HELLO[ECI26] – Привет
```

Часть в квадратных скобках — внутреннее представление ECI‑сегмента; вам больше не придётся вручную её изменять.

## Шаг 4: Сгенерировать QR‑штрихкод с помощью Aspose

Теперь, когда у вас есть **qr barcode from string**, передайте её в `BarcodeGenerator`. Вы также указываете тип кодирования (`QR`) и при желании задаёте размеры изображения или уровень коррекции ошибок.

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

### Что делает код

- `EncodeTypes.QR` указывает Aspose использовать символьность QR.
- `error_correction = H` максимизирует избыточность, что полезно, когда QR содержит многоязычные данные.
- Метод `save` записывает PNG‑файл, который можно открыть в любом просмотрщике изображений.

## Шаг 5: Проверить результат

Откройте `qr_extended.png` с помощью сканера смартфона или онлайн‑декодера QR, поддерживающего ECI (например, онлайн‑демо ZXing). Вы должны увидеть:

```
HELLO – Привет
```

Оба слова — английское **HELLO** и русское приветствие **Привет** — отображаются корректно, подтверждая, что **qr code with eci** успешно сгенерирован.

## Частые ошибки и как их избежать

| Проблема | Причина | Решение |
|----------|---------|---------|
| Искажённый русский текст | Отсутствующее или неверное значение ECI | Используйте `add_eci_codetext(26, ...)` для UTF‑8 |
| Сканер не может прочитать код | Низкий уровень коррекции ошибок | Установите `error_correction` в `Q` или `H` |
| Файл не сохранён | Каталог не существует | Создайте целевую папку (`os.makedirs("output", exist_ok=True)`) перед сохранением |
| Ошибка импорта Aspose | Неправильная версия пакета | Обновите с помощью `pip install --upgrade aspose.barcode` |

## Расширение примера

Вы можете добавить больше языковых сегментов, вызывая `add_eci_codetext` многократно:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Каждый вызов добавляет ещё один ECI‑сегмент, позволяя создать действительно **mixed language qr**, содержащий английский, русский, японский и китайский в одном символе.

## Полный скрипт для быстрого копирования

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

Запустите скрипт командой `python generate_qr.py`. Полученное изображение будет находиться в папке `output`.

## Заключение

Теперь вы знаете, как **aspose generate qr** коды, комбинирующие обычные и ECI‑закодированные сегменты, создавая **qr barcode from string**, содержащий многоязычное содержание. Используя `ExtCodetextBuilder` и метод `add_eci_codetext`, вы надёжно создаёте **qr code with eci** для любого необходимого Unicode‑текста.

Далее изучайте другие возможности Aspose, такие как пользовательские цвета, встраивание логотипа или пакетная генерация QR‑кодов из CSV‑данных. Эти темы естественно расширяют рассмотренные здесь концепции и позволяют построить надёжные, многоязычные решения штрихкодов для производственной среды.

---


## Что изучить дальше?


Следующие руководства охватывают тесно связанные темы, построенные на техниках, продемонстрированных в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогающими вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Как сгенерировать изображение QR‑кода в Python с Aspose.Barcode – Полное руководство](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [использовать extcodetextbuilder aspose: Генерация QR‑кодов с смешанным текстом ECI](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Как сгенерировать штрихкод с ECI с помощью Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}