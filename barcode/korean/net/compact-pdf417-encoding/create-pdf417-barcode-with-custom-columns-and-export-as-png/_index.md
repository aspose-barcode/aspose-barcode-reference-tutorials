---
category: barcode
date: 2026-12-30
description: Aspose.BarCode를 사용하여 C#에서 PDF417 바코드를 생성하고, 사용자 정의 열을 구성하며, 모듈 크기를 설정하고,
  결과를 PNG 이미지로 내보냅니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: ko
lastmod: 2026-12-30
og_description: C#에서 사용자 지정 열로 PDF417 바코드를 생성하고, 모듈 크기를 조정한 뒤, Aspose.BarCode를 사용하여
  PNG 이미지로 내보냅니다.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: PDF417 바코드 만들기 – 사용자 지정 열 및 PNG 내보내기
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: 맞춤 열로 PDF417 바코드 생성 및 PNG로 내보내기
url: /ko/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# 사용자 정의 열로 PDF417 바코드 생성 및 PNG로 내보내기

.NET 프로젝트에서 **PDF417 바코드**를 생성해야 하는 경우, 이 가이드는 정확한 방법을 보여줍니다. 사용자 정의 열을 구성하고, 모듈 크기를 설정하며, 바코드를 PNG 이미지로 내보내는 방법을 몇 줄의 C# 코드로 배울 수 있습니다.

PDF417 바코드 생성은 모바일 장치나 전용 스캐너에서 대량의 데이터를 스캔하도록 인코딩할 때 일반적입니다. 이 튜토리얼은 생성기 초기화부터 레이아웃 조정, 최종 이미지 저장까지 모든 과정을 다루므로 코드를 그대로 복사해 애플리케이션에 적용할 수 있습니다.

## 필요 사항

- .NET 6.0 이상 (코드는 .NET Core 및 .NET Framework에서도 동작)  
- **Aspose.BarCode for .NET** – PDF417 생성을 지원하는 무료 NuGet 패키지  
- Visual Studio 또는 VS Code와 같은 개발 환경  

## 1단계: PDF417 생성기 인스턴스화

첫 번째 단계는 PDF417 심볼을 위한 `BarcodeGenerator`를 만들고 인코딩할 텍스트를 제공하는 것입니다.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**왜 중요한가:** `EncodeTypes.Pdf417`은 라이브러리에 사용할 심볼을 알려줍니다. 문자열은 모든 유니코드 문자를 포함할 수 있으며, 여기서는 악센트 문자를 처리하여 생성기가 전체 UTF‑8을 지원함을 보여줍니다.

## 2단계: 모듈 (X‑dimension) 크기 설정

`XDimension`은 바코드 모듈 하나의 너비를 밀리미터 단위로 정의합니다. 값을 조정하면 데이터 밀도에 영향을 주지 않으면서 전체 이미지 크기가 변합니다.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**X‑dimension을 설정하는 이유:** 값이 작을수록 고해상도 이미지가 생성되어 고밀도 인쇄에 유리합니다. 값이 크면 파일 크기가 줄어들고 렌더링 속도가 빨라집니다.

## 3단계: 사용자 정의 열 및 행 구성

PDF417은 데이터 열과 행의 수를 제어할 수 있습니다. 이는 바코드의 형태와 종횡비에 직접 영향을 줍니다.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**열과 행을 구성하는 이유:**  
- **가독성:** 열 수가 적으면 바코드가 더 길어져 특정 스캐너에서 읽기 쉬워집니다.  
- **공간 제약:** 열 수가 많으면 바코드가 넓어지면서 높이는 줄어들어 넓은 라벨에 더 잘 맞습니다.

열은 1 ~ 30, 행은 3 ~ 90까지 실험해 볼 수 있습니다. 라이브러리는 조합을 검증하고 레이아웃이 데이터를 수용할 수 없을 경우 예외를 발생시킵니다.

## 4단계: (선택) 오류 정정 수준 조정

PDF417은 0 ~ 8까지의 오류 정정 수준을 지원합니다. 수준이 높을수록 바코드 크기가 커지는 대신 내구성이 향상됩니다.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## 5단계: 바코드를 PNG 이미지로 내보내기

레이아웃 설정이 완료되면 바코드를 PNG 파일로 렌더링합니다. PNG는 무손실 품질을 유지하므로 추가 처리나 인쇄에 이상적입니다.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**PNG로 내보내는 이유:** PNG는 투명도를 지원하고 압축 아티팩트를 발생시키지 않아 고해상도 스캐너에서도 바코드가 선명하게 유지됩니다.

### 예상 출력

프로그램을 실행하면 지정된 위치에 `CustomLayout.png` 파일이 생성됩니다. 파일을 열면 네 개의 열과 아홉 개의 행을 가진 깔끔한 PDF417 바코드가 표시되어 스캔 준비가 완료됩니다.

![PDF417 바코드 생성 예시](https://example.com/images/pdf417-sample.png "PDF417 바코드 생성 예시")

*위 이미지(대체 텍스트: *PDF417 바코드 생성 예시*)는 최종 PNG 출력 결과를 보여줍니다.*

## 전체 소스 파일

아래는 새 프로젝트에 복사‑붙여넣기 할 수 있는 완전한 콘솔 애플리케이션 예제입니다. 오류 처리와 각 구성 단계에 대한 설명 주석이 포함되어 있습니다.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**전체 예제의 핵심 포인트**

- `try/catch` 블록은 구성 오류(예: 잘못된 열 수)를 보고합니다.  
- 네 가지 주요 키워드가 자연스럽게 등장합니다: *create PDF417 barcode*, *custom columns*, *export PNG*, *C# barcode generation*.  
- `Aspose.BarCode` NuGet 패키지(`dotnet add package Aspose.BarCode`)를 추가하면 바로 실행할 수 있습니다.

## 일반적인 변형 및 엣지 케이스

| 상황 | 권장 조정 |
|------|-----------|
| **대용량 데이터** ( > 1 KB ) | `Columns`/`Rows`를 명시하지 않고 Aspose가 최적 레이아웃을 자동으로 계산하도록 합니다. |
| **투명 배경 필요** | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## 다음에 배워야 할 내용은?


다음 튜토리얼은 이 가이드에서 다룬 기술을 기반으로 하는 관련 주제를 다룹니다. 각 자료에는 단계별 설명과 완전한 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용하는 데 도움이 됩니다.

- [Aspose.BarCode를 사용해 C#에서 사용자 정의 레이아웃으로 PDF417 바코드 생성](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [C#에서 PDF417 바코드 생성 및 PNG 내보내기](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Aspose.BarCode를 사용한 C# PDF417 바코드 생성 – 단계별 가이드](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)