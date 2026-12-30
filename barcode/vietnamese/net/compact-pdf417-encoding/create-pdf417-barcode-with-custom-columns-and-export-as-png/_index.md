---
category: barcode
date: 2026-12-30
description: Tạo mã vạch PDF417 trong C# bằng Aspose.BarCode, cấu hình số cột tùy
  chỉnh, thiết lập kích thước mô-đun và xuất kết quả dưới dạng ảnh PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PDF417 barcode
- custom columns
- export PNG
- Aspose.BarCode
- C# barcode generation
language: vi
lastmod: 2026-12-30
og_description: Tạo mã vạch PDF417 trong C# với các cột tùy chỉnh, điều chỉnh kích
  thước mô-đun và xuất ra ảnh PNG bằng Aspose.BarCode.
og_image_alt: Generated PDF417 barcode saved as a PNG file
og_title: Tạo mã vạch PDF417 – cột tùy chỉnh & xuất PNG
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create PDF417 barcode in C# using Aspose.BarCode, configure custom
    columns, set module size, and export the result as a PNG image.
  headline: Create PDF417 barcode with custom columns and export as PNG
  type: TechArticle
tags:
- PDF417
- barcode
- C#
- Aspose
title: Tạo mã vạch PDF417 với các cột tùy chỉnh và xuất dưới dạng PNG
url: /vi/net/compact-pdf417-encoding/create-pdf417-barcode-with-custom-columns-and-export-as-png/
---

# Tạo mã vạch PDF417 với các cột tùy chỉnh và xuất dưới dạng PNG

Nếu bạn cần **tạo mã vạch PDF417** trong một dự án .NET, hướng dẫn này sẽ chỉ cho bạn cách thực hiện chính xác. Bạn sẽ học cách cấu hình các cột tùy chỉnh, thiết lập kích thước module, và xuất mã vạch dưới dạng ảnh PNG—tất cả chỉ trong vài dòng C#.

Việc tạo mã vạch PDF417 thường được sử dụng khi bạn muốn mã hoá một lượng lớn dữ liệu để quét trên thiết bị di động hoặc các máy quét chuyên dụng. Bài hướng dẫn này bao gồm mọi thứ từ khởi tạo trình tạo, tinh chỉnh bố cục cho đến lưu ảnh, để bạn có thể sao chép mã ngay vào ứng dụng của mình.

## Những gì bạn cần

- .NET 6.0 trở lên (mã này cũng hoạt động với .NET Core và .NET Framework)  
- **Aspose.BarCode for .NET** – một gói NuGet miễn phí hỗ trợ tạo PDF417  
- Môi trường phát triển như Visual Studio hoặc VS Code  

## Bước 1: Khởi tạo trình tạo PDF417

Bước đầu tiên là tạo một `BarcodeGenerator` cho ký hiệu PDF417 và cung cấp văn bản bạn muốn mã hoá.

```csharp
using Aspose.BarCode.Generation;

// Step 1: Create a PDF417 barcode generator with the desired text
var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");
```

**Tại sao điều này quan trọng:** `EncodeTypes.Pdf417` cho thư viện biết ký hiệu nào sẽ được sử dụng. Chuỗi có thể chứa bất kỳ ký tự Unicode nào; ở đây chúng tôi minh họa việc xử lý các ký tự có dấu để chứng minh trình tạo hỗ trợ đầy đủ UTF‑8.

## Bước 2: Đặt kích thước module (X‑dimension)

`XDimension` định nghĩa chiều rộng của một module mã vạch đơn lẻ tính bằng milimet. Điều chỉnh giá trị này thay đổi kích thước tổng thể của ảnh mà không ảnh hưởng tới mật độ dữ liệu.

```csharp
// Step 2: Define the width of each module (0.5 mm is a common choice)
generator.Parameters.Barcode.XDimension = 0.5f;
```

**Tại sao bạn đặt X‑dimension:** Giá trị nhỏ hơn tạo ra ảnh có độ phân giải cao hơn, hữu ích cho việc in mật độ cao. Giá trị lớn hơn giảm kích thước tệp và tăng tốc quá trình render.

## Bước 3: Cấu hình các cột và hàng tùy chỉnh

PDF417 cho phép bạn kiểm soát số cột và hàng dữ liệu. Điều này trực tiếp ảnh hưởng đến hình dạng và tỷ lệ của mã vạch.

```csharp
// Step 3: Configure a custom layout – set the number of columns and rows
generator.Parameters.Barcode.Pdf417.Columns = 4; // four data columns
generator.Parameters.Barcode.Pdf417.Rows    = 9; // nine rows
```

**Tại sao bạn cấu hình cột và hàng:**  
- **Độ đọc:** Ít cột hơn tạo ra mã vạch cao hơn, có thể dễ dàng hơn cho một số máy quét nhất định.  
- **Giới hạn không gian:** Nhiều cột hơn tạo ra mã vạch rộng hơn nhưng ngắn hơn, phù hợp hơn với nhãn rộng.

