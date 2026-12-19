---
category: general
date: 2026-12-19
description: Tìm hiểu cách tạo hình ảnh mã vạch trong C# — tạo mã vạch, thiết lập
  cột, thiết lập hàng và lưu tệp PNG bằng Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- how to generate barcode
- how to set columns
- how to set rows
- barcode generator c#
language: vi
lastmod: 2026-12-19
og_description: Tạo nhanh hình ảnh mã vạch bằng C#. Hướng dẫn này chỉ cách tạo mã
  vạch, đặt số cột, đặt số hàng và lưu file PNG bằng Aspose.BarCode.
og_image_alt: C# code generating a barcode image with custom column and row settings
og_title: Tạo hình ảnh mã vạch trong C# – hướng dẫn từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create barcode image in C#—generate a barcode, set columns,
    set rows, and save PNG files using Aspose.BarCode.
  headline: How to create barcode image in C# with Aspose.BarCode
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Cách tạo hình ảnh mã vạch trong C# bằng Aspose.BarCode
url: /vi/python-java/general/how-to-create-barcode-image-in-c-with-aspose-barcode/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo ảnh mã vạch trong C# với Aspose.BarCode

Nếu bạn cần **tạo ảnh mã vạch** trong một ứng dụng .NET, hướng dẫn này sẽ cho bạn một giải pháp hoàn chỉnh, có thể chạy ngay. Bạn sẽ thấy cách **tạo mã vạch**, điều chỉnh số cột, thay đổi số hàng, và lưu kết quả dưới dạng file PNG — tất cả đều sử dụng thư viện Aspose.BarCode cho C#.

Việc tạo mã vạch là yêu cầu phổ biến cho các hệ thống quản lý tồn kho, nền tảng bán vé, và các thiết bị điểm bán hàng. Khi kết thúc tutorial này, bạn sẽ có hai file PNG (`DatabarCols4.png` và `DatabarRows3.png`) minh họa cách kiểm soát bố cục của mã vạch DataBar Expanded Stacked.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn đã có:

* .NET 6.0 SDK hoặc mới hơn (mã cũng chạy được với .NET Framework 4.6+)
* Visual Studio 2022 hoặc bất kỳ IDE nào hỗ trợ C#
* Tham chiếu NuGet tới **Aspose.BarCode** (bản dùng thử miễn phí đủ cho việc phát triển)

Bạn có thể thêm package từ dòng lệnh:

```bash
dotnet add package Aspose.BarCode
```

> **Mẹo chuyên nghiệp:** Nếu bạn dự định tạo nhiều mã vạch trong một lô, hãy tái sử dụng một thể hiện `BarcodeGenerator` duy nhất và chỉ thay đổi các tham số khác nhau. Điều này giảm thiểu việc cấp phát bộ nhớ.

## Bước 1: Thiết lập thư mục đầu ra

Đầu tiên, quyết định nơi các file PNG sẽ được ghi. Đoạn mã dưới đây sẽ tạo thư mục nếu nó chưa tồn tại.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");

// Ensure the folder exists
Directory.CreateDirectory(outputDir);
Console.WriteLine($"Output directory: {outputDir}");
```

## Bước 2: Tạo trình tạo mã vạch và tạo mã vạch cơ bản

Bước **cách tạo mã vạch** sử dụng `EncodeTypes.DatabarExpandedStacked`. Kiểu này hỗ trợ cấu hình cột và hàng, chúng ta sẽ chỉnh sửa sau.

```csharp
// Step 2: Create a DataBar Expanded Stacked barcode generator
var barcodeGenerator = new BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,
    "Databar Expanded Stacked long");

// The generator now holds a barcode object ready for customization
Console.WriteLine("Barcode generator instantiated.");
```

## Bước 3: Cách đặt số cột – cấu hình 4 cột

Mã vạch DataBar có thể được chia thành nhiều cột. Mặc định là 1 cột, nhưng bạn có thể thay đổi bằng thuộc tính `Columns`.

```csharp
// Step 3: Set the number of columns (default rows remain unchanged)
barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;

// Save the image that reflects the column change
string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 4 columns saved to {colsPath}");
```

**Tại sao cột quan trọng:** Nhiều cột sẽ trải dữ liệu theo chiều ngang, hữu ích khi mã vạch phải vừa với một nhãn rộng hoặc khi thiết bị quét yêu cầu bố cục cụ thể.

## Bước 4: Cách đặt số hàng – cấu hình 3 hàng

Sau khi lưu ảnh đã điều chỉnh cột, bạn có thể thay đổi số hàng. Bước **cách đặt hàng** sẽ minh họa điều này.

```csharp
// Step 4: Change the barcode to use a specific number of rows
barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;

