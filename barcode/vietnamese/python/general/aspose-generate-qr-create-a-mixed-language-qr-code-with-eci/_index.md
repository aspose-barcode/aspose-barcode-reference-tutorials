---
category: general
date: 2026-12-03
description: Aspose tạo mã QR có hỗ trợ ECI trong Python – tìm hiểu cách thêm ECI
  và tạo mã vạch QR từ chuỗi chứa văn bản đa ngôn ngữ.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- aspose generate qr
- how to add eci
- qr barcode from string
- qr code with eci
- mixed language qr
language: vi
lastmod: 2026-12-03
og_description: Aspose tạo mã QR với ECI trong Python. Hướng dẫn này cho thấy cách
  thêm ECI, tạo mã vạch QR từ chuỗi và xử lý dữ liệu đa ngôn ngữ.
og_image_alt: QR code generated with Aspose showing mixed language text and ECI
og_title: Aspose tạo QR – QR hỗn hợp ngôn ngữ với ECI trong Python
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Aspose generate QR code with ECI support in Python – learn how to add
    ECI and build a QR barcode from string containing mixed language text.
  headline: 'Aspose generate QR: create a mixed‑language QR code with ECI in Python'
  type: TechArticle
tags:
- Aspose
- QR code
- Python
- Barcode generation
title: 'Aspose tạo QR: tạo mã QR đa ngôn ngữ với ECI trong Python'
url: /vi/python/general/aspose-generate-qr-create-a-mixed-language-qr-code-with-eci/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose generate QR: tạo mã QR đa ngôn ngữ với ECI trong Python

Nếu bạn cần **aspose generate qr** hình ảnh chứa hơn một ngôn ngữ, hướng dẫn này sẽ chỉ cho bạn cách thực hiện chỉ trong vài dòng Python. Bạn sẽ học cách thêm các đoạn ECI (Extended Channel Identifier), kết hợp văn bản thường và đã mã hoá, và cuối cùng tạo một mã vạch QR từ chuỗi hiển thị cả ký tự tiếng Anh và tiếng Nga.

Việc tạo mã QR với dữ liệu đa ngôn ngữ là yêu cầu phổ biến cho nhãn vận chuyển quốc tế, tài liệu marketing đa ngôn ngữ, hoặc bất kỳ ứng dụng nào cần nhúng văn bản Unicode trong một ký hiệu duy nhất. Khi kết thúc tutorial này, bạn sẽ có một script hoạt động đầy đủ tạo mã QR có hỗ trợ ECI, và bạn sẽ hiểu tại sao mỗi bước đều quan trọng.

## Prerequisites

Trước khi bắt đầu, hãy chắc chắn rằng bạn có:

- Python 3.8 hoặc mới hơn đã được cài đặt.
- Giấy phép **Aspose.BarCode for Python via .NET** đang hoạt động (bản đánh giá miễn phí đủ cho việc học).
- `pip install aspose.barcode` đã được thực thi trong môi trường ảo của bạn.
- Kiến thức cơ bản về tiêu chuẩn mã QR (không bắt buộc nhưng hữu ích).

> **Pro tip:** Giữ phiên bản Aspose luôn cập nhật; bản phát hành mới nhất (tính đến tháng 12 2026) đã bao gồm các bản sửa lỗi cho việc xử lý ECI.

## Step 1: Import the required Aspose namespaces

Điều đầu tiên bạn làm khi **aspose generate qr** là nhập các lớp tạo mã vạch. Chỉ nhập những gì cần thiết giúp script nhẹ hơn.

```python
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder
```

- `aspose.barcode` cung cấp lớp `BarcodeGenerator` thực hiện việc render ký hiệu.
- `ExtCodetextBuilder` cho phép bạn xây dựng các đoạn **qr code with eci**, điều này là thiết yếu cho dữ liệu đa ngôn ngữ.

## Step 2: Build the extended codetext

Một **qr barcode from string** có thể chứa văn bản thường, văn bản đã mã hoá ECI, hoặc kết hợp cả hai. `ExtCodetextBuilder` trừu tượng hoá cú pháp cấp thấp mà tiêu chuẩn QR yêu cầu.

```python
# Create a builder instance
builder = ExtCodetextBuilder()

# Add a plain (un‑encoded) segment – the basic English data
builder.add_plain_codetext("HELLO")

# Add an ECI segment for UTF‑8 (ECI value 26) and the Russian greeting
builder.add_eci_codetext(26, " – Привет")
```

### Why use `add_eci_codetext`?

Bước **how to add eci** rất quan trọng vì mã QR mặc định sử dụng mã hoá ISO‑8859‑1. Khi chỉ định ECI 26, bạn thông báo cho bộ giải mã rằng các byte tiếp theo là UTF‑8, cho phép các ký tự như “Привет” được diễn giải đúng. Bỏ qua bước này sẽ khiến đầu ra bị rối trên hầu hết các máy quét.

## Step 3: Retrieve the combined extended codetext

Khi builder đã có cả đoạn văn bản thường và đoạn ECI, bạn trích xuất một chuỗi duy nhất mà generator có thể tiêu thụ.

```python
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)
```

Giá trị được in ra trông giống như:

```
Extended codetext: HELLO[ECI26] – Привет
```

