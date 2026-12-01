---
category: general
date: 2026-11-30
description: Học cách tạo mã QR, tạo hình ảnh mã QR và bật mã hóa ECI trong C#. Hướng
  dẫn từng bước kèm mã nguồn đầy đủ.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create qr barcode
- generate qr code image
- how to generate qr
- how to export qr
- how to enable eci
language: vi
lastmod: 2026-11-30
og_description: Tạo mã QR trong C# với hướng dẫn đầy đủ này. Học cách tạo hình ảnh
  mã QR, bật mã hóa ECI và xuất kết quả.
og_image_alt: Screenshot showing a generated QR barcode created with C# code
og_title: Tạo mã QR trong C# – hướng dẫn đầy đủ để tạo và xuất hình ảnh
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create QR barcode, generate QR code image, and enable
    ECI encoding in C#. Step‑by‑step guide with full source code.
  headline: How to create QR barcode and export it as an image in C#
  type: TechArticle
tags:
- QR code
- C#
- BarcodeGenerator
title: Cách tạo mã QR và xuất nó dưới dạng hình ảnh trong C#
url: /vi/python-java/general/how-to-create-qr-barcode-and-export-it-as-an-image-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo QR barcode và xuất nó dưới dạng hình ảnh trong C#

Nếu bạn cần **create QR barcode** cho chiến dịch marketing, hệ thống quản lý tồn kho, hoặc quy trình xác thực, hướng dẫn này sẽ chỉ cho bạn cách thực hiện chính xác. Chúng tôi sẽ hướng dẫn tạo hình ảnh mã QR, bật ECI cho ký tự UTF‑8, và xuất kết quả ra file PNG—tất cả đều sử dụng lớp **BarcodeGenerator** từ thư viện Aspose.BarCode.

Bạn sẽ hoàn thành tutorial với một chương trình C# sẵn sàng chạy, tạo ra hình ảnh QR sắc nét mà bạn có thể nhúng vào trang web, in lên nhãn, hoặc gửi qua email. Các bước cũng bao gồm **how to enable ECI**, một yêu cầu phổ biến khi payload của QR chứa ký tự không phải ASCII.

## Yêu cầu trước

* .NET 6.0 hoặc mới hơn (mã cũng hoạt động với .NET Framework 4.7+)
* Visual Studio 2022 hoặc bất kỳ IDE C# nào
* Gói NuGet **Aspose.BarCode for .NET** (`Install-Package Aspose.BarCode`)

Không cần cấu hình bổ sung; thư viện tự động xử lý mã hoá QR.

## Bước 1: Tạo trình tạo QR barcode – cốt lõi của **create qr barcode**

Hoạt động đầu tiên là khởi tạo `BarcodeGenerator` với kiểu `EncodeTypes.QR` và văn bản bạn muốn mã hoá.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Example text");
```

*Why this step?*  
*Tại sao bước này?*  
`BarcodeGenerator` là điểm vào cho mọi tác vụ tạo mã vạch. Bằng cách truyền `EncodeTypes.QR`, bạn yêu cầu thư viện xây dựng ma trận QR, và đối số thứ hai cung cấp payload. Đây là phần thiết yếu của **create QR barcode**.

## Bước 2: Đặt kích thước module – cải thiện khả năng đọc khi bạn **generate QR code image**

Mã QR bao gồm các ô vuông nhỏ gọi là modules. Điều chỉnh kích thước pixel (`XDimension.Pixels`) kiểm soát kích thước của mỗi module trong hình ảnh cuối cùng.

```csharp
        // Step 2: Set the module size (pixel dimension) for better readability
        generator.Parameters.Barcode.XDimension.Pixels = 4;
```

Giá trị `4` pixel mỗi module tạo ra hình ảnh 200 × 200 pixel cho payload ngắn điển hình, cân bằng giữa kích thước file và độ tin cậy khi quét. Bạn có thể tăng giá trị để in lớn hơn hoặc giảm để hiển thị gọn trên màn hình.

## Bước 3: Bật mã hoá ECI – câu trả lời cho **how to enable eci**

ECI (Extended Channel Interpretation) thông báo cho máy quét QR rằng dữ liệu sử dụng một bộ ký tự cụ thể, chẳng hạn UTF‑8. Điều này rất quan trọng khi payload của bạn chứa ký tự có dấu, emoji, hoặc bất kỳ ký tự không phải ASCII nào.

```csharp
        // Step 3: Enable ECI encoding mode and specify UTF‑8 as the character set
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;
```

*Why enable ECI?*  
*Tại sao bật ECI?*  
Nếu không bật ECI, máy đọc QR sẽ giả định ISO‑8859‑1, có thể làm hỏng văn bản đa ngôn ngữ. Đặt `QrEncodeMode` thành `ECIEncoding` và chọn `UTF8` đảm bảo các byte đã mã hoá khớp với chuỗi gốc.

## Bước 4: Lưu hình ảnh QR code – phần cuối cùng cho **how to export qr**

Sau khi cấu hình trình tạo, bạn chỉ cần gọi `Save`. Phương thức này nhận đường dẫn file và enum định dạng ảnh.

```csharp
        // Step 4: Save the generated QR code image to a file
        generator.Save("QrEncodeModeECIEncoding.png", BarCodeImageFormat.Png);
    }
}
```

Định dạng PNG giữ nguyên các cạnh sắc nét, mà máy quét ưa thích. File `QrEncodeModeECIEncoding.png` sẽ xuất hiện trong thư mục output của dự án (thường là `bin\Debug\net6.0`).

## Ví dụ hoàn chỉnh – từ **create qr barcode** đến hình ảnh sẵn sàng sử dụng

Kết hợp tất cả các phần lại, đây là chương trình đầy đủ, tự chứa:

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create a QR barcode generator with the desired text
        BarcodeGenerator generator = new BarcodeGenerator(EncodeTypes.QR, "Пример текста с Unicode 🚀");

        // Adjust module size for clearer rendering
        generator.Parameters.Barcode.XDimension.Pixels = 5;

        // Enable ECI encoding (UTF‑8) to support Unicode characters
        generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ECIEncoding;
        generator.Parameters.Barcode.QR.QrECIEncoding = ECIEncodings.UTF8;

        // Export the QR code as a PNG image
        generator.Save("UnicodeQr.png", BarCodeImageFormat.Png);
    }
}
```

