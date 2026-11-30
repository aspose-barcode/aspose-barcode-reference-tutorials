---
category: general
date: 2026-11-30
description: Học cách tạo mã vạch PDF417 trong C# và giảm kích thước mã vạch. Hướng
  dẫn từng bước này chỉ cách thiết lập kích thước mã vạch và lưu hình ảnh.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate pdf417 barcode
- how to generate barcode image
- how to reduce barcode size
- how to set barcode size
language: vi
lastmod: 2026-11-30
og_description: Tạo mã vạch PDF417 trong C# nhanh chóng. Hãy theo dõi hướng dẫn này
  để học cách tạo hình ảnh mã vạch, giảm kích thước mã vạch và thiết lập kích thước
  mã vạch để đạt kết quả tối ưu.
og_image_alt: generate pdf417 barcode example showing a compact PNG image
og_title: Tạo mã vạch PDF417 bằng C# – hướng dẫn chi tiết từng bước
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to generate PDF417 barcode in C# and reduce barcode size.
    This step‑by‑step tutorial shows how to set barcode size and save the image.
  headline: How to generate PDF417 barcode in C# – a complete guide
  type: TechArticle
tags:
- barcode
- PDF417
- C#
- image generation
title: Cách tạo mã vạch PDF417 trong C# – hướng dẫn đầy đủ
url: /vi/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-a-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo PDF417 barcode trong C# – hướng dẫn đầy đủ

Nếu bạn cần **tạo PDF417 barcode** cho vé di động, thẻ ID, hoặc nhãn hàng tồn kho, hướng dẫn này sẽ chỉ cho bạn cách thực hiện. Bạn sẽ thấy cách tạo hình ảnh mã vạch, giảm kích thước của nó, và đặt kích thước chính xác của mã vạch chỉ với vài dòng mã C#.

Trong các phần tiếp theo, bạn sẽ học cách cấu hình trình tạo mã vạch, điều chỉnh kích thước mô-đun, chọn số cột, bật chế độ compact, và cuối cùng lưu kết quả dưới dạng tệp PNG. Không cần công cụ bên ngoài—chỉ cần thư viện Aspose.BarCode for .NET (hoặc bất kỳ API tương thích nào) và môi trường phát triển .NET.

---

## Những gì bạn cần

* .NET 6.0 hoặc mới hơn (mã hoạt động với .NET Core và .NET Framework)
* Tham chiếu tới gói NuGet **Aspose.BarCode for .NET** (`Aspose.BarCode`)
* Kiến thức cơ bản về cú pháp C# và Visual Studio (hoặc IDE bạn ưa thích)

Những yêu cầu này đảm bảo mã biên dịch mà không cần cấu hình bổ sung.

---

## Tạo PDF417 barcode với C# (bước chính)

Bước đầu tiên là tạo một thể hiện của `BarcodeGenerator` và chỉ định loại `EncodeTypes.Pdf417`. Điều này cho thư viện biết sẽ sử dụng ký hiệu nào.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Create a PDF417 barcode generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,               // PDF417 symbology
            "Åspóse.Barcóde©");               // Data to encode (Unicode supported)

        // The rest of the configuration is handled in the next sections
    }
}
```

*​Tại sao điều này quan trọng*: Khi khởi tạo trình tạo với `EncodeTypes.Pdf417` sẽ tự động chọn các quy tắc mã hoá đúng cho PDF417, một mã vạch tuyến tính xếp chồng có khả năng lưu trữ lượng dữ liệu lớn.

---

## Cách đặt kích thước mã vạch – điều chỉnh kích thước mô-đun

Kích thước hiển thị của mã vạch được quyết định bởi **kích thước mô-đun (X)**, xác định độ rộng của phần tử nhỏ nhất. Bạn có thể kiểm soát nó bằng pixel:

```csharp
// Step 2: Define the module (X) dimension in pixels
barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;
```

Đặt `XDimension.Pixels` thành **2** sẽ tạo ra một mã vạch gọn nhưng vẫn dễ đọc. Giá trị lớn hơn làm tăng độ rộng tổng thể, trong khi giá trị nhỏ hơn làm mã vạch chặt hơn. Điều chỉnh giá trị này để phù hợp với DPI của máy in hoặc độ phân giải màn hình.

---

## Cách tạo hình ảnh mã vạch – chọn số cột và định dạng

PDF417 cho phép bạn chỉ định số cột, ảnh hưởng đến cân bằng chiều cao và chiều rộng của mã vạch. Ít cột hơn tạo ra mã vạch cao hơn; nhiều cột hơn làm nó rộng hơn.

```csharp
// Step 3: Set the number of columns for the PDF417 code
barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;
```

Sau khi cấu hình số cột, bạn có thể tạo hình ảnh ở bất kỳ định dạng nào được hỗ trợ (PNG, JPEG, BMP, v.v.). PNG không mất dữ liệu và hoạt động tốt cho hầu hết các kịch bản UI.

---

## Cách giảm kích thước mã vạch – bật chế độ compact

Khi bạn cần diện tích nhỏ hơn, bật **chế độ compact** bằng cách cắt ngắn mã vạch. Điều này loại bỏ phần đệm không cần thiết và giảm kích thước hình ảnh cuối cùng mà không ảnh hưởng đến tính toàn vẹn dữ liệu.

```csharp
// Step 4: Enable compact mode by truncating the barcode (reduces size)
barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;
```

*​Mẹo*: Chế độ compact đặc biệt hữu ích cho các ứng dụng di động nơi không gian màn hình bị giới hạn.

---

## Lưu mã vạch đã tạo – bước cuối cùng

Cuối cùng, ghi mã vạch vào tệp. Phương thức `Save` nhận một đường dẫn tệp và một enum định dạng hình ảnh.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CompactPdf417.png";
barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);
```

