---
category: general
date: 2026-11-30
description: Tạo mã vạch QR trong C# và lưu dưới dạng ảnh PNG. Tìm hiểu cách tạo QR,
  tạo micro QR và tạo ảnh QR bằng Aspose.BarCode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create QR barcode
- how to generate QR
- generate micro QR
- create QR image
language: vi
lastmod: 2026-11-30
og_description: Tạo mã QR trong C# và lưu dưới dạng ảnh PNG. Hãy làm theo hướng dẫn
  từng bước này để học cách tạo QR, tạo micro QR và tạo ảnh QR.
og_image_alt: Screenshot of a generated QR barcode saved as a PNG file
og_title: Cách tạo mã QR và xuất dưới dạng hình PNG
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  headline: How to create QR barcode and export it as a PNG image
  type: TechArticle
- description: Create QR barcode in C# and save it as a PNG image. Learn how to generate
    QR, generate micro QR, and create QR image with Aspose.BarCode.
  name: How to create QR barcode and export it as a PNG image
  steps:
  - name: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
    text: '**Validate input length** before assigning it to the generator. If the
      string exceeds the capacity of the chosen version, the library throws an exception.'
  - name: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
    text: '**Wrap the generation in a `try/catch` block** to surface meaningful errors
      (e.g., out‑of‑memory, invalid path).'
  - name: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
    text: '**Cache the generator** if you need to produce many QR codes with the same
      settings; only the payload string needs to change.'
  - name: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
    text: '**Dispose of the generator** when done (it implements `IDisposable`) to
      free native resources:'
  type: HowTo
tags:
- QR code
- C#
- Aspose.BarCode
- barcode generation
title: Cách tạo mã QR và xuất ra dưới dạng ảnh PNG
url: /vi/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo mã vạch QR và xuất ra dưới dạng hình PNG

Nếu bạn cần **tạo mã vạch QR** trong một ứng dụng .NET, hướng dẫn này sẽ cho bạn biết chính xác **cách tạo mã QR**, cấu hình phiên bản **Micro QR**, và **tạo tệp hình ảnh QR** có thể được sử dụng trong báo cáo, ứng dụng di động hoặc tài liệu in. Giải pháp hoạt động với Aspose.BarCode for .NET mới nhất (v23.9) và chỉ yêu cầu vài dòng mã C#.

Bạn sẽ hoàn thành tutorial này với một tệp PNG sẵn sàng sử dụng chứa Micro QR (M4) mã hoá chuỗi “ASPOSE”. Cách tiếp cận này hoạt động cho bất kỳ chuỗi nào, bất kỳ phiên bản QR nào và bất kỳ định dạng hình ảnh nào được hỗ trợ.

## Yêu cầu trước

Trước khi viết mã, hãy đảm bảo bạn có:

| Yêu cầu | Lý do |
|-------------|--------|
| .NET 6.0 SDK hoặc phiên bản mới hơn | Cung cấp môi trường chạy cho các dự án C#. |
| Visual Studio 2022 (hoặc bất kỳ IDE nào hỗ trợ .NET) | Giúp việc tạo dự án và gỡ lỗi dễ dàng hơn. |
| Gói NuGet Aspose.BarCode for .NET | Cung cấp lớp `BarcodeGenerator` được sử dụng trong ví dụ. |
| Quyền ghi vào thư mục đích | Cần thiết để `qrGenerator.Save(...)` thực hiện thành công. |

Bạn có thể thêm gói NuGet bằng lệnh CLI sau:

```bash
dotnet add package Aspose.BarCode
```

> **Mẹo chuyên nghiệp:** Nếu bạn làm việc trong pipeline CI/CD, hãy cố định phiên bản gói để tránh các thay đổi gây lỗi không mong muốn.

## Bước 1: Khởi tạo trình tạo mã vạch QR

Dòng đầu tiên tạo một thể hiện `BarcodeGenerator` biết rằng nó phải tạo mã QR (`EncodeTypes.QR`) và payload được mã hoá là chuỗi `"ASPOSE"`.

```csharp
using Aspose.BarCode;
using Aspose.BarCode.Generation;

// Step 1 – create the QR barcode generator with the desired text
BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");
```

**Tại sao điều này quan trọng:**  
`EncodeTypes.QR` thông báo cho thư viện sử dụng ký hiệu QR. Nếu bạn bỏ qua đối số này, trình tạo sẽ quay lại mặc định (Code128), và hình ảnh tạo ra sẽ không thể quét được như một mã QR.

## Bước 2: Xác định kích thước mô-đun (kích thước pixel)

Mã QR bao gồm các mô-đun hình vuông. Thuộc tính `XDimension` kiểm soát số pixel mà mỗi mô-đun chiếm. Đặt giá trị `4` tạo ra mô-đun 4 × 4 pixel, cân bằng giữa khả năng đọc trên màn hình và kích thước tệp.

