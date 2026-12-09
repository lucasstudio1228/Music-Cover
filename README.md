# Cover Nhạc Tool by Lucas Studio (Music-Cover)

Tool làm **trọn gói video nhạc cover cho YouTube**. Tool làm hết từ bài gốc đến bản nháp trên
YouTube: tải bài gốc + lời → làm cover trên Suno → master → căn lời → ghép mix → vẽ ảnh bìa +
clip động → dựng video có lời chạy → lưu **nháp** YouTube.

> Chỉ cần phần **âm thanh** (cover + master + mix + file lời `.srt` cho CapCut), không làm video?
> Dùng bản gọn **[Cover Music by Lucas Studio (MasterAudio)](https://github.com/lucasstudio1228/MasterAudio)**.
> Bản đó chạy cổng 8200 và dùng song song được với tool này.

**Chạy trên:** Windows 10 / 11 (64-bit) · macOS chip M (M1–M4) · macOS chip Intel.

| Bước | Tab trong project | Việc làm |
|---|---|---|
| ① | **Tải nhạc gốc** | Tìm và tải bài gốc + lời (nhaccuatui), đặt tempo cho Suno |
| ② | **Suno Cover** | Tạo bản cover trên Suno (hoặc **kéo thả bản cover có sẵn**), kiểm tra lỗi, master |
| ③ | **Lời bài hát** | AI căn lời theo nhạc, tải file lời `.srt` / `.lrc` |
| ④ | **Mix** | Cân âm lượng, ghép các bài thành 1 bản mix dài |
| ⑤ | **Video** | Ảnh bìa + bảng nhân vật/bối cảnh, clip động, thumbnail có chữ, dựng `final.mp4` có lời chạy |
| ⑥ | **Duyệt & đăng** | Xem trước, AI viết tiêu đề / mô tả, lưu **nháp** YouTube (không bao giờ tự công khai) |

Cách dùng hằng ngày: xem **[HUONG_DAN.md](HUONG_DAN.md)**.

## Có gì mới

- **Chạy được trên Mac** (chip M và chip Intel): cài bằng `install_mac.command`, mở bằng
  `start_mac.command`, cập nhật bằng `update_mac.command`. Xem [mục Mac](#cài-đặt-trên-mac-macos--chip-m-và-chip-intel).
- **📁 Tự tải nhạc gốc khi tạo project:** tool tự tìm bài đôi khi chọn nhầm bản (sai ca sĩ /
  nhạc sĩ). Ở form tạo Mix Set / Track lẻ, mở **📁 Tự tải nhạc gốc** và kéo thả file bài hát
  đúng vào — tool tự ghép file với bài theo tên (ghép tay được). Bài có file thì tool **bỏ qua
  bước tự tìm & tải**, các bước sau chạy như cũ (cả tự động lẫn bấm tay). Bài đã tạo rồi: tab ①
  → **📁 Dùng file của tôi**.
- **Mở bằng file .exe:** cài xong có lối tắt **Cover Nhac Tool** ngoài Desktop. Tool mở trong
  cửa sổ riêng, không cần trình duyệt, không có cửa sổ đen.
- **Tạo project không chạy tự động:** chọn **✍️ Chỉ tạo, tôi tự chạy** để tool chỉ tạo sẵn
  project và danh sách bài, chưa tốn credit Suno. Khi muốn chạy, bấm **🎧 Auto chỉ audio** hoặc
  **🚀 Auto audio + video**.
- **📂 Project từ bài cover có sẵn:** kéo thả file cover (và file lời) vào. Tool tự **master +
  đồng bộ âm lượng** và **AI căn lời**.
- **File danh sách bài nhận Excel:** `.xlsx`, `.xls`, `.csv`, ngoài `.docx`, `.doc`, `.txt`.
- **Lời bài hát xuống dòng:** câu dài tự chia thành nhiều dòng, **mỗi dòng tối đa 8 từ**. Áp dụng
  cho cả lời chạy trên video và file `.srt`. Trên video các dòng cách nhau thoáng.
- **Tải nhanh file `.srt` của từng bài** (tab ③).
- **`update.bat`:** cập nhật lên bản mới mà không mất dữ liệu.

---

## 1. Tải tool về

Trên trang GitHub bấm **Code → Download ZIP**, rồi giải nén vào nơi bạn muốn để tool (ví dụ
`D:\Tools\Cover nhạc`). Nếu biết dùng git thì có thể chạy
`git clone https://github.com/lucasstudio1228/Music-Cover.git`.

## 2. Cài đặt trên Windows (chỉ làm 1 lần)

**Máy cần có sẵn:**

| Thành phần | Ghi chú |
|---|---|
| Windows 10 / 11 **64-bit** | Đã có sẵn Edge WebView2 để hiện cửa sổ tool. Windows 7 / 8 và bản 32-bit không chạy được |
| **Python 3.11** (hoặc 3.10) bản **64-bit** | https://www.python.org/downloads/release/python-3119/ → *Windows installer (64-bit)*. Khi cài nhớ tick **"Add Python to PATH"**. Máy có nhiều bản Python cũng được — `install.bat` tự chọn đúng bản |
| **ffmpeg** | Mở PowerShell gõ `winget install Gyan.FFmpeg` |
| **Google Chrome** / Cốc Cốc | Để mở Suno, nhaccuatui, ChatGPT |
| Card NVIDIA *(khuyên dùng)* | AI căn lời và tách giọng chạy nhanh hơn nhiều |
| **GPMLogin** *(cho video + YouTube)* | Đăng nháp YouTube, tạo clip bằng Muse.ai / Google Flow |
| **API Key** (OpenAI hoặc tương thích) | Để AI viết Styles, tiêu đề, mô tả, prompt ảnh |

**Cài:** bấm đúp **`install.bat`** trong thư mục tool rồi chờ hiện chữ **CAI DAT XONG**. Lần
đầu mất khoảng 10–20 phút. Cài xong sẽ có:
- File **`CoverNhacTool.exe`** trong thư mục tool.
- Lối tắt **Cover Nhac Tool** (icon tai nghe) ngoài **Desktop**.

Sau đó làm phần **Cài đặt lần đầu** trong [HUONG_DAN.md](HUONG_DAN.md#cài-đặt-lần-đầu-trong-tool).
Phần đó gồm: API Key, đăng nhập Suno / nhaccuatui / ChatGPT, kết nối GPMLogin, kênh YouTube.

## 3. Mở tool

Bấm đúp **Cover Nhac Tool** ngoài Desktop. Tool mở trong **cửa sổ riêng**.

- **Đóng cửa sổ = tắt tool.** Nếu đang có việc chạy (Suno, mix, video…), tool hỏi lại trước khi
  đóng.
- Cách cũ vẫn dùng được: bấm đúp **`start.bat`**, trình duyệt sẽ mở **http://localhost:8100**.
- Tool chạy cổng **8100**, nên dùng song song được với bản gọn MasterAudio (cổng 8200).

## 4. Cập nhật lên bản mới (không mất dữ liệu)

Project, nhạc, video, setting, các đăng nhập và API key **được giữ nguyên**.

1. Chờ các việc đang chạy xong, rồi **đóng tool**. Nếu tool đang mở, `update.bat` sẽ dừng và
   nhắc bạn đóng.
2. Bấm đúp **`update.bat`** trong thư mục tool, chờ hiện chữ **CAP NHAT XONG**.
3. Mở lại tool bằng lối tắt **Cover Nhac Tool**.

`update.bat` tự làm các việc sau:
- tải bản mới từ GitHub và chép đè phần mã;
- cài thêm thư viện nếu bản mới cần;
- tạo lại `.exe` và lối tắt Desktop.

Mã cũ được cất trong `_ban_cu_truoc_cap_nhat\`. Khi tool đã chạy ổn, xoá thư mục này cũng được.

**Bản cũ chưa có `update.bat`?** Mở link
https://raw.githubusercontent.com/lucasstudio1228/Music-Cover/main/update.bat, chuột phải →
**Lưu thành (Save as)** vào thư mục tool (cạnh `start.bat`) với tên `update.bat`. Sau đó làm như
các bước trên.

## 5. Lỗi thường gặp khi cài / mở

| Hiện tượng | Cách xử lý |
|---|---|
| "Khong tim thay Python 3.11 … 64-bit" | Cài Python 3.11 bản 64-bit (tick *Add to PATH*), chạy lại `install.bat` |
| "Khong tim thay ffmpeg" | `winget install Gyan.FFmpeg`, rồi đóng và mở lại tool |
| Không thấy lối tắt / mất `CoverNhacTool.exe` | Chạy `update.bat` (tự tạo lại) |
| Lần đầu mở, tool hỏi cài "thư viện cửa sổ ứng dụng" | Bấm **OK** (cần mạng, khoảng 1 phút) |
| Cửa sổ báo "Không mở được tool" | Chụp màn hình gửi người hỗ trợ, kèm file `data\logs\app_server.log` |
| Cửa sổ trắng / không hiện | Dùng tạm `start.bat` (mở bằng trình duyệt) |
| `update.bat` báo "Tool dang chay" | Đóng tool rồi bấm lại `update.bat` |
| Máy không có card NVIDIA | Vẫn chạy được, chỉ có AI căn lời / tách giọng chậm hơn |

---

## Cài đặt trên Mac (macOS) — chip M và chip Intel

Trên Mac tool mở bằng **trình duyệt** (Chrome / Safari), không có cửa sổ ứng dụng `.exe` như
Windows. Mọi bước ① → ⑥ dùng giống Windows, trừ vài điểm ở [Khác biệt trên Mac](#khác-biệt-trên-mac).

**Xem máy mình chip gì:** bấm **logo quả táo** (góc trên bên trái) → **Giới thiệu về máy Mac
này (About This Mac)**:
- **"Chip: Apple M1/M2/M3/M4…"** → Mac chip M.
- **"Bộ xử lý (Processor): … Intel Core i5/i7/i9…"** → Mac chip Intel.

Không cần chọn gì: **`install_mac.command` tự nhận ra loại chip** và cài đúng bộ thư viện.

1. Mở ứng dụng **Terminal** (Cmd + Space → gõ "Terminal").
2. Cài **Homebrew** nếu chưa có (dán lệnh ở https://brew.sh vào Terminal, Enter).
3. Dán lệnh sau vào Terminal rồi Enter:
   ```bash
   brew install python@3.11 ffmpeg
   ```
4. Cài **Google Chrome** (dùng để mở Suno; không có Chrome thì tool tự dùng Chromium).
5. Tải tool (**Code → Download ZIP**), giải nén. Trong thư mục tool, bấm đúp
   **`install_mac.command`** và chờ hiện **CAI DAT XONG** (lần đầu 10–20 phút).
   - Mac báo *"không thể mở vì từ nhà phát triển không xác định"*: **chuột phải** vào file →
     **Open (Mở)** → **Open** lần nữa. Chỉ cần làm 1 lần cho mỗi file.
   - Mac báo *"không có quyền"*: mở Terminal, gõ `chmod +x ` (có dấu cách), kéo thả thư mục
     tool vào, xoá dấu `/` cuối rồi thêm `/*.command`, Enter. Ví dụ:
     ```bash
     chmod +x ~/Downloads/Music-Cover-main/*.command
     ```
6. Hằng ngày: bấm đúp **`start_mac.command`** → trình duyệt tự mở **http://localhost:8100**.
   Đóng cửa sổ Terminal đó = tắt tool.
7. Cập nhật: chờ việc đang chạy xong, đóng cửa sổ `start_mac.command`, bấm đúp
   **`update_mac.command`**. Project, nhạc, video, setting, đăng nhập được giữ nguyên.

Sau đó làm phần **Cài đặt lần đầu** trong [HUONG_DAN_CAI_DAT.md](HUONG_DAN_CAI_DAT.md) như Windows.

### Mac chip Intel

- **Yêu cầu:** macOS 12 (Monterey) trở lên, RAM từ 8 GB (khuyên 16 GB), trống ổ đĩa ~10 GB.
- Cài giống hệt các bước trên. Cửa sổ cài sẽ ghi *"May Mac chip INTEL (x86_64)"* — tool tự dùng
  **PyTorch 2.2.2** (bản cuối cùng còn hỗ trợ Mac Intel) và các thư viện trong
  `constraints-mac-intel.txt`.
- Cài xong phải thấy dòng **`OK: torch 2.2.2 - numpy 1.26.4`**. Thấy *[CANH BAO]* / *[LOI]* thì
  chụp màn hình gửi người hỗ trợ.
- **Tốc độ:** Mac Intel chạy AI bằng CPU nên AI căn lời (③), tách giọng và dựng video **chậm hơn
  nhiều**. Nên cắm sạc khi chạy.
- **macOS cũ (Homebrew báo không hỗ trợ):**
  - Python: tải **Python 3.11 "macOS 64-bit universal2 installer"** ở
    https://www.python.org/downloads/macos/ rồi cài như phần mềm bình thường.
  - ffmpeg: tải file **ffmpeg** ở https://evermeet.cx/ffmpeg/ , giải nén, rồi mở Terminal gõ:
    ```bash
    sudo mkdir -p /usr/local/bin && sudo cp ~/Downloads/ffmpeg /usr/local/bin/ && sudo chmod +x /usr/local/bin/ffmpeg
    ```
    (Lệnh `sudo` sẽ hỏi mật khẩu máy Mac — bạn tự gõ.)

### Khác biệt trên Mac

- **Mở thư mục** (nút 📂) mở bằng **Finder** thay cho File Explorer.
- **Font chữ thumbnail:** font Windows được đổi sang font tương ứng có trên Mac (Arial, Georgia,
  Trebuchet, Verdana, Impact…). Font trang trí chỉ có trên Windows sẽ không hiện trong danh sách
  chọn font; tiêu đề tự dùng font dự phòng đủ dấu tiếng Việt. Cài **Microsoft Office cho Mac**
  (hoặc tự cài font) để có thêm font.
- **Ẩn / hiện trình duyệt:** chức năng ẩn cửa sổ trình duyệt chỉ có trên Windows. Trên Mac cửa sổ
  Suno / nhaccuatui luôn hiện — cứ để nó chạy, đừng đóng.
- **Chống máy ngủ:** khi chạy job dài, tool tự giữ Mac không ngủ (lệnh `caffeinate`). Nên cắm sạc.
- **GPMLogin** (lưu nháp YouTube, Muse.ai): tool nối GPMLogin qua *Local API*. Nếu bạn có GPMLogin
  chạy trên Mac và bật Local API thì nối giống Windows; không có thì phần ①–⑤ vẫn dùng bình
  thường, còn video thì bạn tự tải lên YouTube.
- **Cốc Cốc / Chrome:** tool tự tìm trong thư mục **Applications**.

### Lỗi thường gặp trên Mac

| Hiện tượng | Cách xử lý |
|---|---|
| Bấm đúp file `.command` mở ra trình soạn thảo chữ | Chuột phải → **Open With (Mở bằng)** → **Terminal** |
| "Khong tim thay Python 3.11" | Cài lại Python 3.11 (Homebrew hoặc python.org), đóng Terminal, chạy lại |
| "Khong tim thay ffmpeg" | `brew install ffmpeg` (hoặc cách thủ công ở trên) |
| Trình duyệt không tự mở | Tự mở Chrome/Safari, vào http://localhost:8100 |
| `update_mac.command` báo "Tool dang chay" | Đóng cửa sổ `start_mac.command` rồi bấm lại |
| Muốn cài lại từ đầu | Xoá thư mục ẩn `.venv` trong thư mục tool (Cmd + Shift + . để hiện file ẩn), chạy lại `install_mac.command` |

---

## Dữ liệu cá nhân: KHÔNG có trong repo

Bản tải về chỉ kèm `data\master_config.json` (thông số master) và `data\suno_workflow.json`.
Lần đầu mở tool, `data\app.db` (project, setting) sẽ tự được tạo.

**Không** kèm theo: API key, mật khẩu, cookie đăng nhập Suno / nhaccuatui / ChatGPT, profile
GPMLogin, nhạc và video của bạn. Mỗi người tự đăng nhập và nhập key của mình.

Khi chia sẻ thư mục tool cho người khác, hãy bỏ ra các mục sau (máy kia sẽ tự tạo lại khi chạy
`install.bat` / `install_mac.command`):
- `.venv`, `.browser_profile*`;
- `data\` (trừ 2 file json ở trên);
- `media`, `outputs`, `stems`, `Trash`;
- `.env` và `CoverNhacTool.exe`.

Cách gọn nhất là gửi link GitHub này.

## Lưu ý về lyrics trên Suno

Lyrics gửi lên Suno được chuẩn hoá (bỏ dòng tên bài / ca sĩ, bỏ nhãn đoạn, chuẩn Unicode NFC) và
tự thay dấu cách bằng `_` để Suno hát tiếng Việt tròn vành rõ chữ; lời gốc trong project vẫn giữ
khoảng trắng tự nhiên cho bước AI căn lời, phụ đề `.srt`/`.lrc` và lời trên video. Bài bị Suno báo
bản quyền sẽ được đánh dấu `rejected` (giữ nguyên dữ liệu) và tool chuyển sang bài tiếp theo. Chỉ
dùng bản cover / lời bạn tự làm hoặc được phép sử dụng. Video chỉ được lưu **nháp** trên YouTube;
bạn tự kiểm tra rồi mới công khai.
