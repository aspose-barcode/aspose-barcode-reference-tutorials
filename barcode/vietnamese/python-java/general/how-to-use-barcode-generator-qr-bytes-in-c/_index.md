---
category: general
date: 2026-11-30
description: Hướng dẫn tạo mã QR từ byte của Barcode Generator cho thấy cách mã hoá
  dữ liệu byte thô và tùy chỉnh kích thước mã QR bằng Aspose.BarCode trong C#. Học
  từng bước.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- barcode generator qr bytes
- customize qr code size
language: vi
lastmod: 2026-11-30
og_description: Hướng dẫn tạo mã vạch QR bytes giải thích cách mã hoá byte thô và
  tùy chỉnh kích thước mã QR với Aspose.BarCode. Theo dõi ví dụ C# đầy đủ.
og_image_alt: barcode generator QR bytes example showing a generated QR code in C#
og_title: Trình tạo mã vạch QR bytes trong C# – hướng dẫn đầy đủ
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  headline: How to use barcode generator QR bytes in C#
  type: TechArticle
- description: barcode generator qr bytes tutorial shows how to encode raw byte data
    and customize QR code size using Aspose.BarCode in C#. Learn step‑by‑step.
  name: How to use barcode generator QR bytes in C#
  steps:
  - name: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
    text: '**Define raw bytes** – The `rawBytes` array contains the exact byte values
      you want the QR code to represent. Using the *bytes* mode ensures no character‑set
      conversion alters the data.'
  - name: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
    text: '**Convert to a string** – Aspose.BarCode expects a `string` input. The
      `StringBuilder` loop casts each byte to a `char` and builds the string without
      changing the underlying values.'
  - name: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
    text: '**Instantiate `BarcodeGenerator`** – The constructor receives `EncodeTypes.QR`
      to indicate a QR barcode and the `dataToEncode` string.'
  - name: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
    text: '**Customize QR code size** – `XDimension.Pixels` controls how many pixels
      each QR module occupies. Increasing this value makes the QR code larger and
      easier to scan on low‑resolution displays. The default is 2 pixels; setting
      it to 4 pixels doubles the overall size.'
  - name: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
    text: '**Set encode mode to Bytes** – `QrEncodeMode.Bytes` tells the generator
      to treat the input as raw bytes rather than trying to interpret it as text or
      numeric data.'
  - name: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
    text: '**Add a label** – `TwoDDisplayText` places a human‑readable caption underneath
      the QR symbol, which can be useful for debugging or user interfaces.'
  - name: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
    text: '**Save as PNG** – The `Save` method writes the QR code to a file. You can
      change the format to `Jpeg`, `Bmp`, or `Svg` by using a different `BarCodeImageFormat`
      value.'
  type: HowTo
- questions:
  - answer: The generator will produce a QR code that encodes an empty string. Scanners
      return no data, which is a valid outcome. You may want to validate the input
      before creating the barcode.
    question: What if the byte array is empty?
  - answer: QR codes support mixed modes, but when you set `QrEncodeMode.Bytes`, the
      library treats the entire payload as raw bytes. To mix, keep the mode at `Auto`
      and let the library decide.
    question: Can I combine bytes with text?
  - answer: Use `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;`
      (or `Medium`, `Quartile`, `Low`). Higher correction levels increase resilience
      to damage but reduce data capacity.
    question: How do I change the error‑correction level?
  - answer: No. Replace `BarCodeImageFormat.Png` with `Jpeg`, `Bmp`, or `Svg` depending
      on your downstream requirements.
    question: Is the PNG format mandatory?
  type: FAQPage
tags:
- QR code
- barcode
- C#
title: Cách sử dụng byte QR của trình tạo mã vạch trong C#
url: /vi/python-java/general/how-to-use-barcode-generator-qr-bytes-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách sử dụng barcode generator QR bytes trong C#

Nếu bạn cần làm việc với dữ liệu byte thô trong mã QR, cách tiếp cận **barcode generator QR bytes** cho phép bạn mã hoá chính xác những gì bạn cung cấp. Hướng dẫn này sẽ chỉ cho bạn cách tạo mã QR từ một mảng byte và **tùy chỉnh kích thước mã QR** trong C#.

