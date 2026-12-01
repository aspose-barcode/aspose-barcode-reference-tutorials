---
category: general
date: 2026-11-30
description: Lưu hình ảnh QR trong C# bằng cách thiết lập chế độ QR, tùy chỉnh mã
  vạch và tạo mã QR mở rộng với văn bản UTF‑8.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save QR image
- how set QR mode
- how customize QR
- create extended QR code
- how to add UTF8
language: vi
lastmod: 2026-11-30
og_description: Lưu hình ảnh QR trong C# bằng cách thiết lập chế độ QR, tùy chỉnh
  mã vạch và thêm văn bản UTF‑8 để tạo mã QR mở rộng.
og_image_alt: Screenshot showing a saved QR image generated with custom mode and extended
  text
og_title: Lưu hình ảnh QR với chế độ tùy chỉnh trong C#
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  headline: Save QR image with custom mode and extended text in C#
  type: TechArticle
- description: Save QR image in C# by setting QR mode, customizing the barcode, and
    creating an extended QR code with UTF‑8 text.
  name: Save QR image with custom mode and extended text in C#
  steps:
  - name: Prerequisites
    text: '- .NET 6.0 or later (the sample targets .NET 6) - Aspose.BarCode for .NET
      NuGet package (`Install-Package Aspose.BarCode`) - An IDE or editor of your
      choice (Visual Studio, VS Code, Rider, etc.)'
  - name: Full source code
    text: '```csharp using System; using Aspose.BarCode.Generation; using Aspose.BarCode.Encoding;'
  - name: How to set QR mode for extended codetext
    text: 'The QR specification defines several encoding modes (Numeric, Alphanumeric,
      Byte, Kanji). When you need to mix character sets, you must enable the **ExtendedCodetext**
      mode:'
  - name: How to customize QR appearance
    text: 'Customizing a QR code is more than just changing its size. You can control:'
  - name: Create extended QR code with multiple encodings
    text: 'The `QrExtCodetextBuilder` abstracts the low‑level ECI syntax. Each call
      to `AddECICodetext` creates a segment:'
  - name: How to add UTF‑8 text to a QR code
    text: 'Adding UTF‑8 is a single line:'
  - name: Verify that the image was saved
    text: 'After running the program, you should see a file named `QrEncodeModeExtendedCodetext.png`
      in the execution directory. Opening the file reveals a QR symbol with three
      distinct text blocks encoded inside it. Scanning the code with a modern QR reader
      displays:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Lưu hình ảnh QR với chế độ tùy chỉnh và văn bản mở rộng trong C#
url: /vi/python-java/general/save-qr-image-with-custom-mode-and-extended-text-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Lưu ảnh QR với chế độ tùy chỉnh và văn bản mở rộng trong C#

Nếu bạn cần **lưu ảnh QR** đồng thời kiểm soát chế độ mã hoá, hướng dẫn này sẽ chỉ cho bạn cách thực hiện chính xác. Bạn sẽ học cách đặt chế độ QR, tùy chỉnh giao diện mã vạch, và tạo một mã QR mở rộng kết hợp nhiều bộ ký tự — bao gồm cả văn bản UTF‑8.

Việc tạo mã QR chứa các mã hoá khác nhau rất hữu ích khi bạn muốn nhúng dữ liệu đa ngôn ngữ trong một ký hiệu duy nhất. Ví dụ dưới đây sử dụng thư viện Aspose.BarCode cho .NET, nhưng các khái niệm áp dụng cho bất kỳ API tạo QR nào hỗ trợ codetext mở rộng.

## Hướng dẫn lưu ảnh QR – từng bước

Các phần sau sẽ hướng dẫn bạn qua từng hành động cần thiết. Mỗi đoạn mã đều hoàn chỉnh và sẵn sàng chạy.

### Yêu cầu trước

- .NET 6.0 trở lên (mẫu này nhắm tới .NET 6)
- Gói NuGet Aspose.BarCode for .NET (`Install-Package Aspose.BarCode`)
- Một IDE hoặc trình soạn thảo mà bạn ưa thích (Visual Studio, VS Code, Rider, v.v.)

