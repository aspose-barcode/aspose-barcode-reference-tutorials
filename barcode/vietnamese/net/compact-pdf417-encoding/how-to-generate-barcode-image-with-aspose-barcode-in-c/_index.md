---
category: general
date: 2026-12-22
description: Cách tạo hình ảnh mã vạch bằng Aspose.BarCode cho .NET. Tìm hiểu cách
  tạo mã vạch PDF417 với các trường MacroPdf417 và lưu dưới dạng PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode image
- how to create pdf417 barcode
- Aspose.BarCode C#
- MacroPdf417 example
- barcode image PNG
language: vi
lastmod: 2026-12-22
og_description: Cách tạo hình ảnh mã vạch và tạo file PNG MacroPdf417 bằng Aspose.BarCode
  cho .NET. Thực hiện theo hướng dẫn đầy đủ, từng bước.
og_image_alt: Screenshot of a generated MacroPdf417 barcode image produced by Aspose.BarCode
  in C#
og_title: Cách tạo hình ảnh mã vạch với Aspose.BarCode – Hướng dẫn C#
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: How to generate barcode image using Aspose.BarCode for .NET. Learn
    to create a PDF417 barcode with MacroPdf417 fields and save it as PNG.
  headline: How to generate barcode image with Aspose.BarCode in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
- PDF417
title: Cách tạo hình ảnh mã vạch bằng Aspose.BarCode trong C#
url: /vi/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-aspose-barcode-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo hình ảnh mã vạch với Aspose.BarCode trong C#

Nếu bạn cần **cách tạo hình ảnh mã vạch** cho quy trình tự động hoá tài liệu, hướng dẫn này sẽ chỉ cho bạn các bước chính xác. Bạn cũng sẽ học **cách tạo dữ liệu mã vạch pdf417** tuân theo đặc tả MacroPdf417, tất cả chỉ với một chương trình C# độc lập.

Tạo hình ảnh mã vạch là một yêu cầu phổ biến khi bạn xây dựng nhãn vận chuyển, hệ thống tồn kho, hoặc tài liệu bảo mật. Khi kết thúc tutorial này, bạn sẽ có một ứng dụng console có thể chạy được, xuất ra một tệp PNG chứa một ký hiệu MacroPdf417 được cấu hình đầy đủ.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* .NET 6.0 SDK hoặc phiên bản mới hơn đã được cài đặt  
* Visual Studio 2022 (hoặc bất kỳ IDE nào hỗ trợ .NET)  
* Giấy phép hoạt động cho **Aspose.BarCode for .NET** (bản dùng thử miễn phí cũng đủ cho việc phát triển)

Thêm gói NuGet Aspose.BarCode vào dự án của bạn:

```bash
dotnet add package Aspose.BarCode
```

Gói này cung cấp lớp `BarcodeGenerator` được sử dụng xuyên suốt tutorial này.

## Tổng quan về MacroPdf417

MacroPdf417 là một phần mở rộng của mã vạch 2‑D PDF417 tiêu chuẩn. Nó cho phép bạn chia một khối dữ liệu lớn thành nhiều ký hiệu mã vạch và sau đó ghép chúng lại sau này. Các trường macro mà bạn thiết lập—file ID, segment ID, tổng số segment, v.v.—cho phép máy quét nhận diện mối quan hệ giữa các ký hiệu.

Aspose.BarCode cung cấp các trường này thông qua nhóm thuộc tính `Parameters.Barcode.Pdf417`, vì vậy bạn chỉ cần gán giá trị; thư viện sẽ tự xử lý việc mã hoá và tính toán checksum.

## Bước 1: Cách tạo hình ảnh mã vạch – tạo trình tạo

Bước đầu tiên là tạo một thể hiện `BarcodeGenerator` cho ký hiệu **MacroPdf417** và cung cấp văn bản bạn muốn mã hoá. Văn bản có thể chứa các ký tự Unicode, mà thư viện hỗ trợ ngay từ đầu.

```csharp
using Aspose.BarCode.Generation;
using Aspose.BarCode;

// Create a generator for MacroPdf417 with Unicode text
using (BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
{
    // The generator is now ready for further configuration
```

