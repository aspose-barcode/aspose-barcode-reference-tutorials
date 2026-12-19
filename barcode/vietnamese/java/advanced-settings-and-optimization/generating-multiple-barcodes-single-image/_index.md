---
date: 2026-12-19
description: Tìm hiểu cách tạo QR code java và tạo nhiều barcode trên một hình ảnh
  duy nhất bằng Aspose.BarCode for Java. Bao gồm cài đặt, mã nguồn và khắc phục sự
  cố.
images:
- /java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/og-image.png
keywords:
- create qr code java
- java barcode library
- generate multiple barcodes
- aspose trial license
- how to create qr
lastmod: 2026-12-19
linktitle: Tạo nhiều barcode trên một hình ảnh duy nhất
og_description: Tạo QR code java và kết hợp nhiều loại barcode vào một hình ảnh duy
  nhất bằng Aspose.BarCode for Java. Hướng dẫn chi tiết này cung cấp các đoạn mã mẫu,
  mẹo cấu hình và lời khuyên khắc phục sự cố để tạo barcode một cách đáng tin cậy.
og_image_alt: Screenshot of a Java application generating a QR code and other barcodes
  on one combined image
og_title: Tạo QR code java – tạo nhiều barcode trên hình ảnh
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to create QR code java and generate multiple barcodes on
    a single image using Aspose.BarCode for Java. Includes setup, code, and troubleshooting.
  headline: Create QR code java – generate multiple barcodes on one image
  type: TechArticle
- questions:
  - answer: Yes. Use the `BarcodeGenerator` properties such as `setBarColor`, `setBackgroundColor`,
      and `setXDimension` to style each barcode independently before adding it to
      the canvas.
    question: Can I customize the appearance of individual barcodes in the generated
      image?
  - answer: Absolutely. The library supports 50+ symbologies, including CODE_39, DATA_MATRIX,
      QR, CODE_128, EAN_13, and AZTEC, as demonstrated in this tutorial.
    question: Is Aspose.BarCode compatible with different barcode symbologies?
  - answer: Download the JAR from the Aspose.BarCode for Java library download page,
      add it to your project’s classpath, and import the required namespaces as shown
      in the “Import namespaces” section.
    question: How do I integrate Aspose.BarCode into my Java project?
  - answer: Yes. Purchase a license from the Aspose.BarCode license purchase page
      to remove trial limitations and obtain full production support.
    question: Can I use Aspose.BarCode for commercial applications?
  - answer: Certainly. A free trial license is available from the Aspose.BarCode free
      trial download page, giving you full API access for evaluation.
    question: Are there trial options available for Aspose.BarCode?
  type: FAQPage
second_title: Aspose.BarCode Java API
tags:
- create qr code
- aspose barcode
- java barcode generation
- multiple barcodes image
title: Tạo QR code java – tạo nhiều barcode trên một hình ảnh
url: /vi/java/advanced-settings-and-optimization/generating-multiple-barcodes-single-image/
weight: 19
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo mã QR Java – tạo nhiều mã vạch trên một hình ảnh

## Giới thiệu

Trong hướng dẫn này, bạn sẽ học **cách tạo mã QR java** và hợp nhất nhiều loại mã vạch khác nhau lên một canvas duy nhất bằng **Aspose.BarCode for Java**. Cho dù bạn cần một nhãn QR gọn nhẹ, một mã vạch sản phẩm, hoặc sự kết hợp giữa các ký hiệu 2‑D và tuyến tính, hướng dẫn này sẽ dẫn bạn qua từng bước — từ thiết lập dự án đến lưu hình ảnh kết hợp cuối cùng — để bạn có thể ngay lập tức tích hợp việc tạo mã vạch vào các ứng dụng Java của mình. Phương pháp này hoạt động trên Java 8 và các phiên bản mới hơn, và cùng một đoạn mã có thể được tái sử dụng trên desktop, server, hoặc môi trường Android.

## Câu trả lời nhanh

