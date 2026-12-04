---
category: general
date: 2026-12-03
description: Aspose가 Python에서 ECI 지원 QR 코드를 생성합니다 – ECI를 추가하고 혼합 언어 텍스트가 포함된 문자열에서
  QR 바코드를 만드는 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: ko
lastmod: 2026-12-03
og_description: Aspose는 Python에서 ECI가 포함된 QR 코드를 생성합니다. 이 가이드는 ECI를 추가하고, 문자열에서 QR
  바코드를 생성하며, 혼합 언어 데이터를 처리하는 방법을 보여줍니다.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose QR 생성 – 파이썬에서 ECI를 사용한 다중 언어 QR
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
title: 'Aspose QR 생성: Python에서 ECI를 사용해 다국어 QR 코드 만들기'
url: /ko/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: Python에서 ECI를 사용한 혼합 언어 QR 코드 만들기

여러 언어가 포함된 **aspose generate qr** 이미지를 만들어야 한다면, 이 가이드는 Python 몇 줄만으로 구현하는 방법을 보여줍니다. ECI(Extended Channel Identifier) 세그먼트를 추가하고, 일반 텍스트와 인코딩된 텍스트를 결합하며, 최종적으로 영어와 러시아어 문자를 모두 표시하는 문자열 기반 QR 바코드를 생성하는 방법을 배울 수 있습니다.

혼합 언어 데이터를 포함한 QR 코드는 국제 배송 라벨, 다국어 마케팅 자료 또는 단일 심볼에 유니코드 텍스트를 삽입해야 하는 모든 애플리케이션에서 일반적인 요구 사항입니다. 이 튜토리얼을 마치면 ECI를 지원하는 QR 코드를 생성하는 완전한 스크립트를 갖게 되며, 각 단계가 왜 중요한지도 이해하게 됩니다.

## 필수 조건

시작하기 전에 다음이 설치되어 있는지 확인하세요:

- Python 3.8 이상 설치
- 활성화된 **Aspose.BarCode for Python via .NET** 라이선스(무료 평가판을 학습용으로 사용할 수 있음)
- `pip install aspose.barcode` 를 가상 환경에서 실행
- QR 코드 표준에 대한 기본적인 이해(선택 사항이지만 도움이 됨)

> **Pro tip:** Aspose 버전을 최신 상태로 유지하세요; 최신 릴리스(2026년 12월 기준)에는 ECI 처리와 관련된 버그 수정이 포함되어 있습니다.

## 1단계: 필요한 Aspose 네임스페이스 가져오기

