---
category: general
date: 2026-12-19
description: Tìm hiểu cách lưu hình ảnh mã vạch trong C# và cách thiết lập tỷ lệ khía
  cạnh cho mã vạch DataBar Stacked Omnidirectional với một ví dụ đầy đủ, có thể chạy
  được.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set aspect ratio
- DataBar Stacked Omnidirectional barcode
- C# barcode generation
- barcode image format
language: vi
lastmod: 2026-12-19
og_description: Cách lưu hình ảnh mã vạch trong C# và cách thiết lập tỷ lệ khung cho
  mã vạch DataBar Stacked Omnidirectional – hướng dẫn chi tiết từng bước kèm mã nguồn
  đầy đủ.
og_image_alt: Example showing how to save barcode image with aspect ratio 15
og_title: Cách lưu hình ảnh mã vạch và thiết lập tỷ lệ khung hình trong C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to save barcode images in C# and how to set aspect ratio
    for DataBar Stacked Omnidirectional barcodes with a complete, runnable example.
  headline: How to save barcode images and set aspect ratio in C#
  type: TechArticle
tags:
- barcode
- C#
- Aspose.BarCode
title: Cách lưu ảnh mã vạch và đặt tỷ lệ khung hình trong C#
url: /vi/python-java/general/how-to-save-barcode-images-and-set-aspect-ratio-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách lưu ảnh mã vạch và đặt tỷ lệ khung hình trong C#

Nếu bạn cần biết **cách lưu ảnh mã vạch** trong C#, hướng dẫn này sẽ chỉ cho bạn các bước chính xác. Chúng tôi cũng sẽ đề cập đến **cách đặt tỷ lệ khung hình** cho các mã vạch DataBar Stacked Omnidirectional, để bạn có thể kiểm soát mật độ hiển thị của các ký hiệu được tạo ra. Khi kết thúc bài học, bạn sẽ có hai tệp PNG—mỗi tệp có một tỷ lệ khung hình khác nhau—được lưu vào thư mục bạn chọn.

Bài hướng dẫn này giả định bạn đã có phiên bản mới nhất của thư viện Aspose.BarCode for .NET và có kiến thức cơ bản về C#. Không cần dịch vụ bên ngoài; mọi thứ chạy cục bộ. Bạn sẽ học cách:

* Xác định thư mục đầu ra một cách an toàn.
* Tạo mã vạch DataBar Stacked Omnidirectional với dữ liệu mẫu.
* Điều chỉnh độ rộng thanh nhỏ nhất (X‑Dimension) để hiển thị sắc nét.
* Thay đổi **tỷ lệ khung hình** của ký hiệu DataBar.
* Lưu mã vạch dưới dạng tệp PNG bằng định dạng ảnh đúng.

---

## Cách lưu ảnh mã vạch trong C#

Bước đầu tiên là chuẩn bị môi trường để lưu tệp. Đoạn mã dưới đây tạo thư mục đầu ra nếu nó chưa tồn tại, sau đó khởi tạo trình tạo mã vạch.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Step 1: Define the output folder and ensure it exists
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Step 2: Create a DataBar Stacked Omnidirectional barcode generator
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Step 3: Set the smallest bar width (X‑Dimension) to 2 pixels
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // The remaining steps are explained in the next section.
    }
}
```

**Tại sao điều này quan trọng:**  
*Việc tạo thư mục bằng mã* ngăn ngừa `FileNotFoundException` khi bạn gọi `Save`. Cài đặt `XDimension` kiểm soát độ rộng tối thiểu của thanh, ảnh hưởng trực tiếp đến khả năng đọc của ảnh đã lưu.

---

## Cách đặt tỷ lệ khung hình cho mã vạch DataBar

Ký hiệu DataBar cho phép bạn kiểm soát mối quan hệ chiều cao‑với‑chiều rộng thông qua thuộc tính **AspectRatio**. Thay đổi giá trị này sẽ làm thay đổi độ “cao” của mã vạch mà không ảnh hưởng đến dữ liệu đã mã hoá.

```csharp
        // Step 4: Set aspect ratio to 15 and save the first image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Step 5: Change aspect ratio to 30 and save the second image
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Lý do bạn nên đặt tỷ lệ khung hình:**  
Tỷ lệ khung hình mặc định có thể tạo ra mã vạch trông quá nén đối với một số máy quét hoặc quy trình in. Bằng cách điều chỉnh tỷ lệ, bạn có thể:

* Tăng không gian dọc để cải thiện độ chịu lỗi của máy quét (`AspectRatio = 30`).
* Giảm không gian dọc khi bạn cần nhãn gọn hơn (`AspectRatio = 15`).

**Mẹo trường hợp đặc biệt:** Giá trị ngoài phạm vi 10–40 có thể gây biến dạng hoặc lỗi hiển thị. Luôn kiểm tra ảnh đã tạo với máy quét mục tiêu của bạn.

---

## Ví dụ đầy đủ, có thể chạy ngay

