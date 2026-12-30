---
category: general
date: 2026-12-30
description: Tìm hiểu cách tạo mã vạch có checksum trong C# bằng cách tạo mã Macro
  PDF417 bao gồm siêu dữ liệu cấp tệp và checksum CCITT‑16.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode with checksum
- macro PDF417 barcode
- Aspose.BarCode C#
- barcode metadata in C#
- barcode checksum example
language: vi
lastmod: 2026-12-30
og_description: Tạo mã vạch có checksum trong C# bằng Aspose.BarCode. Hướng dẫn này
  cho thấy cách cấu hình mã vạch Macro PDF417, thiết lập siêu dữ liệu và thêm checksum
  CCITT‑16.
og_image_alt: Macro PDF417 barcode generated in C# that includes a CCITT‑16 checksum
og_title: Tạo mã vạch có kiểm tra tổng trong C# – hướng dẫn chi tiết từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to create barcode with checksum in C# by generating a Macro
    PDF417 barcode that includes file‑level metadata and a CCITT‑16 checksum.
  headline: How to create barcode with checksum using Aspose.BarCode for C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose
title: Cách tạo mã vạch có checksum bằng Aspose.BarCode cho C#
url: /vi/net/compact-pdf417-encoding/how-to-create-barcode-with-checksum-using-aspose-barcode-for/
---

# Cách tạo mã vạch có checksum bằng Aspose.BarCode cho C#

Nếu bạn cần **tạo mã vạch có checksum** trong một ứng dụng .NET, hướng dẫn này sẽ dẫn bạn qua toàn bộ quá trình. Bạn sẽ tạo một mã vạch Macro PDF417, thêm siêu dữ liệu cấp tệp, và nhúng checksum CCITT‑16 — tất cả đều sử dụng Aspose.BarCode cho C#.

Việc tạo mã vạch có chứa checksum đảm bảo tính toàn vẹn dữ liệu khi mã được quét bởi các hệ thống downstream. Bài hướng dẫn này bao phủ mọi thứ từ thiết lập dự án đến ảnh PNG cuối cùng, để bạn có thể sao chép mã trực tiếp vào dự án của mình.

## Những gì bạn sẽ học

* Cách cài đặt và tham chiếu thư viện Aspose.BarCode.  
* Cách cấu hình **Macro PDF417 barcode** với văn bản tùy chỉnh.  
* Cách thiết lập giao diện mã vạch, như độ rộng mô-đun và số cột.  
* Cách thêm siêu dữ liệu cấp tệp (File ID, Segment ID, tên tệp, v.v.).  
* Cách nhúng **barcode checksum** bằng thuật toán CCITT‑16.  
* Cách lưu mã vạch dưới dạng ảnh PNG.

## Yêu cầu trước

