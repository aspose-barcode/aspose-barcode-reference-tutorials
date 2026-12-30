---
category: barcode
date: 2026-12-30
description: Tạo mã vạch PDF417 trong C# nhanh chóng. Tìm hiểu cách bật chế độ compact,
  đặt số cột và lưu kết quả dưới dạng ảnh PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- generate PDF417 barcode in C#
- PDF417 column count
- compact mode PDF417
- Aspose.BarCode C#
- barcode image format PNG
language: vi
lastmod: 2026-12-30
og_description: Tạo mã vạch PDF417 trong C# bằng Aspose.BarCode. Hướng dẫn này chỉ
  cách bật chế độ compact, thiết lập số cột và tạo ảnh PNG.
og_image_alt: Compact PDF417 barcode rendered as a PNG image
og_title: Tạo mã vạch PDF417 trong C# – hướng dẫn chế độ compact
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  headline: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  type: TechArticle
- description: Generate PDF417 barcode in C# quickly. Learn how to enable compact
    mode, set column count, and save the result as a PNG image.
  name: Generate PDF417 barcode in C# with compact mode – step‑by‑step guide
  steps:
  - name: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
    text: '**Unicode characters not rendering** – Ensure the source string is encoded
      as UTF‑8. The `BarcodeGenerator` constructor handles this automatically, but
      if you read the text from a file, open it with `Encoding.UTF8`.'
  - name: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
    text: '**X‑dimension too small** – Values below `1` pixel can produce blurry output
      on high‑resolution printers. Stick to `1` px or higher.'
  - name: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
    text: '**Scanner incompatibility with compact mode** – Test with the actual hardware.
      If a scanner fails, set `Truncate = false` as a fallback.'
  - name: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
    text: '**File‑path issues** – Use an absolute path or `Path.Combine(Environment.CurrentDirectory,
      "output.png")` to avoid permission errors.'
  type: HowTo
tags:
- PDF417
- C#
- barcode
- image generation
title: Tạo mã vạch PDF417 trong C# với chế độ nén – hướng dẫn từng bước
url: /vi/net/compact-pdf417-encoding/generate-pdf417-barcode-in-c-with-compact-mode-step-by-step/
---

# Tạo mã vạch PDF417 trong C# với chế độ compact – hướng dẫn từng bước

Nếu bạn cần **tạo mã vạch PDF417 trong C#**, hướng dẫn này sẽ đưa bạn qua một giải pháp hoàn chỉnh, sẵn sàng chạy. Bạn sẽ thấy cách thư viện Aspose.BarCode tạo một ký hiệu PDF417 compact, tùy chỉnh kích thước mô-đun, và lưu kết quả dưới dạng file PNG.

Việc tạo mã vạch PDF417 thường gặp khi bạn phải mã hoá lượng lớn dữ liệu cho vé, thẻ lên máy bay, hoặc nhãn kho. Khi kết thúc tutorial này, bạn sẽ có một chương trình console độc lập tạo ra hình ảnh mã vạch PDF417 compact chỉ với vài dòng code.

## Những nội dung tutorial này sẽ đề cập

* Cài đặt gói **Aspose.BarCode** qua NuGet.  
* Cấu hình X‑dimension (kích thước mô-đun) và số cột.  
* Kích hoạt chế độ compact bằng cách cắt ngắn ký hiệu.  
* Lưu mã vạch dưới dạng ảnh PNG và kiểm tra kết quả.  

**Tiền đề**: .NET 6+ SDK, một IDE hỗ trợ C# (Visual Studio, VS Code, Rider), và kết nối internet để cài đặt gói NuGet. Không yêu cầu kinh nghiệm trước về mã vạch.

## Bước 1: Cài đặt thư viện Aspose.BarCode

Mở terminal trong thư mục dự án của bạn và chạy:

```bash
dotnet add package Aspose.BarCode
```

Gói `Aspose.BarCode` cung cấp `BarcodeGenerator`, `EncodeTypes`, và enum `BarCodeImageFormat` được sử dụng trong ví dụ.

## Bước 2: Tạo khung skeleton cho ứng dụng console

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace Pdf417Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            GeneratePdf417();
        }

        /// <summary>
        /// Generates a compact PDF417 barcode and saves it as a PNG file.
        /// </summary>
        private static void GeneratePdf417()
        {
            // -----------------------------------------------------------------
            // Step 3: Initialise the generator with PDF417 and the payload text
            // -----------------------------------------------------------------
            var generator = new BarcodeGenerator(EncodeTypes.Pdf417, "Åspóse.Barcóde©");

            // -----------------------------------------------------------------
            // Step 4: Set the module size (X‑dimension) in pixels
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.XDimension.Pixels = 2;   // 2 px per module

            // -----------------------------------------------------------------
            // Step 5: Define the column count for the PDF417 symbol
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Columns = 3;      // fewer columns → narrower barcode

            // -----------------------------------------------------------------
            // Step 6: Activate compact mode by truncating empty rows
            // -----------------------------------------------------------------
            generator.Parameters.Barcode.Pdf417.Truncate = true;

            // -----------------------------------------------------------------
            // Step 7: Save the generated barcode as a PNG image
            // -----------------------------------------------------------------
            string outputPath = "CompactPdf417.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"PDF417 barcode saved to {outputPath}");
        }
    }
}
```

### Tại sao mỗi dòng lại quan trọng