### Toàn bộ mã nguồn

```csharp
using System;
using Aspose.BarCode.Generation;
using Aspose.BarCode.Encoding;

namespace QRCodeDemo
{
    class Program
    {
        static void Main()
        {
            // Step 1: Build an extended codetext that mixes several encodings
            QrExtCodetextBuilder qrBuilder = new QrExtCodetextBuilder();

            // Add an ECI segment for Windows‑1251 (Cyrillic) text
            qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");

            // Add an ECI segment for UTF‑8 text – this answers the “how to add UTF8” question
            qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");

            // Add an ECI segment for UTF‑16BE text
            qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");

            // Append plain (non‑ECI) text at the end of the QR code
            qrBuilder.AddPlainCodetext("!!!");

            // Step 2: Create a QR barcode generator using the extended codetext
            BarcodeGenerator generator = new BarcodeGenerator(
                EncodeTypes.QR,
                qrBuilder.GetExtendedCodetext()
            );

            // Step 3: Configure the QR mode – this shows “how set QR mode”
            generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;

            // Step 4: Customize visual appearance – this demonstrates “how customize QR”
            generator.Parameters.Barcode.XDimension.Pixels = 4; // size of a single module
            generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";

            // Step 5: Save the generated QR code image – the core “save QR image” operation
            string outputPath = "QrEncodeModeExtendedCodetext.png";
            generator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR code saved to {outputPath}");
        }
    }
}
```

**Chương trình thực hiện gì**

1. **Tạo builder cho văn bản QR mở rộng** – `QrExtCodetextBuilder` cho phép bạn nối nhiều đoạn ECI (Extended Channel Interpretations).
2. **Thêm các ECI** cho Windows‑1251, UTF‑8 và UTF‑16BE, minh họa **cách thêm văn bản UTF8** cùng các mã hoá khác.
3. **Nối văn bản thuần** (`"!!!"`) không cần dấu hiệu ECI.
4. **Khởi tạo `BarcodeGenerator`** với `EncodeTypes.QR` và codetext đã kết hợp.
5. **Đặt chế độ mã hoá QR** thành `ExtendedCodetext`, trả lời **cách đặt chế độ QR**.
6. **Tùy chỉnh mã vạch** – kích thước pixel và văn bản hiển thị cho người đọc minh họa **cách tùy chỉnh QR**.
7. **Lưu ảnh QR** dưới dạng file PNG, hoàn thành mục tiêu chính **lưu ảnh QR**.

### Cách đặt chế độ QR cho codetext mở rộng

Thông số QR định nghĩa một số chế độ mã hoá (Numeric, Alphanumeric, Byte, Kanji). Khi bạn cần trộn các bộ ký tự, phải bật chế độ **ExtendedCodetext**:

```csharp
generator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.ExtendedCodetext;
```

Việc đặt thuộc tính này báo cho trình tạo biết phải tuân theo các dấu hiệu ECI mà bạn đã thêm bằng `QrExtCodetextBuilder`. Nếu không bật chế độ này, thư viện sẽ xem toàn bộ chuỗi như một dãy byte đơn, làm mất bố cục đa ngôn ngữ mong muốn.

### Cách tùy chỉnh giao diện QR

Tùy chỉnh mã QR không chỉ là thay đổi kích thước. Bạn có thể kiểm soát:

| Thuộc tính                              | Ảnh hưởng |
|-----------------------------------------|-----------|
| `XDimension.Pixels`                     | Độ rộng của một mô-đun QR (pixel) |
| `CodeTextParameters.TwoDDisplayText`   | Văn bản hiển thị dưới ký hiệu QR |
| `BarCodeColor` (tùy chọn)               | Màu nền của các thanh |
| `BackgroundColor` (tùy chọn)            | Màu nền phía sau |

Ví dụ trong mã:

```csharp
generator.Parameters.Barcode.XDimension.Pixels = 4;
generator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "ExtendedCodetext mode";
```

Các thiết lập này cho bạn một mã QR vừa có thể quét được, vừa phù hợp về mặt thẩm mỹ với giao diện người dùng.

