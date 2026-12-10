# Cài đặt lần đầu bên trong tool

Làm **1 lần duy nhất**, sau khi đã cài tool lên máy (xem [README.md](README.md)).

Mọi thứ dưới đây đều nằm trong nút **⚙️ Settings** ở góc trên bên phải của tool. Nút có **chấm
cam** nghĩa là bạn chưa nhập API key.

| Bước | Để làm gì | Bắt buộc? |
|---|---|---|
| 1. API Key | AI viết Styles cho Suno, lọc lời, viết tiêu đề + mô tả YouTube | Nên có |
| 2. Đăng nhập nhaccuatui | Tool tự tải nhạc gốc | Có (nếu muốn tool tự tải bài gốc) |
| 3. Đăng nhập Suno | Tool tự làm bản cover | Có (nếu làm cover trên Suno) |
| 4. Đăng nhập ChatGPT | Vẽ ảnh bìa + thumbnail | Chỉ khi làm video |
| 5. GPMLogin + kênh YouTube | Lưu nháp YouTube | Chỉ khi đăng YouTube |
| 6. Máy tạo video | Tạo clip động bằng Muse.ai / Google Flow | Chỉ khi làm video |

> Chỉ dùng bản cover có sẵn và tự tải bài gốc? Bạn có thể bỏ qua bước 2 và 3.

> **Tool không bao giờ gõ mật khẩu hộ bạn.** Ở các bước đăng nhập, tool chỉ mở cửa sổ trình duyệt
> riêng, **bạn tự đăng nhập** như bình thường.

---

## Bước 1 — Nhập API Key

1. Bấm **⚙️ Settings**. Phần đầu tiên là API.
2. **API Key**: dán key của bạn vào.
3. **API Base URL**:
   - Key OpenAI gốc (bắt đầu bằng `sk-`): `https://api.openai.com/v1`
   - Key mua ở nhà cung cấp khác: điền địa chỉ họ đưa (ví dụ `https://api.shopaikey.com/v1`).
4. **Model**: `gpt-4.1`, hoặc `gpt-4o-mini` cho rẻ hơn.
5. Bấm **🔌 Test API**. Thấy báo thành công thì bấm **Lưu API (OpenAI)**.

Xong bước này, chấm cam trên nút Settings biến mất.

## Bước 2 — Đăng nhập nhaccuatui

1. Trong Settings, tìm mục **🎵 nhaccuatui — tải nhạc gốc** → bấm **🔑 Mở nhaccuatui để đăng nhập**.
2. Một cửa sổ trình duyệt mở trang nhaccuatui.com. Bạn **tự bấm Đăng nhập** và đăng nhập tài
   khoản của bạn.
3. Quay lại tool, thấy **✅ Đã đăng nhập** thì bấm **Đóng cửa sổ**.

Chưa đăng nhập thì tool vẫn tìm được bài và lời, nhưng chưa tải được file nhạc (bài hiện
**🔑 Cần đăng nhập**). Đăng nhập xong, bấm **↻ Thử lại** ở bài đó.

## Bước 3 — Đăng nhập Suno

1. Trong Settings, tìm mục **🎤 Suno — làm bản cover** → bấm **🔑 Mở Suno để đăng nhập**.
2. Cửa sổ trình duyệt mở trang suno.com. Bạn **tự đăng nhập** tài khoản Suno.
3. Thấy **✅ Đã đăng nhập Suno** thì bấm **✖ Đóng cửa sổ Suno**.

## Bước 4 — Đăng nhập ChatGPT (chỉ khi làm video)

1. Trong Settings, kéo xuống phần thumbnail. Để nguyên lựa chọn **ChatGPT web**.
2. Bấm **🤖 Mở ChatGPT để đăng nhập**.
3. Đăng nhập bằng **email + mật khẩu**. Tránh nút "Continue with Google" vì Google hay chặn trong
   cửa sổ tự động.
4. Thấy giao diện chat rồi thì quay lại tool, bấm **✖ Đóng cửa sổ ChatGPT**.
5. Kiểm tra thấy dòng **✅ Đã đăng nhập ChatGPT**.

## Bước 5 — GPMLogin + kênh YouTube (chỉ khi đăng YouTube)

> **Trên Mac:** chỉ làm bước 5 và 6 nếu bạn có GPMLogin chạy trên Mac và bật được *Local API*.

### 5a. Trong phần mềm GPMLogin

1. Mở GPMLogin, tạo **1 profile mới** cho kênh YouTube (đặt tên dễ nhớ, ví dụ `Cover Nhac`).
2. Mở profile đó → đăng nhập **tài khoản Google của kênh** → vào studio.youtube.com xem đúng kênh
   chưa → đóng profile.
3. Bật **Local API** trong phần cài đặt của GPMLogin (cổng thường là **9495**).

### 5b. Trong tool

1. Settings → phần **📺 YouTube / GPMLogin**.
2. Ô **GPMLogin Local API base URL** để `http://localhost:9495`. Ô đường dẫn GPMLogin.exe để
   trống cũng được.
3. Bấm **💾 Lưu cấu hình GPM**, rồi bấm **🔌 Test kết nối / tải profiles**. Thấy danh sách profile
   hiện ra là được.

### 5c. Thêm kênh YouTube

Trong bảng **Kênh YouTube — tên kênh → profile GPMLogin**, phần **➕ Thêm kênh mới**:

1. **Tên kênh**: tên kênh của bạn.
2. **Profile**: chọn profile vừa tạo ở bước 5a.
3. **Ngôn ngữ**: để tạm `en-US` (mỗi project tự đổi theo ngôn ngữ của video).
4. **#hashtag mặc định**: ví dụ `#cover #nhacviet #lofi`.
5. **Phong cách hình ảnh**: để `🎲 Tự gán` hoặc chọn kiểu bạn thích.
6. **Dòng nhạc** và **thể loại gợi ý**: không bắt buộc. Điền vào thì khi tạo project để
   **🤖 Tự chọn kênh**, tool tự chọn đúng kênh này.
7. Bấm **➕ Thêm**.

## Bước 6 — Máy tạo video (chỉ khi làm video)

1. Trong GPMLogin, tạo profile riêng rồi mở ra đăng nhập:
   - **muse.ai** (để tạo clip động và vẽ ảnh nền);
   - và/hoặc tài khoản Google ở **flow.google.com** (nếu muốn dùng Google Flow).
2. Trong tool: Settings → kéo xuống cuối, mục **🎬 Máy tạo video qua GPMLogin**:
   - **Máy tạo cảnh động (clip)**: chọn **Muse.ai** hoặc **Flow/Veo**.
   - Chọn profile GPMLogin cho từng máy.
   - **Máy vẽ ảnh nền**: để **Muse.ai**.
   - Bấm **💾 Lưu máy tạo video**.
3. Không thấy profile mới thì bấm **🔄 Tải lại profiles**.

---

## Xong rồi! Tiếp theo làm gì?

Đọc **[HUONG_DAN.md](HUONG_DAN.md)** để làm video cover đầu tiên.

**Ghi nhớ:**
- **Không cho 2 tool dùng cùng 1 profile GPMLogin cùng lúc** (ví dụ cả 2 tool đang cùng upload),
  vì sẽ bị lỗi.
- Khi Suno / nhaccuatui / ChatGPT đòi đăng nhập lại: vào lại Settings, bấm nút mở cửa sổ đăng nhập
  tương ứng và tự đăng nhập.