- **What library should I use?** Aspose.BarCode for Java cung cấp bộ ký hiệu đầy đủ nhất.  
- **Can I generate different barcode types together?** Có, bạn có thể kết hợp CODE_39, QR, AZTEC và các loại khác trên một canvas duy nhất.  
- **Do I need a license for development?** Bản dùng thử miễn phí hoạt động cho việc thử nghiệm; giấy phép thương mại cần thiết cho môi trường sản xuất.  
- **Which Java version is supported?** Java 8 và các phiên bản mới hơn đều tương thích hoàn toàn.  
- **Is the output format configurable?** Bạn có thể xuất hình ảnh kết hợp dưới dạng PNG, JPEG, BMP hoặc TIFF.

## create QR code java là gì?

`create QR code java` là quá trình chuyển một chuỗi văn bản thành ma trận hai chiều mà điện thoại thông minh hoặc máy quét mã vạch có thể đọc được. Trong Java, ma trận này được hiển thị dưới dạng tệp hình ảnh có thể hiển thị, in ra hoặc nhúng vào các tài liệu khác. Aspose.BarCode for Java xử lý việc mã hoá, mức độ sửa lỗi và việc vẽ pixel, vì vậy bạn không cần tự quản lý thao tác ảnh cấp thấp.

## Tại sao nên sử dụng Aspose.BarCode Java để generate barcodes java?

Aspose.BarCode hỗ trợ hơn 50 ký hiệu — bao gồm QR, Data Matrix, Code 128, AZTEC và các mã tuyến tính truyền thống — khiến nó trở thành một thư viện mã vạch Java đa năng. Nó tạo ra các hình ảnh anti‑aliased lên tới 1200 dpi và có thể tạo các tệp raster lên tới 2000 × 2000 pixel. API thuần Java chạy trên bất kỳ JVM nào, từ máy chủ on‑premise đến các container đám mây.

Các lợi ích bổ sung bao gồm đầu ra độ phân giải cao, tùy chỉnh phong phú, và API đơn giản hoạt động trên tất cả các nền tảng chính.

## Yêu cầu trước

- Kiến thức vững chắc về các nguyên tắc cơ bản của Java.  
- JDK 8 hoặc mới hơn đã được cài đặt và cấu hình trong `PATH` của bạn.  
- Tệp JAR Aspose.BarCode for Java (tải về từ trang tải xuống chính thức của Aspose.BarCode for Java).  
- Một IDE như IntelliJ IDEA hoặc Eclipse để chỉnh sửa và chạy mẫu.  
- (Tùy chọn) Tệp giấy phép dùng thử nếu bạn muốn đánh giá toàn bộ tính năng mà không bị hạn chế.

## Nhập không gian tên

Câu lệnh import đưa các lớp của Aspose.BarCode vào phạm vi, cho phép bạn tham chiếu chúng mà không cần tên đầy đủ.  

- `BarcodeGenerator` là lớp cốt lõi tạo hình ảnh mã vạch từ chuỗi dữ liệu.  
- `EncodeTypes` là một enum xác định ký hiệu mã vạch nào sẽ được tạo.  
- `BarCodeImageFormat` định nghĩa định dạng hình ảnh đầu ra cho mã vạch được tạo.

## Bước 1: đặt thư mục tài nguyên

**Thư mục tài nguyên** là thư mục trên hệ thống tập tin của bạn nơi tất cả các hình ảnh mã vạch được tạo sẽ được ghi. Định nghĩa một lần giúp dự án của bạn được tổ chức và dễ dàng dọn dẹp các tệp cũ.

```java
import java.awt.Color;
import java.awt.Graphics;
import java.awt.image.BufferedImage;
import java.io.File;
import java.util.ArrayList;
import java.util.HashMap;

import javax.imageio.ImageIO;

import com.aspose.barcode.BaseEncodeType;
import com.aspose.barcode.EncodeTypes;


import com.aspose.barcode.generation.BarcodeGenerator;
```

## Bước 2: tạo bộ sưu tập các mã vạch

`HashMap<String, EncodeTypes>` lưu trữ chuỗi dữ liệu của mỗi mã vạch cùng với ký hiệu bạn muốn sử dụng. `HashMap` là một collection trong Java ánh xạ khóa tới giá trị. Bộ sưu tập này điều khiển vòng lặp tạo mã sẽ theo sau.

```java
// The path to the resource directory.
String dataDir = Utils.getDataDir(GenerateMultipleBarcodesOnASingleImage.class)
        + "BarcodeReader/advanced_features/";
```

