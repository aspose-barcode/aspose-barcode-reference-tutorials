---
category: general
date: 2026-11-30
description: QR 모드를 설정하고 바코드를 커스터마이즈하며 UTF‑8 텍스트로 확장 QR 코드를 생성하여 C#에서 QR 이미지를 저장합니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: ko
lastmod: 2026-11-30
og_description: QR 모드를 설정하고 바코드를 커스터마이징하며 UTF‑8 텍스트를 추가하여 확장 QR 코드를 생성하고 C#에서 QR 이미지를
  저장합니다.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: C#에서 사용자 정의 모드로 QR 이미지 저장
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: C#에서 사용자 지정 모드와 확장 텍스트로 QR 이미지 저장
url: /ko/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C#에서 사용자 지정 모드와 확장 텍스트로 QR 이미지 저장하기

QR 이미지를 **저장**하면서 인코딩 모드를 제어해야 할 때, 이 가이드는 정확한 방법을 보여줍니다. QR 모드 설정, 바코드 외관 커스터마이징, 여러 문자 집합을 혼합한 확장 QR 코드를 만드는 방법을 배울 수 있습니다(UTF‑8 텍스트 포함).

다양한 인코딩을 포함하는 QR 코드를 생성하면 하나의 심볼에 다국어 데이터를 삽입할 수 있어 유용합니다. 아래 예제는 Aspose.BarCode for .NET 라이브러리를 사용하지만, 개념은 확장 코덱스트를 지원하는 모든 QR 생성 API에 적용됩니다.

## QR 이미지 저장 – 단계별 가이드

다음 섹션에서는 필요한 작업을 하나씩 안내합니다. 모든 코드 스니펫은 완전하며 바로 실행할 수 있습니다.

### 사전 요구 사항

- .NET 6.0 이상(.NET 6을 대상으로 함)
- Aspose.BarCode for .NET NuGet 패키지 (`Install-Package Aspose.BarCode`)
- 원하는 IDE 또는 편집기(Visual Studio, VS Code, Rider 등)

### 전체 소스 코드

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**프로그램이 수행하는 작업**

1. **확장 QR 코드 텍스트용 빌더 생성** – `QrExtCodetextBuilder`를 사용하면 여러 ECI(Extended Channel Interpretation) 구간을 연결할 수 있습니다.
2. **ECI 추가** – Windows‑1251, UTF‑8, UTF‑16BE를 추가하여 **UTF8 텍스트를 다른 인코딩과 함께** 넣는 방법을 정확히 보여줍니다.
3. **일반 텍스트**(`"!!!"`)를 추가합니다. 이 텍스트는 ECI 마커가 필요 없습니다.
4. `EncodeTypes.QR`와 결합된 코덱스트를 사용해 `BarcodeGenerator`를 인스턴스화합니다.
5. QR 인코딩 모드를 `ExtendedCodetext`로 **설정**하여 **QR 모드 설정 방법**을 구현합니다.
6. 바코드 **커스터마이징** – 픽셀 크기와 인간이 읽을 수 있는 표시 텍스트를 통해 **QR 커스터마이징 방법**을 설명합니다.
7. PNG 파일로 **QR 이미지 저장**하여 **QR 이미지 저장**이라는 주요 목표를 달성합니다.

### 확장 코덱스트용 QR 모드 설정 방법

QR 사양은 여러 인코딩 모드(Numeric, Alphanumeric, Byte, Kanji)를 정의합니다. 문자 집합을 혼합해야 할 경우 **ExtendedCodetext** 모드를 활성화해야 합니다:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

이 속성을 설정하면 `QrExtCodetextBuilder`로 추가한 ECI 마커를 생성기가 인식하게 됩니다. 이 모드가 없으면 라이브러리는 전체 문자열을 하나의 바이트 시퀀스로 처리해 다국어 레이아웃이 손실됩니다.

### QR 외관 커스터마이징 방법

QR 코드를 커스터마이징하는 것은 단순히 크기만 바꾸는 것이 아닙니다. 다음을 제어할 수 있습니다:

