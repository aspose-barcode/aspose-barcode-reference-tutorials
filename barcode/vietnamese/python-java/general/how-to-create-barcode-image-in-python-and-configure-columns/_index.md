---
category: general
date: 2026-12-30
description: Tạo nhanh hình ảnh mã vạch trong Python—tạo mã Databar Expanded Stacked
  với các cột tùy chỉnh, thêm văn bản và học cách lưu mã vạch dưới dạng PNG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create barcode image
- generate barcode with text
- how to configure columns
- barcode generator python
- how to save barcode
language: vi
lastmod: 2026-12-30
og_description: Tạo hình ảnh mã vạch trong Python với hướng dẫn này. Học cách tạo
  mã vạch có văn bản, cấu hình các cột và lưu mã vạch dưới dạng PNG.
og_image_alt: Python‑generated Databar Expanded Stacked barcode with 4 columns saved
  as PNG
og_title: Tạo hình ảnh mã vạch trong Python – hướng dẫn từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Create barcode image in Python quickly—generate a Databar Expanded
    Stacked barcode with custom columns, add text, and learn how to save barcode as
    PNG.
  headline: How to create barcode image in Python and configure columns
  type: TechArticle
tags:
- barcode
- python
- image-generation
title: Cách tạo hình ảnh mã vạch trong Python và cấu hình các cột
url: /vi/python-java/general/how-to-create-barcode-image-in-python-and-configure-columns/
---

# Cách tạo ảnh mã vạch trong Python và cấu hình cột

Nếu bạn cần **tạo ảnh mã vạch** từ mã Python, hướng dẫn này sẽ chỉ cho bạn cách thực hiện. Chúng ta sẽ tạo một mã Databar Expanded Stacked có chứa văn bản tùy chỉnh, cấu hình số cột, và sau đó lưu kết quả dưới dạng file PNG.  

Nhiều nhà phát triển thắc mắc cách **tạo mã vạch có văn bản** đồng thời kiểm soát các chi tiết bố cục như số cột. Bài tutorial này trả lời câu hỏi đó và cung cấp một ví dụ sẵn sàng chạy.

Bạn sẽ đi qua từng bước, từ cài đặt thư viện cần thiết đến tùy chỉnh các tham số mã vạch và cuối cùng ghi ảnh ra đĩa. Không cần tài liệu bên ngoài—chỉ cần sao chép mã, chạy nó, và bạn sẽ có một ảnh mã vạch có thể nhúng vào báo cáo, nhãn, hoặc trang web.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

* Python 3.8+ đã được cài đặt.
* Truy cập vào gói `python-barcode` hoặc bất kỳ SDK mã vạch nào cung cấp lớp `BarcodeGenerator` (ví dụ sử dụng API kiểu `aspose.barcode` giả định, nhưng các khái niệm áp dụng cho hầu hết các thư viện).
* Quyền ghi vào thư mục mà bạn dự định lưu ảnh.

Nếu bạn chưa cài thư viện, chạy:

```bash
pip install aspose-barcode
```

> **Mẹo chuyên nghiệp:** Sử dụng môi trường ảo (`python -m venv venv`) để cô lập các phụ thuộc.

## Bước 1: Nhập các lớp mã vạch và tạo bộ tạo

Điều đầu tiên bạn phải làm để **tạo ảnh mã vạch** là khởi tạo một đối tượng generator với loại symbology mong muốn và văn bản bạn muốn mã hoá.

```python
# Step 1: Import required classes
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# Initialize the generator for Databar Expanded Stacked with custom text
generator = BarcodeGenerator(
    EncodeTypes.DatabarExpandedStacked,      # symbology
    "Databar Expanded Stacked long"         # text to encode
)
```

*Tại sao bước này quan trọng*: `BarcodeGenerator` kết nối loại mã vạch (`EncodeTypes.DatabarExpandedStacked`) và văn bản có thể đọc được bởi con người. Nếu bỏ qua đối số văn bản, ảnh được tạo sẽ rỗng hoặc chứa dữ liệu mặc định, làm mất mục đích của **việc tạo mã vạch có văn bản**.

## Bước 2: Cách cấu hình cột cho mã vạch

Mặc định, định dạng Databar Expanded Stacked sử dụng một cột. Để điều chỉnh mật độ hiển thị, bạn có thể đặt thuộc tính `columns` trên nhóm tham số `data_bar`.

```python
# Step 2: Configure the barcode to use 4 columns
generator.parameters.barcode.data_bar.columns = 4
```

### Hiểu về cài đặt cột

* **Chức năng:** Tăng số cột sẽ phân phối dữ liệu đã mã hoá qua nhiều lát dọc hơn, làm mã vạch rộng hơn nhưng dễ đọc hơn cho máy quét khi in ở kích thước lớn.
* **Khi nào nên dùng:** Nếu nhãn của bạn có không gian ngang đủ rộng hoặc bạn cần độ tin cậy quét cao hơn, việc cấu hình cột là khuyến nghị.
* **Trường hợp đặc biệt:** Đặt `columns` thành giá trị ngoài phạm vi cho phép (thông thường 1‑4) sẽ gây ra ngoại lệ. Luôn kiểm tra giá trị nếu nó đến từ đầu vào của người dùng.

## Bước 3: Cách lưu mã vạch dưới dạng file ảnh

Khi generator đã được cấu hình đầy đủ, bạn có thể **lưu mã vạch** ra file PNG (hoặc bất kỳ định dạng hỗ trợ nào). Phương thức `save` nhận đường dẫn đích và kiểu định dạng ảnh.

