---
category: general
date: 2026-12-22
description: Tìm hiểu cách lưu mã vạch và cách đặt kích thước khi tạo mã vạch Planet
  bằng một trình tạo Python đơn giản.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save barcode
- how to set dimensions
- create planet barcode
- barcode generator usage
language: vi
lastmod: 2026-12-22
og_description: 'Cách lưu mã vạch nhanh chóng: hướng dẫn này cho bạn biết cách thiết
  lập kích thước và tạo mã vạch Planet bằng Python.'
og_image_alt: Screenshot showing a saved Planet barcode PNG created by the tutorial
og_title: Cách lưu mã vạch và đặt kích thước bằng trình tạo Planet
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  headline: How to save barcode and set dimensions using Planet generator
  type: TechArticle
- description: Learn how to save barcode and how to set dimensions when creating a
    Planet barcode with a simple Python generator.
  name: How to save barcode and set dimensions using Planet generator
  steps:
  - name: Expected output
    text: Running the script creates a file named `PostalPlanetAutoHeight.png` inside
      `YOUR_DIRECTORY`. Opening the image shows a clean Planet barcode that encodes
      `123456`, with each module 4 px wide and the height automatically calculated.
  - name: Changing the image format
    text: 'If your workflow requires JPEG for web delivery, modify the `save` call:'
  - name: Adding a border or background color
    text: 'The generator’s `parameters` object offers many visual tweaks:'
  - name: Handling errors gracefully
    text: 'When writing production‑grade code, wrap the save operation in a try‑except
      block to catch I/O errors:'
  - name: Next steps
    text: '* Explore other `EncodeTypes` to generate QR codes or Code128 barcodes.
      * Experiment with `generator.parameters` to customize colors, margins, and text
      captions. * Integrate the generator into a Flask or Django web service for on‑demand
      barcode creation.'
  type: HowTo
tags:
- barcode
- Python
- Aspose
title: Cách lưu mã vạch và đặt kích thước bằng trình tạo Planet
url: /vi/python-java/general/how-to-save-barcode-and-set-dimensions-using-planet-generato/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách lưu mã vạch và thiết lập kích thước bằng trình tạo Planet

**How to save barcode** là một nhiệm vụ phổ biến mỗi khi bạn tạo mã vạch một cách lập trình. Trong hướng dẫn này, bạn sẽ học **cách thiết lập kích thước** và **tạo hình ảnh mã vạch Planet** bằng Aspose.BarCode Python API, sau đó lưu chúng dưới dạng tệp PNG trên đĩa.

Bạn sẽ đi qua từng bước — từ cài đặt SDK đến tùy chỉnh X‑dimension và cuối cùng là lưu ảnh. Khi kết thúc, bạn sẽ có một script hoàn chỉnh, có thể chạy được và có thể đưa vào bất kỳ dự án Python nào. Không cần tài liệu bên ngoài; hướng dẫn này tự chứa và hoạt động với Aspose.BarCode 22.9 (phiên bản mới nhất tại thời điểm viết).

## Yêu cầu trước

* Python 3.8 hoặc mới hơn đã được cài đặt.  
* Giấy phép Aspose.BarCode cho Python hợp lệ (hoặc bạn có thể sử dụng khóa dùng thử 30 ngày).  
* Kiến thức cơ bản về import trong Python và lập trình hướng đối tượng.

Nếu bạn cần cài đặt SDK, chạy:

```bash
pip install aspose-barcode
```

> **Mẹo chuyên nghiệp:** Sử dụng môi trường ảo (`python -m venv .venv`) để cô lập các phụ thuộc.

## Bước 1: Nhập thư viện và khởi tạo trình tạo mã vạch Planet

Điều đầu tiên bạn làm khi muốn **tạo mã vạch Planet** là tạo một đối tượng `BarcodeGenerator`. Hàm khởi tạo nhận hai đối số: loại mã vạch (`EncodeTypes.Planet`) và dữ liệu bạn muốn mã hoá.