## Bước 3: tạo hình ảnh mã vạch

Vòng lặp tạo mã lặp qua `HashMap`, tạo một `BarcodeGenerator` cho mỗi mục và gọi `generateBarCodeImage()` để nhận được một `BufferedImage`.  

`BarcodeGenerator` là lớp cốt lõi trong Aspose.BarCode for Java tạo hình ảnh mã vạch từ chuỗi dữ liệu.  

`BufferedImage` là một lớp Java đại diện cho hình ảnh trong bộ nhớ, mà bạn có thể vẽ lên một canvas khác sau này. Tất cả các hình ảnh được thêm vào một `ArrayList<BufferedImage>` để hợp thành sau này. `ArrayList` là một triển khai danh sách có thể mở rộng trong Java.

```java
HashMap<String, EncodeTypes> collection = new HashMap<>();
collection.put("ONE123", EncodeTypes.CODE_39_STANDARD);
collection.put("Process Collection", EncodeTypes.DATA_MATRIX);
collection.put("Dictionary Collection", EncodeTypes.QR);
collection.put("X06712AT", EncodeTypes.CODE_128);
collection.put("979026000043", EncodeTypes.EAN_13);
collection.put("Aztec BarCode", EncodeTypes.AZTEC);
```

## Bước 4: tạo hình ảnh kết hợp

Đầu tiên, thuật toán tính **chiều rộng tối đa** trong số tất cả các hình ảnh mã vạch và **chiều cao tổng** cần thiết để xếp chúng theo chiều dọc với khoảng cách tùy chọn. Sau đó nó tạo một `BufferedImage` có kích thước đó và vẽ mỗi mã vạch lên canvas bằng đối tượng `Graphics2D`.  

`Graphics2D` là một lớp Java cung cấp khả năng render 2D để vẽ hình dạng và hình ảnh. Bằng cách tái sử dụng một thể hiện `Graphics2D` duy nhất, bạn giảm thiểu chi phí cấp phát đối tượng và cải thiện hiệu năng khi xử lý hàng chục mã vạch.

```java
ArrayList<BufferedImage> images = new ArrayList<>();
for (Object key : collection.keySet()) {
    BarcodeGenerator bb = new BarcodeGenerator((BaseEncodeType) collection.get(key));
    bb.setCodeText((String) key);
    images.add(bb.generateBarCodeImage());
}
```

## Bước 5: lưu kết quả

Cuối cùng, hình ảnh hợp thành được ghi ra đĩa bằng `ImageIO.write`, sử dụng định dạng bạn đã chỉ định (PNG, JPEG, BMP hoặc TIFF). `ImageIO.write` ghi một `BufferedImage` vào tệp với định dạng đã chọn. Đường dẫn tệp là tương đối so với thư mục tài nguyên đã định nghĩa trước, giúp bạn dễ dàng tìm thấy kết quả từ môi trường phát triển.

```java
int maxWidth = 0;
int sumHeight = 0;
for (BufferedImage bmp : images) {
    sumHeight += bmp.getHeight();
    if (maxWidth < bmp.getWidth())
        maxWidth = bmp.getWidth();
}

int offset = 10;
BufferedImage resultBitmap = new BufferedImage(maxWidth + offset * 2, sumHeight + offset * images.size(),
        BufferedImage.TYPE_INT_ARGB);
Graphics g = resultBitmap.getGraphics();
g.setColor(Color.white);
g.fillRect(0, 0, resultBitmap.getWidth(), resultBitmap.getHeight());

int yPosition = offset;
for (int i = 0; i < images.size(); ++i) {
    BufferedImage currentBitmap = images.get(i);
    g.drawImage(currentBitmap, offset, yPosition, null);
    yPosition += currentBitmap.getHeight() + offset;
}
```

## Các trường hợp sử dụng phổ biến cho việc tạo nhiều mã vạch

- **Packaging labels** – kết hợp mã sản phẩm, lô và mã vận chuyển trên một nhãn duy nhất để giảm chi phí in.  
- **Event tickets** – nhúng các định danh QR, Data Matrix và Code 128 cho các trạm quét khác nhau tại địa điểm.  
- **Inventory management** – hiển thị SKU, dữ liệu thẻ RFID và số sê-ri cùng nhau để kiểm kê nhanh và truy xuất nguồn gốc.  
- **Retail price tags** – hiển thị mã UPC bên cạnh mã QR liên kết tới chi tiết sản phẩm trực tuyến, tất cả trên một tờ in.