### Kết quả mong đợi

Chạy chương trình sẽ tạo ra `UnicodeQr.png`. Mở file hiển thị ma trận QR tiêu chuẩn, khi quét bằng smartphone sẽ giải mã thành:

```
Пример текста с Unicode 🚀
```

Vì chúng tôi **enabled ECI**, máy quét hiển thị đúng các ký tự Cyrillic và biểu tượng tên lửa.

## Cách tạo hình ảnh QR code ở các định dạng khác nhau

Nếu bạn cần JPEG, BMP, hoặc SVG thay vì PNG, chỉ cần thay đổi đối số `BarCodeImageFormat`:

```csharp
generator.Save("QrCode.jpg", BarCodeImageFormat.Jpeg);
generator.Save("QrCode.svg", BarCodeImageFormat.Svg);
```

Tất cả các định dạng giữ nguyên các cài đặt mã hoá, vì vậy **how to generate QR** vẫn nhất quán giữa các loại ảnh.

## Cách xuất QR cho các ứng dụng web

Các Web API thường trả về hình ảnh QR dưới dạng mảng byte. Bạn có thể điều chỉnh mã trước như sau:

```csharp
using System.IO;

// Generate the image in memory
using (MemoryStream ms = new MemoryStream())
{
    generator.Save(ms, BarCodeImageFormat.Png);
    byte[] qrBytes = ms.ToArray();

    // Example: write the bytes to an ASP.NET Core response
    // context.Response.ContentType = "image/png";
    // await context.Response.Body.WriteAsync(qrBytes);
}
```

Đoạn mã này trả lời **how to export QR** từ endpoint phía server mà không cần thao tác với hệ thống file.

## Những lỗi thường gặp và thực hành tốt

| Vấn đề | Nguyên nhân | Cách khắc phục |
|-------|-------------|----------------|
| Máy quét trả về văn bản rối | Chưa bật ECI khi payload chứa Unicode | Set `QrEncodeMode = ECIEncoding` and `QrECIEncoding = UTF8` |
| Hình ảnh bị mờ khi phóng to | Giá trị `XDimension.Pixels` quá thấp | Tăng kích thước pixel (ví dụ `6` hoặc `8`) trước khi lưu |
| Đường dẫn file gây lỗi `UnauthorizedAccessException` | Cố gắng ghi ra ngoài thư mục có quyền ghi của ứng dụng | Sử dụng đường dẫn tương đối hoặc thư mục `%TEMP%` |
| Kích thước file PNG lớn | Kích thước module lớn + không nén | Sử dụng `BarCodeImageFormat.Jpeg` cho nén mất dữ liệu, hoặc giảm `XDimension` |

### Mẹo chuyên nghiệp

Khi bạn **create QR barcode** để in trên vật liệu thực, tạo ra định dạng vector (`Svg`) và để máy in thực hiện rasterization. Hình ảnh vector có thể phóng to mà không mất độ sắc nét, đảm bảo QR vẫn có thể quét ở bất kỳ kích thước nào.

## Các bước tiếp theo

* **Generate QR code image** với màu tùy chỉnh (`generator.Parameters.Barcode.ForeColor = Color.Blue;`).
* Thêm logo ở trung tâm QR bằng `generator.Parameters.Barcode.QR.QrLogo`.
* Khám phá các loại mã vạch khác (DataMatrix, PDF417) bằng cùng lớp `BarcodeGenerator`.

Bằng cách nắm vững **create QR barcode**, **generate QR code image**, **how to enable ECI**, và **how to export QR**, bạn có thể nhúng các mã QR đa ngôn ngữ, mạnh mẽ vào bất kỳ ứng dụng .NET nào.

---

## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách tạo hình ảnh mã QR trong Python với Aspose.Barcode – Hướng dẫn đầy đủ](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [Cách tạo mã QR bằng Java sử dụng thư viện Aspose.BarCode](/barcode/english/java/barcode-rendering-techniques/)
- [Cách tạo hình ảnh mã PDF417 trong C# – hướng dẫn đầy đủ](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}