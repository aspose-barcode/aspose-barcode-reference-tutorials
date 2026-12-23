---
category: general
date: 2026-12-22
description: Planet 심볼을 사용하여 Python에서 바코드를 생성하는 방법을 배워보세요. 이 단계별 가이드는 빈 바가 있는 플래닛
  바코드를 만드는 방법도 보여줍니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: ko
lastmod: 2026-12-22
og_description: Planet 심볼로지를 사용하여 Python에서 바코드를 생성하는 방법. 맞춤형 크기와 빈 바를 사용해 플래닛 바코드를
  만드는 가이드를 따라보세요.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Python에서 Planet 바코드를 사용하여 바코드 생성하는 방법
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Python에서 Planet 바코드로 바코드를 생성하는 방법
url: /ko/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 파이썬에서 Planet 바코드로 바코드 생성 방법

파이썬에서 **바코드 생성 방법**을 알아야 한다면, 이 가이드는 전체 과정을 단계별로 안내합니다. 또한 **Planet 바코드**를 사용자 정의 차원과 빈 바(bar)로 생성하고 결과를 PNG 이미지로 저장하는 방법도 보여드립니다.

프로그래밍으로 바코드를 생성하면 그래픽 편집기를 수동으로 사용할 필요가 없으며, 모든 스캔이 일관되게 보장됩니다. 이 튜토리얼을 마치면 다음을 할 수 있게 됩니다:

* 필요한 라이브러리를 설치합니다.
* 자체 데이터를 사용해 Planet 바코드 생성기를 초기화합니다.
* 더 세밀한 디테일을 위해 X‑dimension을 조정합니다.
* 빈(채워지지 않은) 바를 사용해 바코드를 렌더링합니다.
* 이미지를 디스크에 저장하고 출력물을 확인합니다.

예제는 **Aspose.BarCode for Python via .NET** 라이브러리를 사용합니다. 이 라이브러리는 150개가 넘는 바코드 심볼을 지원하며, 잘 사용되지 않는 Planet 포맷도 포함합니다.

## 사전 요구 사항

| 요구 사항 | 이유 |
|-------------|--------|
| Python 3.9 이상 | 라이브러리는 .NET 6+를 대상으로 하며, `pythonnet`을 통해 파이썬에 노출됩니다. |
| `pip` (Python 패키지 관리자) | Aspose.BarCode 패키지를 설치하기 위해. |
| 출력 이미지용 쓰기 가능한 디렉터리 | 스크립트가 PNG 파일을 해당 위치에 저장합니다. |

### Aspose.BarCode 패키지 설치

```bash
pip install aspose-barcode
```

.NET 런타임이 없다는 `ImportError`가 발생하면 Microsoft 사이트에서 최신 .NET 6 SDK를 설치하고 `dotnet`이 PATH에 포함되어 있는지 확인하십시오.

## 바코드 생성 방법 – 완전한 파이썬 예제

다음 스크립트는 **Planet 바코드**를 생성하고, 빈 바를 구성하며, 이미지를 `PlanetEmptyBars.png`로 저장하는 자체 포함형 실행 가능한 예제입니다.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**각 단계가 중요한 이유**

1. **Creating the generator** – `BarcodeGenerator` 클래스는 모든 바코드 유형의 진입점입니다. `EncodeTypes.PLANET`을 전달하면 라이브러리에 Planet 심볼을 사용하도록 지시하게 되며, 이는 일부 국가의 우편 서비스에 적합합니다.  
2. **Setting the X‑dimension** – `x_dimension.pixels` 속성은 단일 모듈의 너비를 제어합니다. 값이 `4`이면 더 높은 해상도의 바코드가 생성되어 스캔 가능성을 유지하면서 시각적 디테일이 향상됩니다.  
3. **Empty bar rendering** – `filled_bars`를 `False`로 설정하면 렌더러가 바의 외곽선만 그리게 됩니다. 이는 브랜드나 디자인 제약으로 “속이 빈” 모양이 필요할 때 유용합니다.  
4. **Saving as PNG** – `BarCodeImageFormat.PNG`는 무손실 이미지를 생성하여 신뢰할 수 있는 스캔에 필요한 선명한 가장자리를 보존합니다.

### 예상 출력

스크립트를 실행하면 아래와 유사한 파일이 생성됩니다(이미지는 예시용 자리표시자입니다).

![Planet barcode with empty bars generated by Python](/images/planet-empty-bars.png){: .align-center alt="Python 코드가 생성한 Planet 바코드가 PNG로 저장됨"}