> **Why this matters:** Việc khởi tạo trình tạo với `EncodeTypes` đúng cho phép engine xử lý dữ liệu như một ký hiệu MacroPdf417. Chuỗi Unicode minh chứng rằng thư viện có thể xử lý các ký tự không phải ASCII mà không cần bước bổ sung.

## Bước 2: Cách tạo hình ảnh mã vạch – định nghĩa giao diện cơ bản

Một mã vạch có thể đọc được cần kích thước mô-đun và số cột phù hợp. Thuộc tính `XDimension` điều chỉnh độ rộng của một mô-đun duy nhất (vạch hoặc khoảng trống nhỏ nhất). Thay đổi `Columns` ảnh hưởng đến hình dạng tổng thể và khả năng chứa dữ liệu.

```csharp
    // Define basic appearance
    generator.Parameters.Barcode.XDimension = 2.0;   // width of a single module in points
    generator.Parameters.Barcode.Pdf417.Columns = 5; // number of columns in the symbol
```

> **Pro tip:** `XDimension` là 2 points hoạt động tốt cho PNG hiển thị trên màn hình. Tăng giá trị này lên để có đầu ra in chất lượng cao.

## Bước 3: Cách tạo mã vạch pdf417 – thiết lập các trường đặc thù của MacroPdf417

MacroPdf417 yêu cầu một số trường phụ trợ. Các trường này là tùy chọn trong PDF417 thông thường nhưng bắt buộc đối với ký hiệu hỗ trợ macro khi bạn muốn chia dữ liệu thành nhiều mã vạch.

```csharp
    // MacroPdf417 fields
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileID = 12345678;               // unique file identifier
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentID = 12;                  // this segment's index (0‑based)
    generator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;             // total number of segments
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";             // logical file name
    generator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234;                // optional CCITT‑16 checksum
    generator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000;              // file size in bytes
    generator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
    generator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
    generator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

> **Why each field is important:**  
> * `MacroPdf417FileID` xác định duy nhất toàn bộ bộ dữ liệu qua tất cả các segment.  
> * `MacroPdf417SegmentID` cho bộ giải mã biết phần nào của chuỗi mà ký hiệu này đại diện.  
> * `MacroPdf417SegmentsCount` cho máy quét biết khi nào đã thu thập đủ toàn bộ các segment.  
> * `MacroPdf417Checksum` bổ sung khả năng phát hiện lỗi, đặc biệt hữu ích cho các tệp lớn.

Nếu bạn bỏ qua bất kỳ trường nào trong số này, mã vạch được tạo vẫn sẽ là một PDF417 hợp lệ, nhưng sẽ không được nhận diện là ký hiệu macro bởi các trình đọc tuân chuẩn.

## Bước 4: Cách tạo hình ảnh mã vạch – lưu tệp PNG

Cuối cùng, ghi mã vạch ra một tệp ảnh. Aspose.BarCode hỗ trợ PNG, JPEG, BMP, GIF và TIFF. PNG không mất dữ liệu và lý tưởng cho các bước xử lý tiếp theo.

```csharp
    // Save the barcode as PNG
    generator.Save("MacroPdf417.png", BarCodeImageFormat.Png);
}
```

Tệp kết quả, **MacroPdf417.png**, chứa một ký hiệu MacroPdf417 rõ ràng, độ tương phản cao, sẵn sàng để in hoặc nhúng vào PDF.

## Ví dụ đầy đủ, có thể chạy

Sao chép đoạn mã dưới đây vào một dự án console mới (`dotnet new console`) và chạy nó. Chương trình sẽ tạo PNG trong thư mục output của dự án.

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode;

class Program
{
    static void Main()
    {
        // Step 1


## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã đầy đủ, hoạt động với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách tạo hình ảnh mã vạch PDF417 với Aspose.BarCode trong .NET](/barcode/english/net/compact-pdf417-encoding/how-to-create-barcode-image-with-aspose-barcode-pdf417/)
- [Cách tạo hình ảnh mã vạch với MacroPdf417 trong C#](/barcode/english/net/compact-pdf417-encoding/how-to-generate-barcode-image-with-macropdf417-in-c/)
- [Cách tạo mã vạch micro pdf417 và tạo PNG trong C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}