```csharp
// Step 2 – adjust the size of each QR module (pixel dimension)
qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;
```

**Tại sao điều này quan trọng:**  
Nếu kích thước mô-đun quá nhỏ (ví dụ, 1 pixel), mã có thể trở nên không đọc được trên màn hình độ phân giải thấp. Ngược lại, mô-đun quá lớn (ví dụ, 10 pixel) làm tăng kích thước hình ảnh mà không mang lại lợi ích thực tế.

## Bước 3: Chọn phiên bản Micro QR bạn cần

Micro QR có bốn phiên bản (M1‑M4). Phiên bản M4 có thể lưu tới 35 ký tự số hoặc 21 ký tự alphanumeric, phù hợp cho các định danh ngắn. Dòng sau buộc trình tạo sử dụng **phiên bản Micro QR M4**.

```csharp
// Step 3 – select the specific Micro QR version (M4) to control data capacity
qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;
```

**Tại sao điều này quan trọng:**  
Nếu không thiết lập rõ ràng phiên bản, thư viện sẽ chọn phiên bản nhỏ nhất phù hợp với dữ liệu. Đối với bố cục xác định—đặc biệt khi bạn cần số mô-đun đã biết để căn chỉnh với các đồ họa khác—việc chỉ định `VersionM4` đảm bảo cùng kích thước mỗi lần.

## Bước 4: Lưu mã vạch dưới dạng hình PNG

Bước cuối cùng ghi mã QR đã tạo ra lên đĩa. PNG là định dạng không mất dữ liệu, giữ được các cạnh sắc nét cần thiết cho việc quét đáng tin cậy.

```csharp
// Step 4 – save the generated QR code as a PNG image
qrGenerator.Save("YOUR_DIRECTORY/QRVersionM4.png", BarCodeImageFormat.Png);
```

> **Quan trọng:** Thay thế `YOUR_DIRECTORY` bằng đường dẫn tuyệt đối hoặc tương đối tồn tại trên máy chạy mã. Phương thức `Save` sẽ ném `DirectoryNotFoundException` nếu thư mục không tồn tại.

### Kết quả mong đợi

Sau khi chương trình chạy, bạn sẽ thấy một tệp có tên **QRVersionM4.png** trong thư mục đích. Mở nó bằng bất kỳ trình xem ảnh nào sẽ hiển thị Micro QR (M4) sạch sẽ mã hoá từ “ASPOSE”. Quét hình ảnh bằng trình đọc QR trên điện thoại thông minh sẽ trả về cùng văn bản.

![Mã QR được tạo bởi Aspose.BarCode hiển thị văn bản “ASPOSE”. Hình ảnh được lưu dưới dạng tệp PNG.](/images/qr-version-m4.png){: .center width="250"}

*Văn bản thay thế cho hình ảnh (cho SEO & khả năng truy cập):* **Mã vạch QR được tạo bằng Aspose.BarCode cho thấy cách tạo mã vạch QR và lưu nó dưới dạng hình PNG**.

## Ví dụ đầy đủ, có thể chạy được

Dưới đây là một ứng dụng console tự chứa, kết hợp cả bốn bước lại với nhau. Sao chép mã vào một tệp `Program.cs` mới, khôi phục các gói NuGet, và chạy nó.

```csharp
using System;
using Aspose.BarCode;
using Aspose.BarCode.Generation;

namespace QrBarcodeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Create the QR barcode generator with the desired text
            BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, "ASPOSE");

            // 2️⃣ Adjust the size of each QR module (pixel dimension)
            qrGenerator.Parameters.Barcode.XDimension.Pixels = 4;

            // 3️⃣ Select the specific Micro QR version (M4) to control data capacity
            qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.VersionM4;

            // 4️⃣ Save the generated QR code as a PNG image
            string outputPath = "QRVersionM4.png";
            qrGenerator.Save(outputPath, BarCodeImageFormat.Png);

            Console.WriteLine($"QR barcode saved to {outputPath}");
        }
    }
}
```

**Giải thích ví dụ đầy đủ**

* Các câu lệnh `using` nhập không gian tên Aspose.BarCode.
* Tất cả cấu hình được thực hiện thông qua thuộc tính `Parameters`, nhóm các thiết lập riêng cho mã vạch.
* Phương thức `Save` nhận hai đối số: tên tệp (kèm đường dẫn) và định dạng hình ảnh mong muốn (`BarCodeImageFormat.Png`).

Running the program prints:

```
QR barcode saved to QRVersionM4.png
```

và tạo tệp hình ảnh trong cùng thư mục với tệp thực thi.

## Xử lý các biến thể phổ biến

