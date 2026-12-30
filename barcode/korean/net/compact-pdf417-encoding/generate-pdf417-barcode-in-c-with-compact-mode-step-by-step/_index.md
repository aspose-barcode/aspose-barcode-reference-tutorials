---
category: barcode
date: 2026-12-30
description: C#에서 PDF417 바코드를 빠르게 생성하세요. 컴팩트 모드를 활성화하고, 열 수를 설정하며, 결과를 PNG 이미지로 저장하는
  방법을 배우세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: ko
lastmod: 2026-12-30
og_description: Aspose.BarCode를 사용하여 C#에서 PDF417 바코드를 생성합니다. 이 가이드는 컴팩트 모드를 활성화하고,
  열을 설정하며, PNG 이미지를 생성하는 방법을 보여줍니다.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: C#에서 PDF417 바코드 생성 – 컴팩트 모드 튜토리얼
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: C#에서 컴팩트 모드로 PDF417 바코드 생성 – 단계별 가이드
url: /ko/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# C#에서 컴팩트 모드로 PDF417 바코드 생성 – 단계별 가이드

C#에서 **PDF417 바코드 생성**이 필요하다면, 이 가이드는 완전하고 바로 실행할 수 있는 솔루션을 단계별로 안내합니다. Aspose.BarCode 라이브러리가 컴팩트 PDF417 심볼을 생성하고, 모듈 크기를 맞춤 설정하며, 결과를 PNG 파일로 저장하는 과정을 확인할 수 있습니다.

티켓, 탑승권, 재고 라벨 등 대량의 데이터를 인코딩해야 할 때 PDF417 바코드 생성은 일반적입니다. 이 튜토리얼을 마치면 몇 줄의 코드만으로 컴팩트 PDF417 바코드 이미지를 생성하는 독립 실행형 콘솔 프로그램을 갖게 됩니다.

## 이 튜토리얼에서 다루는 내용

* **Aspose.BarCode** NuGet 패키지 설치.  
* X‑dimension(모듈 크기) 및 열 수 설정.  
* 심볼을 잘라내어 컴팩트 모드 활성화.  
* 바코드를 PNG 이미지로 저장하고 출력 확인.  

**전제 조건**: .NET 6+ SDK, C# 호환 IDE(Visual Studio, VS Code, Rider) 및 NuGet 패키지를 설치할 인터넷 연결. 바코드 경험은 필요하지 않습니다.

## 1단계: Aspose.BarCode 라이브러리 설치

프로젝트 폴더에서 터미널을 열고 다음을 실행합니다:

```bash
dotnet add package Aspose.BarCode
```

`Aspose.BarCode` 패키지는 예제에서 사용되는 `BarcodeGenerator`, `EncodeTypes`, 그리고 `BarCodeImageFormat` 열거형을 제공합니다.

## 2단계: 콘솔 애플리케이션 스켈레톤 만들기

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### 각 라인의 의미

* **제너레이터 초기화** – `EncodeTypes.Pdf417`은 PDF417 심볼을 선택합니다. 샘플 텍스트는 유니코드 지원을 보여주며, PDF417은 모든 8‑bit 문자 집합을 인코딩할 수 있습니다.  
* **X‑dimension** – 각 모듈(가장 작은 검은색 또는 흰색 사각형)의 물리적 크기를 제어합니다. `2` 픽셀 값은 대부분의 화면에 적합한 선명한 이미지를 제공합니다.  
* **Columns** – 바코드의 너비를 조정합니다. 열 수가 적을수록 심볼이 좁아지지만 행 수가 늘어납니다.  
* **Compact mode** – `Truncate = true`로 설정하면 불필요한 패딩 행이 제거되어 더 촘촘한 심볼이 생성됩니다.  
* **Save** – `Save` 메서드는 이미지를 디스크에 저장합니다. `BarCodeImageFormat.Png`는 무손실 압축을 제공하여 후속 처리나 인쇄에 이상적입니다.