### Tạo mã QR mở rộng với nhiều mã hoá

`QrExtCodetextBuilder` trừu tượng hoá cú pháp ECI cấp thấp. Mỗi lần gọi `AddECICodetext` tạo một đoạn:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.Win1251, "Aspose");
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
qrBuilder.AddECICodetext(ECIEncodings.UTF16BE, "を行く");
```

- **Win1251** – hữu ích cho các script Cyrillic.
- **UTF‑8** – bao phủ hầu hết các ngôn ngữ hiện đại, vì vậy bạn thường hỏi **cách thêm UTF8**.
- **UTF‑16BE** – cần thiết cho một số ký tự Đông Á.

Khi gọi `GetExtendedCodetext()`, builder trả về một chuỗi duy nhất chứa các dấu hiệu ECI thích hợp. Trình tạo QR sau đó nhúng mỗi đoạn chính xác như bạn đã định nghĩa.

### Cách thêm văn bản UTF‑8 vào mã QR

Thêm UTF‑8 chỉ cần một dòng:

```csharp
qrBuilder.AddECICodetext(ECIEncodings.UTF8, "常に先");
```

Vì trình tạo QR đã ở chế độ **ExtendedCodetext**, đoạn UTF‑8 sẽ được mã hoá bằng định danh ECI đúng (26). Điều này giúp các máy quét hỗ trợ ECI giải mã văn bản một cách chính xác.

### Xác minh ảnh đã được lưu

Sau khi chạy chương trình, bạn sẽ thấy một file tên `QrEncodeModeExtendedCodetext.png` trong thư mục thực thi. Mở file sẽ hiển thị một ký hiệu QR với ba khối văn bản riêng biệt được mã hoá bên trong. Quét mã bằng một trình đọc QR hiện đại sẽ hiển thị:

```
Aspose
常に先
を行く!!!
```

Nếu file không tồn tại, hãy kiểm tra lại quyền ghi của ứng dụng vào thư mục đích.

## Những lỗi thường gặp và mẹo chuyên nghiệp

- **Đừng quên đặt `QrEncodeMode`** – nếu không, các dấu hiệu ECI sẽ bị bỏ qua và QR sẽ trở thành một luồng byte thuần.
- **Kích thước pixel quan trọng** – giá trị dưới 2 px có thể làm ký hiệu không đọc được trên màn hình độ phân giải thấp.
- **UTF‑8 vs UTF‑16** – nên chọn UTF‑8 trừ khi bạn có yêu cầu đặc biệt cho UTF‑16, vì UTF‑8 tạo ra mã QR nhỏ hơn.
- **Kiểm thử** – luôn thử mã QR đã tạo bằng ít nhất hai ứng dụng quét khác nhau (ví dụ: Android Camera, ZXing) để xác nhận mọi đoạn ECI được diễn giải đúng.

## Kết luận

Bây giờ bạn đã biết cách **lưu ảnh QR** đồng thời kiểm soát chế độ QR, tùy chỉnh các thuộc tính hiển thị, và xây dựng một **mã QR mở rộng** kết hợp nhiều bộ mã hoá — bao gồm **cách thêm UTF8**. Ví dụ hoàn chỉnh minh họa từng bước từ việc xây dựng codetext mở rộng đến việc lưu file PNG cuối cùng.

Từ đây bạn có thể khám phá:

- Thêm mức độ sửa lỗi (`generator.Parameters.Barcode.QR.ErrorLevel`)
- Nhúng logo hoặc hình ảnh vào trong ký hiệu QR
- Tạo các mã 2‑D khác (DataMatrix, Aztec) bằng các kỹ thuật văn bản mở rộng tương tự

Hãy thoải mái thử nghiệm các ECI, kích thước mô-đun và màu sắc khác nhau để phù hợp với thương hiệu ứng dụng của bạn. Chúc bạn lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên đều bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to save barcode as an image – complete C# guide](/barcode/english/net/compact-pdf417-encoding/how-to-save-barcode-as-an-image-complete-c-guide/)
- [Create barcode image and save PNG format in C# with Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}