---
category: general
date: 2026-12-30
description: Giải mã mã vạch macro PDF417 bằng ví dụ trình đọc mã vạch C# cho thấy
  cách trích xuất tất cả các trường Macro PDF417 từ một hình ảnh.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- decode macro PDF417 barcode
- c# barcode reader example
- macro pdf417 extended properties
- read barcode in C#
- barcode decoding tutorial
language: vi
lastmod: 2026-12-30
og_description: Giải mã mã vạch macro PDF417 bằng ví dụ về trình đọc mã vạch C#. Thực
  hiện theo hướng dẫn từng bước để đọc tất cả siêu dữ liệu Macro PDF417 từ một hình
  ảnh.
og_image_alt: Diagram showing decode macro PDF417 barcode process in C#
og_title: Giải mã mã vạch macro PDF417 bằng C# – ví dụ đầy đủ về trình đọc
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
title: Giải mã mã vạch macro PDF417 bằng ví dụ trình đọc mã vạch C#
url: /vi/net/compact-pdf417-encoding/decode-macro-pdf417-barcode-with-c-barcode-reader-example/
---

# Giải mã mã vạch macro PDF417 bằng ví dụ đọc mã vạch C#

Nếu bạn cần **giải mã mã vạch macro PDF417** trong một ứng dụng .NET, hướng dẫn này sẽ cho bạn thấy một ví dụ đầy đủ, sẵn sàng chạy cho trình đọc mã vạch C#. Bạn sẽ thấy cách cấu hình trình đọc, lặp qua các ký hiệu được phát hiện, và lấy mọi thuộc tính mở rộng của Macro PDF417 như file ID, segment ID, checksum và timestamp.

Đọc dữ liệu macro‑PDF417 thường gặp khi quét nhãn vận chuyển, thẻ lên máy bay, hoặc bất kỳ tài liệu nào chia một payload lớn thành nhiều ký hiệu. Hướng dẫn này bao phủ toàn bộ quy trình để bạn có thể tích hợp giải pháp vào hệ thống điểm bán hàng, ứng dụng quét di động, hoặc bộ xử lý batch ở back‑office.