Dưới đây là chương trình hoàn chỉnh mà bạn có thể sao chép, dán và chạy. Nó bao gồm tất cả các chỉ thị `using` cần thiết, xử lý thư mục, cấu hình mã vạch và logic lưu tệp.

```csharp
using System;
using System.IO;
using Aspose.BarCode.Generation;

class Program
{
    static void Main()
    {
        // Define and create the output folder
        string outputFolder = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "Barcodes");

        if (!Directory.Exists(outputFolder))
        {
            Directory.CreateDirectory(outputFolder);
        }

        // Initialize the barcode generator with sample GTIN data
        BarcodeGenerator barcode = new BarcodeGenerator(
            EncodeTypes.DatabarStackedOmniDirectional,
            "(01)12345678901231");

        // Set the smallest bar width to 2 pixels for crisp edges
        barcode.Parameters.Barcode.XDimension.Pixels = 2;

        // First image – aspect ratio 15
        barcode.Parameters.Barcode.DataBar.AspectRatio = 15;
        string file15 = Path.Combine(outputFolder, "DatabarAspectRatio15.png");
        barcode.Save(file15, BarCodeImageFormat.Png);

        // Second image – aspect ratio 30
        barcode.Parameters.Barcode.DataBar.AspectRatio = 30;
        string file30 = Path.Combine(outputFolder, "DatabarAspectRatio30.png");
        barcode.Save(file30, BarCodeImageFormat.Png);

        Console.WriteLine($"Barcodes saved to: {outputFolder}");
    }
}
```

**Kết quả mong đợi**

Chạy chương trình sẽ tạo hai tệp PNG trong `~/Desktop/Barcodes`:

* `DatabarAspectRatio15.png` – một mã vạch tương đối gọn.
* `DatabarAspectRatio30.png` – một mã vạch cao hơn với nhiều khoảng đệm dọc hơn.

Cả hai tệp đều chứa cùng một dữ liệu đã mã hoá `(01)12345678901231` và có thể được quét bởi bất kỳ máy đọc DataBar‑compatible nào.

---

## Những lỗi thường gặp và mẹo thực tiễn

| Vấn đề | Cách tránh / khắc phục |
|-------|------------------------|
| **Thư mục đầu ra không tồn tại** | Sử dụng `Directory.CreateDirectory` như trong ví dụ; hàm này không gây lỗi khi thư mục đã có. |
| **Thiếu quyền ghi** | Lưu vào vị trí người dùng có quyền ghi (ví dụ: Desktop hoặc `Environment.SpecialFolder.MyDocuments`). |
| **Định dạng ảnh không đúng** | `BarCodeImageFormat.Png` tạo ảnh không mất dữ liệu; chỉ chuyển sang `Jpeg` nếu bạn quan tâm tới kích thước tệp. |
| **Tỷ lệ khung hình nằm ngoài phạm vi** | Giữ giá trị trong khoảng 10 đến 40; thử nghiệm với máy quét của bạn để tìm tỷ lệ tối ưu. |
| **Mã vạch bị mờ** | Tăng `XDimension.Pixels` (ví dụ: lên 3 hoặc 4) để có độ phân giải cao hơn, đặc biệt khi in. |

---

## Kết luận

Bây giờ bạn đã biết **cách lưu ảnh mã vạch** trong C# và **cách đặt tỷ lệ khung hình** cho các ký hiệu DataBar Stacked Omnidirectional. Ví dụ đầy đủ minh họa cách chuẩn bị thư mục, tạo mã vạch, điều chỉnh tỷ lệ khung hình và lưu tệp—tất cả trong một chương trình tự chứa.

Từ đây, bạn có thể khám phá:

* Tạo các loại mã vạch khác (`EncodeTypes.QR`, `EncodeTypes.Code128`, v.v.).
* Xuất ra các định dạng bổ sung (`BarCodeImageFormat.Jpeg`, `BarCodeImageFormat.Svg`).
* Điều chỉnh `XDimension` một cách động dựa trên độ phân giải đầu ra.
* Tích hợp các ảnh đã tạo vào PDF hoặc báo cáo.

Hãy thoải mái thử nghiệm các tỷ lệ khung hình và định dạng ảnh khác nhau để phù hợp với yêu cầu quét của dự án của bạn. Chúc bạn lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên đều bao gồm mã mẫu hoạt động đầy đủ với các giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách tạo ảnh mã vạch trong C# với DataBar Stacked Omni‑Directional](/barcode/english/python-java/general/how-to-generate-barcode-image-in-c-with-databar-stacked-omni/)
- [Cách tạo ảnh mã vạch và điều chỉnh tỷ lệ khung hình trong C#](/barcode/english/python-java/general/how-to-create-barcode-image-and-adjust-its-aspect-ratio-in-c/)
- [Cách lưu ảnh mã vạch trong C# bằng API BarcodeGenerator](/barcode/english/python-java/general/how-to-save-barcode-images-in-c-using-the-barcodegenerator-a/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}