## Khắc phục sự cố & mẹo

- **Image size issues** – điều chỉnh biến `offset` để tăng hoặc giảm khoảng cách giữa các mã vạch.  
- **Unsupported symbology** – xác minh rằng phiên bản Aspose.BarCode của bạn hỗ trợ loại mã vạch mong muốn; các bản phát hành mới hơn bổ sung các mã 2‑D bổ sung.  
- **Performance** – tái sử dụng một đối tượng `Graphics2D` duy nhất khi tạo nhiều hình ảnh trong vòng lặp để giảm chi phí cấp phát đối tượng.  
- **Memory consumption** – đối với các lô lớn, cân nhắc ghi mỗi mã vạch vào tệp tạm thời và hợp thành bằng các API streaming để tránh giữ tất cả các đối tượng `BufferedImage` trong bộ nhớ cùng lúc.

## Câu hỏi thường gặp

**Q: Tôi có thể tùy chỉnh giao diện của từng mã vạch trong hình ảnh được tạo không?**  
A: Có. Sử dụng các thuộc tính của `BarcodeGenerator` như `setBarColor`, `setBackgroundColor`, và `setXDimension` để định dạng mỗi mã vạch một cách độc lập trước khi thêm vào canvas.

**Q: Aspose.BarCode có tương thích với các ký hiệu mã vạch khác nhau không?**  
A: Hoàn toàn. Thư viện hỗ trợ hơn 50 ký hiệu, bao gồm CODE_39, DATA_MATRIX, QR, CODE_128, EAN_13 và AZTEC, như đã minh họa trong hướng dẫn này.

**Q: Làm thế nào tôi tích hợp Aspose.BarCode vào dự án Java của mình?**  
A: Tải JAR từ trang tải xuống thư viện Aspose.BarCode for Java, thêm nó vào classpath của dự án, và nhập các không gian tên cần thiết như đã trình bày trong phần “Nhập không gian tên”.

**Q: Tôi có thể sử dụng Aspose.BarCode cho các ứng dụng thương mại không?**  
A: Có. Mua giấy phép từ trang mua giấy phép Aspose.BarCode để loại bỏ các hạn chế của bản dùng thử và nhận hỗ trợ đầy đủ cho sản xuất.

**Q: Có các tùy chọn dùng thử cho Aspose.BarCode không?**  
A: Chắc chắn. Giấy phép dùng thử miễn phí có sẵn từ trang tải xuống dùng thử Aspose.BarCode, cung cấp quyền truy cập đầy đủ API để đánh giá.

**Q: Làm thế nào tôi tạo mã QR độ phân giải cao để in?**  
A: Đặt thuộc tính `setResolutionDpi` trên `BarcodeGenerator` trước khi gọi `generateBarCodeImage()`, sau đó lưu kết quả ở định dạng không mất dữ liệu như PNG.

**Q: Tôi nên làm gì nếu hình ảnh kết hợp bị cắt ngắn?**  
A: Kiểm tra rằng các phép tính `offset` và kích thước canvas đã tính đúng tất cả chiều cao của mã vạch; tăng chiều cao canvas hoặc giảm kích thước từng mã vạch sẽ giải quyết hầu hết các vấn đề cắt ngắn.

## Bài viết liên quan

- [Cách tạo hình ảnh mã vạch Java – Thêm viền với Aspose](/barcode/java/image-manipulation/adding-borders-barcode-image/)
- [Cách tạo mã vạch Java: Lưu vào Stream với Aspose.BarCode](/barcode/java/advanced-settings-and-optimization/saving-barcode-image-streams/)
- [Cách tạo mã vạch Java và in mã vạch với Aspose](/barcode/java/barcode-rendering-techniques/rendering-barcode-printer/)

**Cập nhật lần cuối:** 2026-12-19  
**Được kiểm tra với:** Aspose.BarCode for Java 24.11  
**Tác giả:** Aspose

```java
File outputfile = new File(dataDir + "output.png");
ImageIO.write(resultBitmap, "png", outputfile);
```

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}