Khi bạn chạy chương trình, `CompactPdf417.png` sẽ chứa một mã vạch PDF417 sắc nét, tuân theo các cài đặt kích thước bạn đã định nghĩa.

---

## Ví dụ đầy đủ, có thể chạy

Kết hợp tất cả các phần lại với nhau tạo ra một chương trình tự chứa mà bạn có thể sao chép, dán và thực thi:

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Create the generator with the desired text
        BarcodeGenerator barcodeGenerator = new BarcodeGenerator(
            EncodeTypes.Pdf417,
            "Åspóse.Barcóde©");

        // Set module size (how to set barcode size)
        barcodeGenerator.Parameters.Barcode.XDimension.Pixels = 2;

        // Choose column count (affects overall dimensions)
        barcodeGenerator.Parameters.Barcode.Pdf417.Columns = 3;

        // Reduce visual footprint (how to reduce barcode size)
        barcodeGenerator.Parameters.Barcode.Pdf417.Truncate = true;

        // Save as PNG (how to generate barcode image)
        string outputPath = @"C:\Barcodes\CompactPdf417.png";
        barcodeGenerator.Save(outputPath, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcode saved to {outputPath}");
    }
}
```

**Kết quả mong đợi**: Console in ra đường dẫn tệp, và hình ảnh PNG hiển thị một mã vạch PDF417 gọn gàng mã hoá chuỗi `"Åspóse.Barcóde©"`.

---

## Các câu hỏi thường gặp và xử lý trường hợp biên

| Question | Answer |
|----------|--------|
| *Nếu dữ liệu chứa nhiều ký tự hơn một ký hiệu PDF417 có thể chứa?* | PDF417 tự động chia dữ liệu thành nhiều hàng. Bạn có thể tăng `Columns` hoặc để thư viện xử lý việc tràn hàng. |
| *Tôi có thể thay đổi mức độ sửa lỗi không?* | Có. Sử dụng `barcodeGenerator.Parameters.Barcode.Pdf417.ErrorLevel = Pdf417ErrorLevel.Level3;` (Level0–Level8). Mức cao hơn tăng độ dư thừa nhưng cũng làm tăng kích thước. |
| *Làm sao để tạo mã vạch với nền trong suốt?* | Đặt `barcodeGenerator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` trước khi gọi `Save`. |
| *Unicode có được hỗ trợ không?* | Chắc chắn. Ví dụ sử dụng các ký tự như `Å` và `©`. Thư viện mã hoá chúng bằng UTF‑8 nội bộ. |
| *Nếu tôi cần JPEG thay vì PNG thì sao?* | Thay `BarCodeImageFormat.Png` bằng `BarCodeImageFormat.Jpeg`. Điều chỉnh chất lượng qua `barcodeGenerator.Parameters.Image.JpegQuality`. |

---

## Các thực tiễn tốt nhất và mẹo hiệu năng

* **Tái sử dụng trình tạo** nếu bạn cần tạo nhiều mã vạch trong một vòng lặp—chỉ thay đổi thuộc tính `CodeText` thay vì tạo lại đối tượng.
* **Lưu trữ giá trị XDimension** khi tạo mã vạch cho cùng một DPI máy in để tránh tính lại kích thước.
* **Xác thực dữ liệu đầu vào** trước khi mã hoá; PDF417 sẽ ném ngoại lệ nếu chuỗi null hoặc rỗng.
* **Giải phóng đối tượng** khi hoàn thành (ví dụ, bao bọc trình tạo trong khối `using`) để giải phóng tài nguyên gốc kịp thời.

---

## Các bước tiếp theo

Bây giờ bạn đã biết **cách tạo hình ảnh mã vạch**, **cách giảm kích thước mã vạch**, và **cách đặt kích thước mã vạch**, bạn có thể khám phá các chủ đề liên quan:

* **Nhúng mã vạch vào PDF** – sử dụng Aspose.PDF để đặt PNG trực tiếp lên trang tài liệu.
* **Quét mã vạch PDF417** – tích hợp `BarcodeReader` của Aspose.BarCode để giải mã hình ảnh bạn vừa tạo.
* **Tạo mã vạch động trong ASP.NET Core** – trả về PNG dưới dạng phản hồi HTTP để hiển thị ngay lập tức.

Mỗi phần mở rộng này dựa trên các khái niệm đã đề cập trong hướng dẫn và mở rộng tính hữu ích của quy trình làm việc với mã vạch của bạn.

---

## Kết luận

Bạn giờ đã có một phương pháp hoàn chỉnh, sẵn sàng cho sản xuất để **tạo PDF417 barcode** trong C#. Bằng cách cấu hình kích thước mô-đun, số cột và chế độ compact, bạn kiểm soát **cách đặt kích thước mã vạch** và **cách giảm kích thước mã vạch**, trong khi lời gọi `Save` cho thấy **cách tạo hình ảnh mã vạch** ở định dạng PNG. Hãy thử nghiệm với các cài đặt khác nhau, tích hợp mã vào dịch vụ của bạn, và tận hưởng việc tạo mã vạch đáng tin cậy mà không cần công cụ bên ngoài.

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao phủ các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã đầy đủ, hoạt động với các giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách tạo PDF417 barcode trong C# và đặt kích thước mã vạch](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-and-set-barcode-size/)
- [Cách tạo PDF417 barcode trong C# – hướng dẫn từng bước](/barcode/english/net/compact-pdf417-encoding/how-to-generate-pdf417-barcode-in-c-step-by-step-guide/)
- [Cách tạo PDF417 barcode micro trong C# – hướng dẫn từng bước](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}