// Save the image that reflects the row change
string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
Console.WriteLine($"Barcode with 3 rows saved to {rowsPath}");
```

**Tại sao hàng quan trọng:** Thêm hàng sẽ xếp chồng mã vạch theo chiều dọc, giúp giảm chiều rộng tổng thể của ảnh và cải thiện khả năng đọc trên các bề mặt hẹp.

## Bước 5: Mã nguồn đầy đủ để sao chép nhanh

Dưới đây là chương trình hoàn chỉnh, tự chứa. Sao chép nó vào một dự án console mới (`dotnet new console`) và chạy. Hai file PNG sẽ xuất hiện trong thư mục `Barcodes`.

```csharp
using System;
using System.IO;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace BarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // 1️⃣ Set up output directory
            // -----------------------------------------------------------------
            string outputDir = Path.Combine(Environment.CurrentDirectory, "Barcodes");
            Directory.CreateDirectory(outputDir);
            Console.WriteLine($"Output directory: {outputDir}");

            // -----------------------------------------------------------------
            // 2️⃣ Create the generator (how to generate barcode)
            // -----------------------------------------------------------------
            var barcodeGenerator = new BarcodeGenerator(
                EncodeTypes.DatabarExpandedStacked,
                "Databar Expanded Stacked long");

            // -----------------------------------------------------------------
            // 3️⃣ Set columns (how to set columns)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Columns = 4;
            string colsPath = Path.Combine(outputDir, "DatabarCols4.png");
            barcodeGenerator.Save(colsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 4 columns → {colsPath}");

            // -----------------------------------------------------------------
            // 4️⃣ Set rows (how to set rows)
            // -----------------------------------------------------------------
            barcodeGenerator.Parameters.Barcode.DataBar.Rows = 3;
            string rowsPath = Path.Combine(outputDir, "DatabarRows3.png");
            barcodeGenerator.Save(rowsPath, BarCodeImageFormat.Png);
            Console.WriteLine($"Saved barcode with 3 rows → {rowsPath}");

            // -----------------------------------------------------------------
            // 5️⃣ Finish
            // -----------------------------------------------------------------
            Console.WriteLine("Barcode image creation complete.");
        }
    }
}
```

### Kết quả mong đợi

Chạy chương trình sẽ in ra các thông báo console tương tự:

```
Output directory: C:\Projects\BarcodeDemo\Barcodes
Barcode generator instantiated.
Saved barcode with 4 columns → C:\Projects\BarcodeDemo\Barcodes\DatabarCols4.png
Saved barcode with 3 rows → C:\Projects\BarcodeDemo\Barcodes\DatabarRows3.png
Barcode image creation complete.
```

Mở hai file PNG để xem sự khác biệt về hình ảnh:

* **DatabarCols4.png** – một hàng duy nhất được chia thành bốn cột ngang.  
* **DatabarRows3.png** – cùng dữ liệu được xếp chồng thành ba hàng dọc.

Cả hai ảnh đều là **ảnh mã vạch** hợp lệ và có thể được quét bởi bất kỳ máy đọc DataBar tiêu chuẩn nào.

## Câu hỏi thường gặp & các trường hợp đặc biệt

| Câu hỏi | Trả lời |
|----------|--------|
| *Tôi có thể dùng loại mã vạch khác không?* | Có. Thay `EncodeTypes.DatabarExpandedStacked` bằng bất kỳ loại nào được hỗ trợ (ví dụ, `EncodeTypes.Code128`). Cài đặt cột/hàng chỉ áp dụng cho các họ DataBar. |
| *Nếu tôi cần định dạng ảnh khác thì sao?* | Thay `BarCodeImageFormat.Png` thành `Jpeg`, `Bmp`, hoặc `Gif`. Phương thức `Save` sẽ tự động xử lý việc chuyển đổi. |
| *Có cần phải giải phóng bộ nhớ cho generator không?* | `BarcodeGenerator` triển khai `IDisposable`. Trong một dịch vụ chạy lâu, hãy bọc nó trong khối `using` hoặc gọi `Dispose()` khi hoàn tất. |
| *Cách đặt kích thước ảnh?* | Sử dụng `barcodeGenerator.Parameters.Image.Width` và `Height` trước khi gọi `Save`. |
| *Bản dùng thử miễn phí có đủ cho môi trường production không?* | Bản dùng thử sẽ vô hiệu hoá watermark và phù hợp cho phát triển. Đối với production, hãy mua giấy phép. |

## Kết luận

Bây giờ bạn đã biết cách **tạo ảnh mã vạch** trong C# bằng Aspose.BarCode, cách **tạo mã vạch**, cách **đặt cột**, và cách **đặt hàng**. Ví dụ hoàn chỉnh minh họa toàn bộ quy trình từ thiết lập dự án đến việc lưu các file PNG.

Tiếp theo, bạn có thể khám phá:

* Thêm **màu sắc mã vạch** tùy chỉnh (`Parameters.Barcode.ForeColor` / `BackColor`)
* Nhúng mã vạch vào PDF bằng Aspose.PDF
* Tạo nhiều mã vạch trong một vòng lặp cho việc dán nhãn hàng loạt

Chúc bạn lập trình vui vẻ, và hãy thoải mái thử nghiệm các loại mã vạch và cài đặt ảnh khác!

## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, dựa trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên đều bao gồm mã mẫu đầy đủ với các giải thích từng bước, giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to set barcode columns and rows with C# BarcodeGenerator](/barcode/english/python-java/general/how-to-set-barcode-columns-and-rows-with-c-barcodegenerator/)
- [How to generate barcode set custom size and save image in C#](/barcode/english/python-java/general/how-to-generate-barcode-set-custom-size-and-save-image-in-c/)
- [How to create barcode image with Aspose.Barcode in C#](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}