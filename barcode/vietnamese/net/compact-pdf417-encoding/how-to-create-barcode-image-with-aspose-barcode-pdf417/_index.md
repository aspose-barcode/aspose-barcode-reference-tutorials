---
category: general
date: 2026-11-30
description: Tạo hình ảnh mã vạch bằng Aspose.BarCode PDF417 trong C#. Tham khảo hướng
  dẫn tạo mã vạch này để có kết quả nhanh chóng.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- barcode generator tutorial
- aspose barcode pdf417
language: vi
lastmod: 2026-11-30
og_description: Tạo hình ảnh mã vạch bằng Aspose.BarCode PDF417 trong C#. Hướng dẫn
  tạo mã vạch này sẽ chỉ cho bạn từng bước.
og_image_alt: Screenshot showing a generated barcode image created with Aspose Barcode
  PDF417
og_title: Cách tạo hình ảnh mã vạch với Aspose Barcode PDF417
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  headline: How to create barcode image with Aspose Barcode PDF417
  type: TechArticle
- description: Create barcode image using Aspose.BarCode PDF417 in C#. Follow this
    barcode generator tutorial for quick results.
  name: How to create barcode image with Aspose Barcode PDF417
  steps:
  - name: Initialise the barcode generator
    text: Create a `BarcodeGenerator` instance for the `MacroPdf417` symbology and
      supply the text you want to encode. The constructor automatically configures
      the generator for PDF417‑type barcodes.
  - name: Set basic appearance parameters
    text: Adjust the visual size of the barcode. `XDimension.Pixels` controls the
      width of a single module, while `Pdf417.Columns` sets how many columns appear
      in each row.
  - name: Define Macro PDF417 metadata (file segmentation)
    text: Macro PDF417 lets you embed information such as file ID, segment number,
      total segments, and a checksum. These fields are optional but essential when
      you need to split a large file across multiple barcodes.
  - name: Save the barcode as a PNG image
    text: Finally, write the generated barcode to disk. The `BarCodeImageFormat.Png`
      option produces a lossless image that retains sharp edges.
  type: HowTo
tags:
- barcode
- Aspose
- PDF417
title: Cách tạo hình ảnh mã vạch PDF417 bằng Aspose Barcode
url: /vi/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo hình ảnh mã vạch với Aspose Barcode PDF417

Nếu bạn cần **tạo hình ảnh mã vạch** trong một ứng dụng .NET, Aspose.BarCode giúp công việc trở nên đơn giản. Hướng dẫn này sẽ đưa bạn qua một **bài hướng dẫn tạo mã vạch** hoàn chỉnh, tạo ra mã vạch Macro PDF417, lưu dưới dạng PNG và cho phép bạn điều chỉnh tất cả siêu dữ liệu liên quan.

Bạn sẽ học cách cài đặt thư viện, cấu hình các tham số Macro PDF417 và xác minh kết quả. Không cần công cụ bên ngoài—chỉ cần một môi trường .NET mới và gói NuGet Aspose.BarCode.

## Yêu cầu trước

