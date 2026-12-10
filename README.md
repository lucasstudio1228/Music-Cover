# Cover Nhạc Tool by Lucas Studio (Music-Cover)

Tool giúp bạn làm **video nhạc cover cho YouTube** gần như tự động:

> bài gốc → bản cover trên Suno → làm đẹp âm thanh (master) → căn lời theo nhạc → ghép nhiều bài
> thành 1 bản mix → vẽ ảnh bìa, clip động → dựng video có lời chạy → lưu **nháp** lên YouTube.

**Chạy được trên:** Windows 10 / 11 (64-bit) · Mac chip M (M1–M4) · Mac chip Intel.

> Chỉ cần **phần âm thanh** (cover + master + mix + file lời `.srt` cho CapCut), không làm video?
> Dùng bản gọn **[MasterAudio](https://github.com/lucasstudio1228/MasterAudio)**. Hai tool dùng
> song song trên cùng một máy được.

## Đọc gì trước?

| Bạn muốn… | Đọc |
|---|---|
| Cài tool lên máy | Mục [Cài trên Windows](#cài-trên-windows) hoặc [Cài trên Mac](#cài-trên-mac) ngay bên dưới |
| Cài đặt lần đầu bên trong tool (API key, đăng nhập Suno…) | **[HUONG_DAN_CAI_DAT.md](HUONG_DAN_CAI_DAT.md)** |
| Biết cách làm 1 video cover từ đầu đến cuối | **[HUONG_DAN.md](HUONG_DAN.md)** |

## Tool làm những gì?

Mỗi project có 6 tab, đi lần lượt từ trái sang phải:

| Tab | Việc làm |
|---|---|
| ① **Tải nhạc gốc** | Tìm và tải bài gốc + lời. Có sẵn file bài gốc đúng thì **kéo thả vào** |
| ② **Suno Cover** | Làm bản cover trên Suno (hoặc kéo thả bản cover bạn đã có), rồi master |
| ③ **Lời bài hát** | AI căn từng câu lời theo nhạc, tải file lời `.srt` |
| ④ **Mix** | Ghép các bài thành 1 bản nhạc dài, đều âm lượng |
| ⑤ **Video** | Ảnh bìa, clip động, thumbnail có chữ, dựng video có lời chạy |
| ⑥ **Duyệt & đăng** | Xem lại, AI viết tiêu đề + mô tả, lưu **nháp** YouTube (không bao giờ tự công khai) |

## Có gì mới

- **📂 Kéo thả bài gốc có sẵn** (tab ①): kéo nhiều file bài hát gốc **đúng ca sĩ, đúng bản** vào
  cùng lúc. Tool tự đọc tên bài + ca sĩ từ tên file, tự ghép với bài đã có trong project (hoặc
  thêm bài mới). Các bài này tool **không tự tìm & tải nhạc nữa**, các bước sau chạy như cũ.
- **📁 Tự tải nhạc gốc khi tạo project:** ở form tạo Mix Set / Track lẻ, đưa luôn file bài gốc
  của bạn vào từng bài.
- **Chạy được trên Mac** (chip M và chip Intel).
- Sửa lỗi tên ca sĩ có dấu gạch nối (ví dụ «Sơn Tùng M-TP») bị cắt mất phần sau.

---

## Cài trên Windows

Chỉ làm **1 lần**. Lần đầu mất khoảng 20–30 phút (phần lớn là chờ máy tự tải).

### Bước 1 — Cài 3 phần mềm cần có

1. **Python 3.11 bản 64-bit**
   - Mở trang https://www.python.org/downloads/release/python-3119/
   - Kéo xuống cuối, bấm **Windows installer (64-bit)** để tải về, rồi mở file vừa tải.
   - ⚠️ Ở màn hình đầu tiên **tick ô "Add Python to PATH"**, rồi bấm **Install Now**.
2. **ffmpeg** (để xử lý âm thanh, video)
   - Bấm nút Start, gõ **PowerShell**, mở lên.
   - Dán dòng sau rồi bấm Enter, chờ chạy xong:
     ```powershell
     winget install Gyan.FFmpeg
     ```
3. **Google Chrome** (để tool mở Suno, nhaccuatui, ChatGPT). Máy có Chrome rồi thì bỏ qua.

Nên có thêm (không bắt buộc):
- **Card màn hình NVIDIA**: AI căn lời và tách giọng chạy nhanh hơn nhiều.
- **GPMLogin**: để lưu nháp YouTube và tạo clip video bằng Muse.ai / Google Flow.
- **API Key** (OpenAI hoặc nhà cung cấp tương tự): để AI viết Styles, tiêu đề, mô tả.

### Bước 2 — Tải tool về

1. Trên trang GitHub này, bấm nút xanh **Code** → **Download ZIP**.
2. Chuột phải file ZIP vừa tải → **Extract All (Giải nén tất cả)**.
3. Để thư mục tool ở chỗ dễ nhớ, ví dụ `D:\Tools\Cover nhạc`.

### Bước 3 — Cài tool

1. Mở thư mục tool, **bấm đúp `install.bat`**.
2. Một cửa sổ đen hiện ra và tự chạy. **Đừng tắt**, chờ đến khi thấy chữ **CAI DAT XONG**.
3. Cài xong, ngoài **Desktop** có biểu tượng **Cover Nhac Tool** (hình tai nghe).

### Bước 4 — Mở tool và cài đặt lần đầu

Bấm đúp **Cover Nhac Tool** ngoài Desktop, rồi làm theo
**[HUONG_DAN_CAI_DAT.md](HUONG_DAN_CAI_DAT.md)** (nhập API key, đăng nhập Suno / nhaccuatui…).

> Windows 7, Windows 8 và Windows bản 32-bit **không chạy được**.

---

## Cài trên Mac

Dùng được cho cả **Mac chip M** (M1, M2, M3, M4) và **Mac chip Intel**. Bạn không cần chọn gì:
file cài **tự nhận ra loại chip** và cài đúng bản.

Trên Mac, tool mở bằng **trình duyệt** (Chrome hoặc Safari) thay cho cửa sổ riêng như Windows.

### Bước 1 — Mở Terminal

Bấm **Cmd + Dấu cách**, gõ **Terminal**, bấm Enter. Một cửa sổ để gõ lệnh hiện ra.

### Bước 2 — Cài Homebrew, Python và ffmpeg

1. Nếu máy chưa có **Homebrew**: vào https://brew.sh , sao chép dòng lệnh ở giữa trang, dán vào
   Terminal, bấm Enter, làm theo hướng dẫn trên màn hình (máy sẽ hỏi mật khẩu máy Mac — bạn tự gõ).
2. Dán dòng sau vào Terminal rồi bấm Enter:
   ```bash
   brew install python@3.11 ffmpeg
   ```
3. Cài **Google Chrome** nếu chưa có.

### Bước 3 — Tải tool về

Trên trang GitHub này bấm **Code** → **Download ZIP**. Mac thường tự giải nén vào thư mục
**Downloads** (Tải về).

### Bước 4 — Cài tool

1. Mở thư mục tool, **bấm đúp `install_mac.command`**.
2. Chờ đến khi thấy chữ **CAI DAT XONG** (lần đầu 10–20 phút).

Nếu Mac chặn không cho mở:
- Báo *"không thể mở vì từ nhà phát triển không xác định"* → **chuột phải** vào file →
  **Open (Mở)** → bấm **Open** lần nữa. Mỗi file chỉ cần làm 1 lần.
- Báo *"không có quyền"* → dán dòng sau vào Terminal rồi Enter (sửa lại đường dẫn nếu bạn để
  thư mục tool ở chỗ khác):
  ```bash
  chmod +x ~/Downloads/Music-Cover-main/*.command
  ```
- Bấm đúp mà lại mở ra trình soạn thảo chữ → chuột phải → **Open With (Mở bằng)** → **Terminal**.

### Bước 5 — Mở tool và cài đặt lần đầu

Bấm đúp **`start_mac.command`** → trình duyệt tự mở trang **http://localhost:8100**. Sau đó làm
theo **[HUONG_DAN_CAI_DAT.md](HUONG_DAN_CAI_DAT.md)**.

### Mac chip Intel — cần biết thêm

- Cần **macOS 12 (Monterey) trở lên**, RAM từ 8 GB (nên 16 GB), ổ đĩa trống khoảng 10 GB.
- Cài xong phải thấy dòng **`OK: torch 2.2.2 - numpy 1.26.4`**. Thấy chữ *CANH BAO* hoặc *LOI*
  thì chụp màn hình gửi người hỗ trợ.
- Mac Intel không có chip AI riêng nên **AI căn lời, tách giọng và dựng video chạy chậm hơn
  nhiều**. Nên cắm sạc khi chạy.
- Máy quá cũ, Homebrew báo không hỗ trợ:
  - Python: tải **Python 3.11 "macOS 64-bit universal2 installer"** ở
    https://www.python.org/downloads/macos/ , cài như phần mềm thường.
  - ffmpeg: tải file **ffmpeg** ở https://evermeet.cx/ffmpeg/ , giải nén, rồi dán vào Terminal
    (máy sẽ hỏi mật khẩu máy Mac — bạn tự gõ):
    ```bash
    sudo mkdir -p /usr/local/bin && sudo cp ~/Downloads/ffmpeg /usr/local/bin/ && sudo chmod +x /usr/local/bin/ffmpeg
    ```

### Trên Mac có gì khác Windows?

- Nút **📂 Mở thư mục** mở bằng **Finder**.
- **Font chữ thumbnail:** tool tự đổi sang font có sẵn trên Mac (Arial, Georgia, Verdana…). Vài
  font trang trí chỉ có trên Windows sẽ không có trong danh sách.
- Chức năng **ẩn trình duyệt** chỉ có trên Windows. Trên Mac cửa sổ Suno / nhaccuatui luôn
  hiện — cứ để nó chạy, đừng đóng.
- Khi đang chạy việc dài, tool tự giữ Mac **không ngủ**.
- **GPMLogin** (lưu nháp YouTube, Muse.ai): chỉ dùng được nếu bạn có GPMLogin chạy trên Mac và bật
  được *Local API*. Không có thì tab ①–⑤ vẫn dùng bình thường, video bạn tự tải lên YouTube.

---

## Mở và tắt tool hằng ngày

| | Windows | Mac |
|---|---|---|
| **Mở** | Bấm đúp **Cover Nhac Tool** ngoài Desktop | Bấm đúp **`start_mac.command`** |
| **Tắt** | Bấm ✕ đóng cửa sổ tool | Đóng cửa sổ Terminal của `start_mac.command` |

- Nếu đang có việc chạy (Suno, mix, video…), tool hỏi lại trước khi tắt.
- Windows: bấm đúp **`start.bat`** cũng mở được tool, bằng trình duyệt ở **http://localhost:8100**.

## Cập nhật lên bản mới

Project, nhạc, video, cài đặt, đăng nhập và API key **được giữ nguyên**.

1. Chờ các việc đang chạy xong, rồi **tắt tool**.
2. Windows: bấm đúp **`update.bat`**. Mac: bấm đúp **`update_mac.command`**.
3. Chờ chữ **CAP NHAT XONG**, rồi mở lại tool.

Mã của bản cũ được cất vào thư mục `_ban_cu_truoc_cap_nhat`. Khi tool chạy ổn, xoá thư mục này
cũng được.

> **Bản cũ chưa có `update.bat`?** Mở
> https://raw.githubusercontent.com/lucasstudio1228/Music-Cover/main/update.bat → chuột phải →
> **Lưu thành (Save as)** → lưu vào thư mục tool (cạnh `start.bat`) với tên `update.bat`.

## Lỗi thường gặp khi cài / mở

| Hiện tượng | Cách xử lý |
|---|---|
| Báo "Khong tim thay Python 3.11 … 64-bit" | Cài Python 3.11 bản 64-bit (nhớ tick *Add Python to PATH*), rồi chạy lại file cài |
| Báo "Khong tim thay ffmpeg" | Windows: `winget install Gyan.FFmpeg`. Mac: `brew install ffmpeg`. Rồi tắt và mở lại tool |
| Không thấy biểu tượng ngoài Desktop | Bấm đúp `update.bat` (tự tạo lại) |
| Lần đầu mở, tool hỏi cài "thư viện cửa sổ ứng dụng" | Bấm **OK** (cần mạng, khoảng 1 phút) |
| Cửa sổ tool trắng / không hiện | Dùng tạm `start.bat` (mở bằng trình duyệt) |
| Báo "Không mở được tool" | Chụp màn hình gửi người hỗ trợ, kèm file `data\logs\app_server.log` |
| File cập nhật báo "Tool dang chay" | Tắt tool rồi bấm lại file cập nhật |
| Mac: trình duyệt không tự mở | Tự mở Chrome / Safari, vào http://localhost:8100 |
| Mac: muốn cài lại từ đầu | Xoá thư mục ẩn `.venv` trong thư mục tool (bấm **Cmd + Shift + .** để hiện file ẩn), rồi chạy lại `install_mac.command` |
| Máy không có card NVIDIA | Vẫn chạy được, chỉ có AI căn lời / tách giọng chậm hơn |

---

## Dữ liệu của bạn an toàn

Trên GitHub **không có**: API key, mật khẩu, đăng nhập Suno / nhaccuatui / ChatGPT, profile
GPMLogin, nhạc và video của bạn. Mỗi người tự đăng nhập và nhập key của mình.

Muốn chia sẻ tool cho người khác: **gửi link GitHub này** là gọn nhất. Nếu gửi cả thư mục, hãy bỏ
ra các mục `.venv`, `.browser_profile*`, `data` (trừ `master_config.json` và
`suno_workflow.json`), `media`, `outputs`, `stems`, `Trash`, `.env` và `CoverNhacTool.exe`.

## Lưu ý về bản quyền

- Chỉ dùng bản cover và lời bạn tự làm hoặc được phép sử dụng.
- Bài bị Suno báo bản quyền sẽ được đánh dấu **⛔ Suno từ chối**, tool giữ nguyên dữ liệu và làm
  bài tiếp theo.
- Video chỉ được lưu **nháp** trên YouTube. Bạn tự xem lại rồi mới công khai.
