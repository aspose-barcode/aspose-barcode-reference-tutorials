---
category: barcode
date: 2026-12-22
description: Tạo mã vạch PDF417 bằng C# và học cách tạo hình ảnh PNG với bố cục tùy
  chỉnh — hướng dẫn nhanh về việc tạo mã vạch.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode
- how to create pdf417
- create barcode png
- PDF417 C# example
- Aspose.BarCode tutorial
language: vi
lastmod: 2026-12-22
og_description: Tạo mã vạch PDF417 bằng C# và học cách tạo hình ảnh PNG với bố cục
  tùy chỉnh. Thực hiện ví dụ đầy đủ để có được tệp mã vạch sẵn sàng sử dụng.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Tạo mã vạch PDF417 và tạo PNG mã vạch trong C# – hướng dẫn từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Generate PDF417 barcode in C# and learn how to create a PNG image with
    custom layout—quick guide for barcode generation.
  headline: Generate PDF417 barcode and create barcode PNG in C#
  type: TechArticle
tags:
- PDF417
- barcode
- C#
title: Tạo mã vạch PDF417 và tạo PNG mã vạch trong C#
url: /vi/net/compact-pdf417-encoding/generate-pdf417-barcode-and-create-barcode-png-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo mã vạch PDF417 và tạo ảnh PNG cho mã vạch trong C#

Nếu bạn cần **tạo mã vạch PDF417** cho vé lên máy bay, vé tham dự, hoặc thẻ kho, hướng dẫn này sẽ chỉ cho bạn cách thực hiện trong C#. Trong vài dòng đầu tiên, bạn sẽ thấy một ví dụ hoàn chỉnh, có thể chạy được, tạo mã vạch PDF417 và lưu nó dưới dạng ảnh PNG. Bạn cũng sẽ học **cách tạo PDF417** với bố cục tùy chỉnh để mã vạch phù hợp với kích thước chính xác mà bạn yêu cầu.

Hướng dẫn này bao gồm mọi thứ bạn cần:

* Gói NuGet và các namespace cần thiết.  
* Mã từng bước khởi tạo trình tạo, cấu hình cột, hàng và mức sửa lỗi, và ghi file PNG.  
* Mẹo xử lý chuỗi dữ liệu lớn, điều chỉnh độ phân giải ảnh, và nhúng mã vạch vào tài liệu PDF.

Không cần kinh nghiệm trước với thư viện mã vạch—chỉ cần môi trường phát triển .NET cơ bản.

## Yêu cầu trước

* .NET 6.0 SDK hoặc mới hơn (mã cũng hoạt động với .NET Core 3.1+).  
* Visual Studio 2022, VS Code, hoặc bất kỳ IDE nào hỗ trợ C#.  
* Gói NuGet **Aspose.BarCode for .NET** (hoặc bất kỳ thư viện nào cung cấp `BarcodeGenerator` với `EncodeTypes.Pdf417`). Cài đặt bằng:

```bash
dotnet add package Aspose.BarCode
```

## Bước 1: Khởi tạo trình tạo mã vạch PDF417

Dòng đầu tiên tạo một thể hiện `BarcodeGenerator`, chỉ cho thư viện sử dụng ký hiệu PDF417, và cung cấp dữ liệu bạn muốn mã hoá.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// ...

// Step 1: Initialize a PDF417 barcode generator with the desired data
BarcodeGenerator generator = new BarcodeGenerator(
    EncodeTypes.Pdf417,
    "https://example.com/flight/AB1234");
```

**Tại sao điều này quan trọng** – `EncodeTypes.Pdf417` chọn tiêu chuẩn PDF417 2‑D, có thể lưu tới 1 800 ký tự. Hàm khởi tạo cũng kiểm tra độ dài dữ liệu, vì vậy bạn sẽ nhận được ngoại lệ sớm nếu chuỗi quá dài.

## Bước 2: Cấu hình bố cục tùy chỉnh (cột, hàng và mức sửa lỗi)

PDF417 cho phép bạn kiểm soát số cột và hàng, ảnh hưởng trực tiếp đến chiều rộng và chiều cao của mã vạch. Điều chỉnh các giá trị này giúp bạn vừa mã vạch vào kích thước nhãn đã định trước.

```csharp
// Step 2: Configure a custom layout by setting columns, rows, and error correction
generator.Parameters.Barcode.Pdf417.Columns = 4;          // Number of data columns
generator.Parameters.Barcode.Pdf417.Rows = 9;             // Number of rows (height)
generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;      // Range 0‑8, higher = more redundancy
```

**Tại sao bạn có thể muốn thay đổi các thiết lập này**  

* **Columns** ảnh hưởng đến kích thước ngang; ít cột hơn làm mã vạch hẹp hơn.  
* **Rows** ảnh hưởng đến kích thước dọc; nhiều hàng hơn tăng chiều cao nhưng cải thiện khả năng đọc trên máy quét độ phân giải thấp.  
* **ErrorLevel** thêm dữ liệu dư thừa, hữu ích khi mã vạch có thể bị hư hỏng hoặc in trên chất liệu kém chất lượng.

## Bước 3: Lưu mã vạch dưới dạng ảnh PNG

PNG không mất dữ liệu, rất phù hợp cho việc in ấn và hiển thị trên màn hình. Phương thức `Save` ghi ảnh đã tạo ra vào đĩa.

```csharp
using System;
using System.IO;