Bạn sẽ học cách chuẩn bị payload byte, cấu hình generator, điều chỉnh kích thước module và lưu kết quả dưới dạng hình ảnh. Hướng dẫn giả định bạn đã cài đặt thư viện Aspose.BarCode for .NET và có hiểu biết cơ bản về cú pháp C#.

## Những gì bạn cần

- .NET 6.0 trở lên (mã cũng hoạt động với .NET Framework 4.6+)
- Aspose.BarCode for .NET (gói NuGet `Aspose.BarCode`)
- Bất kỳ IDE nào hỗ trợ C# (Visual Studio, Rider, VS Code, v.v.)

Có các yêu cầu này sẽ đảm bảo ví dụ biên dịch được mà không cần cấu hình bổ sung.

## Cách sử dụng barcode generator QR bytes trong C#

Dưới đây là một chương trình hoàn chỉnh, có thể chạy được, minh họa quy trình **barcode generator QR bytes** và cho thấy cách **tùy chỉnh kích thước mã QR**.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            // Step 1: Define the raw data to encode (bytes mode)
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };

            // Step 2: Convert the byte array to a string that the generator can consume
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            // Step 3: Create a QR barcode generator with the prepared data
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);

            // Step 4: Adjust the size of the QR modules (pixels per module)
            // This is where we **customize QR code size**.
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4; // 4 pixels per module

            // Step 5: Set the encoding mode to Bytes so the raw byte values are used directly
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;

            // Step 6: Provide a human‑readable label that will appear below the QR code
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";

            // Step 7: Save the generated QR code as a PNG image
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

### Giải thích từng bước

1. **Define raw bytes** – Mảng `rawBytes` chứa các giá trị byte chính xác mà bạn muốn mã QR biểu diễn. Sử dụng chế độ *bytes* đảm bảo không có chuyển đổi bộ ký tự nào làm thay đổi dữ liệu.  
2. **Convert to a string** – Aspose.BarCode yêu cầu đầu vào là một `string`. Vòng lặp `StringBuilder` chuyển mỗi byte thành `char` và xây dựng chuỗi mà không thay đổi các giá trị gốc.  
3. **Instantiate `BarcodeGenerator`** – Hàm khởi tạo nhận `EncodeTypes.QR` để chỉ ra một mã QR và chuỗi `dataToEncode`.  
4. **Customize QR code size** – `XDimension.Pixels` điều khiển số pixel mà mỗi module QR chiếm. Tăng giá trị này làm mã QR lớn hơn và dễ quét hơn trên màn hình độ phân giải thấp. Mặc định là 2 pixel; đặt thành 4 pixel sẽ gấp đôi kích thước tổng thể.  
5. **Set encode mode to Bytes** – `QrEncodeMode.Bytes` báo cho generator xử lý đầu vào như các byte thô thay vì cố gắng diễn giải nó thành văn bản hoặc dữ liệu số.  
6. **Add a label** – `TwoDDisplayText` đặt chú thích có thể đọc được bởi con người dưới biểu tượng QR, hữu ích cho việc gỡ lỗi hoặc giao diện người dùng.  
7. **Save as PNG** – Phương thức `Save` ghi mã QR vào một tệp. Bạn có thể thay đổi định dạng thành `Jpeg`, `Bmp`, hoặc `Svg` bằng cách sử dụng giá trị `BarCodeImageFormat` khác.  

#### Kết quả mong đợi

Khi chạy chương trình sẽ tạo một tệp có tên **QrEncodeModeBytes.png** trong thư mục output của dự án. Hình ảnh chứa một mã QR mà khi quét sẽ trả về chuỗi byte gốc. Chú thích “Bytes mode” xuất hiện dưới biểu tượng.

![barcode generator QR bytes example](images/qr-example.png){: .align-center alt="ví dụ barcode generator QR bytes"}

## Tùy chỉnh kích thước QR code với XDimension

Kích thước của một mã QR được quyết định bởi hai yếu tố:

| Yếu tố                         | Cách điều chỉnh                                 |
|--------------------------------|-----------------------------------------------|
| **Module pixel size**          | `qrGenerator.Parameters.Barcode.XDimension.Pixels = <int>` |
| **Overall image dimensions**  | Use `qrGenerator.Save(..., BarCodeImageFormat.Png, new Size(width, height))` (optional) |

