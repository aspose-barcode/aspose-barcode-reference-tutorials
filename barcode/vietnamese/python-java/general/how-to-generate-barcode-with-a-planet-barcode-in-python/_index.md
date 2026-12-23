---
category: general
date: 2026-12-22
description: Tìm hiểu cách tạo mã vạch trong Python bằng ký hiệu Planet. Hướng dẫn
  từng bước này cũng chỉ cách tạo mã vạch Planet với các thanh trống.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to generate barcode
- create planet barcode
- Python barcode library
- Planet symbology
- empty bar barcode
- barcode image format PNG
language: vi
lastmod: 2026-12-22
og_description: Cách tạo mã vạch trong Python bằng ký hiệu Planet. Hãy làm theo hướng
  dẫn này để tạo mã vạch Planet với kích thước tùy chỉnh và các thanh trống.
og_image_alt: Python code generating a Planet barcode saved as PNG
og_title: Cách tạo mã vạch bằng mã Planet trong Python
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  headline: How to generate barcode with a Planet barcode in Python
  type: TechArticle
- description: Learn how to generate barcode in Python using the Planet symbology.
    This step‑by‑step guide also shows how to create planet barcode with empty bars.
  name: How to generate barcode with a Planet barcode in Python
  steps:
  - name: Install the Aspose.BarCode package
    text: '```bash pip install aspose-barcode ```'
  - name: Expected output
    text: Running the script creates a file similar to the one shown below (the image
      is a placeholder for illustration purposes).
  - name: Adjusting image size and background color
    text: '```python barcode_generator.parameters.image.width = 300 # width in pixels
      barcode_generator.parameters.image.height = 150 # height in pixels barcode_generator.parameters.image.background_color
      = System.Drawing.Color.LightGray ```'
  - name: Changing the foreground color
    text: '```python barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
      ```'
  - name: Exporting to other formats
    text: '```python barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
      barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF) ```'
  - name: Handling non‑numeric data
    text: Planet barcodes only accept up to six numeric characters. Attempting to
      encode `"ABC123"` raises an `ArgumentException`. Validate your input before
      calling `generate_planet_barcode`.
  type: HowTo
tags:
- barcode
- Python
- Aspose.BarCode
- image generation
title: Cách tạo mã vạch bằng mã Planet trong Python
url: /vi/python-java/general/how-to-generate-barcode-with-a-planet-barcode-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo mã vạch Planet trong Python

Nếu bạn muốn biết **cách tạo mã vạch** trong Python, hướng dẫn này sẽ dẫn bạn qua toàn bộ quy trình. Chúng tôi cũng sẽ chỉ cho bạn cách **tạo mã vạch planet** với kích thước tùy chỉnh và các thanh trống, sau đó lưu kết quả dưới dạng ảnh PNG.

Việc tạo mã vạch bằng chương trình loại bỏ bước thủ công sử dụng trình chỉnh sửa đồ họa và đảm bảo mỗi lần quét đều nhất quán. Khi kết thúc tutorial này, bạn sẽ có thể:

* Cài đặt thư viện cần thiết.
* Khởi tạo bộ tạo mã vạch Planet với dữ liệu của riêng bạn.
* Điều chỉnh kích thước X‑dimension để có chi tiết mịn hơn.
* Kết xuất mã vạch với các thanh trống (không được tô đầy).
* Lưu ảnh vào đĩa và kiểm tra kết quả.

Ví dụ sử dụng thư viện **Aspose.BarCode for Python via .NET**, hỗ trợ hơn 150 loại mã vạch, bao gồm cả định dạng Planet hiếm gặp.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

| Yêu cầu | Lý do |
|-------------|--------|
| Python 3.9 hoặc mới hơn | Thư viện nhắm tới .NET 6+, được mở rộng cho Python thông qua `pythonnet`. |
| `pip` (trình quản lý gói Python) | Để cài đặt gói Aspose.BarCode. |
| Thư mục có quyền ghi cho ảnh đầu ra | Script sẽ lưu file PNG vào vị trí này. |

### Cài đặt gói Aspose.BarCode

```bash
pip install aspose-barcode
```

Nếu bạn gặp `ImportError` liên quan đến .NET runtime bị thiếu, hãy cài đặt .NET 6 SDK mới nhất từ trang của Microsoft và đảm bảo `dotnet` có trong PATH của bạn.

## Cách tạo mã vạch – ví dụ Python hoàn chỉnh

Script dưới đây là một ví dụ tự chứa, có thể chạy ngay, **tạo một mã vạch Planet**, cấu hình các thanh trống, và ghi ảnh dưới tên `PlanetEmptyBars.png`.

```python
# barcode_planet_example.py
import os
from aspose.barcode import BarcodeGenerator, EncodeTypes, BarCodeImageFormat