| Tình huống | Cần thay đổi | Lý do |
|-----------|----------------|--------|
| **Payload khác** | Thay thế `"ASPOSE"` bằng bất kỳ chuỗi UTF‑8 nào (ví dụ, `"https://example.com"`). | Mã QR có thể mã hoá URL, thông tin liên hệ, hoặc bất kỳ văn bản ngắn nào. |
| **Phiên bản QR lớn hơn** | Đặt `qrGenerator.Parameters.Barcode.QR.QrVersion = QRVersion.Version7;` (hoặc bất kỳ phiên bản không phải Micro nào). | Cần thiết khi dữ liệu vượt quá khả năng của Micro QR. |
| **Độ phân giải cao hơn** | Tăng `XDimension.Pixels` lên `6` hoặc `8`. | Hữu ích khi in trên bề mặt lớn, nơi mỗi mô-đun cần được nhìn rõ. |
| **Định dạng hình ảnh khác** | Sử dụng `BarCodeImageFormat.Jpeg` hoặc `BarCodeImageFormat.Bmp`. | JPEG giảm kích thước tệp cho việc sử dụng trên web, BMP có thể cần thiết cho các hệ thống cũ. |
| **Nền trong suốt** | Đặt `qrGenerator.Parameters.Barcode.BackgroundColor = Color.Transparent;`. | Cho phép mã QR được đặt lên các phần tử UI có màu mà không có hộp trắng. |

### Các lưu ý trong trường hợp đặc biệt

* **Quyền thư mục:** Nếu ứng dụng chạy dưới tài khoản dịch vụ bị hạn chế, hãy đảm bảo thư mục đích cấp quyền ghi.
* **Ký tự Unicode:** Aspose.BarCode hỗ trợ UTF‑8, nhưng một số máy quét cũ có thể không xử lý được một số script. Hãy kiểm tra với phần cứng máy quét dự định.
* **Tự động chọn phiên bản:** Khi bạn bỏ qua cài đặt `QrVersion`, thư viện sẽ chọn phiên bản nhỏ nhất phù hợp. Điều này tiện cho dữ liệu động nhưng làm cho kích thước hình ảnh cuối cùng không thể đoán trước.

## Các thực tiễn tốt nhất cho mã sản xuất

1. **Xác thực độ dài đầu vào** trước khi gán cho trình tạo. Nếu chuỗi vượt quá khả năng của phiên bản đã chọn, thư viện sẽ ném ngoại lệ.
2. **Bao quanh quá trình tạo trong khối `try/catch`** để hiển thị lỗi có ý nghĩa (ví dụ, hết bộ nhớ, đường dẫn không hợp lệ).
3. **Lưu trữ (cache) trình tạo** nếu bạn cần tạo nhiều mã QR với cùng cài đặt; chỉ cần thay đổi chuỗi payload.
4. **Giải phóng (Dispose) trình tạo** khi hoàn thành (nó triển khai `IDisposable`) để giải phóng tài nguyên gốc:

   ```csharp
   using (BarcodeGenerator qrGenerator = new BarcodeGenerator(EncodeTypes.QR, data))
   {
       // configuration and Save calls
   }
   ```

## Kết luận

Bây giờ bạn đã biết cách **tạo mã vạch QR**, kiểm soát kích thước, chọn phiên bản **Micro QR**, và **tạo tệp hình ảnh QR** trong C#. Bằng cách thực hiện bốn bước—khởi tạo, định kích thước mô-đun, chọn phiên bản và lưu—bạn có thể nhúng mã QR ở bất kỳ nơi nào ứng dụng của bạn cần, từ tệp đính kèm email đến lớp phủ trên màn hình.

Tiếp theo, khám phá các chủ đề liên quan như **cách tạo mã QR** với các mức sửa lỗi khác nhau, nhúng logo vào trong ký hiệu QR, hoặc tạo hàng loạt hình ảnh QR từ danh sách CSV. Mỗi mục này dựa trên các kiến thức cơ bản đã trình bày và có thể được thực hiện bằng cùng API Aspose.BarCode.

Hãy thoải mái thử nghiệm với mô-đun lớn hơn, định dạng thay thế, hoặc nguồn dữ liệu động. Nếu bạn gặp câu hỏi, tài liệu Aspose.BarCode và diễn đàn cộng đồng cung cấp các ví dụ chi tiết và mẹo khắc phục sự cố. Chúc lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các tutorial sau đây bao gồm các chủ đề liên quan chặt chẽ, dựa trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoạt động đầy đủ với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách tạo hình ảnh mã vạch với Aspose.Barcode – hướng dẫn từng bước](/barcode/english/python-java/general/how-to-create-barcode-image-with-aspose-barcode-step-by-step/)
- [Tạo hình ảnh mã vạch và lưu định dạng PNG trong C# với Aspose.BarCode](/barcode/english/net/one-dimensional-barcode-types/create-barcode-image-and-save-png-format-in-c/)
- [Cách tạo mã vạch micro pdf417 và tạo PNG trong C#](/barcode/english/net/compact-pdf417-encoding/how-to-create-micro-pdf417-barcode-and-generate-png-in-c/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}