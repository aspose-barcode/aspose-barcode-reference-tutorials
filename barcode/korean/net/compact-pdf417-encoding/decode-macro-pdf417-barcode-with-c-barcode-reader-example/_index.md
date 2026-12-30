---
category: general
date: 2026-12-30
description: 이미지에서 모든 매크로 PDF417 필드를 추출하는 방법을 보여주는 C# 바코드 리더 예제를 사용하여 매크로 PDF417 바코드를
  디코딩합니다.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: ko
lastmod: 2026-12-30
og_description: C# 바코드 리더 예제를 사용하여 매크로 PDF417 바코드를 디코딩하세요. 단계별 가이드를 따라 이미지에서 모든 매크로
  PDF417 메타데이터를 읽어보세요.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: C#로 매크로 PDF417 바코드 디코드 – 전체 리더 예제
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Decode macro PDF417 barcode using a C# barcode reader example that
    shows how to extract all Macro PDF417 fields from an image.
  headline: Decode macro PDF417 barcode with C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- PDF417
title: C# 바코드 리더 예제로 매크로 PDF417 바코드 디코드
url: /ko/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# C# 바코드 리더 예제로 매크로 PDF417 바코드 디코드

.NET 애플리케이션에서 **매크로 PDF417 바코드**를 디코드해야 하는 경우, 이 튜토리얼에서는 완전하고 바로 실행 가능한 C# 바코드 리더 예제를 보여줍니다. 리더 설정 방법, 감지된 심볼을 반복 처리하는 방법, 파일 ID, 세그먼트 ID, 체크섬, 타임스탬프와 같은 모든 확장 매크로 PDF417 속성을 추출하는 방법을 확인할 수 있습니다.

매크로‑PDF417 데이터를 읽는 것은 배송 라벨, 탑승권 또는 큰 페이로드를 여러 심볼에 나눠 담은 문서를 스캔할 때 일반적입니다. 이 가이드는 전체 워크플로우를 다루므로 POS 시스템, 모바일 스캔 앱, 백오피스 배치 프로세서 등에 솔루션을 쉽게 통합할 수 있습니다.