```python
# Step 3: Save the generated barcode as a PNG image
output_path = "YOUR_DIRECTORY/DatabarExpandedCols4.png"
generator.save(output_path, BarCodeImageFormat.PNG)
print(f"Barcode image saved to {output_path}")
```

*Tại sao điều này quan trọng*: Hoạt động `save` ghi đại diện raster lên đĩa, cho phép bạn nhúng file vào PDF, trang HTML, hoặc in trực tiếp. Sử dụng `BarCodeImageFormat.PNG` đảm bảo nén không mất dữ liệu và tương thích rộng.

### Kết quả mong đợi

Chạy ba bước trên sẽ tạo ra một file có tên `DatabarExpandedCols4.png`. Mở file sẽ hiển thị một **ảnh mã vạch** giống như minh họa dưới đây:

![Databar Expanded Stacked barcode with 4 columns](databar_expanded_cols4.png){alt="Mã vạch Databar Expanded Stacked được tạo bằng Python với 4 cột, lưu dưới dạng PNG"}

Ảnh chứa văn bản đã mã hoá “Databar Expanded Stacked long” phía dưới các thanh, xác nhận rằng chúng ta đã **tạo mã vạch có văn bản** thành công.

## Ví dụ đầy đủ, có thể chạy ngay

Kết hợp mọi thứ lại, dưới đây là một script tự chứa mà bạn có thể sao chép‑dán vào `create_barcode.py` và thực thi:

```python
"""
Full example: create barcode image in Python,
configure columns, and save as PNG.
"""

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def create_databar_expanded_stacked(output_dir: str, filename: str = "DatabarExpandedCols4.png"):
    # Initialize generator with desired text
    generator = BarcodeGenerator(
        EncodeTypes.DatabarExpandedStacked,
        "Databar Expanded Stacked long"
    )

    # Configure to use 4 columns
    generator.parameters.barcode.data_bar.columns = 4

    # Build full output path
    output_path = f"{output_dir}/{filename}"

    # Save as PNG
    generator.save(output_path, BarCodeImageFormat.PNG)
    print(f"Barcode image saved to {output_path}")

if __name__ == "__main__":
    # Replace with your actual directory
    create_databar_expanded_stacked("YOUR_DIRECTORY")
```

Chạy script này sẽ tạo ra cùng một file PNG như đã mô tả ở trên. Bạn có thể thay đổi giá trị `columns`, enum `EncodeTypes`, hoặc chuỗi văn bản để phù hợp với nhu cầu của mình.

## Câu hỏi thường gặp và khắc phục sự cố

| Câu hỏi | Trả lời |
|----------|--------|
| **Tôi có thể tạo các loại mã vạch khác không?** | Có. Thay `EncodeTypes.DatabarExpandedStacked` bằng bất kỳ giá trị enum nào được hỗ trợ, chẳng hạn `EncodeTypes.Code128` hoặc `EncodeTypes.QR`. |
| **Nếu thư mục không tồn tại thì sao?** | Phương thức `save` sẽ ném `FileNotFoundError`. Hãy tạo thư mục trước (`os.makedirs(output_dir, exist_ok=True)`). |
| **Làm sao thay đổi định dạng ảnh?** | Truyền giá trị `BarCodeImageFormat` khác, ví dụ `BarCodeImageFormat.JPEG` hoặc `BarCodeImageFormat.BMP`. |
| **Có cách đặt độ phân giải ảnh không?** | Có. Điều chỉnh `generator.parameters.image.resolution` trước khi gọi `save`. |
| **Nếu tôi muốn nhúng mã vạch vào PDF thì sao?** | Đầu tiên tạo PNG, sau đó dùng thư viện PDF (như `reportlab`) để chèn ảnh. |

## Mẹo cho môi trường sản xuất

* **Xác thực đầu vào** – luôn làm sạch văn bản bạn truyền vào generator để tránh các cuộc tấn công injection nếu nguồn dữ liệu đến từ người dùng.
* **Lưu trữ ảnh đã tạo** – nếu cùng một mã vạch được yêu cầu nhiều lần, hãy lưu PNG và phục vụ từ đĩa hoặc CDN.
* **Xử lý hàng loạt** – gói logic tạo trong một vòng lặp để tạo nhiều mã vạch trong một lần chạy, tái sử dụng một đối tượng `BarcodeGenerator` duy nhất để tăng hiệu năng.

## Kết luận

Bây giờ bạn đã biết cách **tạo ảnh mã vạch** trong Python, **tạo mã vạch có văn bản**, **cấu hình cột**, và **lưu mã vạch** dưới dạng PNG. Bằng cách tuân theo quy trình ba bước—khởi tạo generator, điều chỉnh số cột, và ghi ảnh—bạn có thể nhúng mã vạch vào bất kỳ quy trình làm việc nào dựa trên Python, từ hệ thống quản lý tồn kho đến tự động tạo báo cáo.

Sẵn sàng khám phá thêm? Hãy thử tạo mã QR, điều chỉnh màu sắc, hoặc tích hợp đầu ra trực tiếp vào PDF bằng `reportlab`. Mỗi mở rộng này dựa trên những nền tảng đã được trình bày ở đây, giúp bạn học nhanh và hiệu quả.

Chúc lập trình vui vẻ!
## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên đều bao gồm mã nguồn đầy đủ hoạt động cùng các giải thích chi tiết từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to create barcode image in Python with Aspose.BarCode](/barcode/english/python-java/general/how-to-create-barcode-image-in-python-with-aspose-barcode/)
- [How to create QR barcode and export it as a PNG image](/barcode/english/python-java/general/how-to-create-qr-barcode-and-export-it-as-a-png-image/)
- [How to create postal barcode image with Python](/barcode/english/python-java/general/how-to-create-postal-barcode-image-with-python/)