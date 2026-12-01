---
category: general
date: 2026-11-30
description: C#에서 QR 바코드를 생성하고 PNG 이미지로 저장합니다. QR 생성, 마이크로 QR 생성, 그리고 Aspose.BarCode를
  사용한 QR 이미지 생성 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: ko
lastmod: 2026-11-30
og_description: C#에서 QR 바코드를 생성하고 PNG 이미지로 저장하세요. 이 단계별 가이드를 따라 QR 생성, 마이크로 QR 생성,
  QR 이미지 만들기를 배워보세요.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: QR 바코드를 생성하고 PNG 이미지로 내보내는 방법
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: QR 바코드를 생성하고 PNG 이미지로 내보내는 방법
url: /ko/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# QR 바코드 생성 및 PNG 이미지로 내보내는 방법

.NET 애플리케이션에서 **QR 바코드 생성**이 필요하다면, 이 가이드는 **QR 코드 생성 방법**, **Micro QR** 버전 구성, 그리고 보고서, 모바일 앱 또는 인쇄물에 사용할 수 있는 **QR 이미지** 파일을 만드는 방법을 정확히 보여줍니다. 이 솔루션은 최신 Aspose.BarCode for .NET (v23.9)와 함께 동작하며 C# 코드 몇 줄만 필요합니다.

이 튜토리얼을 마치면 “ASPOSE” 텍스트를 인코딩한 Micro QR (M4) PNG 파일을 바로 사용할 수 있게 됩니다. 동일한 방법은 모든 문자열, 모든 QR 버전 및 지원되는 이미지 형식에 적용할 수 있습니다.

## 전제 조건

코드를 작성하기 전에 다음이 준비되어 있는지 확인하십시오:

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 SDK or later | C# 프로젝트 실행에 필요한 런타임을 제공합니다. |
| Visual Studio 2022 (or any IDE that supports .NET) | 프로젝트 생성 및 디버깅을 쉽게 해줍니다. |
| Aspose.BarCode for .NET NuGet package | 예제에서 사용되는 `BarcodeGenerator` 클래스를 제공합니다. |
| Write permission to the target folder | `qrGenerator.Save(...)`가 성공하려면 필요합니다. |

다음 CLI 명령으로 NuGet 패키지를 추가할 수 있습니다:

```bash
dotnet add package Aspose.BarCode
```

> **Pro tip:** CI/CD 파이프라인에서 작업하는 경우, 예기치 않은 깨지는 변경을 방지하기 위해 패키지 버전을 고정하십시오.

## Step 1: QR 바코드 생성기 초기화

첫 번째 줄은 QR 코드(`EncodeTypes.QR`)를 생성해야 함을 알고, 인코딩된 페이로드가 문자열 `"ASPOSE"`임을 지정하는 `BarcodeGenerator` 인스턴스를 생성합니다.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**왜 중요한가:**  
`EncodeTypes.QR`은 라이브러리에게 QR 심볼을 사용하도록 알려줍니다. 이 인수를 생략하면 생성기가 기본값(Code128)으로 돌아가며, 결과 이미지가 QR 코드로 스캔되지 않습니다.

## Step 2: 모듈 크기 정의 (픽셀 차원)

QR 코드는 정사각형 모듈로 구성됩니다. `XDimension` 속성은 각 모듈이 차지하는 픽셀 수를 제어합니다. 이를 `4`로 설정하면 4 × 4 픽셀 모듈이 되어 화면 가독성과 파일 크기 사이의 균형을 맞춥니다.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**왜 중요한가:**  
모듈 크기가 너무 작으면(예: 1 픽셀) 저해상도 디스플레이에서 코드를 읽기 어려울 수 있습니다. 반대로 모듈이 너무 크면(예: 10 픽셀) 실질적인 이점 없이 이미지 크기가 커집니다.

## Step 3: 필요한 Micro QR 버전 선택

Micro QR 코드는 네 가지 버전(M1‑M4)으로 제공됩니다. M4 버전은 최대 35개의 숫자 문자 또는 21개의 영숫자 문자를 저장할 수 있어 짧은 식별자에 이상적입니다. 다음 줄은 생성기가 **Micro QR 버전 M4**를 사용하도록 강제합니다.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**왜 중요한가:**  
버전을 명시적으로 설정하지 않으면 라이브러리가 데이터에 맞는 가장 작은 버전을 선택합니다. 특히 다른 그래픽과 정렬을 위해 알려진 모듈 수가 필요할 때와 같은 결정적인 레이아웃에서는 `VersionM4`를 지정하면 매번 동일한 차원을 보장합니다.

## Step 4: 바코드를 PNG 이미지로 저장

마지막 단계에서는 생성된 QR 코드를 디스크에 저장합니다. PNG는 무손실 형식으로, 신뢰할 수 있는 스캔에 필요한 선명한 가장자리를 유지합니다.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **중요:** `YOUR_DIRECTORY`를 코드가 실행되는 머신에 존재하는 절대 경로나 상대 경로로 교체하십시오. 폴더가 존재하지 않으면 `Save` 메서드가 `DirectoryNotFoundException`을 발생시킵니다.

### 예상 출력

프로그램 실행 후 대상 폴더에 **QRVersionM4.png** 파일이 생성됩니다. 이미지 뷰어에서 열면 “ASPOSE”라는 단어를 인코딩한 깔끔한 Micro QR (M4) 이미지를 확인할 수 있습니다. 스마트폰 QR 리더기로 이미지를 스캔하면 동일한 텍스트가 반환됩니다.