```python
# Step 1: Create a Planet barcode generator with the data to encode
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

# The string "123456" is the payload that will be encoded in the Planet symbol
generator = BarcodeGenerator(EncodeTypes.Planet, "123456")
```

*Lý do quan trọng:* `BarcodeGenerator` là đối tượng cốt lõi chứa tất cả các cài đặt mã vạch. Bằng cách chỉ định `EncodeTypes.Planet` bạn thông báo cho thư viện sử dụng ký hiệu Planet, phù hợp cho các ứng dụng bưu chính.

## Bước 2: Cách thiết lập kích thước – điều chỉnh X‑dimension (độ rộng mô-đun)

Mã vạch Planet tự động tính chiều cao dựa trên X‑dimension. Đặt X‑dimension thành một giá trị pixel cụ thể cho phép bạn kiểm soát kích thước tổng thể mà không cần tính toán chiều cao thủ công.

```python
# Step 2: Set the X‑dimension (module width) to 4 pixels for automatic height scaling
generator.parameters.barcode.x_dimension.pixels = 4
```

*Giải thích:*  
* `generator.parameters.barcode.x_dimension` là một nhóm thuộc tính kiểm soát độ rộng của một mô-đun mã vạch đơn lẻ.  
* Gán giá trị `4` pixel có nghĩa mỗi thanh (hoặc khoảng trống) sẽ rộng 4 px. Thư viện sau đó sẽ tỷ lệ chiều cao của mã vạch một cách tỷ lệ, duy trì tỷ lệ khung hình đúng cho các ký hiệu Planet.

> **Câu hỏi thường gặp:** *Nếu tôi cần một mã vạch lớn hơn thì sao?*  
> Tăng giá trị pixel (ví dụ, `8` hoặc `12`). Chiều cao sẽ tự động điều chỉnh, vì vậy bạn không cần logic chiều cao riêng.

## Bước 3: Cách lưu mã vạch – lưu ảnh dưới dạng PNG

Bây giờ trình tạo đã được cấu hình, bạn có thể **lưu mã vạch** vào một tệp. Phương thức `save` nhận một đường dẫn tệp và một enum định dạng ảnh.

```python
# Step 3: Save the barcode as a PNG image
output_path = "YOUR_DIRECTORY/PostalPlanetAutoHeight.png"
generator.save(output_path, BarCodeImageFormat.Png)
print(f"Barcode saved to {output_path}")
```

*Lý do bạn muốn làm điều này:* PNG cung cấp nén không mất dữ liệu, làm cho mã vạch sắc nét cho việc in ấn hoặc hiển thị trên web. Nếu bạn cần định dạng khác (JPEG, BMP, TIFF), thay `BarCodeImageFormat.Png` bằng giá trị enum phù hợp.

### Kết quả mong đợi

Chạy script sẽ tạo một tệp có tên `PostalPlanetAutoHeight.png` trong thư mục `YOUR_DIRECTORY`. Mở ảnh sẽ hiển thị một mã vạch Planet sạch sẽ, mã hoá `123456`, với mỗi mô-đun rộng 4 px và chiều cao được tính tự động.

## Ví dụ đầy đủ, có thể chạy được

Dưới đây là chương trình hoàn chỉnh mà bạn có thể sao chép‑dán vào một tệp có tên `generate_planet_barcode.py` và thực thi:

```python
# generate_planet_barcode.py
# -------------------------------------------------
# Complete example: create, configure, and save a Planet barcode
# -------------------------------------------------

from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat
import os

def main():
    # Ensure the output directory exists
    output_dir = "output"
    os.makedirs(output_dir, exist_ok=True)

    # 1️⃣ Create the generator with the payload
    generator = BarcodeGenerator(EncodeTypes.Planet, "123456")

    # 2️⃣ Set the X‑dimension to control size (4 px = moderate size)
    generator.parameters.barcode.x_dimension.pixels = 4

    # 3️⃣ Save as PNG
    output_file = os.path.join(output_dir, "PostalPlanetAutoHeight.png")
    generator.save(output_file, BarCodeImageFormat.Png)

    print(f"✅ Barcode saved successfully: {output_file}")

if __name__ == "__main__":
    main()
```