## 유용한 추가 PDF417 설정

| 설정 | 설명 | 일반값 |
|---------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | 최대 행 수; `0`은 라이브러리가 자동으로 계산하도록 합니다. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | 오류 정정 레벨(0‑8). 값이 높을수록 중복성이 증가합니다. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | 오류 정정 코드워드 수. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | 바코드 주변의 흰 여백(픽셀). | `10` |

특정 스캐너 요구 사항이나 시각적 제약에 맞추기 위해 이러한 값을 실험해 보세요.

## 컴팩트 모드 작동 방식 – 심층 분석

컴팩트 모드는 마지막 데이터 행 이후에 심볼을 **잘라내어** 작동합니다. 라이브러리는 페이로드를 저장하는 데 필요한 최소 행 수를 계산하고 빈 패딩 행을 제거합니다. 이렇게 하면 전체 높이가 감소하여 화면 공간이 제한된 모바일 티켓팅에 특히 유용합니다.

> **팁:** `Truncate`를 활성화할 때는 항상 대상 스캐너로 바코드를 테스트하세요. 일부 레거시 스캐너는 전체 크기의 심볼을 기대하고 잘라낸 버전을 거부할 수 있습니다. 그러나 최신 스캐너는 컴팩트 PDF417을 문제 없이 처리합니다.

## 열 수를 동적으로 계산하기

특정 너비에 맞는 바코드가 필요하다면, 원하는 모듈 크기를 기준으로 열 수를 계산합니다:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

런타임에 열 수를 조정하면 다양한 라벨 크기나 UI 구성 요소에 맞게 바코드를 생성할 수 있습니다.

## 예상 출력

프로그램을 실행하면 프로젝트 폴더에 **CompactPdf417.png** 파일이 생성됩니다. 이미지 예시는 아래와 같습니다:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="PNG 이미지로 렌더링된 컴팩트 PDF417 바코드"}

바코드에는 유니코드 문자열 `"Åspóse.Barcóde©"`가 포함되어 있으며, 컴팩트 모드로 렌더링되어 표준 PDF417 심볼보다 행 수가 적습니다.

## 흔히 발생하는 문제와 해결 방법

1. **Unicode 문자 미표시** – 소스 문자열이 UTF‑8로 인코딩되었는지 확인하세요. `BarcodeGenerator` 생성자는 이를 자동으로 처리하지만, 파일에서 텍스트를 읽는 경우 `Encoding.UTF8`으로 열어야 합니다.  
2. **X‑dimension이 너무 작음** – `1` 픽셀 이하 값은 고해상도 프린터에서 흐릿한 출력이 될 수 있습니다. `1` 픽셀 이상을 사용하세요.  
3. **컴팩트 모드와 스캐너 호환성 문제** – 실제 하드웨어로 테스트하세요. 스캐너가 실패하면 `Truncate = false`로 설정하여 대체합니다.  
4. **파일 경로 문제** – 절대 경로나 `Path.Combine(Environment.CurrentDirectory, "output.png")`를 사용해 권한 오류를 방지하세요.

## 전체 소스 코드 요약



## 다음에 배울 내용은?

다음 튜토리얼은 이 가이드에서 시연한 기술을 기반으로 하는 밀접한 관련 주제를 다룹니다. 각 자료는 단계별 설명과 함께 완전한 동작 코드 예제를 제공하여 추가 API 기능을 숙달하고 프로젝트에서 대체 구현 방식을 탐색할 수 있도록 돕습니다.

- [Aspose.BarCode for .NET으로 PDF417 바코드 생성 – 컴팩트 PDF417 인코딩](/barcode/english/net/compact-pdf417-encoding/)
- [C#에서 PDF417 바코드를 PNG로 생성 – 단계별 가이드](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [C#에서 마이크로 PDF417 바코드 생성 방법 – 단계별 가이드](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)