* .NET 6.0 trở lên (mã cũng hoạt động với .NET Framework 4.6+).  
* Visual Studio 2022 (hoặc bất kỳ IDE nào hỗ trợ C#).  
* Giấy phép NuGet hợp lệ cho **Aspose.BarCode** hoặc khóa dùng thử miễn phí.  
* Kiến thức cơ bản về cú pháp C#.

## Bước 1: Cài đặt Aspose.BarCode qua NuGet

Mở Package Manager Console và chạy:

```powershell
Install-Package Aspose.BarCode
```

Gói này sẽ thêm namespace `Aspose.BarCode.Generation`, chứa lớp `BarcodeGenerator` được sử dụng xuyên suốt trong tutorial này.

## Bước 2: Tạo trình tạo mã vạch cho Macro PDF417

Khối mã đầu tiên tạo một thể hiện `BarcodeGenerator` để tạo **Macro PDF417 barcode**. Enum `EncodeTypes.MacroPdf417` cho thư viện biết sẽ sử dụng biểu tượng nào, và đối số thứ hai cung cấp văn bản có thể đọc được bởi con người.

```csharp
using Aspose.BarCode.Generation;
using System;

class Program
{
    static void Main()
    {
        // Step 2: Create a barcode generator for Macro PDF417 with the desired text
        using (BarcodeGenerator barcodeGenerator =
               new BarcodeGenerator(EncodeTypes.MacroPdf417, "Åspóse.Barcóde©"))
        {
            // Subsequent steps are performed inside this using block
```

**Tại sao điều này quan trọng:** Khởi tạo trình tạo bên trong câu lệnh `using` đảm bảo các tài nguyên không quản lý (như bộ đệm ảnh) được giải phóng tự động.

## Bước 3: Đặt giao diện cơ bản cho mã vạch

Điều chỉnh độ rộng mô-đun (`XDimension`) và số cột quyết định kích thước và mật độ tổng thể của mã vạch. Các thiết lập này là thiết yếu khi mã vạch phải vừa với kích thước nhãn cụ thể.

```csharp
            // Step 3: Set the basic barcode appearance
            barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;   // module width
            barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 5;    // number of columns
```

**Tại sao điều này quan trọng:** `XDimension` nhỏ hơn tạo ra mã vạch gọn hơn, trong khi nhiều cột hơn làm tăng không gian ngang cần thiết. Hãy chọn các giá trị phù hợp với phần cứng in của bạn.

## Bước 4: Định nghĩa siêu dữ liệu cấp tệp cho Macro PDF417

Macro PDF417 cho phép bạn chia một tập dữ liệu lớn thành nhiều ký hiệu mã vạch. Các trường siêu dữ liệu (FileId, SegmentId, v.v.) giúp máy quét tái tạo lại tệp gốc.

```csharp
            // Step 4: Define Macro PDF417 file‑level metadata
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileId = 12345678;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentId = 12;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417SegmentsCount = 20;
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileName = "file01";
```

**Tại sao điều này quan trọng:** Nếu không có siêu dữ liệu đúng, máy quét không thể xác định thứ tự của các ký hiệu đã phân đoạn, dẫn đến mất dữ liệu.

## Bước 5: Thêm checksum và thông tin macro bổ sung

Checksum xác thực tính toàn vẹn của dữ liệu đã mã hoá. Đối với Macro PDF417, thuật toán mặc định là CCITT‑16, bạn có thể đặt rõ ràng thông qua thuộc tính `MacroPdf417Checksum`.

```csharp
            // Step 5: Add additional macro information (checksum, size, timestamp, etc.)
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Checksum = 1234; // CCITT‑16 example
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417FileSize = 400_000; // bytes
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417TimeStamp = new DateTime(2019, 11, 1);
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Addressee = "street";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Sender = "aspose";
            barcodeGenerator.Parameters.Barcode.Pdf417.MacroPdf417Terminator = Pdf417MacroTerminator.Set;
```

**Tại sao điều này quan trọng:** Checksum (`MacroPdf417Checksum`) cho phép máy quét phát hiện lỗi truyền. Các trường khác (kích thước tệp, thời gian, người gửi, v.v.) là tùy chọn nhưng thường cần thiết trong các hệ thống logistics hoặc quản lý tài liệu.

## Bước 6: Lưu mã vạch dưới dạng ảnh PNG

Cuối cùng, xuất mã vạch đã tạo ra thành file PNG. Bạn có thể đổi định dạng sang JPEG, BMP hoặc TIFF bằng cách thay `BarCodeImageFormat.Png`.

```csharp
            // Step 6: Save the generated barcode as a PNG image
            barcodeGenerator.Save("ExtPDF417Meta.png", BarCodeImageFormat.Png);
        } // End of using block – resources are released here
    }
}
```

### Expected output


## Bạn Nên Học Gì Tiếp Theo?

Các tutorial sau đây bao phủ các chủ đề liên quan chặt chẽ, xây dựng dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước, giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to create macro PDF417 barcode in C# using Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-macro-pdf417-barcode-in-c-using-aspose-barcode/)
- [How to create PDF417 barcode image in C# with Macro PDF417 options](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-image-in-c-with-macro-pdf417-op/)
- [How to Create PDF417 Barcode with Aspose – Complete Step‑by‑Step Guide](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-aspose-complete-step-by-st/)