![Aspose.BarCode가 생성한 QR 코드로 텍스트 “ASPOSE”를 표시합니다. 이미지가 PNG 파일로 저장되었습니다.](/images/qr-version-m4.png){: .center width="250"}

*이미지 대체 텍스트 (SEO 및 접근성을 위해):* **Aspose.BarCode로 생성한 QR 바코드로 QR 바코드 생성 및 PNG 이미지 저장 방법을 보여줍니다**.

## 전체 실행 가능한 예제

아래는 네 단계 전체를 하나로 묶은 독립 실행형 콘솔 애플리케이션입니다. 코드를 새 `Program.cs` 파일에 복사하고, NuGet 패키지를 복원한 뒤 실행하십시오.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**전체 예제 설명**

* `using` 문은 Aspose.BarCode 네임스페이스를 가져옵니다.
* 모든 구성은 바코드별 설정을 그룹화하는 `Parameters` 속성을 통해 수행됩니다.
* `Save` 메서드는 두 개의 인수를 받습니다: 파일 이름(경로 포함)과 원하는 이미지 형식(`BarCodeImageFormat.Png`).

프로그램을 실행하면 다음이 출력됩니다:

```
QR barcode saved to QRVersionM4.png
```

그리고 실행 파일과 동일한 폴더에 이미지 파일이 생성됩니다.

## 일반적인 변형 처리

| Situation | What to change | Reason |
|-----------|----------------|--------|
| **다른 페이로드** | `"ASPOSE"`를 원하는 UTF‑8 문자열(예: `"https://example.com"`)로 교체합니다. | QR 코드는 URL, 연락처 정보 또는 짧은 텍스트를 인코딩할 수 있습니다. |
| **더 큰 QR 버전** | `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (또는 다른 비-Micro 버전)으로 설정합니다. | 데이터가 Micro QR 용량을 초과할 때 필요합니다. |
| **고해상도** | `XDimension.Pixels`를 `6` 또는 `8`로 증가시킵니다. | 각 모듈이 명확히 보이는 큰 표면에 인쇄할 때 유용합니다. |
| **다른 이미지 형식** | `BarCodeImageFormat.Jpeg` 또는 `BarCodeImageFormat.Bmp`를 사용합니다. | JPEG은 웹 사용 시 파일 크기를 줄이고, BMP는 레거시 시스템에서 필요할 수 있습니다. |
| **투명 배경** | `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`를 설정합니다. | 흰색 박스 없이 컬러 UI 요소 위에 QR 코드를 배치할 수 있습니다. |

### 엣지 케이스 고려 사항

* **디렉터리 권한:** 애플리케이션이 제한된 서비스 계정으로 실행되는 경우, 대상 폴더에 쓰기 권한이 부여되어 있는지 확인하십시오.
* **유니코드 문자:** Aspose.BarCode는 UTF‑8을 지원하지만, 일부 오래된 스캐너는 특정 스크립트를 처리하지 못할 수 있습니다. 대상 스캐너 하드웨어에서 테스트하십시오.
* **버전 자동 선택:** `QrVersion` 설정을 생략하면 라이브러리가 가장 작은 적합 버전을 선택합니다. 동적 데이터에 편리하지만 최종 이미지 크기가 예측 불가능해집니다.

## 프로덕션 코드 모범 사례

1. **입력 길이 검증**을 generator에 할당하기 전에 수행합니다. 문자열이 선택한 버전의 용량을 초과하면 라이브러리가 예외를 발생시킵니다.
2. **생성 로직을 `try/catch` 블록으로 감싸** 의미 있는 오류(예: 메모리 부족, 잘못된 경로)를 표시합니다.
3. 동일한 설정으로 많은 QR 코드를 생성해야 하는 경우 **generator를 캐시**합니다; 페이로드 문자열만 변경하면 됩니다.
4. **사용이 끝난 후 generator를 Dispose**합니다( `IDisposable` 구현). 네이티브 리소스를 해제합니다:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## 결론

이제 **QR 바코드 생성**, 크기 제어, **Micro QR** 버전 선택, 그리고 C#에서 **QR 이미지** 파일을 만드는 방법을 알게 되었습니다. 초기화, 모듈 크기 지정, 버전 선택, 저장의 네 단계를 따르면 이메일 첨부 파일부터 화면 오버레이까지 애플리케이션이 필요로 하는 어디에든 QR 코드를 삽입할 수 있습니다.

다음으로, 다른 오류 정정 수준을 가진 **QR 코드 생성**, QR 심볼에 로고 삽입, CSV 목록에서 QR 이미지를 일괄 생성하는 등 관련 주제를 탐색해 보십시오. 이들 각각은 여기서 다룬 기본을 기반으로 하며 동일한 Aspose.BarCode API로 구현할 수 있습니다.

더 큰 모듈, 다른 형식, 동적 데이터 소스를 자유롭게 실험해 보세요. 질문이 생기면 Aspose.BarCode 문서와 커뮤니티 포럼에서 상세 예제와 문제 해결 팁을 제공합니다. 즐거운 코딩 되세요!

## 다음에 배울 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 관련 주제를 다룹니다. 각 자료에는 단계별 설명이 포함된 완전한 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에서 대체 구현 방식을 탐색하는 데 도움이 됩니다.

- [Aspose.Barcode로 바코드 이미지 생성 – 단계별 가이드](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [C#에서 Aspose.BarCode를 사용해 바코드 이미지 생성 및 PNG 형식 저장](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [C#에서 마이크로 PDF417 바코드 생성 및 PNG 생성 방법](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}