| 속성                                 | 효과 |
|--------------------------------------|------|
| `XDimension.Pixels`                  | 단일 QR 모듈(픽셀)의 너비 |
| `CodeTextParameters.TwoDDisplayText`| QR 심볼 아래에 표시되는 텍스트 |
| `BarCodeColor` (선택)                | 바코드 전경색 |
| `BackgroundColor` (선택)             | 배경 채우기 색상 |

코드 예시:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

이 설정을 통해 스캔 가능하면서 UI와 미학적으로 일치하는 QR 코드를 만들 수 있습니다.

### 여러 인코딩을 사용한 확장 QR 코드 만들기

`QrExtCodetextBuilder`는 저수준 ECI 구문을 추상화합니다. `AddECICodetext` 호출마다 하나의 구간이 생성됩니다:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – 키릴 문자에 유용합니다.
- **UTF‑8** – 대부분의 현대 언어를 포괄하며, 그래서 **UTF8을 추가하는 방법**을 자주 묻습니다.
- **UTF‑16BE** – 특정 동아시아 문자에 필요합니다.

`GetExtendedCodetext()`를 호출하면 빌더는 적절한 ECI 마커가 포함된 단일 문자열을 반환합니다. QR 생성기는 각 구간을 정의한 대로 정확히 삽입합니다.

### QR 코드에 UTF‑8 텍스트 추가하는 방법

UTF‑8 추가는 한 줄로 가능합니다:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

QR 생성기가 이미 **ExtendedCodetext** 모드에 있기 때문에, UTF‑8 구간은 올바른 ECI 식별자(26)를 사용해 인코딩됩니다. 이를 통해 ECI를 이해하는 스캐너가 텍스트를 정확히 디코딩합니다.

### 이미지가 저장되었는지 확인하기

프로그램을 실행하면 실행 디렉터리에 `QrEncodeModeExtendedCodetext.png` 파일이 생성됩니다. 파일을 열면 세 개의 서로 다른 텍스트 블록이 인코딩된 QR 심볼을 확인할 수 있습니다. 최신 QR 리더로 스캔하면 다음과 같이 표시됩니다:

```
Aspose
常に先
を行く!!!
```

파일이 없으면 애플리케이션이 대상 폴더에 쓰기 권한이 있는지 다시 확인하십시오.

## 흔히 발생하는 문제와 전문가 팁

- **`QrEncodeMode` 설정을 잊지 마세요** – 이 설정이 없으면 ECI 마커가 무시되고 QR이 일반 바이트 스트림이 됩니다.
- **픽셀 크기가 중요** – 2 px 이하로 설정하면 저해상도 디스플레이에서 심볼을 읽기 어려워집니다.
- **UTF‑8 vs UTF‑16** – 특별한 요구 사항이 없는 한 UTF‑8을 선택하세요. UTF‑8이 더 작은 QR 심볼을 생성합니다.
- **테스트** – 최소 두 개 이상의 스캐너 앱(예: Android 카메라, ZXing)으로 생성된 QR 코드를 항상 테스트해 모든 ECI 구간이 올바르게 해석되는지 확인하십시오.

## 결론

이제 **QR 이미지 저장**하면서 QR 모드를 제어하고, 시각적 속성을 커스터마이징하며, 여러 문자 인코딩을 혼합한 **확장 QR 코드**를 만드는 방법을 알게 되었습니다(특히 **UTF8 텍스트 추가 방법** 포함). 전체 예제는 확장 코덱스트 구축부터 최종 PNG 파일 저장까지 모든 단계를 보여줍니다.

다음 단계로 탐색할 수 있는 내용:

- 오류 정정 레벨 추가 (`generator.Parameters.Barcode.QR.ErrorLevel`)
- QR 심볼 내부에 로고 또는 이미지 삽입
- 유사한 확장 텍스트 기법을 사용한 다른 2‑D 바코드 생성(DataMatrix, Aztec)

다양한 ECI, 모듈 크기, 색상을 실험해 애플리케이션 브랜드에 맞게 조정해 보세요. 즐거운 코딩 되세요!

## 다음에 배워야 할 내용은?


아래 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 한 관련 주제를 다룹니다. 각 리소스는 단계별 설명과 완전한 코드 예제를 포함해 추가 API 기능을 마스터하고 프로젝트에 적용할 수 있도록 돕습니다.

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}