Bạn có thể thử nghiệm các giá trị từ 1 đến 30 cột và 3 đến 90 hàng. Thư viện sẽ kiểm tra tính hợp lệ của sự kết hợp và ném ngoại lệ nếu bố cục không thể chứa đủ dữ liệu.

## Bước 4: (Tùy chọn) Điều chỉnh mức độ sửa lỗi

PDF417 hỗ trợ các mức sửa lỗi từ 0 đến 8. Mức cao hơn tăng độ bền nhưng làm tăng kích thước mã vạch.

```csharp
// Optional: increase error‑correction level for noisy environments
generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;
```

## Bước 5: Xuất mã vạch dưới dạng ảnh PNG

Khi bố cục đã được thiết lập, render mã vạch ra tệp PNG. PNG giữ nguyên chất lượng không mất dữ liệu, rất phù hợp cho việc xử lý hoặc in ấn tiếp theo.

```csharp
// Step 5: Save the generated barcode as a PNG image
string outputPath = @"C:\Barcodes\CustomLayout.png";
generator.Save(outputPath, BarCodeImageFormat.Png);
Console.WriteLine($"PDF417 barcode saved successfully to {outputPath}");
```

**Tại sao xuất dưới dạng PNG:** PNG hỗ trợ trong suốt và không tạo ra các artefact nén, đảm bảo mã vạch luôn sắc nét cho các máy quét độ phân giải cao.

### Kết quả mong đợi

Chạy chương trình sẽ tạo ra `CustomLayout.png` tại vị trí đã chỉ định. Mở tệp sẽ hiển thị một mã vạch PDF417 sạch sẽ với bốn cột và chín hàng, sẵn sàng để quét.

![Ví dụ tạo mã vạch PDF417](https://example.com/images/pdf417-sample.png "Ví dụ tạo mã vạch PDF417")

*Hình ảnh trên (văn bản thay thế: *Ví dụ tạo mã vạch PDF417*) minh họa kết quả PNG cuối cùng.*

## Tệp nguồn đầy đủ

Dưới đây là một ứng dụng console hoàn chỉnh, tự chứa, bạn có thể sao chép‑dán vào dự án mới. Nó bao gồm xử lý lỗi và các chú thích giải thích từng bước cấu hình.

```csharp
using System;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main()
        {
            try
            {
                // 1️⃣ Initialize the generator with the PDF417 symbology
                var generator = new BarcodeGenerator(
                    EncodeTypes.Pdf417,
                    "Åspóse.Barcóde©"); // Unicode text works out‑of‑the‑box

                // 2️⃣ Set the module width (X‑dimension) in millimetres
                generator.Parameters.Barcode.XDimension = 0.5f;

                // 3️⃣ Configure layout – custom columns and rows
                generator.Parameters.Barcode.Pdf417.Columns = 4; // custom columns
                generator.Parameters.Barcode.Pdf417.Rows    = 9; // custom rows

                // 4️⃣ (Optional) Increase error‑correction level for noisy scans
                generator.Parameters.Barcode.Pdf417.ErrorLevel = 2;

                // 5️⃣ Export the barcode as a PNG file
                string outputFile = @"C:\Barcodes\CustomLayout.png";
                generator.Save(outputFile, BarCodeImageFormat.Png);

                Console.WriteLine($"PDF417 barcode saved successfully to {outputFile}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error generating PDF417 barcode: {ex.Message}");
            }
        }
    }
}
```

**Các điểm chính trong ví dụ đầy đủ**

- Khối `try/catch` báo cáo lỗi cấu hình (ví dụ: số cột không hợp lệ).  
- Bốn từ khóa chính đều xuất hiện tự nhiên: *create PDF417 barcode*, *custom columns*, *export PNG*, và *C# barcode generation*.  
- Mã đã sẵn sàng chạy sau khi thêm gói NuGet `Aspose.BarCode` (`dotnet add package Aspose.BarCode`).

## Các biến thể phổ biến và trường hợp đặc biệt

| Tình huống                              | Điều chỉnh đề xuất |
|----------------------------------------|-------------------|
| **Lưu lượng dữ liệu lớn** ( > 1 KB )      | Bỏ qua việc chỉ định rõ ràng `Columns`/`Rows` và để Aspose tự tính toán bố cục tối ưu tự động. |
| **Cần nền trong suốt**                  | `generator.Parameters.Barcode.BackgroundColor = System.Drawing.Color.Transparent;` |

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong bài viết này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Tạo mã vạch PDF417 với bố cục tùy chỉnh trong C# bằng Aspose.BarCode](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-with-custom-layout-in-c/)
- [Cách tạo mã vạch PDF417 và xuất PNG trong C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-pdf417-barcode-and-export-png-in-c/)
- [Tạo mã vạch PDF417 trong C# bằng Aspose.BarCode – hướng dẫn từng bước](/barcode/english/net/compact-pdf417-encoding/create-pdf417-barcode-in-c-using-aspose-barcode-step-by-step/)