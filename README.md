# Hướng dẫn cài đặt & chạy Server (Windows 10/11)

## 1. Cài đặt môi trường (PowerShell / CMD)
Mở **PowerShell** và chạy lệnh sau để cài đặt **Git**, **Python** và **Cloudflare Tunnel (`cloudflared`)** cho máy chưa có sẵn:

```powershell
winget install --id Git.Git -e --source winget
winget install --id Python.Python.3.11 -e --source winget
winget install --id Cloudflare.cloudflared -e --source winget
```
> **Lưu ý:** Tắt và mở lại cửa sổ PowerShell sau khi cài xong để hệ thống nhận diện các lệnh mới.

---

## 2. Tải source code & Cài thư viện

```powershell
git clone https://github.com/QUANPHAM-banyan/esp32s3.git
cd esp32s3\server

python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
```
*(Tùy chọn — chỉ chạy nếu muốn bật nhận diện người YOLO):*
```powershell
pip install ultralytics opencv-python numpy torch
```

---

## 3. Chạy Server & Cloudflare Tunnel

**Cửa sổ 1 — Chạy Flask Server (cổng 5555):**
```powershell
cd esp32s3\server
.\venv\Scripts\activate
python app.py
```
*(Ghi chú: File `app.py` là server chính; `server.py` chỉ là bản cũ để tham khảo).*

**Cửa sổ 2 — Kích hoạt Cloudflare Tunnel:**
* **Chạy nhanh (lấy link tạm thời):**
  ```powershell
  cloudflared tunnel --url http://localhost:5555
  ```
* **Hoặc chạy bằng Token (nếu đã cấu hình tên miền trên Cloudflare Zero Trust):**
  ```powershell
  cloudflared tunnel run --token <DAN_TOKEN_CUA_BAN_VAO_DAY>
  ```