Phần trong ngoặc vuông là biểu diễn nội bộ của đoạn ECI; bạn không cần phải thao tác thủ công nữa.

## Step 4: Generate the QR barcode using Aspose

Bây giờ bạn đã có **qr barcode from string**, hãy truyền nó cho `BarcodeGenerator`. Bạn cũng chỉ định kiểu mã hoá (`QR`) và tùy chọn đặt kích thước ảnh hoặc mức sửa lỗi.

```python
# Initialize the generator with QR type and the extended text
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)

# Optional: increase error correction to level H for better resilience
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# Save the QR image to disk
output_path = "output/qr_extended.png"
generator.save(output_path)
print(f"QR code saved to {output_path}")
```

### What the code does

- `EncodeTypes.QR` thông báo cho Aspose sử dụng ký hiệu QR.
- `error_correction = H` tối đa hoá độ dư thừa, hữu ích khi QR chứa dữ liệu đa ngôn ngữ.
- Phương thức `save` ghi file PNG mà bạn có thể mở bằng bất kỳ trình xem ảnh nào.

## Step 5: Verify the result

Mở `qr_extended.png` bằng một ứng dụng quét trên điện thoại hoặc một công cụ giải mã QR trực tuyến hỗ trợ ECI (ví dụ: demo trực tuyến của ZXing). Bạn sẽ thấy:

```
HELLO – Привет
```

Cả từ tiếng Anh **HELLO** và lời chào tiếng Nga **Привет** đều hiển thị đúng, xác nhận rằng **qr code with eci** đã được tạo thành công.

## Common pitfalls and how to avoid them

| Issue | Cause | Fix |
|-------|-------|-----|
| Văn bản tiếng Nga bị rối | Giá trị ECI thiếu hoặc sai | Sử dụng `add_eci_codetext(26, ...)` cho UTF‑8 |
| Máy quét không đọc được mã | Mức sửa lỗi quá thấp | Đặt `error_correction` thành `Q` hoặc `H` |
| File không được lưu | Thư mục đích không tồn tại | Tạo thư mục mục tiêu (`os.makedirs("output", exist_ok=True)`) trước khi lưu |
| Lỗi nhập khẩu Aspose | Phiên bản gói không đúng | Nâng cấp bằng `pip install --upgrade aspose.barcode` |

## Extending the example

Bạn có thể thêm nhiều đoạn ngôn ngữ hơn bằng cách gọi `add_eci_codetext` nhiều lần:

```python
builder.add_eci_codetext(26, " – こんにちは")   # Japanese Hiragana
builder.add_eci_codetext(26, " – 你好")        # Chinese Simplified
```

Mỗi lần gọi sẽ nối thêm một đoạn ECI, cho phép bạn tạo một **mixed language qr** thực sự chứa tiếng Anh, tiếng Nga, tiếng Nhật và tiếng Trung trong một ký hiệu duy nhất.

## Full script for quick copy‑paste

```python
import os
import aspose.barcode as barcode
from aspose.barcode.generation import ExtCodetextBuilder

# Ensure output directory exists
os.makedirs("output", exist_ok=True)

# 1️⃣ Build extended codetext
builder = ExtCodetextBuilder()
builder.add_plain_codetext("HELLO")
builder.add_eci_codetext(26, " – Привет")   # Russian text using UTF‑8 ECI

# 2️⃣ Retrieve combined text
extended_text = builder.get_extended_codetext()
print("Extended codetext:", extended_text)

# 3️⃣ Generate QR with Aspose
generator = barcode.BarcodeGenerator(barcode.EncodeTypes.QR, extended_text)
generator.parameters.get_barcode().get_qr().error_correction = barcode.QRErrorCorrectionLevel.H

# 4️⃣ Save image
output_file = "output/qr_extended.png"
generator.save(output_file)
print(f"QR code saved to {output_file}")
```

Chạy script bằng `python generate_qr.py`. Ảnh đầu ra sẽ được lưu trong thư mục `output`.

## Conclusion

Bây giờ bạn đã biết cách **aspose generate qr** các mã QR kết hợp các đoạn văn bản thường và đã mã hoá ECI, cho phép tạo **qr barcode from string** chứa nội dung đa ngôn ngữ. Bằng cách sử dụng `ExtCodetextBuilder` và phương thức `add_eci_codetext`, bạn có thể tin cậy tạo **qr code with eci** cho bất kỳ văn bản Unicode nào bạn cần.

Tiếp theo, khám phá các tính năng khác của Aspose như màu tùy chỉnh, nhúng logo, hoặc tạo hàng loạt mã QR từ dữ liệu CSV. Những chủ đề này mở rộng tự nhiên các khái niệm đã đề cập ở đây và giúp bạn xây dựng các giải pháp mã vạch đa ngôn ngữ mạnh mẽ cho môi trường sản xuất.

---


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to Generate QR Code Image in Python with Aspose.Barcode – Full Guide](/barcode/english/python/general/how-to-generate-qr-code-image-in-python-with-aspose-barcode/)
- [use extcodetextbuilder aspose: Generate QR Codes with Mixed ECI Text](/barcode/english/python/general/use-extcodetextbuilder-aspose-generate-qr-codes-with-mixed-e/)
- [How to generate barcode with ECI using Aspose.Barcode Python](/barcode/english/python/general/how-to-generate-barcode-with-eci-using-aspose-barcode-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}