---
category: general
date: 2026-11-30
description: Tìm hiểu cách giải mã mã vạch PDF417 trong C# với Aspose.BarCode. Hướng
  dẫn từng bước này cũng chỉ cách đọc ảnh mã vạch và đọc nhiều mã vạch một cách hiệu
  quả.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to decode pdf417
- how to read barcode
- read multiple barcodes
language: vi
lastmod: 2026-11-30
og_description: Cách giải mã mã vạch PDF417 trong C# bằng Aspose.BarCode. Hãy theo
  dõi hướng dẫn này để học cách đọc hình ảnh mã vạch và đọc nhiều mã vạch trong một
  bước duy nhất.
og_image_alt: Screenshot showing how to decode PDF417 barcodes in C#
og_title: Cách giải mã mã vạch PDF417 trong C# – hướng dẫn nhanh, đầy đủ
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  headline: How to decode PDF417 barcodes in C# – complete guide
  type: TechArticle
- description: Learn how to decode PDF417 barcodes in C# with Aspose.BarCode. This
    step‑by‑step guide also shows how to read barcode images and read multiple barcodes
    efficiently.
  name: How to decode PDF417 barcodes in C# – complete guide
  steps:
  - name: Create a `BarCodeReader` for a Macro PDF417 image
    text: '```csharp using Aspose.BarCode; using Aspose.BarCode.ReadEngine;'
  - name: Read all barcodes found in the image
    text: Macro PDF417 can embed several segments into a single image, so you must
      iterate over the results.
  - name: Output basic information and Macro PDF417 metadata
    text: '```csharp foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
      { Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}"); Console.WriteLine($"CodeText:
      {barcodeResult.CodeText}");'
  - name: Handle edge cases and common pitfalls
    text: '| Situation | What to watch for | Recommended fix | |-----------|-------------------|-----------------|
      | **No barcode found** | `ReadBarCodes()` returns an empty collection. | Check
      `if (!barcodeReader.ReadBarCodes().Any())` and log a friendly message. | | **Corrupted
      segment** | Some fields (e.g.,'
  - name: Assemble the full program
    text: Below is the complete, self‑contained console application. Copy it into
      a new `.csproj` and run it; it will decode the PDF417 image and print every
      piece of metadata.
  - name: Example filter for
    text: ' ## What Should You Learn Next?


      The following tutorials cover closely related topics that build on the techniques
      demonstrated in this guide. Each resource includes complete working code examples
      with step-by-step explanations to help you master additional API features and
      explore alternative implementation approaches in your own projects.

      - [How to decode PDF417 and read multiple barcodes in C#](/barcode/english/net/compact-pdf417-encoding/read-multiple-barcodes-c-complete-guide-with-pdf417/)
      - [How to generate PDF417 barcodes in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcodes-in-c-with-aspose-barcode/)
      - [How to read macro PDF417 barcode in C# with Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)

      {{< /blocks/products/pf/tutorial-page-section >}} {{< /blocks/products/pf/main-container
      >}} {{< /blocks/products/pf/main-wrap-class >}} {{< blocks/products/products-backtop-button
      >}}'
  type: HowTo
tags:
- barcode decoding
- PDF417
- C#
title: Cách giải mã mã vạch PDF417 trong C# – hướng dẫn đầy đủ
url: /vi/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách giải mã mã vạch PDF417 trong C# – hướng dẫn đầy đủ

Nếu bạn cần biết **cách giải mã PDF417** trong một ứng dụng .NET, hướng dẫn này cung cấp cho bạn một giải pháp sẵn sàng chạy. Bạn sẽ thấy chính xác cách đọc hình ảnh mã vạch, trích xuất siêu dữ liệu Macro PDF417 mở rộng, và **đọc nhiều mã vạch** từ cùng một bức ảnh.

Ví dụ sử dụng thư viện Aspose.BarCode .NET, hỗ trợ đầy đủ chuẩn PDF417, bao gồm các phần mở rộng Macro PDF417 chứa thông tin cấp tệp. Khi kết thúc hướng dẫn này, bạn sẽ có thể chèn đoạn mã vào bất kỳ dự án C# nào và bắt đầu giải mã các mã PDF417 ngay lập tức.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* .NET 6.0 trở lên (mã cũng hoạt động với .NET Framework 4.7+)
* Phiên bản mới nhất của gói NuGet **Aspose.BarCode for .NET**  
  ```bash
  dotnet add package Aspose.BarCode
  ```
* Một tệp hình ảnh chứa mã vạch Macro PDF417 (ví dụ `ExtPDF417Meta.png`)
* Kiến thức cơ bản về ứng dụng console C#

Không cần SDK hay công cụ bên ngoài nào khác.

## Cách giải mã mã vạch PDF417 – từng bước

Các phần sau sẽ hướng dẫn chi tiết từng phần của quy trình. Từ khóa chính xuất hiện trong tiêu đề để đáp ứng SEO, trong khi các từ khóa phụ được lồng ghép một cách tự nhiên trong văn bản.

### Bước 1: Tạo một `BarCodeReader` cho hình ảnh Macro PDF417

```csharp
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

// Specify the path to your barcode image and the decode type.
using (BarCodeReader barcodeReader = new BarCodeReader(
           "YOUR_DIRECTORY/ExtPDF417Meta.png",
           DecodeType.MacroPdf417))
{
    // The reader is now ready to scan the image.
}
```

**Tại sao bước này quan trọng** – Lớp `BarCodeReader` là điểm khởi đầu để **cách đọc mã vạch**. Khi truyền `DecodeType.MacroPdf417` bạn báo cho engine tìm định dạng PDF417 **và** các phần mở rộng Macro, chúng chứa siêu dữ liệu cấp tệp như ID đoạn và dấu thời gian.

### Bước 2: Đọc tất cả các mã vạch được tìm thấy trong hình ảnh

Macro PDF417 có thể nhúng nhiều đoạn vào một hình ảnh duy nhất, vì vậy bạn phải lặp qua các kết quả.

```csharp
// Step 2: Read all barcodes found in the image
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    // Process each barcodeResult inside the loop.
}
```

**Cách thức này giải quyết “đọc nhiều mã vạch”** – `ReadBarCodes()` trả về một collection, không chỉ một kết quả duy nhất. Đây là cách được khuyến nghị để **đọc nhiều mã vạch** khi chúng xuất hiện cùng nhau (ví dụ, các ký hiệu PDF417 xếp chồng).

### Bước 3: Xuất thông tin cơ bản và siêu dữ liệu Macro PDF417

```csharp
foreach (BarCodeResult barcodeResult in barcodeReader.ReadBarCodes())
{
    Console.WriteLine($"CodeType: {barcodeResult.CodeTypeName}");
    Console.WriteLine($"CodeText: {barcodeResult.CodeText}");

    // Macro PDF417 specific fields
    Console.WriteLine($"MacroPdf417FileID: {barcodeResult.Extended.Pdf417.MacroPdf417FileID}");
    Console.WriteLine($"MacroPdf417SegmentID: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentID}");
    Console.WriteLine($"MacroPdf417SegmentsCount: {barcodeResult.Extended.Pdf417.MacroPdf417SegmentsCount}");
    Console.WriteLine($"MacroPdf417FileName: {barcodeResult.Extended.Pdf417.MacroPdf417FileName}");
    Console.WriteLine($"MacroPdf417Checksum: {barcodeResult.Extended.Pdf417.MacroPdf417Checksum}");
    Console.WriteLine($"MacroPdf417FileSize: {barcodeResult.Extended.Pdf417.MacroPdf417FileSize}");
    Console.WriteLine($"MacroPdf417TimeStamp: {barcodeResult.Extended.Pdf417.MacroPdf417TimeStamp}");
    Console.WriteLine($"MacroPdf417Addressee: {barcodeResult.Extended.Pdf417.MacroPdf417Addressee}");
    Console.WriteLine($"MacroPdf417Sender: {barcodeResult.Extended.Pdf417.MacroPdf417Sender}");
    Console.WriteLine($"MacroPdf417Terminator: {barcodeResult.Extended.Pdf417.MacroPdf417Terminator}");
}
```

**Giải thích** – Mỗi `BarCodeResult` chứa các trường chung (`CodeTypeName`, `CodeText`) cộng với một đối tượng `Extended.Pdf417` lưu trữ siêu dữ liệu Macro PDF417. Các thuộc tính này cho phép bạn tái tạo lại tệp gốc đã được chia thành nhiều đoạn PDF417.

#### Kết quả console dự kiến

```
CodeType: MacroPdf417
CodeText: https://example.com/document.pdf
MacroPdf417FileID: 12345
MacroPdf417SegmentID: 1
MacroPdf417SegmentsCount: 3
MacroPdf417FileName: document.pdf
MacroPdf417Checksum: 0x1A2B
MacroPdf417FileSize: 254321
MacroPdf417TimeStamp: 2023-04-01T12:34:56Z
MacroPdf417Addressee: John Doe
MacroPdf417Sender: Acme Corp
MacroPdf417Terminator: True
```

Nếu hình ảnh chứa ba đoạn, vòng lặp sẽ in ra ba khối tương tự, mỗi khối có một `MacroPdf417SegmentID` khác nhau.

### Bước 4: Xử lý các trường hợp biên và những khó khăn thường gặp

| Situation | What to watch for | Recommended fix |
|-----------|-------------------|-----------------|
| **Không tìm thấy mã vạch** | `ReadBarCodes()` trả về một collection rỗng. | Kiểm tra `if (!barcodeReader.ReadBarCodes().Any())` và ghi lại một thông báo thân thiện. |
| **Đoạn bị hỏng** | Một số trường (ví dụ, `MacroPdf417Checksum`) có thể là `null`. | Bảo vệ mỗi thuộc tính bằng toán tử hợp nhất null (`?? "N/A"`). |
| **Hình ảnh lớn** | Quá trình giải mã có thể chậm hơn trên các PNG độ phân giải cao. | Thay đổi kích thước hình ảnh sao cho chiều rộng tối đa 1500 px trước khi đưa vào bộ đọc. |
| **Nhiều loại mã vạch** | Hình ảnh có thể cũng chứa mã QR. | Khởi tạo bộ đọc với `DecodeType.AllSupported` và lọc kết quả theo `CodeTypeName`. |

Những mẹo này cải thiện độ tin cậy khi bạn triển khai logic **cách đọc mã vạch** trong các hệ thống sản xuất.

### Bước 5: Tập hợp chương trình đầy đủ

Dưới đây là ứng dụng console hoàn chỉnh, tự chứa. Sao chép nó vào một `.csproj` mới và chạy; nó sẽ giải mã hình ảnh PDF417 và in ra mọi phần siêu dữ liệu.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.ReadEngine;

class Program
{
    static void Main()
    {
        // Path to the image that contains one or more Macro PDF417 barcodes.
        const string imagePath = "YOUR_DIRECTORY/ExtPDF417Meta.png";

        // Initialise the reader for MacroPdf417.
        using (BarCodeReader barcodeReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
        {
            var results = barcodeReader.ReadBarCodes();

            if (results.Count == 0)
            {
                Console.WriteLine("No PDF417 barcodes were detected in the image.");
                return;
            }

            // Iterate over each detected barcode – this is how you read multiple barcodes.
            foreach (BarCodeResult result in results)
            {
                Console.WriteLine($"CodeType: {result.CodeTypeName}");
                Console.WriteLine($"CodeText: {result.CodeText}");

                // Macro PDF417 metadata – may be null if the image lacks extensions.
                var pdf417 = result.Extended?.Pdf417;
                if (pdf417 != null)
                {
                    Console.WriteLine($"MacroPdf417FileID: {pdf417.MacroPdf417FileID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentID: {pdf417.MacroPdf417SegmentID ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417SegmentsCount: {pdf417.MacroPdf417SegmentsCount ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileName: {pdf417.MacroPdf417FileName ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Checksum: {pdf417.MacroPdf417Checksum ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417FileSize: {pdf417.MacroPdf417FileSize ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417TimeStamp: {pdf417.MacroPdf417TimeStamp ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Addressee: {pdf417.MacroPdf417Addressee ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Sender: {pdf417.MacroPdf417Sender ?? "N/A"}");
                    Console.WriteLine($"MacroPdf417Terminator: {pdf417.MacroPdf417Terminator ?? "N/A"}");
                }
                else
                {
                    Console.WriteLine("Macro PDF417 metadata not available.");
                }

                Console.WriteLine(new string('-', 40));
            }
        }
    }
}
```

**Tại sao đây là cách tiếp cận được khuyến nghị** – Chương trình tuân theo trình tự chính xác cần thiết cho **cách giải mã PDF417**: tạo bộ đọc, gọi `ReadBarCodes()`, lặp qua kết quả, và truy cập an toàn các trường mở rộng. Tất cả các chỉ thị `using` cần thiết đã có, và mã biên dịch với một tham chiếu NuGet duy nhất.

## Cách đọc hình ảnh mã vạch một cách hiệu quả

Khi bạn chỉ cần phát hiện một loại mã vạch duy nhất, thay thế `DecodeType.MacroPdf417` bằng `DecodeType.Pdf417`. Nếu bạn muốn một trình quét đa năng tự động chọn thuật toán tốt nhất, sử dụng `DecodeType.AllSupported`. Tính linh hoạt này cho phép bạn trả lời câu hỏi rộng hơn **cách đọc mã vạch** trong nhiều tình huống mà không cần thay đổi logic cốt lõi.

## Đọc nhiều mã vạch từ một hình ảnh duy nhất

`Phương thức `ReadBarCodes()` trả về một `BarCodeResultCollection`. Ngay cả khi hình ảnh chỉ chứa một ký hiệu PDF417, collection vẫn hoạt động, nghĩa là bạn luôn có thể viết mã để **đọc nhiều mã vạch** mà không cần các điều kiện phụ. Đối với hình ảnh kết hợp các ký hiệu khác nhau (ví dụ, PDF417 + QR), vòng lặp tương tự sẽ đưa ra từng mã, và bạn có thể lọc bằng `result.CodeTypeName`.

### Example filter for

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}