**aspose generate qr** 를 시작할 때 가장 먼저 해야 할 일은 바코드 생성 클래스를 가져오는 것입니다. 필요한 것만 가져오면 스크립트가 가벼워집니다.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode`는 실제로 심볼을 렌더링하는 `BarcodeGenerator` 클래스를 제공합니다.
- `ExtCodetextBuilder`는 **qr code with eci** 세그먼트를 구축할 수 있게 해 주며, 혼합 언어 데이터를 처리하는 데 필수적입니다.

## 2단계: 확장된 코드텍스트 구축

`ExtCodetextBuilder`는 QR 사양에서 요구하는 저수준 구문을 추상화합니다. **qr barcode from string** 은 일반 텍스트, ECI‑인코딩 텍스트 또는 두 가지를 조합할 수 있습니다.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### `add_eci_codetext`를 사용하는 이유

**how to add eci** 단계는 QR 코드가 기본적으로 ISO‑8859‑1 인코딩을 사용하기 때문에 매우 중요합니다. ECI 26을 지정하면 디코더에 뒤따르는 바이트가 UTF‑8임을 알려 주어 “Привет”와 같은 문자를 올바르게 해석할 수 있습니다. 이 단계를 건너뛰면 대부분의 스캐너에서 깨진 출력이 발생합니다.

## 3단계: 결합된 확장 코드텍스트 가져오기

빌더에 일반 텍스트와 ECI 세그먼트가 모두 포함되면, 생성기가 사용할 수 있는 단일 문자열을 추출합니다.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

출력된 값은 다음과 유사합니다:

```
Extended codetext: HELLO[ECI26] – Привет
```

대괄호 안의 부분은 ECI 세그먼트의 내부 표현이며, 이후에 수동으로 조작할 필요가 없습니다.

## 4단계: Aspose를 사용해 QR 바코드 생성

이제 **qr barcode from string** 을 `BarcodeGenerator`에 전달합니다. 인코드 유형(`QR`)을 지정하고, 필요에 따라 이미지 크기나 오류 정정 수준을 설정할 수 있습니다.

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

### 코드 설명

- `EncodeTypes.QR`는 Aspose에 QR 심볼리를 사용하도록 지시합니다.
- `error_correction = H`는 중복성을 최대화하여 QR에 다국어 데이터가 포함될 때 도움이 됩니다.
- `save` 메서드는 PNG 파일을 작성하며, 이는 모든 이미지 뷰어에서 열 수 있습니다.

## 5단계: 결과 확인

`qr_extended.png`를 스마트폰 스캐너나 ECI를 지원하는 온라인 QR 디코더(예: ZXing 온라인 데모)로 열어 보세요. 다음과 같이 표시됩니다:

```
HELLO – Привет
```

영어 단어 **HELLO**와 러시아어 인사말 **Привет**가 모두 올바르게 나타나며, **qr code with eci**가 성공적으로 생성되었음을 확인할 수 있습니다.

## 일반적인 함정 및 회피 방법

| 문제 | 원인 | 해결 방법 |
|------|------|----------|
| 깨진 러시아어 텍스트 | ECI 값 누락 또는 잘못된 값 | `add_eci_codetext(26, ...)` 를 사용하여 UTF‑8 지정 |
| 스캐너가 코드를 읽지 못함 | 오류 정정 수준이 낮음 | `error_correction` 을 `Q` 또는 `H` 로 설정 |
| 파일이 저장되지 않음 | 디렉터리가 존재하지 않음 | 저장하기 전에 대상 폴더(`os.makedirs("output", exist_ok=True)`)를 생성 |
| Aspose 가져오기 오류 | 패키지 버전이 잘못됨 | `pip install --upgrade aspose.barcode` 로 업그레이드 |

## 예제 확장

`add_eci_codetext`를 반복 호출하여 더 많은 언어 세그먼트를 추가할 수 있습니다:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

각 호출은 새로운 ECI 세그먼트를 추가하므로, 영어, 러시아어, 일본어, 중국어를 하나의 심볼에 담은 진정한 **mixed language qr**를 만들 수 있습니다.

## 빠른 복사를 위한 전체 스크립트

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

`python generate_qr.py` 로 스크립트를 실행하세요. 출력 이미지는 `output` 폴더에 저장됩니다.

## 결론

이제 **aspose generate qr** 코드를 사용해 일반 텍스트와 ECI‑인코딩 세그먼트를 결합하는 방법을 알게 되었으며, 혼합 언어 콘텐츠를 포함하는 **qr barcode from string** 을 만들 수 있습니다. `ExtCodetextBuilder`와 `add_eci_codetext` 메서드를 활용하면 필요한 모든 유니코드 텍스트에 대해 안정적으로 **qr code with eci** 를 생성할 수 있습니다.

다음으로는 사용자 정의 색상, 로고 삽입, CSV 데이터에서 QR 코드를 일괄 생성하는 등 Aspose의 다른 기능을 탐색해 보세요. 이러한 주제는 여기서 다룬 개념을 자연스럽게 확장하며, 프로덕션 환경에서 강력하고 다국어 바코드 솔루션을 구축하는 데 도움이 됩니다.

---

## 다음에 배울 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 자료에는 완전한 작동 코드 예제와 단계별 설명이 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에 적용할 수 있는 다양한 구현 방식을 탐색하는 데 도움이 됩니다.

- [Python에서 Aspose.Barcode를 사용해 QR 코드 이미지 생성 방법 – 전체 가이드](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [extcodetextbuilder aspose 사용: 혼합 ECI 텍스트로 QR 코드 생성](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [Aspose.Barcode Python을 사용해 ECI가 포함된 바코드 생성 방법](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}