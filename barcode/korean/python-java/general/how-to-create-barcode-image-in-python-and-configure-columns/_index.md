---
category: general
date: 2026-12-30
description: Python에서 바코드 이미지를 빠르게 만들기—맞춤 열로 Databar Expanded Stacked 바코드를 생성하고, 텍스트를
  추가하며, 바코드를 PNG로 저장하는 방법을 배우세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: ko
lastmod: 2026-12-30
og_description: 이 튜토리얼로 파이썬에서 바코드 이미지를 생성하세요. 텍스트가 포함된 바코드를 만들고, 열을 설정하며, 바코드를 PNG
  파일로 저장하는 방법을 배웁니다.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Python에서 바코드 이미지 만들기 – 단계별 가이드
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Python으로 바코드 이미지를 만들고 열을 설정하는 방법
url: /ko/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Python에서 바코드 이미지 생성 및 열 구성 방법

Python 코드로 **바코드 이미지** 파일을 생성해야 한다면, 이 가이드가 정확히 어떻게 하는지 보여줍니다. 사용자 지정 텍스트를 포함한 Databar Expanded Stacked 바코드를 생성하고, 열 수를 구성한 뒤 PNG 파일로 저장합니다.  

많은 개발자들이 **텍스트가 포함된 바코드 생성** 방법과 동시에 열 개수와 같은 레이아웃 세부 사항을 제어하는 방법을 궁금해합니다. 이 튜토리얼은 그 질문에 답하고 바로 실행할 수 있는 예제를 제공합니다.

필요한 라이브러리 설치부터 바코드 매개변수 커스터마이징, 최종 이미지 디스크에 쓰기까지 모든 단계를 차근차근 따라갑니다. 별도의 외부 문서는 필요 없습니다—코드를 복사해 실행하면 보고서, 라벨, 웹 페이지 등에 삽입할 수 있는 바코드 이미지를 얻을 수 있습니다.

## Prerequisites

시작하기 전에 다음이 준비되어 있는지 확인하세요:

* Python 3.8+ 설치
* `python-barcode` 패키지 또는 `BarcodeGenerator` 클래스를 제공하는 바코드 SDK(예시에서는 가상의 `aspose.barcode` 스타일 API를 사용하지만 대부분의 라이브러리에 적용됩니다)
* 이미지를 저장하려는 디렉터리에 대한 쓰기 권한

아직 라이브러리를 설치하지 않았다면 다음을 실행하세요:

```bash
pip install aspose-barcode
```

> **Pro tip:** 가상 환경(`python -m venv venv`)을 사용하면 종속성을 격리할 수 있습니다.

## Step 1: Import the barcode classes and create the generator

**바코드 이미지** 파일을 **생성**하려면 먼저 원하는 심볼과 인코딩할 텍스트를 지정해 생성기 객체를 인스턴스화해야 합니다.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Why this step matters*: `BarcodeGenerator`는 바코드 유형(`EncodeTypes.DatabarExpandedStacked`)과 사람이 읽을 수 있는 텍스트를 연결합니다. 텍스트 인수를 생략하면 생성된 이미지가 비어 있거나 기본 데이터가 들어가게 되어 **텍스트가 포함된 바코드 생성**의 목적을 상실합니다.

## Step 2: How to configure columns for the barcode

기본적으로 Databar Expanded Stacked 형식은 단일 열을 사용합니다. 시각적 밀도를 조정하려면 `data_bar` 매개변수 그룹의 `columns` 속성을 설정하면 됩니다.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Understanding the column setting

* **What it does:** 열 개수를 늘리면 인코딩된 데이터가 더 많은 수직 슬라이스에 걸쳐 배치되어 바코드가 넓어지지만, 큰 크기로 인쇄했을 때 스캐너가 읽기 쉬워집니다.  
* **When to use it:** 라벨에 충분한 가로 공간이 있거나 스캔 신뢰성을 높여야 할 경우 열 구성을 권장합니다.  
* **Edge case:** 허용 범위(보통 1‑4) 밖의 값을 `columns`에 지정하면 예외가 발생합니다. 사용자 입력에서 온 값이라면 항상 검증하세요.

## Step 3: How to save barcode as an image file