Tăng `Pixels` từ mặc định **2** lên **4** (như trong ví dụ) sẽ gấp đôi chiều rộng và chiều cao của ma trận QR. Nếu bạn cần một mã QR phù hợp với khu vực in cụ thể, hãy thử các giá trị từ **2** đến **10**. Giá trị lớn hơn cải thiện khả năng đọc trên màn hình nhưng làm tăng kích thước tệp.

**Mẹo chuyên nghiệp:** Khi bạn dự định nhúng mã QR vào PDF hoặc in trên nhãn, hãy đặt `Pixels` thành giá trị phù hợp với DPI mục tiêu. Đối với in 300 DPI, kích thước pixel **6** hoặc **8** thường cho kết quả sắc nét.

## Xử lý các trường hợp đặc biệt và câu hỏi thường gặp

- **Nếu mảng byte rỗng thì sao?**  
  Generator sẽ tạo một mã QR mã hoá một chuỗi rỗng. Máy quét sẽ không trả về dữ liệu, đây là kết quả hợp lệ. Bạn có thể muốn kiểm tra đầu vào trước khi tạo mã vạch.

- **Tôi có thể kết hợp byte với văn bản không?**  
  Mã QR hỗ trợ chế độ hỗn hợp, nhưng khi bạn đặt `QrEncodeMode.Bytes`, thư viện sẽ xử lý toàn bộ payload như các byte thô. Để kết hợp, giữ chế độ ở `Auto` và để thư viện quyết định.

- **Làm sao thay đổi mức độ sửa lỗi?**  
  Sử dụng `qrGenerator.Parameters.Barcode.QR.ErrorLevel = QRCorrectionLevel.High;` (hoặc `Medium`, `Quartile`, `Low`). Mức sửa lỗi cao hơn tăng khả năng chịu hư hỏng nhưng giảm dung lượng dữ liệu.

- **Định dạng PNG có bắt buộc không?**  
  Không. Thay `BarCodeImageFormat.Png` bằng `Jpeg`, `Bmp`, hoặc `Svg` tùy theo yêu cầu của bạn.

## Danh sách mã nguồn đầy đủ

Để tiện lợi, dưới đây là toàn bộ chương trình trong một khối. Sao chép vào một dự án console mới, thêm gói NuGet Aspose.BarCode, và chạy.

```csharp
using System;
using System.Text;
using Aspose.BarCode.Generation;

namespace QrBytesExample
{
    class Program
    {
        static void Main()
        {
            byte[] rawBytes = { 0xFF, 0xFE, 0xFD, 0xFC, 0xFB, 0xFA, 0xF9 };
            StringBuilder sb = new StringBuilder();
            foreach (byte b in rawBytes)
                sb.Append((char)b);
            string dataToEncode = sb.ToString();

            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, dataToEncode);
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
            qrGenerator.Parameters.Barcode.QR.QrEncodeMode = QREncodeMode.Bytes;
            qrGenerator.Parameters.Barcode.CodeTextParameters.TwoDDisplayText = "Bytes mode";
            qrGenerator.Save("QrEncodeModeBytes.png", BarCodeImageFormat.Png);

            Console.WriteLine("QR code generated successfully: QrEncodeModeBytes.png");
        }
    }
}
```

## Kết luận

Bạn giờ đã có một giải pháp **barcode generator QR bytes** hoàn chỉnh, mã hoá dữ liệu byte thô và cho phép bạn **tùy chỉnh kích thước mã QR** thông qua thuộc tính `XDimension.Pixels`. Bằng cách điều chỉnh kích thước pixel và tùy chọn mức sửa lỗi, bạn có thể tạo mã QR đáp ứng yêu cầu về hình ảnh và

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên đều có các ví dụ mã hoàn chỉnh, hoạt động với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách mã hoá Aztec Bytes bằng Barcode Generator .NET](/barcode/english/net/aztec-barcode-encoding/aztec-bytes-encoding/)
- [Cách sử dụng Aspose barcode generation để tùy chỉnh kích thước mã vạch trong C#](/barcode/english/python-java/general/how-to-use-aspose-barcode-generation-to-customize-barcode-si/)
- [Hướng dẫn barcode generator: tạo và tùy chỉnh mã vạch](/barcode/english/python-java/general/barcode-generator-tutorial-create-and-customize-barcodes/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}