`output/PlanetEmptyBars.png` 파일을 이미지 뷰어에서 열면 숫자 문자열 `123456`을 나타내는 빈 바가 직사각형 패턴으로 표시됩니다. Planet을 지원하는 바코드 리더기로 이미지를 스캔하면 원본 데이터가 반환됩니다.

## 사용자 지정 옵션으로 Planet 바코드 생성 단계

바코드를 더 세부적으로 조정해야 하는 경우, Aspose.BarCode API는 다양한 추가 매개변수를 제공합니다. 아래는 **Planet 바코드** 이미지를 만들 때 흔히 마주치는 변형 예시입니다.

### 이미지 크기 및 배경 색상 조정

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### 전경 색상 변경

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### 다른 포맷으로 내보내기

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### 비숫자 데이터 처리

Planet 바코드는 최대 6자리 숫자만 허용합니다. `"ABC123"`을 인코딩하려 하면 `ArgumentException`이 발생합니다. `generate_planet_barcode`를 호출하기 전에 입력을 검증하십시오.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## 일반적인 함정 및 전문가 팁

| 함정 | 회피 방법 |
|---------|-----------------|
| **Missing .NET runtime** | 최신 .NET 6 SDK를 설치하고 `dotnet --info`가 오류 없이 실행되는지 확인합니다. |
| **Incorrect data length** | Planet 바코드는 최대 6자리 숫자만 허용합니다; 필요에 따라 문자열을 잘라내거나 패딩합니다. |
| **File permission errors** | 쓰기 대상 디렉터리가 존재하고 쓰기 권한이 있는지 확인합니다. 예시와 같이 `os.makedirs(..., exist_ok=True)`를 사용합니다. |
| **Unexpected image size** | 기본 이미지 크기가 인쇄에 너무 작을 수 있으니 `image.width`와 `image.height`를 명시적으로 설정합니다. |
| **Confusing `filled_bars` flag** | `True`는 실선 바를, `False`는 윤곽선만 그립니다. 원하는 시각 스타일에 맞게 플래그를 다시 확인합니다. |

**Pro tip:** 배치로 많은 바코드를 생성할 때는 단일 `BarcodeGenerator` 인스턴스를 재사용하고 `code_text` 속성만 업데이트하십시오. 이렇게 하면 객체 생성 오버헤드가 감소하고 처리 속도가 빨라집니다.

## 바코드 작동 확인

PNG를 저장한 후, 무료 바코드 스캐너 앱(예: ZXing Companion)을 사용해 데이터를 확인할 수 있습니다:

1. 모바일 기기에서 스캐너 앱을 엽니다.
2. 모니터에 표시된 `PlanetEmptyBars.png`에 카메라를 향합니다.
3. 앱에 `123456`(또는 인코딩한 데이터)이 표시됩니다.

스캐너가 오류를 보고하면 다음을 확인하십시오:

* 이미지는 압축되지 않았는지(PNG 사용 권장).
* X‑dimension이 너무 낮게 설정되지 않았는지(값이 2픽셀 미만이면 읽기 어려울 수 있음).
* 바코드 데이터가 Planet의 숫자 전용 규칙을 준수하는지.

## 결론

이 튜토리얼을 통해 파이썬에서 **바코드 생성 방법**을 배우고, 특히 빈 바, 사용자 정의 모듈 크기, PNG 출력이 포함된 **Planet 바코드 생성** 방법을 익혔습니다. 전체 실행 가능한 예제는 Aspose.BarCode 패키지 설치부터 최종 이미지 검증까지 필요한 모든 단계를 보여줍니다.

이제 다음과 같이 확장할 수 있습니다:

* `EncodeTypes.PLANET`을 다른 심볼(`QR`, `Code128`, `DataMatrix` 등)로 교체해 다양한 바코드 생성.
* 바코드 생성을 웹 서비스나 배치 처리 파이프라인에 통합.
* 색상, 크기, 이미지 포맷을 맞춤화해 브랜드 가이드라인에 부합.

코딩을 즐기세요, 그리고 스캔이 언제나 정확하길 바랍니다!

## 다음에 배울 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하며, 밀접하게 관련된 주제를 다룹니다. 각 자료에는 완전한 코드 예제와 단계별 설명이 포함되어 있어 추가 API 기능을 숙달하고 프로젝트에 다양한 구현 방식을 적용하는 데 도움이 됩니다.

- [파이썬으로 Planet 바코드 PNG 만들기](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [파이썬에서 Planet 포맷을 사용해 텍스트가 포함된 바코드 만들기](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [채워진 바와 빈 바가 있는 Planet 바코드 만들기](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}