생성기가 완전히 구성되었으니 이제 **바코드** 출력을 PNG 파일(또는 지원되는 다른 형식)로 **저장**할 수 있습니다. `save` 메서드는 대상 경로와 이미지 형식 열거형을 인수로 받습니다.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Why this matters*: `save` 작업은 래스터 표현을 디스크에 기록하므로 PDF, HTML 페이지에 파일을 삽입하거나 직접 인쇄할 수 있습니다. `BarCodeImageFormat.PNG`를 사용하면 무손실 압축과 높은 호환성을 보장합니다.

### Expected output

위의 세 단계를 실행하면 `DatabarExpandedCols4.png`라는 파일이 생성됩니다. 파일을 열면 아래 그림과 유사한 **바코드 이미지**가 표시됩니다:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Python으로 생성한 Databar Expanded Stacked 바코드(4열) PNG 저장"}

이미지에는 바코드 아래에 인코딩된 텍스트 “Databar Expanded Stacked long”이 포함되어 있어 **텍스트가 포함된 바코드 생성**에 성공했음을 확인할 수 있습니다.

## Full, runnable example

모든 내용을 하나로 합치면 `create_barcode.py`에 복사‑붙여넣기만 하면 실행 가능한 스크립트가 됩니다:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

이 스크립트를 실행하면 앞서 설명한 PNG 파일이 동일하게 생성됩니다. 필요에 따라 `columns` 값, `EncodeTypes` 열거형, 텍스트 문자열을 자유롭게 변경해 보세요.

## Common questions and troubleshooting

| 질문 | 답변 |
|----------|--------|
| **다른 바코드 유형을 생성할 수 있나요?** | 예. `EncodeTypes.DatabarExpandedStacked`를 `EncodeTypes.Code128` 또는 `EncodeTypes.QR`와 같은 지원되는 enum 값으로 교체하면 됩니다. |
| **디렉터리가 존재하지 않으면 어떻게 해야 하나요?** | `save` 메서드가 `FileNotFoundError`를 발생시킵니다. 먼저 디렉터리를 생성하세요 (`os.makedirs(output_dir, exist_ok=True)`). |
| **이미지 형식을 어떻게 변경하나요?** | 다른 `BarCodeImageFormat` 값을 전달합니다. 예: `BarCodeImageFormat.JPEG` 또는 `BarCodeImageFormat.BMP`. |
| **이미지 해상도를 설정하는 방법이 있나요?** | 예. `save` 호출 전에 `generator.parameters.image.resolution`을 조정합니다. |
| **바코드를 PDF에 삽입해야 하면 어떻게 하나요?** | 먼저 PNG를 생성한 다음 PDF 라이브러리(`reportlab` 등)를 사용해 이미지를 삽입합니다. |

## Tips for production use

* **입력값 검증** – 사용자 입력이 있을 경우 텍스트를 반드시 정제하여 인젝션 공격을 방지하세요.  
* **생성된 이미지 캐시** – 동일한 바코드가 반복 요청될 경우 PNG를 저장해 두고 디스크 또는 CDN에서 제공하면 효율적입니다.  
* **배치 처리** – 생성 로직을 루프에 감싸 여러 바코드를 한 번에 만들고, 성능을 위해 단일 `BarcodeGenerator` 인스턴스를 재사용하세요.

## Conclusion

이제 Python에서 **바코드 이미지** 파일을 **생성**, **텍스트가 포함된 바코드 생성**, **열 구성**, 그리고 **PNG로 저장**하는 방법을 알게 되었습니다. 생성기 초기화 → 열 개수 조정 → 이미지 쓰기의 세 단계만 따르면 재고 시스템부터 자동 보고서 생성까지 모든 Python 기반 워크플로에 바코드를 손쉽게 삽입할 수 있습니다.

더 깊이 탐구하고 싶나요? QR 코드를 생성하거나 색상을 조정하고, `reportlab`을 사용해 직접 PDF에 출력하는 등 여기서 다룬 기본 원리를 확장해 보세요. 동일한 기본 개념을 바탕으로 부드러운 학습 곡선을 경험할 수 있습니다.

Happy coding!

## What Should You Learn Next?

다음 튜토리얼들은 이 가이드에서 다룬 기술을 기반으로 하여 관련 주제를 자세히 다룹니다. 각 리소스는 완전한 코드 예제와 단계별 설명을 제공하므로 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용하는 데 도움이 됩니다.

- [Python에서 Aspose.BarCode로 바코드 이미지 생성 방법](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [QR 바코드 생성 및 PNG 이미지로 내보내는 방법](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [Python으로 우편 바코드 이미지 생성 방법](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)