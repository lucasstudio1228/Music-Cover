# Hướng dẫn dùng Cover Nhạc Tool hằng ngày

Chưa cài tool? Xem [README.md](README.md). Chưa cài đặt lần đầu (API key, đăng nhập Suno…)? Xem
[HUONG_DAN_CAI_DAT.md](HUONG_DAN_CAI_DAT.md).

## Mục lục

1. [Làm 1 video cover nhanh nhất](#1-làm-1-video-cover-nhanh-nhất)
2. [Tạo project](#2-tạo-project)
3. [Tab ① Tải nhạc gốc](#3-tab--tải-nhạc-gốc)
4. [Tab ② Suno Cover](#4-tab--suno-cover)
5. [Tab ③ Lời bài hát](#5-tab--lời-bài-hát)
6. [Tab ④ Mix](#6-tab--mix)
7. [Tab ⑤ Video & đăng](#7-tab--video--đăng)
8. [Đăng YouTube (cuối tab ⑤)](#8-đăng-youtube-cuối-tab-)
9. [File nằm ở đâu?](#9-file-nằm-ở-đâu)
10. [Khi có trục trặc](#10-khi-có-trục-trặc)

---

## 1. Làm 1 video cover nhanh nhất

> **Giao diện:** trong mỗi project, các tab là một thanh bước ở trên cùng (1 Nhạc gốc › 2 Suno Cover › 3 Lời bài hát › 4 Mix › 5 Video & đăng). Mỗi bài chỉ hiện nút hay dùng; nút ít dùng (Tìm bài khác, Dùng file của tôi, Loại bài, Xoá…) nằm trong **⋯ Thêm** ở cuối dòng bài. Phần giải thích dài được thu gọn trong **ℹ️ Hướng dẫn** — bấm để mở.

1. Mở tool → bấm **＋ Tạo project mới** → chọn **🎼 Mix Set**.
2. Gõ tên project (tên này sẽ in trên thumbnail, nên đặt đẹp) và dán danh sách bài, mỗi dòng 1
   bài dạng **Tên bài - Ca sĩ**.
3. Chọn **🎧 Tạo & chạy tự động** → kiểu **🎬 Audio + Video** → tick ô xác nhận dùng credit Suno →
   bấm tạo.
4. Tool tự làm hết. Bạn chỉ cần để ý khi tool **kêu «bíp»**: đó là lúc cần bạn bấm tay trong cửa
   sổ Suno (captcha, đồng ý điều khoản, chỉnh Tempo…).
5. Xong, vào tab **⑤ Video & đăng** xem lại video. Video đã được lưu **nháp** trên YouTube, bạn
   tự vào YouTube Studio để công khai.

> **Tool tìm nhầm bài gốc** (sai ca sĩ, sai bản)? Tự tải bài đúng về máy, rồi **kéo thả vào
> ô 📂 Kéo thả bài gốc có sẵn** ở tab ①. Xem [mục 3](#3-tab--tải-nhạc-gốc).

---

## 2. Tạo project

Bấm **＋ Tạo project mới**, chọn 1 trong 4 kiểu:

| Kiểu | Dùng khi |
|---|---|
| 🎼 **Mix Set** | Nhiều bài ghép thành **1 video dài** |
| 🎵 **Track lẻ** | **Mỗi bài 1 video** riêng (mỗi dòng thành 1 project) |
| 📂 **Project từ bài cover có sẵn** | Bạn đã có file cover, không cần tải bài gốc, không dùng Suno |
| ✍️ **Tạo 1 project thủ công (trống)** | Muốn tự làm từng bước |

Form còn cho chọn kênh YouTube, phong cách ảnh, chủ đề, kiểu intro, có cô gái hay chỉ cảnh vật,
thời lượng mix.

### Chạy tự động hay tự chạy?

- **✍️ Chỉ tạo, tôi tự chạy** (mặc định): tool chỉ tạo project và danh sách bài. **Chưa tải bài,
  chưa dùng Suno, chưa tốn credit.** Bạn tự bấm từng bước, hoặc bấm nút chạy tự động ở thanh dưới
  cùng khi muốn.
- **🎧 Tạo & chạy tự động**: tool làm luôn. Chọn thêm:
  - **🎬 Audio + Video**: làm đến video và lưu nháp YouTube.
  - **🎧 Chỉ audio**: làm đến bản master, file lời `.srt` (và bản mix) rồi dừng.

### Đưa luôn file bài gốc của bạn (không bắt buộc)

Trong form Mix Set / Track lẻ có ô **📁 Tự tải nhạc gốc**. Kéo thả các file bài hát đúng vào, tool
tự ghép file với từng bài theo tên file. Bài có file thì tool **không tự tìm & tải** nữa.

### Danh sách bài từ file Word / Excel

Kéo thả file vào ô **📄** trong form. Mỗi file tối đa 50 bài.

| Loại file | Cách ghi |
|---|---|
| Word `.docx`, `.doc` hoặc `.txt` | Mỗi dòng 1 bài: **Tên bài - Ca sĩ** |
| Excel `.xlsx`, `.xls`, `.csv` | Mỗi hàng 1 bài: cột A = Tên bài, cột B = Ca sĩ |

Ví dụ Excel:

| STT | Tên bài | Ca sĩ |
|---|---|---|
| 1 | Nơi này có anh | Sơn Tùng M-TP |
| 2 | Em gái mưa | Hương Tràm |

File Office đời cũ (`.xls`, `.doc`) đọc không được thì mở bằng Excel / Word → **Lưu thành** →
chọn `.xlsx` / `.docx`.

### Thanh dưới cùng: nút chạy tự động

- **🎧 Auto chỉ audio**: project đang mở chạy tiếp đến hết phần âm thanh + file lời `.srt`.
- **🚀 Auto audio + video**: chạy tiếp tới video + nháp YouTube.
- Khi đang chạy có thêm **⏸ Tạm dừng**, **▶ Tiếp tục**, **⏹ Dừng lại**. Phần đã làm được giữ lại.
- Bấm vào một việc đang chạy để nhảy tới đúng project / tab đó.

---

## 3. Tab ① Tải nhạc gốc

### Cách 1 — Để tool tự tìm & tải

1. Gõ mỗi dòng 1 bài **Tên bài - Ca sĩ** (hoặc dán link bài nhaccuatui).
2. Bấm **🔎 Tìm & tải**.

Tool tìm trên NhacCuaTui → Zing MP3 → YouTube, chọn **bản gốc (official)**, tránh remix / karaoke /
live. Tool lấy luôn **lời bài hát**. Bài có lời lấy từ mạng sẽ hiện **🌐 lời lấy trên mạng**, nên
bấm **📝 Xem/sửa lời** liếc lại.

### Cách 2 — Dùng file bài gốc bạn tự tải (khi tool tìm nhầm)

**Nhiều bài một lúc — ô 📂 Kéo thả bài gốc có sẵn:**

1. Đặt tên file dạng **Tên bài - Ca sĩ**, ví dụ `Nơi này có anh - Sơn Tùng M-TP.mp3`.
2. Kéo các file thả vào ô **📂 Kéo thả bài gốc có sẵn** (hoặc bấm vào ô để chọn file).
3. Mỗi file hiện 1 dòng, tool đã tự chọn sẵn:
   - **↻ Thay file cho bài …** nếu bài đó đã có trong project;
   - **➕ Thêm bài mới vào project** nếu chưa có. Kiểm tra lại ô tên bài và ca sĩ.

   Chọn sai thì đổi ở ô chọn của dòng đó.
4. Bấm **⬆ Nhập N bài gốc**. Mỗi dòng báo ✅ khi xong.

**Một bài:** bấm **⋯ Thêm → 📁 Dùng file của tôi** ngay ở bài đó trong danh sách bên phải.

Bài dùng file của bạn sẽ **không bị tool tự tìm & tải nữa**. Tool chỉ lấy lời (nếu thiếu) và làm
bản đổi tempo; các bước sau chạy như bình thường. Muốn quay lại để tool tự tìm thì bấm ✕ bỏ file.

### Các nút khác

- **⋯ Thêm → ✏️ Tìm bài khác**: tool chọn nhầm bài → dán thẳng link bài đúng.
- **⋯ Thêm** còn có: ✅ Đối chiếu lại lyrics, 🚫 Loại khỏi Mix Set, 🗑 Xoá.
- **🎚 Tempo**: tool tự làm bản đổi tempo (mặc định 4.5×) để đưa lên Suno; kéo thanh này để chỉnh tay.
- **🔑 Cần đăng nhập**: chưa đăng nhập nhaccuatui. Đăng nhập xong bấm **↻ Thử lại**.
- Kéo biểu tượng **⠿** để đổi thứ tự bài (thứ tự phát trong bản mix theo thứ tự này).

---

## 4. Tab ② Suno Cover

### Tool làm cover trên Suno thế nào?

1. **Tool:** đưa bản đổi tempo lên Suno, mở **Song Editor**, điền lời và Styles do AI soạn.
2. **Bạn:** chỉnh **Tempo** trong Editor (tool gợi ý số) → bấm **Save as New Song**.
3. **Tool:** mở bài vừa lưu → **Remix → Cover**, điền đủ form rồi bấm **Create** (mỗi bài ra 2 bản,
   khoảng 20 credit).
4. **Tool:** tải 2 bản về, tự nghe kiểm tra lỗi, master, rồi làm bài tiếp theo.

**Lần đầu nên bấm 🧪 Chạy thử (không bấm Create)**: tool điền form cho 1 bài rồi dừng, không tốn
credit. Bạn nhìn cửa sổ Suno xem điền đúng chưa.

### Khi nào bạn cần làm tay?

- Tool **kêu «bíp»** và đưa cửa sổ Suno lên trước: có captcha hoặc hộp đồng ý điều khoản. **Bạn
  tự bấm**, tool chờ rồi làm tiếp.
- Giọng nam / nữ tool đoán theo ca sĩ gốc. Đoán sai thì chọn lại ở ô **Giọng** trước khi chạy.

### Bản cover bị lỗi

- Tool báo **🔴 Lỗi** khi bản cover bị rè, cắt ngắn, mất tiếng hoặc im lặng.
  - Máy báo nhầm → bấm **✓ Nghe ổn**.
  - Bạn nghe thấy lỗi mà máy không báo → bấm **🚩 Báo lỗi**.
- Muốn làm lại → bấm **🔁 Tạo lại**. File lỗi được cất vào `ban_cover\_loi`, không bị xoá.
- Lỗi sau khi đã bấm Create (mất mạng…) → bấm **⬇ Tải lại 2 bản từ Suno**. Không tốn credit lại.
- Suno báo bản quyền → bài hiện **⛔ Suno từ chối**, tool làm bài tiếp.
- **🗑 Xoá bản này**: đưa bản cover vào thùng rác (file trên máy vẫn còn). Mở **🗑 Thùng rác** dưới
  mỗi bài để nghe lại và **♻ Khôi phục**.

### Đã có sẵn bản cover? Kéo thả vào

Ô **📂 Kéo thả bài cover có sẵn** ở đầu tab ②:

1. Kéo các file cover (`.wav`, `.mp3`, `.flac`, `.m4a`) thả vào. Kéo kèm file lời `.txt` / `.lrc`
   cùng tên cũng được.
   - Đặt tên file **Tên bài - Ca sĩ** để tool tự điền.
   - Các bản `(1)`, `(2)` của cùng một bài được gom lại.
2. Kiểm tra tên bài, ca sĩ, lời.
3. Để nguyên 2 ô tick **Master + đồng bộ âm lượng** và **AI căn lời ngay**.
4. Bấm **⬆ Nhập N bài**.

### Master (làm đẹp + đều âm lượng)

Tải xong là tool tự master. Khung **🎚 Master** bên trái cho chọn kiểu:

| Kiểu | Nghe thế nào |
|---|---|
| `natural` (mặc định) | Độ to chuẩn YouTube |
| `dynamic` | Nhỏ hơn một chút, giữ nhấn nhá tự nhiên |
| `loud` | To hơn (YouTube sẽ tự hạ xuống khi phát) |

Bản master nằm ở `ban_cover\mastered\`, file gốc giữ nguyên. Đổi kiểu xong muốn áp cho bài cũ thì
bấm **↻ Master lại**.

---

## 5. Tab ③ Lời bài hát

1. Ở tab ①, bấm **🎤 Tạo lời bài hát**. Tool điền lời cho từng bản cover và **AI căn từng câu theo
   nhạc**.
2. Mỗi bài có nút **⬇ .srt** và **⬇ .lrc** để tải file lời. Câu dài tự xuống dòng, tối đa 8 từ.

**AI căn sai?**
- Chỉnh đúng giờ câu đầu (**📌Đầu**) và câu cuối (**📌Cuối**) bằng ô giờ hoặc nút **⏱đầu / ⏹cuối**.
- Bấm **🎯 Giữ câu đầu & cuối — AI căn lại phần còn lại**.
- Cả bài lệch đều một chút thì dùng **-0.5s / -0.2s / +0.2s / +0.5s**.

> ⚠️ Mix xong là tool **tự làm video ngay**. Hãy **căn lời xong rồi mới bấm Mix**.

---

## 6. Tab ④ Mix

- Ghép các bản cover thành 1 file nhạc dài. **Mỗi bài phát đúng 1 lần** theo thứ tự bạn xếp, chuyển
  bài mượt 5 giây.
- Bài đã master thì dùng bản master, các bài to đều nhau.
- Mỗi bản mix trong **Mix History** có nút **Lời .srt (CapCut)**.

---

## 7. Tab ⑤ Video & đăng

Tool làm lần lượt:
1. **3 ảnh** (bằng ChatGPT, lỗi thì tự chuyển Muse.ai): ảnh bìa, bảng nhân vật, bảng bối cảnh.
2. **Thumbnail có chữ**: tiêu đề lớn, dòng thể loại, danh sách bài.
3. **Clip động**: ảnh bìa «sống dậy» làm phần mở đầu, rồi các cảnh chuyển động.
4. **Video `final.mp4`**: danh sách bài bên phải (bài đang phát tô vàng), lời chạy phía dưới, sóng
   âm sát đáy (nếu bật ở tab ③).

Các nút: **Tạo toàn bộ video** · **Tạo tiếp** (giữ cái đã có, làm phần còn thiếu) · **Làm lại từ
đầu** · **📂 Mở thư mục video final**.

---

## 8. Đăng YouTube (cuối tab ⑤)

- Bấm **▶ Xem trước video** để tự duyệt.
- AI viết **tiêu đề + mô tả** (có mốc thời gian từng bài).
- Tool chỉ lưu **NHÁP** lên kênh đã chọn và **không bao giờ tự công khai**. Bạn tự vào YouTube
  Studio kiểm tra rồi mới công khai.
- Có thể bật **Tự động đăng nháp sau khi render xong** và **Tự động tạo Short**.

---

## 9. File nằm ở đâu?

Mỗi project có 1 thư mục trong `media\`. Bấm nút **📂** trong tool để mở nhanh.

| Thư mục | Chứa gì |
|---|---|
| `nhac_goc\` | Bài gốc + lời |
| `da_chinh_tempo\` | Bản đổi tempo để đưa lên Suno |
| `ban_cover\` | Bản cover (bản master trong `ban_cover\mastered\`) |
| `nhac_mix\` | File mix `.wav` + lời `.srt` |
| thư mục video | Ảnh, clip, `final.mp4` |

**Dùng file `.srt` trong CapCut:**
1. Kéo file nhạc / video vào CapCut, rồi kéo file `.srt` vào (**Văn bản → Nhập phụ đề**).
2. Cho thoáng dòng: chọn phụ đề → **Văn bản → Cơ bản → Khoảng cách dòng** → tăng thêm (ví dụ +1) →
   **Áp dụng cho tất cả**.

Project đã xoá nằm trong **Thùng rác** vài ngày (trang Projects → **⋯ Quản lý → 🗑 Thùng rác**), khôi phục được.

---

## 10. Khi có trục trặc

| Hiện tượng | Cách xử lý |
|---|---|
| Tool tìm nhầm bài gốc (sai ca sĩ, sai bản) | Tự tải bài đúng, kéo thả vào ô **📂 Kéo thả bài gốc có sẵn** ở tab ① |
| Lỡ tắt tool khi đang chạy | Mở lại tool, vào project, bấm **🎧 Auto chỉ audio** hoặc **🚀 Auto audio + video** để làm tiếp |
| Suno / nhaccuatui / ChatGPT đòi đăng nhập lại | **⚙️ Settings** → mở cửa sổ đăng nhập tương ứng, tự đăng nhập |
| File danh sách báo "Dòng sai định dạng" | Mỗi dòng phải là **Tên bài - Ca sĩ** (có dấu cách hai bên dấu `-`) |
| Kéo thả cover mà file lời không tự gắn | Đặt tên file lời giống tên file nhạc, hoặc kéo file lời thả thẳng vào dòng của bài |
| **⬇ .srt** báo "chưa có lời đã căn" | Dán lời cho bài rồi bấm **🤖 AI căn lời** ở tab ③ |
| Lời trên video bị lệch | Sửa mốc ở tab ③, rồi dựng lại video ở tab ⑤ |
| Không thấy profile GPMLogin | Mở GPMLogin, bật Local API, bấm **🔄 Tải lại profiles** |
| Upload YouTube lỗi | Kiểm tra profile GPMLogin còn đăng nhập kênh, và không có tool khác đang dùng profile đó |
| Báo "Không mở được tool" | Chụp màn hình gửi người hỗ trợ, kèm file `data\logs\app_server.log` |
| Muốn lấy bản mới nhất | Tắt tool → bấm đúp `update.bat` (Mac: `update_mac.command`) |
