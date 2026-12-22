---
category: general
date: 2026-12-22
description: Tìm hiểu cách đọc mã vạch từ hình ảnh trong C# bằng ví dụ trình đọc mã
  vạch đầy đủ, hỗ trợ các trường Macro PDF417.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- read barcodes from image
- c# barcode reader example
- macro pdf417 decoding
- barcode processing C#
- Aspose.BarCode tutorial
language: vi
lastmod: 2026-12-22
og_description: Đọc mã vạch từ hình ảnh bằng C# sử dụng ví dụ trình đọc mã vạch đầy
  đủ. Thực hiện theo hướng dẫn chi tiết từng bước để giải mã Macro PDF417 và truy
  cập các trường mở rộng.
og_image_alt: Screenshot showing C# console output after reading barcodes from an
  image
og_title: Đọc mã vạch từ hình ảnh trong C# – ví dụ đầy đủ về trình đọc mã vạch
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to read barcodes from image in C# using a complete barcode
    reader example that handles Macro PDF417 fields.
  headline: How to read barcodes from image with a C# barcode reader example
  type: TechArticle
tags:
- barcode
- C#
- image processing
title: Cách đọc mã vạch từ hình ảnh với ví dụ trình đọc mã vạch C#
url: /vi/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-with-a-c-barcode-reader-exam/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách đọc mã vạch từ hình ảnh với ví dụ trình đọc mã vạch C# 

Nếu bạn cần **đọc mã vạch từ hình ảnh** trong một ứng dụng .NET, hướng dẫn này sẽ cho bạn một ví dụ trình đọc mã vạch C# đã sẵn sàng để chạy. Khi kết thúc tutorial, bạn sẽ có một chương trình console giải mã mã vạch Macro PDF417, in ra dữ liệu cơ bản và trích xuất các trường mở rộng Macro PDF417.

Đọc mã vạch từ hình ảnh là một yêu cầu phổ biến cho các hệ thống quản lý tồn kho, số hoá tài liệu và ứng dụng quét di động. Cách tiếp cận được trình bày ở đây hoạt động với bất kỳ tệp hình ảnh nào được thư viện mã vạch hỗ trợ và có thể được điều chỉnh cho các loại mã vạch khác.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn đã có:

* .NET 6 SDK hoặc phiên bản mới hơn được cài đặt (mã cũng biên dịch được với .NET Framework 4.7.2+)
* Môi trường phát triển C# như Visual Studio 2022, Visual Studio Code, hoặc Rider
* Gói NuGet **Aspose.BarCode for .NET** (cung cấp các lớp `BarCodeReader`, `DecodeType` và `BarCodeResult`)
* Một tệp hình ảnh chứa mã vạch Macro PDF417 (ví dụ: `MacroPdf417.png`)

Thêm thư viện vào dự án của bạn bằng lệnh sau:

```bash
dotnet add package Aspose.BarCode
```

## Đọc mã vạch từ hình ảnh – thiết lập trình đọc

Tạo một dự án console mới và tham chiếu thư viện mã vạch.

```bash
dotnet new console -n BarcodeReaderDemo
cd BarcodeReaderDemo
dotnet add package Aspose.BarCode
```

Mở `Program.cs` và thêm các chỉ thị `using` cần thiết:

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;
```

Các không gian tên này cung cấp các lớp `BarCodeReader`, `DecodeType` và các lớp kết quả mà bạn sẽ sử dụng.

## Bước 1: Khởi tạo trình đọc mã vạch C# cho hình ảnh Macro PDF417

Tạo một thể hiện `BarCodeReader` trỏ tới tệp hình ảnh và cho thư viện biết ký hiệu nào cần tìm.

```csharp
// Path to the image that contains the Macro PDF417 barcode
const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