def generate_planet_barcode(data: str, output_path: str, x_pixels: int = 4, filled: bool = False):
    """
    Generates a Planet barcode with the given data.

    Args:
        data: The string to encode (Planet supports numeric data up to 6 digits).
        output_path: Full file path where the PNG image will be saved.
        x_pixels: Width of a single module (X‑dimension) in pixels. Default is 4 for finer detail.
        filled: When False the bars are rendered empty (unfilled). When True they are solid.
    """
    # Step 1: Create a Planet barcode generator with the desired data
    barcode_generator = BarcodeGenerator(EncodeTypes.PLANET, data)

    # Step 2: Set the module (X) dimension to the requested pixel size
    barcode_generator.parameters.barcode.x_dimension.pixels = x_pixels

    # Step 3: Configure the barcode to render empty (unfilled) bars
    barcode_generator.parameters.barcode.filled_bars = filled

    # Ensure the output directory exists
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Step 4: Save the generated barcode as a PNG image
    barcode_generator.save(output_path, BarCodeImageFormat.PNG)

    print(f"Barcode saved to {output_path}")

if __name__ == "__main__":
    # Example usage – change the values as needed
    data_to_encode = "123456"                     # Planet accepts up to 6 numeric characters
    output_file = "output/PlanetEmptyBars.png"   # Adjust the directory to your preference

    generate_planet_barcode(
        data=data_to_encode,
        output_path=output_file,
        x_pixels=4,        # finer detail than the default 2‑pixel module
        filled=False      # render empty bars (the core of this tutorial)
    )
```

**Lý do mỗi bước quan trọng**

1. **Tạo bộ tạo** – Lớp `BarcodeGenerator` là điểm vào cho bất kỳ loại mã vạch nào. Bằng cách truyền `EncodeTypes.PLANET` bạn thông báo cho thư viện sử dụng ký hiệu Planet, thích hợp cho dịch vụ bưu chính ở một số quốc gia.
2. **Đặt X‑dimension** – Thuộc tính `x_dimension.pixels` điều khiển độ rộng của một mô-đun đơn lẻ. Giá trị `4` tạo ra mã vạch độ phân giải cao hơn, vẫn có thể quét được đồng thời cung cấp chi tiết hình ảnh tốt hơn.
3. **Kết xuất thanh trống** – Đặt `filled_bars` thành `False` yêu cầu trình kết xuất chỉ vẽ viền của các thanh. Điều này hữu ích khi bạn cần một giao diện “rỗng” cho mục đích thương hiệu hoặc thiết kế.
4. **Lưu dưới dạng PNG** – `BarCodeImageFormat.PNG` tạo ra ảnh không mất dữ liệu, giữ nguyên các cạnh sắc nét cần thiết cho việc quét đáng tin cậy.

### Kết quả mong đợi

Chạy script sẽ tạo một tệp tương tự như hình dưới đây (hình chỉ mang tính minh hoạ).

![Mã vạch Planet với các thanh trống được tạo bằng Python](/images/planet-empty-bars.png){: .align-center alt="Mã Python tạo mã vạch Planet và lưu dưới dạng PNG"}

Mở `output/PlanetEmptyBars.png` bằng bất kỳ trình xem ảnh nào; bạn sẽ thấy một mẫu hình chữ nhật của các thanh không được tô đầy, đại diện cho chuỗi số `123456`. Quét ảnh này bằng trình đọc mã vạch hỗ trợ Planet sẽ trả về dữ liệu gốc.

## Các bước tạo mã vạch planet với tùy chọn tùy chỉnh

Nếu bạn muốn tinh chỉnh mã vạch hơn nữa, API Aspose.BarCode cung cấp nhiều tham số bổ sung. Dưới đây là một số biến thể phổ biến mà bạn có thể gặp khi **tạo ảnh mã vạch planet**.

### Điều chỉnh kích thước ảnh và màu nền

```python
barcode_generator.parameters.image.width = 300   # width in pixels
barcode_generator.parameters.image.height = 150  # height in pixels
barcode_generator.parameters.image.background_color = System.Drawing.Color.LightGray
```

### Thay đổi màu nền (foreground)

```python
barcode_generator.parameters.barcode.bar_color = System.Drawing.Color.DarkBlue
```

### Xuất ra các định dạng khác

```python
barcode_generator.save("PlanetBarcode.jpg", BarCodeImageFormat.JPEG)
barcode_generator.save("PlanetBarcode.tif", BarCodeImageFormat.TIFF)
```

### Xử lý dữ liệu không phải số

Mã vạch Planet chỉ chấp nhận tối đa sáu ký tự số. Cố gắng mã hoá `"ABC123"` sẽ gây ra `ArgumentException`. Hãy xác thực đầu vào của bạn trước khi gọi `generate_planet_barcode`.

```python
if not data.isdigit() or len(data) > 6:
    raise ValueError("Planet barcode requires 1‑6 numeric characters.")
