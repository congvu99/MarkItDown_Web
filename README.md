# MarkItDown

MarkItDown là công cụ Python dùng để chuyển nhiều định dạng file sang Markdown, như PDF, Word, Excel, PowerPoint, HTML, ảnh, audio, JSON, XML, ZIP và nhiều định dạng khác.

## Yêu cầu

- Python 3.10 trở lên
- Nên dùng môi trường ảo để tránh xung đột thư viện

## Cài đặt

### Cài từ source

```bash
cd D:\anonymous\markitdown
py -m venv .venv
.\.venv\Scripts\python -m pip install -e "packages/markitdown[all]"
```

Nếu dùng Linux/macOS:

```bash
source .venv/bin/activate
```

### Cài bản web

```bash
.\.venv\Scripts\python -m pip install -e "packages/markitdown-web"
```

## Sử dụng

### Chạy giao diện web

```bash
.\.venv\Scripts\markitdown-web
```

Mở trình duyệt tại:

```text
http://127.0.0.1:8080
```

### Chuyển file bằng dòng lệnh

```bash
markitdown path-to-file.pdf -o document.md
```

Hoặc xuất trực tiếp ra terminal:

```bash
markitdown path-to-file.pdf
```

### Dùng trong Python

```python
from markitdown import MarkItDown

md = MarkItDown(enable_plugins=False)
result = md.convert("test.pdf")
print(result.text_content)
```

## Docker

```bash
docker build -t markitdown:latest .
docker run --rm -i markitdown:latest < input.pdf > output.md
```

## Ghi chú bảo mật

Không truyền file, đường dẫn hoặc URL không đáng tin cậy vào MarkItDown nếu chạy trong môi trường server. Công cụ sẽ đọc tài nguyên bằng quyền của process hiện tại.
# MarkItDown_Web