// Create a barcode reader configured for Macro PDF417
using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
{
    // The reader is ready – proceed to decode the image
}
```

*Lý do quan trọng*: Việc chỉ định `DecodeType.MacroPdf417` giới hạn việc quét ở định dạng Macro PDF417, giúp cải thiện hiệu năng và tránh các kết quả dương tính giả từ các loại mã vạch khác.

## Bước 2: Giải mã tất cả các mã vạch có trong hình ảnh

Một hình ảnh duy nhất có thể chứa nhiều ký hiệu Macro PDF417. Duyệt qua tập hợp trả về bởi `ReadBarCodes()` để xử lý từng ký hiệu.

```csharp
// Decode every barcode found in the image
foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
{
    // Process each barcode instance
}
```

`ReadBarCodes()` trả về một `IEnumerable<BarCodeResult>` mà bạn có thể lặp lại một cách an toàn bên trong khối `using`.

## Bước 3: Xuất thông tin cơ bản của mã vạch

Trong vòng lặp, in ra các trường phổ biến nhất: tên loại và văn bản đã giải mã.

```csharp
Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
Console.WriteLine($"CodeText: {barcode.CodeText}");
```

`CodeTypeName` cho bạn biết ký hiệu chính xác (ví dụ, “MacroPdf417”), trong khi `CodeText` chứa dữ liệu thô được mã hoá trong mã vạch.

## Bước 4: Truy cập các trường mở rộng đặc thù của Macro PDF417

Macro PDF417 bổ sung siêu dữ liệu giúp tái tạo các tài liệu đa đoạn. Aspose.BarCode SDK cung cấp các trường này thông qua thuộc tính `Extended.Pdf417`.

```csharp
Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");
```

*Lý do các trường này hữu ích*  

* **MacroPdf417FileID** xác định duy nhất tệp logic trên tất cả các đoạn.  
* **MacroPdf417SegmentID** cho biết số thứ tự của đoạn hiện tại.  
* **MacroPdf417SegmentCount** cho biết tổng số đoạn thuộc tệp.  
* **MacroPdf417FileName** lưu tên tệp gốc, có thể dùng để tái tạo.

## Ví dụ hoàn chỉnh có thể chạy

Dưới đây là toàn bộ tệp `Program.cs` kết hợp tất cả các bước. Thay `YOUR_DIRECTORY` bằng đường dẫn thực tế tới hình ảnh của bạn.

```csharp
using System;
using Aspose.BarCode.BarCodeRecognition;

namespace BarcodeReaderDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Path to the image that contains the Macro PDF417 barcode
            const string imagePath = @"YOUR_DIRECTORY\MacroPdf417.png";

            // Create a barcode reader configured for Macro PDF417
            using (BarCodeReader macroReader = new BarCodeReader(imagePath, DecodeType.MacroPdf417))
            {
                // Decode every barcode found in the image
                foreach (BarCodeResult barcode in macroReader.ReadBarCodes())
                {
                    // Basic information
                    Console.WriteLine($"CodeType: {barcode.CodeTypeName}");
                    Console.WriteLine($"CodeText: {barcode.CodeText}");

                    // Extended Macro PDF417 fields
                    Console.WriteLine($"MacroPdf417FileID: {barcode.Extended.Pdf417.MacroPdf417FileID}");
                    Console.WriteLine($"MacroPdf417SegmentID: {barcode.Extended.Pdf417.MacroPdf417SegmentID}");
                    Console.WriteLine($"MacroPdf417SegmentCount: {barcode.Extended.Pdf417.MacroPdf417SegmentCount}");
                    Console.WriteLine($"MacroPdf417FileName: {barcode.Extended.Pdf417.MacroPdf417FileName}");


## Bạn nên học gì tiếp theo?


Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [hướng dẫn đọc mã vạch c# – đọc mã Macro PDF417 từng bước bằng GroupDocs.Barcode](/barcode/english/net/compact-pdf417-encoding/c-barcode-reader-tutorial-read-macro-pdf417-barcodes-step-by/)
- [Cách đọc mã vạch macro PDF417 trong C# với Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-read-macro-pdf417-barcode-in-c-with-aspose-barcode/)
- [Cách giải mã mã PDF417 trong C# và đọc hình ảnh mã vạch C#](/barcode/english/net/compact-pdf417-encoding/how-to-decode-pdf417-barcodes-in-c-and-read-barcode-image-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}