```

## Những lỗi thường gặp và mẹo chuyên nghiệp

| Lỗi | Cách tránh |
|---------|-----------------|
| **Thiếu .NET runtime** | Cài đặt .NET 6 SDK mới nhất và xác minh `dotnet --info` chạy mà không có lỗi. |
| **Độ dài dữ liệu không đúng** | Mã vạch Planet chấp nhận tối đa sáu chữ số; hãy cắt ngắn hoặc bổ sung chuỗi theo nhu cầu. |
| **Lỗi quyền truy cập tệp** | Đảm bảo thư mục ghi tồn tại và bạn có quyền ghi. Sử dụng `os.makedirs(..., exist_ok=True)` như trong ví dụ. |
| **Kích thước ảnh không mong muốn** | Kích thước ảnh mặc định có thể quá nhỏ để in; hãy đặt rõ `image.width` và `image.height`. |
| **Nhầm lẫn cờ `filled_bars`** | `True` vẽ thanh đầy; `False` vẽ chỉ viền. Kiểm tra lại cờ để đạt phong cách hình ảnh mong muốn. |

**Mẹo chuyên nghiệp:** Khi tạo nhiều mã vạch trong một lô, hãy tái sử dụng một đối tượng `BarcodeGenerator` duy nhất và chỉ cập nhật thuộc tính `code_text`. Điều này giảm chi phí tạo đối tượng và tăng tốc xử lý.

## Xác minh mã vạch hoạt động

Sau khi lưu PNG, bạn có thể dùng bất kỳ ứng dụng quét mã vạch miễn phí nào (ví dụ ZXing Companion) để xác nhận dữ liệu:

1. Mở ứng dụng quét trên thiết bị di động của bạn.
2. Đưa camera vào hướng `PlanetEmptyBars.png` hiển thị trên màn hình máy tính.
3. Ứng dụng sẽ hiển thị `123456` (hoặc dữ liệu bạn đã mã hoá).

Nếu trình quét báo lỗi, hãy kiểm tra:

* Ảnh không bị nén (sử dụng PNG để giữ chất lượng không mất dữ liệu).
* X‑dimension không được đặt quá thấp (giá trị < 2 pixel có thể không đọc được).
* Dữ liệu mã vạch tuân thủ quy tắc chỉ số số của Planet.

## Kết luận

Trong tutorial này, bạn đã học **cách tạo mã vạch** trong Python và, cụ thể, **cách tạo mã vạch planet** với các thanh trống, kích thước mô-đun tùy chỉnh và xuất ra PNG. Ví dụ đầy đủ, có thể chạy ngay đã minh họa mọi bước cần thiết—from cài đặt gói Aspose.BarCode tới việc xác minh ảnh cuối cùng.

Bây giờ bạn có thể mở rộng nền tảng này để:

* Tạo các ký hiệu khác (QR, Code128, DataMatrix) bằng cách thay `EncodeTypes.PLANET`.
* Tích hợp việc tạo mã vạch vào dịch vụ web hoặc quy trình xử lý hàng loạt.
* Tùy chỉnh màu sắc, kích thước và định dạng ảnh để phù hợp với hướng dẫn thương hiệu của bạn.

Chúc lập trình vui vẻ, và mong mọi lần quét của bạn luôn chính xác!

## Bạn nên học gì tiếp theo?

Các tutorial sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm mã mẫu đầy đủ với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [How to create planet barcode PNG with Python](/barcode/english/python-java/general/how-to-create-planet-barcode-png-with-python/)
- [How to create barcode with text using the Planet format in Python](/barcode/english/python-java/general/how-to-create-barcode-with-text-using-the-planet-format-in-p/)
- [How to create planet barcode with filled and empty bars](/barcode/english/python-java/general/how-to-create-planet-barcode-with-filled-and-empty-bars/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}