* .NET 6.0 SDK hoặc phiên bản mới hơn đã được cài đặt (mã cũng hoạt động với .NET Framework 4.6+).  
* Visual Studio 2022 (hoặc bất kỳ IDE nào hỗ trợ C#).  
* Kết nối Internet để tải gói NuGet **Aspose.BarCode**.

Nếu bất kỳ mục nào còn thiếu, hãy cài đặt chúng trước; phần còn lại của hướng dẫn giả định môi trường phát triển đã sẵn sàng.

## Hướng dẫn tạo mã vạch: cài đặt Aspose.BarCode

1. Mở solution của bạn trong Visual Studio.  
2. Nhấp chuột phải vào dự án → **Manage NuGet Packages…**.  
3. Tìm `Aspose.BarCode` và nhấn **Install**.  
4. Sau khi gói được khôi phục, thêm các chỉ thị `using` cần thiết ở đầu file của bạn:

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;
```

> **Mẹo:** Đặt mục tiêu `net6.0` hoặc cao hơn để tận dụng các cải tiến hiệu năng mới nhất trong Aspose.BarCode.

## Cách tạo hình ảnh mã vạch với Aspose Barcode PDF417

Cốt lõi của hướng dẫn là quy trình bốn bước, phản ánh đoạn mã gốc nhưng bổ sung ngữ cảnh, xử lý lỗi và chú thích.

### Bước 1: Khởi tạo trình tạo mã vạch

Tạo một thể hiện `BarcodeGenerator` cho ký hiệu `MacroPdf417` và cung cấp văn bản bạn muốn mã hoá. Hàm khởi tạo tự động cấu hình trình tạo cho các mã vạch loại PDF417.

```csharp
// Initialise the generator with Macro PDF417 and the payload text
using (BarcodeGenerator generator = new BarcodeGenerator(
           EncodeTypes.MacroPdf417,
           "Åspóse.Barcóde©"))
{
    // All further configuration occurs inside this using block
```

*​Tại sao điều này quan trọng:* Enum `EncodeTypes.MacroPdf417` thông báo cho Aspose sử dụng định dạng Macro PDF417, hỗ trợ siêu dữ liệu phân đoạn tệp hữu ích cho tài liệu lớn.

### Bước 2: Đặt các tham số hiển thị cơ bản

Điều chỉnh kích thước hiển thị của mã vạch. `XDimension.Pixels` kiểm soát độ rộng của một mô-đun, trong khi `Pdf417.Columns` xác định số cột xuất hiện trong mỗi hàng.

```csharp
    // Visual appearance
    generator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
    generator.Parameters.Barcode.Pdf417.Columns = 5;    // columns per row
```

*​Tại sao điều này quan trọng:* `XDimension` nhỏ hơn tạo ra hình ảnh độ phân giải cao hơn, nhưng giá trị quá nhỏ có thể làm mã vạch không đọc được trên máy quét có dpi thấp.

### Bước 3: Định nghĩa siêu dữ liệu Macro PDF417 (phân đoạn tệp)

Macro PDF417 cho phép bạn nhúng thông tin như ID tệp, số đoạn, tổng số đoạn và checksum. Các trường này là tùy chọn nhưng cần thiết khi bạn muốn chia một tệp lớn thành nhiều mã vạch.

```csharp
    // Macro PDF417 metadata
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

*​Tại sao điều này quan trọng:* Mỗi thuộc tính tương ứng trực tiếp với một đoạn của khối điều khiển Macro PDF417. Khi máy quét đọc mã vạch, nó có thể tái tạo lại tệp gốc bằng các giá trị này.

### Bước 4: Lưu mã vạch dưới dạng ảnh PNG

Cuối cùng, ghi mã vạch đã tạo ra lên đĩa. Tùy chọn `BarCodeImageFormat.Png` tạo ra ảnh không mất dữ liệu, giữ được các cạnh sắc nét.

```csharp
    // Persist the barcode as PNG
    string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
    generator.Save(outputPath, BarCodeImageFormat.Png);
}
```

> **Kết quả:** Sau khi chạy chương trình, `ExtPDF417Meta.png` xuất hiện trong thư mục đã chỉ định. Mở file sẽ thấy một mã vạch Macro PDF417 độ tương phản cao, mã hoá cả văn bản tải trọng và siêu dữ liệu bạn đã thiết lập.

## aspose barcode pdf417: xác minh kết quả

Bạn có thể xác nhận mã vạch chứa dữ liệu mong muốn bằng bất kỳ ứng dụng quét PDF417 nào (nhiều ứng dụng di động miễn phí có sẵn). Quét PNG và kiểm tra rằng:

- Văn bản có thể đọc được bằng mắt người khớp với **Åspóse.Barcóde©**.  
- Các trường siêu dữ liệu (File ID, Segment ID, v.v.) xuất hiện trong chế độ xem chi tiết của máy quét.

Nếu máy quét báo lỗi, hãy kiểm tra lại các mục sau:

- `XDimension` không được đặt dưới 1 pixel.  
- Tất cả các giá trị siêu dữ liệu số đều nằm trong phạm vi được định nghĩa bởi tiêu chuẩn PDF417 (ví dụ, File ID ≤ 2³²‑1).  
- Đường dẫn tệp phải có quyền ghi; nếu không sẽ ném ra `UnauthorizedAccessException`.

## Các biến thể phổ biến và trường hợp góc cạnh

| Situation | Adjustment |
|-----------|------------|
| **Ký tự Unicode gây lỗi mã hoá** | Đảm bảo file nguồn được lưu với mã hoá UTF‑8 và truyền `EncodeTypes.MacroPdf417` (hỗ trợ Unicode). |
| **Tệp lớn yêu cầu hơn 20 đoạn** | Tăng `MacroPdf417SegmentsCount` cho phù hợp; giá trị tối đa hỗ trợ là 999. |
| **Cần độ phân giải cao hơn cho việc in** | Tăng `XDimension.Pixels` lên 4 hoặc 5 và xuất dưới dạng `BarCodeImageFormat.Tiff` để hỗ trợ đầu ra CMYK. |
| **Chạy trên .NET Framework 4.6** | Mã giống nhau hoạt động; chỉ cần tham chiếu phiên bản DLL Aspose.BarCode phù hợp. |

## Ví dụ đầy đủ, có thể chạy

Sao chép khối dưới đây vào một dự án console mới (`dotnet new console`) và thay thế `YOUR_DIRECTORY` bằng đường dẫn thư mục hợp lệ trên máy của bạn.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // Initialise the generator for Macro PDF417
            using (BarcodeGenerator generator = new BarcodeGenerator(
                       EncodeTypes.MacroPdf417,
                       "Åspóse.Barcóde©"))
            {
                // Appearance settings
                generator.Parameters.Barcode.XDimension.Pixels = 2;
                generator.Parameters.Barcode.Pdf417.Columns = 5;

                // Macro PDF417 metadata
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;
                generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;
                generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;
                generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
                generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
                generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;

                // Save as PNG
                string outputPath = @"YOUR_DIRECTORY\ExtPDF417Meta.png";
                generator.Save(outputPath, BarCodeImageFormat.Png);
                Console.WriteLine($"Barcode image saved to: {outputPath}");
            }
        }
    }
}
```

Chạy chương trình sẽ in ra dòng xác nhận và tạo file PNG. Mở ảnh bằng bất kỳ trình xem ảnh nào để xem mã vạch đã tạo.

## Kết luận

Bài hướng dẫn này đã chỉ cho bạn cách **tạo hình ảnh mã vạch** bằng việc sử dụng triển khai **Macro PDF417** của Aspose.BarCode. Bạn đã cài đặt thư viện, cấu hình hiển thị và siêu dữ liệu, lưu kết quả và xác minh đầu ra.  

Từ đây bạn có thể khám phá thêm **bài hướng dẫn tạo mã vạch**


## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên đều có các ví dụ mã hoàn chỉnh kèm giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Create PDF417 barcode in C# using Aspose.BarCode – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)
- [How to create PDF417 barcode image in C# with Macro PDF417 options](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [How to read barcodes from image using C# with Aspose.BarCode – step‑by‑step guide](/barcode/english/net/one-dimensional-barcode-types/how-to-read-barcodes-from-image-using-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}