Chạy `python generate_planet_barcode.py` sẽ in:

```
✅ Barcode saved successfully: output/PostalPlanetAutoHeight.png
```

Hình ảnh bây giờ có thể được sử dụng trong nhãn thư, phần mềm logistics, hoặc bất kỳ hệ thống nào chấp nhận mã vạch Planet.

## Sử dụng nâng cao (tùy chọn)

### Thay đổi định dạng ảnh

Nếu quy trình làm việc của bạn yêu cầu JPEG cho việc truyền tải trên web, hãy sửa đổi lời gọi `save`:

```python
generator.save(output_file.replace(".png", ".jpg"), BarCodeImageFormat.Jpeg)
```

### Thêm viền hoặc màu nền

Đối tượng `parameters` của trình tạo cung cấp nhiều tùy chỉnh về hình ảnh:

```python
# Add a light gray background
generator.parameters.barcode.back_color = (220, 220, 220)  # RGB tuple

# Add a thin black border
generator.parameters.barcode.border_width = 1
generator.parameters.barcode.border_color = (0, 0, 0)
```

Các cài đặt này hữu ích khi mã vạch phải được hiển thị trên các biểu mẫu có màu.

### Xử lý lỗi một cách nhẹ nhàng

Khi viết mã cấp sản xuất, hãy bao quanh thao tác lưu trong một khối try‑except để bắt các lỗi I/O:

```python
try:
    generator.save(output_path, BarCodeImageFormat.Png)
except Exception as e:
    print(f"❌ Failed to save barcode: {e}")
```

## Câu hỏi thường gặp

| Question | Answer |
|----------|--------|
| **Có cần phải chỉ định chiều cao thủ công không?** | Không. Đối với mã vạch Planet, chiều cao được suy ra từ X‑dimension, vì vậy chỉ cần đặt `x_dimension.pixels` là đủ. |
| **Tôi có thể mã hoá chuỗi dài hơn không?** | Ký hiệu Planet hỗ trợ tối đa 12 ký tự số. Vượt quá giới hạn sẽ gây ra `ArgumentException`. |
| **PNG được tạo có phù hợp cho máy in không?** | Có. PNG không mất dữ liệu, và độ phân giải được xác định bởi X‑dimension. Tăng giá trị pixel để có đầu ra DPI cao hơn. |
| **Tôi có thể tạo những loại mã vạch nào khác?** | Lớp `BarcodeGenerator` tương tự hỗ trợ QR, Code128, DataMatrix và nhiều loại khác — chỉ cần thay đổi `EncodeTypes.Planet` thành một giá trị enum khác. |

## Kết luận

Bạn giờ đã biết **cách lưu mã vạch** dưới dạng hình ảnh, **cách thiết lập kích thước**, và **cách tạo ký hiệu Planet** bằng thư viện Aspose.BarCode Python. Script hoàn chỉnh minh họa **cách sử dụng trình tạo mã vạch** từ đầu đến cuối, và bạn có thể mở rộng nó sang các định dạng, màu sắc hoặc kịch bản xử lý lỗi khác tùy nhu cầu.

### Các bước tiếp theo

* Khám phá các `EncodeTypes` khác để tạo mã QR hoặc mã Code128.  
* Thử nghiệm với `generator.parameters` để tùy chỉnh màu sắc, lề và chú thích văn bản.  
* Tích hợp trình tạo vào dịch vụ web Flask hoặc Django để tạo mã vạch theo yêu cầu.

Chúc bạn lập trình vui vẻ, và tận hưởng những mã vạch sắc nét, có thể in được mà bạn có thể tạo ngay chỉ với vài dòng Python!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã đầy đủ hoạt động với các giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách lưu PNG từ ví dụ trình tạo mã vạch trong Python](/barcode/english/python-java/general/how-to-save-png-from-a-barcode-generator-example-in-python/)
- [Cách tạo PNG mã vạch planet với Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [Cách tạo mã vạch có văn bản sử dụng định dạng Planet trong Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}