* **Khởi tạo generator** – `EncodeTypes.Pdf417` chọn ký hiệu PDF417. Văn bản mẫu minh hoạ hỗ trợ Unicode; PDF417 có thể mã hoá bất kỳ bộ ký tự 8‑bit nào.  
* **X‑dimension** – Kiểm soát kích thước thực tế của mỗi mô-đun (ô đen hoặc trắng nhỏ nhất). Giá trị `2` pixel cho ra hình ảnh sắc nét, phù hợp với hầu hết màn hình.  
* **Columns** – Điều chỉnh độ rộng của mã vạch. Ít cột hơn làm ký hiệu hẹp hơn nhưng tăng số hàng.  
* **Compact mode** – Đặt `Truncate = true` loại bỏ các hàng đệm không cần thiết, tạo ra ký hiệu chặt chẽ hơn.  
* **Save** – Phương thức `Save` ghi ảnh ra đĩa. `BarCodeImageFormat.Png` cung cấp nén không mất dữ liệu, lý tưởng cho xử lý hoặc in ấn tiếp theo.

## Các thiết lập PDF417 bổ sung có thể hữu ích

| Setting | Description | Typical value |
|---------|-------------|---------------|
| `generator.Parameters.Barcode.Pdf417.Rows` | Số hàng tối đa; `0` để thư viện tự tính toán. | `0` |
| `generator.Parameters.Barcode.Pdf417.ErrorLevel` | Mức độ sửa lỗi (0‑8). Giá trị cao hơn tăng độ dư thừa. | `2` |
| `generator.Parameters.Barcode.Pdf417.SecurityLevel` | Số từ mã sửa lỗi. | `2` |
| `generator.Parameters.Barcode.Pdf417.Margin` | Lề trắng quanh mã vạch (pixel). | `10` |

Hãy thử nghiệm các giá trị này để đáp ứng yêu cầu cụ thể của máy quét hoặc ràng buộc về hình ảnh.

## Cách chế độ compact hoạt động – phân tích sâu hơn

Chế độ compact hoạt động bằng cách **cắt ngắn** ký hiệu sau hàng dữ liệu cuối cùng. Thư viện xác định số hàng tối thiểu cần thiết để lưu payload của bạn và loại bỏ bất kỳ hàng đệm trống nào. Điều này giảm tổng chiều cao, đặc biệt hữu ích cho vé di động khi không gian màn hình bị giới hạn.

> **Mẹo chuyên nghiệp:** Khi bật `Truncate`, luôn kiểm tra mã vạch với máy quét mục tiêu của bạn. Một số máy quét cũ có thể mong đợi ký hiệu đầy đủ và sẽ từ chối phiên bản đã cắt ngắn. Các máy quét hiện đại, tuy nhiên, xử lý PDF417 compact mà không gặp vấn đề.

## Tính toán số cột một cách động

Nếu bạn cần một mã vạch vừa vặn trong một chiều rộng nhất định, tính số cột dựa trên kích thước mô-đun mong muốn:

```csharp
int targetWidthInPixels = 300; // Approx. 2 inches at 150 dpi
int moduleSize = 2;            // Must match XDimension.Pixels
int columns = targetWidthInPixels / moduleSize;
generator.Parameters.Barcode.Pdf417.Columns = Math.Max(1, columns);
```

Việc điều chỉnh số cột tại thời gian chạy cho phép bạn tạo mã vạch thích ứng với các kích thước nhãn hoặc thành phần UI khác nhau.

## Kết quả mong đợi

Chạy chương trình sẽ tạo một file có tên **CompactPdf417.png** trong thư mục dự án. Hình ảnh trông tương tự như minh hoạ dưới đây:

![Compact PDF417 barcode rendered as a PNG image](https://example.com/placeholder.png){: .center-image alt="Compact PDF417 barcode rendered as a PNG image"}

Mã vạch chứa chuỗi Unicode `"Åspóse.Barcóde©"` và được render ở chế độ compact, vì vậy nó chiếm ít hàng hơn so với ký hiệu PDF417 tiêu chuẩn.

## Những lỗi thường gặp và cách tránh

1. **Ký tự Unicode không hiển thị** – Đảm bảo chuỗi nguồn được mã hoá dưới dạng UTF‑8. Hàm khởi tạo `BarcodeGenerator` tự động xử lý, nhưng nếu bạn đọc văn bản từ file, hãy mở bằng `Encoding.UTF8`.  
2. **X‑dimension quá nhỏ** – Giá trị dưới `1` pixel có thể tạo ra hình mờ trên máy in độ phân giải cao. Giữ ở mức `1` px hoặc lớn hơn.  
3. **Không tương thích của máy quét với chế độ compact** – Kiểm tra với phần cứng thực tế. Nếu máy quét gặp lỗi, đặt `Truncate = false` làm dự phòng.  
4. **Vấn đề đường dẫn file** – Sử dụng đường dẫn tuyệt đối hoặc `Path.Combine(Environment.CurrentDirectory, "output.png")` để tránh lỗi quyền truy cập.

## Tổng hợp mã nguồn đầy đủ



## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ code hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Generate PDF417 Barcodes with Aspose.BarCode for .NET – Compact PDF417 Encoding](/barcode/english/net/compact-pdf417-encoding/)
- [Generate PDF417 barcode as PNG in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/generate-pdf417-barcode-as-png-in-c-step-by-step-guide/)
- [How to generate micro pdf417 barcode in C# – step‑by‑step guide](/barcode/english/net/compact-pdf417-encoding/how-to-generate-micro-pdf417-barcode-in-c-step-by-step-guide/)