![C#에서 매크로 PDF417 바코드 디코드 프로세스](placeholder.png "C#에서 매크로 PDF417 바코드 디코드 프로세스")

## 사전 요구 사항

시작하기 전에 다음이 준비되어 있는지 확인하세요:

* .NET 6.0 SDK 이상 (코드는 .NET Framework 4.7+에서도 동작합니다)
* C# IDE (Visual Studio, Rider, 또는 C# 확장 기능이 설치된 VS Code)
* `BarCodeReader`, `DecodeType`, `Extended.Pdf417` 속성 그룹을 제공하는 **GroupDocs.Barcode** NuGet 패키지
* 매크로 PDF417 바코드가 포함된 이미지 파일 (예제에서는 `ExtPDF417Meta.png` 사용)

> **프로 팁:** 샘플 이미지가 없으면 무료 온라인 매크로 PDF417 생성기로 이미지를 만든 뒤 PNG 형식으로 저장하세요.

## 1단계: 바코드 라이브러리 설치

프로젝트 폴더에서 터미널을 열고 다음을 실행합니다:

```bash
dotnet add package GroupDocs.Barcode
```

이 패키지는 `BarCodeReader` 클래스, `DecodeType` 열거형, 그리고 매크로 필드를 노출하는 `BarCodeResult` 객체를 추가합니다.

## 2단계: 새 콘솔 프로젝트 생성

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

위 명령은 데모 코드를 넣을 `Program.cs` 파일을 생성합니다.

## 3단계: 이미지 경로 추가 및 리더 초기화

```csharp
using System;
using GroupDocs.Barcode;
using GroupDocs.Barcode.Enums;

class Program
{
    static void Main()
    {
        // Define the path to the image that contains a Macro PDF417 barcode
        string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Create a BarCodeReader for the image, specifying the MacroPdf417 decode type
        using (BarCodeReader reader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            // Iterate through all detected barcodes in the image
            foreach (BarCodeResult result in reader.ReadBarCodes())
            {
                // Basic barcode information
                Console.WriteLine($"Code type: {result.CodeTypeName}");
                Console.WriteLine($"Code text: {result.CodeText}");

                // Macro PDF417 specific extended properties
                Console.WriteLine($"Macro file ID: {result.Extended.Pdf417.MacroPdf417FileId}");
                Console.WriteLine($"Macro segment ID: {result.Extended.Pdf417.MacroPdf417SegmentId}");
                Console.WriteLine($"Macro segments count: {result.Extended.Pdf417.MacroPdf417SegmentsCount}");
                Console.WriteLine($"Macro file name: {result.Extended.Pdf417.MacroPdf417FileName}");
                Console.WriteLine($"Macro checksum: {result.Extended.Pdf417.MacroPdf417Checksum}");
                Console.WriteLine($"Macro file size: {result.Extended.Pdf417.MacroPdf417FileSize}");
                Console.WriteLine($"Macro timestamp: {result.Extended.Pdf417.MacroPdf417TimeStamp}");
                Console.WriteLine($"Macro addressee: {result.Extended.Pdf417.MacroPdf417Addressee}");
                Console.WriteLine($"Macro sender: {result.Extended.Pdf417.MacroPdf417Sender}");
                Console.WriteLine($"Macro terminator: {result.Extended.Pdf417.MacroPdf417Terminator}");
            }
        }
    }
}
```

### 작동 원리

* **`DecodeType.MacroPdf417`** 은 라이브러리에게 매크로 변형을 찾도록 지시합니다. 매크로 변형은 일반 PDF417 페이로드에 추가 메타데이터를 포함합니다.  
* **`result.Extended.Pdf417`** 은 매크로 심볼에 대해 ISO/IEC 15438 표준에서 정의한 추가 필드를 노출합니다. 직접 접근함으로써 수동 파싱이 필요 없게 됩니다.

## 4단계: 예제 빌드 및 실행

```bash
dotnet run
```

다음과 유사한 출력이 표시됩니다 (값은 원본 이미지에 따라 다름):

```
Code type: MacroPdf417
Code text: https://example.com/track?id=12345
Macro file ID: 42
Macro segment ID: 1
Macro segments count: 3
Macro file name: shipment_data.pdf
Macro checksum: 0x1A2B
Macro file size: 204800
Macro timestamp: 2023-04-12T08:45:00Z
Macro addressee: Warehouse A
Macro sender: Logistics Co.
Macro terminator: True
```

콘솔은 인간이 읽을 수 있는 페이로드(`CodeText`)와 모든 **매크로 PDF417 확장 속성**을 출력합니다. 이제 이 값을 데이터베이스에 저장하거나 체크섬을 검증하거나 분할된 파일을 재조합할 수 있습니다.

## C# 바코드 리더 예제: 다중 심볼 처리

실제 상황에서는 하나의 이미지에 여러 매크로 PDF417 심볼이 포함될 수 있습니다(예: 다중 페이지 문서). 동일한 `foreach` 루프가 각 심볼을 처리하지만, 원본 데이터를 복원하려면 `MacroPdf417FileId` 로 그룹화하고 싶을 수 있습니다.

```csharp
using System.Collections.Generic;
using System.Linq;

// Assume the reader has already been created as shown above
var segments = new SortedDictionary<int, BarCodeResult>();

foreach (BarCodeResult result in reader.ReadBarCodes())
{
    int fileId = result.Extended.Pdf417.MacroPdf417FileId;
    int segmentId = result.Extended.Pdf417.MacroPdf417SegmentId;
    // Store the result by its segment order
    segments[segmentId] = result;
}

// Reassemble the payload in correct order
string fullPayload = string.Concat(
    segments.OrderBy(kvp => kvp.Key)
            .Select(kvp => kvp.Value.CodeText));

Console.WriteLine($"Reassembled payload: {fullPayload}");
```

**설명**

* 사전(dictionary)은 세그먼트 ID를 키로 사용해 올바른 순서를 보장합니다.  
* `OrderBy` 는 바코드 사양에 정의된 순서대로 세그먼트를 연결합니다.  
* 이 패턴은 여러 매크로 PDF417 심볼에 걸쳐 분할된 대용량 메시지를 재구성하는 권장 방법입니다.

## 흔히 발생하는 문제와 해결 방법

| 문제 | 발생 원인 | 해결 방법 |
|------|----------|-----------|
| **결과가 반환되지 않음** | 이미지가 흐리거나 `DecodeType` 이 `Pdf417` 로 설정됨 | `DecodeType.MacroPdf417` 를 사용하고 고해상도 이미지(≥300 dpi)를 제공하세요. |
| **확장 속성이 null** | 라이브러리 버전이 매크로 전용 확장을 지원하지 않음 | 최신 GroupDocs.Barcode 패키지로 업그레이드하세요. |
| **세그먼트 순서 오류** | `ReadBarCodes()` 반환 순서에 의존하고 세그먼트 ID를 사용하지 않음 | 위 예시처럼 세그먼트 ID(`MacroPdf417SegmentId`) 로 정렬하세요. |
| **체크섬 불일치** | 바코드 손상 또는 오류 정정 레벨 불일치 | `MacroPdf417Checksum` 을 계산된 체크섬과 비교하고 실패 시 재스캔을 요청하세요. |

## 예제 확장

다음과 같이 하나의 호출에 매크로 리더와 다른 디코드 타입을 결합할 수 있습니다:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

라벨에 빠른 URL 접근을 위한 QR 코드와 대용량 데이터를 위한 매크로 PDF417 블록이 혼합된 경우에 유용합니다. 또한 **C#에서 바코드 읽기**를 여러 심볼 종류에 대해 별도 리더를 만들지 않고도 수행할 수 있음을 보여줍니다.

## 결론
## 다음에 배워야 할 내용은?

다음 튜토리얼은 이 가이드에서 다룬 기술을 기반으로 하는 밀접한 주제를 다룹니다. 각 자료에는 단계별 설명과 완전한 코드 예제가 포함되어 있어 추가 API 기능을 마스터하고 자체 프로젝트에 다양한 구현 방식을 탐색하는 데 도움이 됩니다.

- [c# barcode reader tutorial – read Macro PDF417 barcodes step by step using GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Generate barcode C# with Macro PDF417 – full example](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)