// Step 3: Save the generated barcode as a PNG image
string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode saved to {outputPath}");
```

**Bạn sẽ thấy gì** – Một tệp có tên `CustomPdf417.png` xuất hiện trong thư mục dự án của bạn. Mở nó sẽ hiển thị một mã vạch PDF417 sạch sẽ, mã hoá URL bạn đã cung cấp.

## Ví dụ đầy đủ, có thể chạy

Tạo một dự án console mới (`dotnet new console`), thay thế `Program.cs` được tạo tự động bằng mã dưới đây, và chạy nó. Chương trình sẽ tạo tệp PNG trong cùng thư mục với tệp thực thi.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Initialize the generator with the data to encode
        BarcodeGenerator generator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "https://example.com/flight/AB1234");

        // Configure layout: 4 columns, 9 rows, medium error correction
        generator.Parameters.Barcode.Pdf417.Columns = 4;
        generator.Parameters.Barcode.Pdf417.Rows = 9;
        generator.Parameters.Barcode.Pdf417.ErrorLevel = 5;

        // Optional: increase image resolution for high‑quality prints
        generator.Parameters.ImageResolution = 300; // DPI

        // Save as PNG
        string outputPath = Path.Combine(Directory.GetCurrentDirectory(), "CustomPdf417.png");
        generator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Kết quả dự kiến trên console**

```
Barcode saved to C:\Path\To\Your\Project\CustomPdf417.png
```

Mở tệp PNG bằng bất kỳ trình xem ảnh nào để xác nhận mã vạch đã được tạo đúng.

## Xử lý chuỗi dữ liệu lớn

PDF417 có thể mã hoá tới 1 800 ký tự, nhưng các thiết lập cột/hàng mặc định có thể không đủ cho chuỗi rất dài. Nếu bạn nhận được `ArgumentException` về thiếu hàng, để thư viện tự tính kích thước tối ưu:

```csharp
generator.Parameters.Barcode.Pdf417.AutoSize = true;
```

Đặt `AutoSize` thành `true` cho phép Aspose tự động chọn kết hợp cột/hàng phù hợp với dữ liệu, loại bỏ nhu cầu tinh chỉnh thủ công.

## Nhúng mã vạch vào PDF (tùy chọn)

Nếu bạn cần mã vạch trong báo cáo PDF, có thể lưu nó vào `MemoryStream` và thêm vào tài liệu Aspose.PDF mà không cần tạo tệp trung gian:

```csharp
using System.IO;
using Aspose.Pdf;
using Aspose.Pdf.Text;

// ...

using (MemoryStream ms = new MemoryStream())
{
    // Write PNG data to the memory stream
    generator.Save(ms, BarCodeImageFormat.Png);
    ms.Position = 0; // reset stream for reading

    // Create a new PDF document
    Document pdfDoc = new Document();
    Page page = pdfDoc.Pages.Add();

    // Add the barcode image to the PDF page
    Image pdfImage = new Image
    {
        ImageStream = ms,
        Width = 200,
        Height = 100,
        HorizontalAlignment = HorizontalAlignment.Center
    };
    page.Paragraphs.Add(pdfImage);

    // Save the PDF
    string pdfPath = Path.Combine(Directory.GetCurrentDirectory(), "BarcodeReport.pdf");
    pdfDoc.Save(pdfPath);
    Console.WriteLine($"PDF with barcode saved to {pdfPath}");
}
```

Cách này giữ mọi thứ trong bộ nhớ, nhanh hơn cho các dịch vụ web tạo PDF ngay lập tức.

## Các lỗi thường gặp và cách khắc phục

| Vấn đề                               | Nguyên nhân                              | Cách khắc phục |
|--------------------------------------|------------------------------------------|----------------|
| Mã vạch bị mờ khi in                 | PNG được lưu với DPI thấp                | Đặt `generator.Parameters.ImageResolution = 300;` trước `Save`. |
| Máy quét không đọc được mã vạch      | Mức sửa lỗi không đủ                     | Tăng `ErrorLevel` (0‑8). |
| Ngoại lệ file‑not‑found               | Đường dẫn đầu ra không hợp lệ            | Sử dụng `Path.Combine(Directory.GetCurrentDirectory(), ...)` hoặc cung cấp đường dẫn tuyệt đối. |
| Dữ liệu bị cắt ngắn                  | Dữ liệu vượt quá 1 800 ký tự             | Chia dữ liệu thành nhiều mã vạch hoặc chuyển sang ký hiệu dung lượng cao hơn (ví dụ: QR). |

## Mẹo chuyên nghiệp: Thêm văn bản có thể đọc được

Nếu bạn muốn giá trị đã mã hoá hiển thị dưới mã vạch, bật chú thích:

```csharp
generator.Parameters.Barcode.CodeText = "Flight AB1234";
generator.Parameters.Barcode.ShowCodeText = true;
```

Văn bản sẽ được tự động vẽ khi bạn lưu ảnh.

## Kết luận

Bây giờ bạn đã biết cách **tạo mã vạch PDF417** trong C# và **tạo file PNG cho mã vạch** với bố cục tùy chỉnh. Ví dụ hoàn chỉnh bao gồm khởi tạo, cấu hình bố cục, tinh chỉnh mức sửa lỗi, độ phân giải ảnh, và lưu tệp. Các phần tùy chọn

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã đầy đủ với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách tạo mã vạch PDF417 với Aspose – Hướng dẫn đầy đủ](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-with-aspose-complete-guide/)
- [Tạo mã vạch PDF417 với bố cục tùy chỉnh trong C# bằng Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Cách tạo mã vạch PDF417 trong C# – ví dụ ngắn gọn](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-compact-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}