![Quá trình giải mã mã vạch macro PDF417 bằng C#](placeholder.png "Quá trình giải mã mã vạch macro PDF417 bằng C#")

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* .NET 6.0 SDK hoặc phiên bản sau (mã cũng hoạt động với .NET Framework 4.7+)
* Một IDE C# (Visual Studio, Rider, hoặc VS Code với extension C#)
* Gói NuGet **GroupDocs.Barcode**, cung cấp `BarCodeReader`, `DecodeType`, và nhóm thuộc tính `Extended.Pdf417`
* Một tệp hình ảnh chứa mã vạch Macro PDF417 (ví dụ sử dụng `ExtPDF417Meta.png`)

> **Mẹo chuyên nghiệp:** Nếu bạn không có hình mẫu, hãy tạo một hình bằng trình tạo Macro PDF417 trực tuyến miễn phí và lưu dưới dạng PNG.

## Bước 1: Cài đặt thư viện mã vạch

Mở terminal trong thư mục dự án và chạy:

```bash
dotnet add package GroupDocs.Barcode
```

Gói này sẽ thêm lớp `BarCodeReader`, enum `DecodeType`, và đối tượng `BarCodeResult` cung cấp các trường macro `Extended.Pdf417`.

## Bước 2: Tạo một dự án console mới

```bash
dotnet new console -n MacroPdf417Demo
cd MacroPdf417Demo
```

Lệnh này sẽ tạo tệp `Program.cs` nơi bạn sẽ đặt mã demo.

## Bước 3: Thêm đường dẫn hình ảnh và khởi tạo trình đọc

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

### Tại sao cách này hoạt động

* **`DecodeType.MacroPdf417`** cho thư viện biết tìm kiếm biến thể macro, chứa siêu dữ liệu bổ sung ngoài payload PDF417 thông thường.  
* **`result.Extended.Pdf417`** hiển thị các trường bổ sung được định nghĩa bởi tiêu chuẩn ISO/IEC 15438 cho các ký hiệu macro. Truy cập trực tiếp loại bỏ nhu cầu phân tích thủ công.

## Bước 4: Xây dựng và chạy ví dụ

```bash
dotnet run
```

Bạn sẽ thấy đầu ra tương tự như sau (giá trị phụ thuộc vào hình ảnh nguồn):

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

Console sẽ in cả payload dạng người đọc được (`CodeText`) và mọi **thuộc tính mở rộng Macro PDF417**. Bây giờ bạn có thể lưu các giá trị này vào cơ sở dữ liệu, xác thực checksum, hoặc ghép lại các tệp đã chia.

## Ví dụ đọc mã vạch C#: xử lý nhiều ký hiệu

Trong các tình huống thực tế, một hình ảnh có thể chứa nhiều ký hiệu Macro PDF417 (ví dụ, tài liệu đa trang). Vòng `foreach` hiện có đã xử lý mỗi ký hiệu, nhưng bạn có thể muốn nhóm chúng theo `MacroPdf417FileId` để tái tạo dữ liệu gốc.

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

**Giải thích**

* Dictionary sử dụng segment ID làm khóa, đảm bảo thứ tự đúng.  
* `OrderBy` đảm bảo các segment được nối theo thứ tự được định nghĩa trong đặc tả mã vạch.  
* Mẫu này là cách được khuyến nghị để tái tạo một thông điệp lớn được chia thành nhiều ký hiệu Macro PDF417.

## Các lỗi thường gặp và cách tránh

| Vấn đề | Nguyên nhân | Cách khắc phục |
|-------|------------|----------------|
| **Không có kết quả trả về** | Hình ảnh quá mờ hoặc `DecodeType` được đặt thành `Pdf417` thay vì `MacroPdf417`. | Đảm bảo truyền `DecodeType.MacroPdf417` và cung cấp hình ảnh độ phân giải cao (≥300 dpi). |
| **Thuộc tính mở rộng null** | Phiên bản thư viện cũ hơn các phần mở rộng dành cho macro. | Nâng cấp lên phiên bản mới nhất của gói GroupDocs.Barcode. |
| **Thứ tự segment sai** | Dựa vào thứ tự của `ReadBarCodes()` thay vì segment ID. | Sử dụng segment ID (`MacroPdf417SegmentId`) để sắp xếp, như trong ví dụ trên. |
| **Checksum không khớp** | Mã vạch bị hỏng hoặc mức sửa lỗi không khớp. | Xác thực `MacroPdf417Checksum` với checksum tính toán; nếu không khớp, yêu cầu quét lại hình ảnh. |

## Mở rộng ví dụ

Bạn có thể kết hợp trình đọc macro với các kiểu giải mã khác trong một lời gọi duy nhất:

```csharp
using (BarCodeReader reader = new BarCodeReader(
    imagePath,
    DecodeType.MacroPdf417 | DecodeType.QR | DecodeType.Code128))
{
    // The same loop now returns QR codes, Code128, and Macro PDF417 symbols.
}
```

Điều này hữu ích khi một nhãn kết hợp QR code để truy cập URL nhanh và một khối Macro PDF417 cho dữ liệu bulk. Nó cũng minh họa cách bạn có thể **đọc mã vạch trong C#** qua nhiều symbology mà không cần tạo các trình đọc riêng biệt.

## Kết luận

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [hướng dẫn đọc mã vạch c# – đọc mã vạch Macro PDF417 từng bước bằng GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Tạo mã vạch C# với Macro PDF417 – ví dụ đầy đủ](/barcode/english/net/compact-pdf417-encoding/generate-barcode-c-with-macro-pdf417-full-example/)
- [Cách đọc mã vạch macro PDF417 trong C# với Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)