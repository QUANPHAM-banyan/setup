# Hướng dẫn cài đặt và chạy Server trên Windows 10/11

## 1. Cài đặt môi trường (Git, Python & Cloudflared)

Mở **PowerShell** (hoặc **Command Prompt**) và chạy lần lượt các lệnh sau bằng công cụ `winget` có sẵn trên Windows 10/11:

```powershell
# Cài đặt Git
winget install --id Git.Git -e --source winget

# Cài đặt Python 3.11
winget install --id Python.Python.3.11 -e --source winget

# Cài đặt Cloudflare Tunnel (cloudflared)
winget install --id Cloudflare.cloudflared -e --source winget
```

> **Lưu ý:** Sau khi cài đặt xong, hãy **đóng và mở lại** cửa sổ PowerShell/CMD để hệ thống nhận diện các lệnh `git`, `python` và `cloudflared`.

---

## 2. Tải mã nguồn và cài đặt thư viện

Chạy các lệnh sau để clone repository từ GitHub về máy và cài đặt các gói phụ thuộc:

```powershell
# Clone dự án về máy
git clone https://github.com/QUANPHAM-banyan/esp32s3.git

# Di chuyển vào thư mục server
cd esp32s3\server

# Cài đặt thư viện Python
pip install -r requirements.txt
```

*(Tùy chọn - Nếu muốn bật tính năng AI nhận diện người qua camera, cài thêm lệnh dưới đây)*:
```powershell
pip install ultralytics opencv-python numpy torch
```

---

## 3. Chạy Server

Tại thư mục `esp32s3\server`, khởi chạy server bằng lệnh:

```powershell
python app.py
```
*(Ghi chú: File `server.py` trong repo là bản cũ chỉ để tham khảo, file chạy chính thức là `app.py` ở cổng mặc định **5555**. Nếu bạn vẫn muốn chạy bản cũ, hãy thay bằng `python server.py`)*.

Kiểm tra server hoạt động bằng cách mở trình duyệt và truy cập: `http://localhost:5555`

---

## 4. Kết nối Cloudflare Tunnel

Mở một cửa sổ **PowerShell/CMD mới** (chạy với quyền **Administrator**) để cài đặt dịch vụ Tunnel bằng Token đã có sẵn từ Cloudflare Dashboard:

```powershell
cloudflared.exe service install <DÁN_TOKEN_CỦA_BẠN_VÀO_ĐÂY>
```
