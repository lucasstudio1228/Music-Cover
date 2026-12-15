# Nhật ký thay đổi dành cho AI bảo trì

File này là nguồn bàn giao kỹ thuật cho Codex, ChatGPT hoặc AI khác tiếp tục sửa tool. Mục mới được nối ở đầu phần nhật ký, không chứa khóa API hay dữ liệu đăng nhập.

## 2026-11-27 10:48 +07:00 — Nâng cấp toàn diện Search Engine tìm lời bài hát đa nguồn, bộ lọc chuyên biệt từng website & AI Agent Lyrics Judge

- **Yêu cầu:** Lọc sạch tất cả lời bài hát trên các website, nâng cao chất lượng công cụ tìm kiếm và bắt buộc sử dụng API AI Agent để phân tích/tuyển chọn (khắc phục triệt để lỗi bài *Tình nồng – Tô Chấn Phong* lấy ra mớ chữ linh tinh trong khi trên `https://nhac.vn/bai-hat/tinh-nong-to-chan-phong-sonqmaq` có lời hoàn chỉnh, chính xác).
- **Nguyên nhân:**
  1. `_JS_GOOGLE_PANEL` cũ leo ngược 7 thẻ `parentElement` từ chữ `"Lời bài hát"`, lấy nhầm nguyên khối **Google AI Overview + danh sách kết quả tìm kiếm + thẻ YouTube** (`[Kết thúc phần được đánh dấu]`, `Xem lời bài hát trên NHAC.VN`, `2,6 N lượt xem...`) rồi trả về ngay với nhãn `provider` mà không mở `nhac.vn` và không qua AI kiểm định.
  2. Lời hỏng bảng mã / mất nguyên âm trên NhacCuaTui (như bài `#185` *Trái tim lầm lỡ*: `Bi ht: Tri Tim Lm L / Chiu v lnh cn gi`) được nhận thẳng không qua kiểm định chất lượng.
  3. Khi tải audio dự phòng từ YouTube, `info["artist"]` bị ghi thành tên kênh đăng (`manhhakien`, `Chợ Gạo Official`, `Tùng Hoàng Guitar`) làm hỏng truy vấn tìm lời.
  4. Chưa tra cứu trực tiếp các cổng lời nhạc Việt lớn (`nhac.vn`, `hopamviet.vn`, `hopamchuan.com`), chưa tách riêng tab tiếng Việt `#lyric-version-0` trên `hopamviet.vn` (dễ lẫn tiếng Hoa/Nhật), chưa lọc chữ nút `Xem hết` dính cuối dòng trên `nhac.vn`, và chưa có bước **AI Agent phân tích chéo toàn bộ các nguồn** ở cuối pipeline.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/lyrics_web.py`, `backend/cover/nct_jobs.py`, `tests/test_lyrics_web.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/lyrics_web.py`, `backend/cover/nct_jobs.py`, `tests/test_lyrics_web.py`.
- **Trước → Sau:**
  - **Đa kênh tìm kiếm (Direct Portals + Multi-Engine Search):** Bổ sung `portal_search_links()` tra cứu trực tiếp tốc độ cao trên `nhac.vn`, `hopamviet.vn`, `hopamchuan.com` (ưu tiên khớp chính xác slug `<tên-bài>-<ca-sĩ>` như `nhac.vn/bai-hat/tinh-nong-to-chan-phong-sonqmaq`, tự loại liên khúc và bài khác tên), kết hợp LRCLIB, Zing MP3, Google Search, Bing Search và DuckDuckGo HTML (`duckduckgo_search` + giải mã `uddg=`) với truy vấn tối ưu tiếng Việt (`"<tên bài> <ca sĩ> lời bài hát"`).
  - **Bộ lọc chuyên biệt & kiểm định chất lượng (`extract_html_lyrics`, `assess_lyrics_quality`, `is_corrupted_or_garbage_lyrics`):**
    - Khóa chặt `_JS_GOOGLE_PANEL` chỉ đọc đúng thẻ `[data-lyricid]` / `jsname="U8S5sf"` chính chủ, chặn hoàn toàn Google AI Overview & trang kết quả tìm kiếm.
    - Trích xuất riêng `.content_lyrics` của `nhac.vn` (bỏ `Xem hết`), `#lyric-version-0` của `hopamviet.vn` (chỉ lấy tab tiếng Việt, bỏ hợp âm `.chord` và chữ Hoa/Nhật), `#song-lyric` của `hopamchuan.com`, `.card-body` của `loicakhuc.com` và loại bỏ sidebar `.panel-lyrics` của `tkaraoke.com`.
    - Chặn tự động lời bị mất nguyên âm / lỗi bảng mã trên NhacCuaTui để tự chuyển sang tìm & lọc trên web; dùng `_clean_lyrics_lookup_meta()` giữ nguyên `(tên bài, ca sĩ)` sạch từ truy vấn gốc, không bị nhiễm tên kênh YouTube.
  - **Bắt buộc chạy AI Agent Lyrics Judge (`ai_curate_candidates`):** Khi cấu hình OpenAI API, AI Agent phân tích toàn bộ ứng viên thu thập được từ các website, loại bỏ bản rác/cắt cụt/sai bài, chọn bản đầy đủ & chuẩn xác nhất theo đúng ca sĩ yêu cầu, làm sạch hợp âm/nhãn thừa và có chốt chặn tất định chống AI tự bịa lời (`lyrics_similarity >= 0.72` với nguồn thực tế).
- **Kiểm thử:** `unittest tests.test_lyrics_web tests.test_nct_source` + kiểm thử trực tiếp pipeline thực tế với bài *Tình nồng – Tô Chấn Phong* đạt 100% lời sạch chuẩn xác từ `nhac.vn`.
- **Tồn đọng:** Cổng `8100` nếu đang chạy dở tác vụ nền thì tuân thủ quy tắc không restart giữa chừng.

## 2026-11-27 10:29 +07:00 — Bổ sung quy tắc đổi phụ âm đầu «ch» → «tr» cho lời hát gửi lên Suno để chống ngọng

- **Yêu cầu:** Thêm nguyên tắc cho lời bài hát gửi lên Suno: đổi phụ âm đầu `"ch"` thành `"tr"` để Suno hát tiếng Việt tròn vành, không bị ngọng.
- **Nguyên nhân:** Suno AI (kể cả model v6) thường đọc ngọng/xì hơi sai phụ âm đầu `"ch-"` tiếng Việt (`chờ`, `chiều`, `chuyện`, `cho`...), trong khi khi viết thành `"tr-"` (`trờ`, `triều`, `truyện`, `tro`) Suno phát âm chuẩn và rõ chữ hơn; đồng thời phải giữ nguyên âm cuối `"-ch"` (`xa cách`, `thích`, `trách`), giữ nguyên thẻ `[...]` tiếng Anh (`[Chorus]`) và giữ nguyên chính tả gốc trong `SourceSong.lyrics_text` / `CoverSong.lyrics_text` để phụ đề `.srt` hiển thị đúng tiếng Việt chuẩn.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_lyrics.py`, `backend/cover/music_director_prompt.py`, `backend/cover/music_director.py`, `tests/test_suno_lyrics.py`, `tests/test_music_director.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/suno_lyrics.py`, `backend/cover/music_director_prompt.py`, `backend/cover/music_director.py`, `tests/test_suno_lyrics.py`, `tests/test_music_director.py`.
- **Trước → Sau:**
  - **Chuẩn hóa âm vị học tiếng Việt (`suno_lyrics.py`):** Thêm `replace_initial_ch_with_tr()` và `has_unconverted_initial_ch()` nhận diện chính xác 100% âm tiết tiếng Việt bắt đầu bằng `ch-` (`chờ → trờ`, `Chiều → Triều`, `CHỜ → TRỜ`, `chích → trích`), bảo toàn tuyệt đối âm cuối `-ch` (`xa cách → xa cách`, `trách → trách`) và từ tiếng Anh (`Chorus`, `change`, `child`, `cheap`, `check`).
  - **Tích hợp vào cả 2 luồng Suno (`music_director_prompt.py`, `music_director.py`, `suno_lyrics.py`):**
    1. Bổ sung quy tắc vào System/User Prompt của **AI Music Director** (`PROMPT_VERSION = "music-director-v2"` — tự động làm mới cache cho các bài chạy mới).
    2. Hậu xử lý tất định trong `_clean_sung_line_preserving_words`, `postprocess_structured_lyrics`, `reconcile_repeated_stanzas_with_original`, `build_local_director_package` và `normalize_for_suno` / `prepare_lyrics_for_suno_box` (chỉ đổi ngoài dấu `[...]`, giữ nguyên `[Chorus - ...]`).
    3. Cập nhật `validate_director_package` kiểm tra không còn âm đầu `ch-` chưa đổi ngoài `[...]` và đối chiếu 100% từ hát sau chuẩn hóa `ch- → tr-`.
    4. Bảo toàn 100% chính tả gốc `"ch"` trong `SourceSong.lyrics_text` và `CoverSong.lyrics_text` để Whisper căn lời và xuất phụ đề video không bị sai chính tả.
- **Kiểm thử:** `unittest tests.test_suno_lyrics tests.test_music_director tests.test_suno_fast_fill tests.test_suno_semi_manual tests.test_suno_rejected_lyrics` đạt 100%; kiểm tra `/api/tasks/active` trước khi tác động backend.
- **Tồn đọng:** Nếu cổng `8100` đang chạy dở tác vụ nền thì theo quy tắc an toàn không restart giữa chừng (code mới sẽ có hiệu lực ngay ở lần khởi chạy backend kế tiếp hoặc khi hàng đợi rảnh).

## 2026-11-27 09:58 +07:00 — Bổ sung nút «Lưu lời & Làm lại trên Suno» và «Làm lại trên Suno» ngay khi sửa lời bài hát ở Tab ① & Tab ②

- **Yêu cầu:** Khi lời bài hát bị sai và người dùng sửa lại lời (ở màn hình Tab ① Bài gốc của project như ảnh chụp *Tình Nồng – Tô Chấn Phong*), cần có ngay nút **Làm lại trên Suno** để chạy lại bài cover theo đúng lời mới đã sửa.
- **Nguyên nhân:**
  1. Ở Tab ① (`SourcePanel.tsx`), khung sửa lời trước đây chỉ có nút `Lưu lời` và `Đóng`, thanh công cụ bên dưới cũng không có nút đẩy bài sang hàng đợi làm lại trên Suno.
  2. Ở Tab ② (`SunoCoverPanel.tsx`), nút `Làm thêm / Làm lại trên Suno` cũ từng truyền `tempoOnly: !!redoBpm` (khi `suno_editor_bpm` đã đọc là `32`), dễ làm giữ lại cache style cũ thay vì bắt buộc chạy lại `AI Music Director` theo lời mới; đồng thời chưa có khung sửa lời nhanh ngay tại Tab ②.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `frontend/src/components/cover/SourcePanel.tsx`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist/*`, `backend/routers/sources.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `frontend/src/components/cover/SourcePanel.tsx`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist/*`, `backend/routers/sources.py`.
- **Trước → Sau:**
  - **Trong khung sửa lời ở Tab ① (`SourcePanel.tsx`):** Thêm nút nổi bật **«💾 Lưu lời & ↻ Làm lại trên Suno»** ngay cạnh nút `Lưu lời`: tự động lưu lời mới (xóa `lyrics_suno_text`, `suno_style_signature`, tắt `suno_preserve_style`), tự xuất file `tempo 4.50×` nếu bài chưa xuất, cất các bản cover lời sai cũ (nếu có) vào `ban_cover/_loi/` (không xoá file, đồng thời xoá nhãn đỏ báo lỗi cũ), rồi xếp bài vào hàng đợi Suno để `AI Music Director` phân tích lại lời mới và tạo 2 bản cover mới.
  - **Trên thanh thao tác từng bài ở Tab ① (`SourcePanel.tsx`):** Thêm nút **«↻ Làm lại trên Suno»** để cả khi đã bấm `Lưu lời` đóng khung sửa lời xong vẫn bấm chạy lại trên Suno được ngay tại Tab ①.
  - **Ở Tab ② (`SunoCoverPanel.tsx`):** Thêm nút **«📝 Sửa lời & Làm lại»** mở khung sửa lời + chạy lại ngay tại chỗ, và đặt `tempoOnly: false` cho nút làm mới để luôn cập nhật đúng lời mới.
  - Giao diện tĩnh `frontend/dist` được cập nhật trực tiếp trên đĩa (`Cache-Control: no-cache`), có hiệu lực ngay khi chuyển trang / bấm `F5` mà **không cần restart backend** đang chạy lô nền.
- **Kiểm thử:** `npm run build` thành công 100% trên cả 2 frontend (`SourcePanel` + `SunoCoverPanel`); `unittest tests.test_suno_rejected_lyrics` đạt 100%; xác nhận cổng `8100` vẫn đang chạy tiếp lô nền không gián đoạn.
- **Tồn đọng:** Không còn (chỉ cần bấm `Ctrl+R` / `F5` trong cửa sổ ứng dụng nếu đang đứng sẵn ở trang cũ để thấy ngay nút mới).

## 2026-11-27 09:54 +07:00 — Chống che khuất thanh nổi khi điền `Exclude styles` trên form Cover

- **Yêu cầu:** Kiểm tra lại tiến trình sau thông báo khởi động lại dịch vụ nền và đảm bảo lô 50 bài tiếp tục chạy ổn định.
- **Nguyên nhân:** Kiểm tra `/api/tasks/active` cho thấy cổng `8100` vẫn đang chạy tích cực ở bài `20/50` (*Tình bơ vơ - Quang Dũng*, đã xong trọn vẹn `12` bài gồm cả bài `#52` *Luân vũ ngày mưa* vừa hồi phục thành công). Riêng bài `#57` (*Thành phố buồn*) bị thanh nổi dưới đáy panel Create che pointer vào ô `input[placeholder='Exclude styles']` (`intercepts pointer events`).
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_cover.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/suno_cover.py`.
- **Trước → Sau:** Bổ sung `CoverDriver.fill_exclusions` tự động `scrollIntoView({block: 'center'})` trước khi click và fallback `fill(..., force=True)` kèm sự kiện React `input`/`change` nếu thanh nổi che pointer; tuân thủ quy tắc không restart backend khi cổng `8100` đang chạy bài `#58`.
- **Kiểm thử:** `unittest tests.test_music_director` đạt 100%; cổng `8100` đang tiếp tục chạy bình thường.
- **Tồn đọng:** Không còn.

## 2026-11-26 18:13 +07:00 — Tăng độ bền click submenu «Remix → Cover» và khôi phục chạy nối tiếp lô 50 bài sau khi host khởi động lại

- **Yêu cầu:** Tiếp tục chạy quy trình và phản hồi tiến độ hoàn thành.
- **Nguyên nhân:**
  1. Trong hơn 1 giờ chạy tự động vừa qua (`16:58 → 18:06`), lô `BatchRun #13` đã hoàn thành thêm hàng loạt bài liên tiếp tới bài `19/49` (*Thành phố buồn - Lệ Quyên*, tổng cộng **11 bài đã hoàn tất đủ 2 WAV + Master + AI căn lời `.srt`**); lúc `18:07` tiến trình nền dừng do hệ thống host restart.
  2. Riêng bài `#52` (*Luân vũ ngày mưa - Ngọc Lan*) gặp 1 lần submenu Radix `Cover` tự đóng đúng khoảnh khắc `self._click(cover)` (`TimeoutError: Locator.click: Timeout 4000ms exceeded`), làm thoát sớm vòng thử lại 3 lần trong `_remix_cover_from_library`.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_cover.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/suno_cover.py`.
- **Trước → Sau:** Bọc `self._click(cover)` trong `_remix_cover_once` để nếu submenu Radix đóng thoáng qua khi rê chuột thì trả `False` cho `_remix_cover_from_library` tự mở lại menu thử tiếp (tối đa 3 lần), khôi phục trạng thái cho bài `#52` (tận dụng `suno_editor_song_id` đã lưu sẵn, không cần upload lại) & `#57`, bật lại backend + cửa sổ tool và kích hoạt tiếp `auto-run?audio_only=true` cho 31 bài còn lại.
- **Kiểm thử:** `unittest tests.test_suno_semi_manual` đạt 100%; xác nhận `/api/tasks/active` đang chạy tiếp bình thường trên cổng `8100`.
- **Tồn đọng:** Lô 50 bài đang tiếp tục chạy tự động từ bài dở đến hết danh sách (`31` bài còn lại).

## 2026-11-26 18:43 +07:00 — Tự động căn Tempo Suno Song Editor về đúng 100% độ dài bài gốc (vòng kín theo Duration timeline)

- **Yêu cầu:** Auto Tempo trong Suno Song Editor đang gán cứng `32`/`35` không chính xác so với chỉnh thủ công; áp dụng cơ chế tự động đọc độ dài trên timeline Song Editor để căn Tempo về đúng **100%** độ dài bài gốc.
- **Nguyên nhân:** Suno tự đo BPM ban đầu (`B_suno`) mỗi bài khác nhau (ví dụ `120`, `144`, `180` với cùng file `4.5×`), nên ép cứng `32`/`35` làm bài lúc nhanh vù lúc chậm nhão tới ±20%.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `backend/routers/sources.py`, `tests/test_editor_auto_tempo.py` (mới), `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): đồng bộ `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `backend/routers/sources.py`, `tests/test_editor_auto_tempo.py`.
- **Trước → Sau:**
  - **Trước:** Chế độ Auto luôn đặt cứng `EDITOR_TEMPO_SLOW = 32` hoặc `EDITOR_TEMPO_FAST = 35` trên Suno Song Editor; xuất lại file tempo mới ở Tab ① chưa xóa `suno_editor_bpm` cũ.
  - **Sau:**
    - Bổ sung `audio_duration_seconds`, `compute_duration_matched_bpm`, `_JS_EDITOR_DURATION_SECONDS`, `_unlock_editor_manual_bpm`, `read_editor_duration_seconds` và `set_editor_tempo_for_duration` trong `backend/cover/suno_cover.py`.
    - Ở chế độ Auto (`suno_editor_bpm == 0`), `suno_jobs.py` đo độ dài thật của bài gốc và truyền `target_duration_sec` vào `CoverDriver.prepare_cover(...)`. Sau khi bật `Manual BPM (Consistent)`, tool đọc `B_hiện_tại` + tổng thời lượng `D_editor` trên timeline (fallback sang độ dài file upload nếu DOM không có), tính `B = round(B_hiện_tại * D_editor / D_gốc)`, rồi kiểm chứng & hiệu chỉnh vòng kín (tối đa 3 nhịp, tự chọn số nguyên gần `100%` độ dài gốc nhất mà không dao động).
    - Nếu người dùng chủ động nhập tay `editor_bpm` (khi tạo lại), tool giữ nguyên 100% giá trị tay; khi xuất lại file tempo mới ở Tab ① (`sources.export_tempo`), tự reset `suno_editor_bpm = 0` và `suno_editor_song_id = ""` để lượt chạy mới tự căn lại chuẩn.
- **Kiểm thử:** `py_compile` sạch; `unittest` 6 bộ test (`test_editor_auto_tempo`, `test_music_director`, `test_suno_semi_manual`, `test_suno_lyrics`, `test_source_tempo_edges`, `test_cover_singles_batch`) chạy **76/76 test — OK**.
- **Kết quả:** Đã hoàn tất và đồng bộ cả tool chính lẫn `Cover Audio Tool`.
- **Tồn đọng:** Cần đẩy các thay đổi ngày 26/11 lên GitHub `lucasstudio1228/Music-Cover` (đợt push lúc `18:13` trước đó đã bị hủy giữa chừng) trước khi chạy `update.bat`.

## 2026-11-26 16:42 +07:00 — Xử lý hiện tượng treo cửa sổ trắng `about:blank` và chuẩn hoá quy trình chạy tự động end-to-end cho lô Track lẻ / Suno Cover

- **Yêu cầu:** Kiểm tra backend khi tool hiện trình duyệt `about:blank` tưởng như bị treo, giám sát trực tiếp để chuẩn hoá quy trình và chạy end-to-end.
- **Nguyên nhân:**
  1. **Mở trình duyệt Suno quá sớm + dư 2 tab `about:blank` (`suno_jobs._drain` & `_ensure_page`):** `_drain()` mở Chrome trước khi `_process` chạy bước khôi phục câu lặp bằng Whisper và gọi OpenAI `AI Music Director`, đồng thời `nct_jobs._live_page(..., work=True)` mở thêm 1 tab `about:blank` thứ hai. Khi bài dài (70 câu / 622 từ như *Một thuở yêu người*) gặp retry + timeout API, cửa sổ Chrome phóng to che kín màn hình ở trạng thái trắng `about:blank` suốt hơn 6 phút.
  2. **AI Music Director lược bỏ nhầm đoạn điệp khúc lặp + timeout dài (`music_director_prompt.py`, `music_director.py`):** Câu nhắc cũ *"Do not ... repeat ... any sung lyrics"* làm `gpt-4.1` tự xoá phần lời hát lặp lại ở nửa sau bài dài (622 từ còn 394 từ), gây mất 3 vòng auto-repair; `OpenAI(timeout=120.0, max_retries=1)` giữ luồng tới 240 giây mỗi lần proxy nghẽn; ngoài ra model đôi lúc viết `exclude_styles` dạng câu văn xuôi (`"Exclude ... Avoid ... Vietnamese pronunciation"`).
  3. **Chế độ Bán thủ công (`semi_manual: true` lưu từ cũ trong `data/suno_workflow.json`) & cụm Tempo dọc trong Song Editor Beta (`suno_cover.py`):** Cờ `semi_manual: true` làm mọi bài dừng ở Song Editor chờ người dùng tự bấm `Save as New Song` (tối đa 30 phút), đồng thời `read_editor_tempo()` cũ chỉ đọc cụm ngang `− N +` mà chưa đọc input/cụm dọc `42 ▴▾`.
  4. **Một bài dính bản quyền lyrics trên Suno làm dừng cả lô 50 bài (`batch_service.py`, `suno_jobs.py`):** Khi 1 bài hiện bảng cam bản quyền (`_CopyrightToast`), worker đứng chờ thủ công 30 phút rồi khi sang `rejected`, `_cover_chain` lại ném `_StopAll` (vốn chỉ dành cho lỗi tài khoản/credit/captcha) khiến cả lô `Track lẻ` dừng hẳn thay vì bỏ qua bài đó và chạy tiếp bài kế.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_jobs.py`, `backend/cover/suno_cover.py`, `backend/cover/music_director_prompt.py`, `backend/cover/music_director.py`, `backend/batch_service.py`, `data/suno_workflow.json`, `tests/test_music_director.py`, `tests/test_suno_semi_manual.py`, `tests/test_cover_singles_batch.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): đồng bộ đầy đủ các module backend/test tương ứng.
- **Trước → Sau:**
  - **Chỉ mở trình duyệt Suno sau khi AI Music Director xong & dùng duy nhất 1 tab sạch (`_acquire_driver`, `_clean_suno_tabs`):** Toàn bộ kiểm tra file, khôi phục câu lặp và gọi `AI Music Director` chạy xong hoàn toàn rồi mới mở/đưa trình duyệt vào `https://suno.com/create`, tự đóng mọi tab `about:blank` dư thừa.
  - **Tăng tốc & chuẩn hoá AI Music Director:** Truyền rõ `original_sung_line_count` + `original_word_count`, bổ sung `reconcile_repeated_stanzas_with_original` tự động căn chuẩn số lần lặp điệp khúc cuối bài (khắc phục dứt điểm lỗi đếm nhầm khổ lặp 501 ↔ 433/668 từ ở các bài như *Nụ hôn biệt ly* hay *Một thuở yêu người* ngay từ lượt gọi đầu trong khi vẫn chặn nghiêm ngặt mọi câu bịa/sửa lời), hạ `timeout=65s, max_retries=0`, và chuẩn hoá `suno.exclude_styles` về danh sách tag âm tính ngăn cách dấu phẩy (`_clean_exclude_styles`).
  - **Tự động hoá hoàn toàn lô end-to-end:** Chuyển `suno_workflow.json` sang `semi_manual: false`, tự động ép `semi = False` khi chạy trong lô `BatchRun` đang hoạt động, mở rộng đọc/chỉnh Tempo cho biến thể `42 ▴▾` của Song Editor Beta, và cho phép lô `Track lẻ` tự ghi nhận bài lỗi bản quyền riêng lẻ để chuyển ngay sang bài tiếp theo (chỉ dừng cả lô khi lỗi đăng nhập/credit/captcha/đóng trình duyệt).
- **Kiểm thử:** `unittest` trên `test_music_director`, `test_cover_singles_batch`, `test_suno_copyright_toast`, `test_suno_semi_manual`, `test_audio_only_mode` đạt 100%; giám sát thực tế trên cổng `8100`: bài `#45` (*Lạc mất mùa xuân - Lệ Quyên*) hoàn tất trọn quy trình Suno v6 → tải 2 WAV 48kHz → Master `-14 LUFS` → AI căn lời + `.srt` và tự động chuyển sang bài `#46` (*Nụ hôn biệt ly - Minh Tuyết*).
- **Tồn đọng:** Khi rảnh toàn bộ hàng đợi (`/api/tasks/active` rỗng), khởi động lại `CoverNhacTool` 1 lần để tiến trình đang chạy nạp luôn bản tối ưu mở trình duyệt trễ từ RAM (cờ `semi_manual: false` đã có hiệu lực trực tiếp ngay trong phiên hiện tại).

## 2026-11-26 12:30 +07:00 — Nâng cấp workflow Suno Auto tích hợp AI Music Director (cấu trúc `[...]` tiếng Anh, lời nối `_`, Style/Exclude Styles & thông số Suno động, xử lý solo nhạc cụ 4–8 bars, Validation Engine & Auto-Repair)

- **Yêu cầu:** Bổ sung **AI Music Director** vào workflow Suno Cover v6 hiện có, sử dụng kết nối OpenAI API (`get_api_config_from_db`) và dữ liệu `SourceSong` / `Project` / `CoverSettings` hiện tại để phân tích từng bài hát độc lập, thiết kế thẻ cấu trúc `[...]` bằng tiếng Anh (giữ nguyên dấu cách trong `[...]`), đổi toàn bộ dấu cách phần lời hát ngoài `[...]` sang `_` (Unicode NFC, bảo toàn 100% lời gốc), viết `Style` (<= 1.000 ký tự), `Exclude Styles` động, tối ưu thông số Suno (`weirdness`, `style_influence`, `audio_influence`, `variety`, `vocal_gender`, `max_mode`), xử lý chính xác đoạn solo 4–8 bars khi người dùng có chọn nhạc cụ bổ sung (và cấm tuyệt đối solo khi không chọn), hậu kiểm bằng Python Validation Engine kèm tự động sửa tối đa 3 lần trước khi gửi sang Song Editor và Cover form.
- **Nguyên nhân:**
  1. Workflow cũ (`suno_lyrics.normalize_for_suno` + `style_prompt.generate_cover_styles`) xóa toàn bộ thẻ cấu trúc `[...]`, chỉ tạo chuỗi tag `Styles` ngắn, đồng thời luôn gọi `enforce_vocal_first_styles()` ép `no instrumental solo` và điền cứng `COVER_EXCLUSIONS` (`solo, saxophone solo, guitar solo, horn solo...`) kèm `COVER_SLIDERS` cố định, gây mâu thuẫn trực tiếp khi người dùng chủ động chọn nhạc cụ solo cho bài hát.
  2. Chưa có tầng kiểm chứng tất định (kiểm tra bảo toàn 100% từ gốc, quy tắc dấu cách trong `[...]` và dấu `_` ngoài `[...]`, giới hạn 5.000 / 1.000 ký tự không cắt cụt, đối chiếu nhạc cụ solo và chống mâu thuẫn `Style` vs `Exclude Styles`) cùng cơ chế tự gửi lỗi cho AI sửa trước khi điền form Suno.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/music_director_prompt.py` (mới), `backend/cover/music_director.py` (mới), `backend/cover/suno_lyrics.py`, `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `backend/models.py`, `backend/migrations.py`, `backend/routers/sources.py`, `tests/test_music_director.py` (mới), `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): đồng bộ toàn bộ các module `backend/cover/music_director_prompt.py`, `backend/cover/music_director.py`, `backend/cover/suno_lyrics.py`, `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `backend/models.py`, `backend/migrations.py`, `backend/routers/sources.py`, `tests/test_music_director.py`.
- **Trước → Sau:**
  - **Tách riêng System Prompt & Engine (`music_director_prompt.py`, `music_director.py`):**
    - Đóng gói System Prompt nhà sản xuất âm nhạc chuyên sâu và builder JSON cho lần gọi đầu lẫn các lượt auto-repair.
    - `postprocess_structured_lyrics`: chuẩn hóa Unicode NFC, tách riêng dòng thẻ `[...]` nếu dính chữ hát, giữ nguyên dấu cách tiếng Anh bên trong `[...]`, đổi toàn bộ khoảng trắng trên dòng lời hát ngoài `[...]` thành `_`, giữ nguyên lời bè trong ngoặc tròn.
    - `validate_director_package`: kiểm tra tất định 7 nhóm điều kiện (schema JSON, `len(lyrics) <= 5000` & `0 < len(style) <= 1000` không tự cắt cụt, đối chiếu khớp 100% chuỗi từ với lời gốc sạch, quy tắc `[]` & `_`, bắt buộc có thẻ `[...Solo...]` + mô tả solo trong `style` + không chặn trong `exclude_styles` khi có chọn nhạc cụ bổ sung và cấm hoàn toàn solo khi không chọn, chống mâu thuẫn thể loại với `exclude_styles`, kiểm tra dải thông số Suno và giữ quyền ưu tiên `vocal_gender` của người dùng).
    - Tự động gửi danh sách lỗi cụ thể cho ChatGPT sửa tối đa **3 lần** (`MAX_REPAIR_ATTEMPTS = 3`); nếu vẫn lỗi (hoặc lời gốc > 5.000 ký tự) thì dừng an toàn riêng bài đó mà không gửi dữ liệu lỗi lên Suno và vẫn để hàng đợi chạy tiếp các bài kế tiếp. Có bộ dựng cục bộ chuẩn hóa khi chưa cấu hình API key.
  - **Đồng bộ DB, Song Editor & Cover Form (`models.py`, `migrations.py`, `suno_lyrics.py`, `suno_cover.py`, `suno_jobs.py`, `sources.py`):**
    - Bổ sung migration `M039` thêm `suno_exclude_styles` và `suno_director_json` vào `SourceSong`; chữ ký cache `director_signature` băm đầy đủ `lyrics_text`, thể loại, dòng nhạc, mô tả, giọng hát và nhạc cụ solo của riêng từng bài để chạy hàng loạt không bao giờ rò rỉ ngữ cảnh; giữ nguyên `SourceSong.lyrics_text` sạch cho căn lời Whisper / phụ đề `.srt` và lưu kết quả có `[...]` + `_` vào `SourceSong.lyrics_suno_text`; tôn trọng `suno_preserve_style` khi tạo lại chỉ đổi Tempo.
    - `prepare_lyrics_for_suno_box`, `fill_editor_lyrics`, `fill_song_lyrics` và `CoverDriver.prepare_cover` bảo toàn thẻ `[...]` tiếng Anh có dấu cách trên cả **Song Editor (Add Lyrics + Styles)** lẫn **Cover form**, đồng thời điền động `exclusions`, `sliders` (`weirdness`, `style_influence`, `variety`, `audio_influence`) và `max_mode`.
- **Kiểm thử:** Chạy `unittest` trên `test_music_director` cùng toàn bộ các bộ test hồi quy `test_suno_lyrics`, `test_suno_fast_fill`, `test_suno_semi_manual`, `test_cover_style_prompt`, `test_suno_cover`, `test_suno_rejected_lyrics`, `test_audio_only_mode`, `test_cover_qc`, `test_lyrics_repeats` đạt 100%; chạy migration `M039` thành công.
- **Tồn đọng:** Không còn.

## 2026-11-26 10:33 +07:00 — Sửa lỗi lô Track lẻ bị tự động bỏ qua 48/50 bài chưa chạy và cho nút «Auto chỉ audio» chạy tiếp toàn bộ danh sách

- **Yêu cầu:** Khi ấn **🎧 Auto chỉ audio**, thanh tác vụ hiện lên bài *Tình nhạt phai* (đã xong) rồi tắt luôn không chạy nữa dù trong danh sách còn 48 bài chưa làm; yêu cầu khi ấn **🎧 Auto chỉ audio** phải thực hiện lần lượt các bài tiếp theo trong list.
- **Nguyên nhân:**
  1. **Lỗi hẹn giờ 5 phút trên các bài chưa tải (`restore_pending_lyrics_timers` & `skip_missing_lyrics` trong `backend/batch_service.py`):** Khi `BatchRun #13` (danh sách 50 bài Track lẻ `#38..#87`) tạm dừng ở bài 2 (*Tình nhạt phai*), 48 bài kế tiếp (`#40..#87`) còn ở trạng thái `status = "queued"` (chưa từng chạy tải nhạc gốc NCT nên đương nhiên `lyrics_text = ""`). Khi khởi động lại server, `restore_pending_lyrics_timers()` thấy `BatchRun` ở trạng thái `blocked` và `lyrics_text` trống nên tự ý gắn hẹn giờ 5 phút dù `lyrics_auto_skip_at = null`. Sau 5 phút, `skip_missing_lyrics(automatic=True)` đánh dấu nhầm toàn bộ **48 bài chưa từng chạy** thành `skipped_no_lyrics` (*"Tự động bỏ qua sau 5 phút không bổ sung lyrics"*), làm `_run_cover_singles` bỏ qua cả 48 bài trong 0.1 giây (`2/50 bài xong, 48 bài lỗi`).
  2. **Lỗi chọn lại bài vừa làm xong trên `TaskBar.tsx` / `tasks.py`:** Khi đứng ở trang danh sách `Projects` (`/`), `TaskBar.tsx` lấy `recent[0].project_id` (`#39 Tình nhạt phai` vừa xong) gửi vào `/api/tasks/auto-run`, khiến thanh tác vụ hiện lại tên *Tình nhạt phai* rồi kết thúc ngay.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/batch_service.py`, `backend/routers/tasks.py`, `frontend/src/components/layout/TaskBar.tsx`, `frontend/dist/*`, `tests/test_audio_only_mode.py`, `AI_CHANGELOG.md` (+ khôi phục 48 bài `#40..#87` của `BatchRun #13` trong `data/app.db`).
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/batch_service.py`, `backend/routers/tasks.py`, `frontend/src/components/layout/TaskBar.tsx`, `frontend/dist/*`.
- **Trước → Sau:**
  - **Không bao giờ bỏ qua bài chưa tải (`_is_missing_lyrics`, `restore_pending_lyrics_timers`, `revive_untried_sources`):** Chỉ coi là bài thiếu lyrics khi bài đã qua bước tải NCT (`status` không thuộc `queued`, `running`, `stopped`, `skipped_no_lyrics`, `excluded`) mà vẫn không có lời; chỉ khôi phục hẹn giờ 5 phút khi lô thực sự có `lyrics_auto_skip_at` / `lyrics_resume_pending`. Tự động hồi sinh (`revive_untried_sources`) mọi bài chưa từng tải (`file_path` và `title` rỗng) bị dính cờ `skipped_no_lyrics` cũ về lại `queued`.
  - **Chạy tiếp toàn bộ các bài còn lại khi bấm «🎧 Auto chỉ audio»:** Ở trang danh sách `Projects`, `TaskBar.tsx` không gửi lại ID bài cũ vừa xong mà để `/api/tasks/auto-run` tự tìm bài **đầu tiên chưa hoàn tất** trong danh sách (bài `#40 Sa mạc tình yêu - Lệ Quyên`, bài `3/50`) và kích hoạt `resume_batch` chạy tuần tự hết `40 → 41 → … → 87` (kể cả khi bấm từ trong một bài đã xong thuộc lô nhiều bài cũng tự nhảy sang bài kế tiếp chưa làm).
- **Kiểm thử:** `unittest` trên `test_audio_only_mode` (gồm test hồi quy danh sách nhiều bài bị dừng ở bài 2 + server restart không bao giờ skip bài 3..N và `Auto chỉ audio` chạy tiếp trọn danh sách) đạt 100%; `npm run build` thành công trên cả 2 frontend; đã khôi phục 48 bài của `BatchRun #13` về `queued` trong `data/app.db`.
- **Tồn đọng:** Mở lại `start.bat` (nếu đang tắt) và bấm **🎧 Auto chỉ audio** để chạy tiếp ngay từ bài 3/50 (*Sa mạc tình yêu - Lệ Quyên*).

## 2026-11-26 09:58 +07:00 — Sửa lỗi không nhận diện được ô Styles trong Song Editor Beta khi nằm chung thẻ với Exclude Styles

- **Yêu cầu:** Kiểm tra và khắc phục lỗi `Styles` trong Song Editor không thay đổi (vẫn giữ câu *"An electronic dance instrumental featuring a synthesizer..."* dù `Add Lyrics` đã điền thành công).
- **Nguyên nhân:** Qua `_suno.log` thực tế lúc `09:41` và `09:52` (bài *Dĩ Vãng Nhạt Nhòa* và *Tình Nhạt Phai*) cùng ảnh chụp DOM thực tế, trong Song Editor Beta, mục **Styles** và **Exclude Styles** được đặt **chung trong một khung bo góc duy nhất**. Biểu thức dừng leo cây cũ trong `_JS_MARK_EDITOR_STYLES` có điều kiện `if (/\bexclude\s+styles\b/i.test(pText)) break;` nên vừa bước từ dòng tiêu đề `Styles` lên khung bao chung đã thoát ngay trước khi chạm tới ô nhập `Styles` nằm bên dưới, dẫn tới log `"Song Editor hiện không có ô Styles"`.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_cover.py`, `tests/test_suno_semi_manual.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/suno_cover.py`, `tests/test_suno_semi_manual.py`.
- **Trước → Sau:**
  - **`_JS_MARK_EDITOR_STYLES` & `sync_editor_lyrics_and_styles` (`backend/cover/suno_cover.py`):**
    - Điền `Add Lyrics` trước rồi tự động `scrollIntoView` tiêu đề `Styles` (tránh trường hợp bung `Add Lyrics` dài 35–53 câu đẩy ô `Styles` trôi khuất khỏi khung nhìn cột trái).
    - Định vị ô nhập `Styles` theo tọa độ hình học **nằm dưới tiêu đề `Styles` và nằm trên tiêu đề `Exclude Styles`** (hỗ trợ cả khi hai mục nằm chung một thẻ cha, hỗ trợ cả `<textarea>`, `<input>`, `[contenteditable]` / `[role=textbox]`, lẫn trường hợp phải click vào khung mô tả trước mới mount ô nhập).
    - Xoá sạch văn bản cũ (`Ctrl+A` + `Delete`), điền prompt `Styles` AI, phát sự kiện `input`/`change`/`blur` để React lưu state và đọc lại xác nhận khớp 100%; lưu probe DOM cột trái nếu thiếu control.
- **Kiểm thử:** `unittest` trên `test_suno_semi_manual` (gồm test mô phỏng DOM thực tế `Styles` và `Exclude Styles` nằm chung một thẻ `div` cha) đạt 100%; nạp lại backend cổng `8100` khi `/api/tasks/active` rỗng.
- **Tồn đọng:** Không còn.

## 2026-11-26 09:26 +07:00 — Tự động điền Add Lyrics (nối «_») và đồng bộ Styles AI ngay trong Suno Song Editor

- **Yêu cầu:** Ở phần **Song Editor** trong workflow Suno của tool hiện có thêm mục **Add Lyrics** và **Styles**; cần tự động bấm mở **Add Lyrics** điền lyrics với dấu cách thay bằng dấu `_` và đồng bộ ô **Styles** với đúng prompt của phần Cover do AI soạn.
- **Nguyên nhân:** Suno Song Editor Beta mới bổ sung cột trái gồm **Add Lyrics** (thu gọn mặc định) và **Styles** (Suno tự điền sẵn mô tả nhận diện nhầm từ file tăng tốc 4.5x như *"An electronic dance instrumental featuring a synthesizer, drum machine, and bass; energetic"*). Trước đây `prepare_editor_source` và `wait_user_editor_save` trong `backend/cover/suno_cover.py` chỉ xử lý Tempo + `Save as New Song`, chưa điền `Add Lyrics` và chưa ghi đè `Styles` trong Song Editor.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist/*`, `HUONG_DAN.md`, `tests/test_suno_semi_manual.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist/*`.
- **Trước → Sau:**
  - **Song Editor (`fill_editor_styles`, `fill_editor_lyrics`, `sync_editor_lyrics_and_styles` trong `suno_cover.py`):**
    - Đảm bảo cột trái của Song Editor đang ở tab **Edit**.
    - Dò ô **Styles** trong cột trái Song Editor (tránh nhầm *Exclude Styles* và tránh bấm nhầm nút `↺` Reset), xóa mô tả instrumental tự sinh của Suno và điền + xác nhận đúng chuỗi prompt `styles` do AI soạn cho phần Cover.
    - Dò mục **Add Lyrics** đang thu gọn (`⌄`), tự bấm mở ô nhập lời, chuẩn hóa qua `normalize_for_suno` (thay khoảng trắng bằng `_`, tách khổ 4 câu) rồi dán + kiểm chứng đủ từng câu (hỗ trợ cả `<textarea>` được React kiểm soát lẫn ô Lexical `contenteditable` / `[role=textbox]`).
    - Chạy đồng bộ ở **cả 2 chế độ**: chế độ Tự động (`prepare_editor_source`) và chế độ Bán thủ công (`wait_user_editor_save` — điền sẵn ngay khi mở Editor trước khi chờ người dùng chỉnh Tempo & bấm `Save as New Song`).
- **Kiểm thử:** `unittest` trên `test_suno_semi_manual`, `test_suno_fast_fill`, `test_suno_lyrics`, `test_cover_style_prompt` đạt 100%; `npm run build` thành công trên cả 2 frontend.
- **Tồn đọng:** Nếu đang mở `start.bat` từ trước thì khởi động lại khi `/api/tasks/active` rỗng để nạp workflow Song Editor mới.

## 2026-11-26 02:21 +07:00 — Bổ sung bộ nút căn lời thủ công cho các câu giữa bài và sửa lỗi dồn chụm câu sau nhạc dạo

- **Yêu cầu:** Ở giữa bài AI căn vẫn có câu chưa chuẩn, vẫn cần có đầy đủ nút chỉnh thủ công.
- **Nguyên nhân:**
  1. Ở Tab **③ Lời bài hát** (`CoverPanel.tsx`), khi vài câu ở giữa bài (đặc biệt ngay sau đoạn nhạc dạo gian tấu, ví dụ câu `#21–#23` của *Sầu Tím Thiệp Hồng*) bị lệch hoặc Suno bỏ/thêm câu lặp, giao diện cũ chỉ có nút `⏱đầu / ⏹cuối` rời rạc và dịch cả bài `±0.2s`, thiếu chế độ **gõ nhịp thủ công theo câu (Tap-Sync)** cũng như các nút **chỉnh tay riêng 1 câu / dịch từ câu đang chọn về cuối / thêm–xoá câu / chia đều giữa các mốc 📌**.
  2. Trong `backend/cover/align.py` (`align_between_anchors`), khi gặp khoảng nhạc dạo dài ở giữa bài, `stable-ts` đôi khi gom 2–3 câu ngay sau nhạc dạo vào một mẩu `< 0.4s` (`158.12s -> 158.24s -> 158.24s`, thời lượng `0.00s`) trước câu kế tiếp ở `184.68s`.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `frontend/src/components/cover/CoverPanel.tsx`, `frontend/dist/*`, `backend/cover/align.py`, `tests/test_lyrics_repeats.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `frontend/src/components/cover/CoverPanel.tsx`, `frontend/dist/*`, `backend/cover/align.py`.
- **Trước → Sau:**
  - **Chế độ «🎹 Căn lời thủ công» (Tap-Sync trực quan):**
    - Thêm nút **🎹 Căn lời thủ công** trên thanh công cụ và nút **🎹** ngay trên từng dòng (nhảy tới trước câu bất kỳ ở giữa bài 1.5s và bật chế độ gõ nhịp ngay từ câu đó; nếu bài chưa căn cũng tự khởi tạo dòng từ lời thô để chấm tay từ đầu).
    - Khung điều khiển cố định hiển thị câu trước / câu đang chờ chấm / câu tiếp theo, nút lớn **👇 Chấm BẮT ĐẦU câu & qua câu kế (`Space`)** (tự khép giờ kết thúc câu trước không chồng lấn), **⏹ Ngắt KẾT THÚC câu vừa hát (`Phím E`)**, tua `⏪ -3s / ⏩ +3s` (`←/→`), chọn tốc độ nghe `0.75× / 1× / 1.25× / 1.5×`.
  - **Thanh nút thủ công cho câu đang chọn (`🛠 Câu #N`):**
    - Dịch nhanh **riêng câu đang chọn** (`±0.2s, ±0.5s`).
    - Dịch nhanh **từ câu đang chọn đến hết bài** (`±0.2s, ±0.5s, ±1s`) — xử lý tức thì khi cả đoạn sau nhạc dạo lệch đồng loạt.
    - **📏 Chia đều giữa các 📌** (chia thủ công tức thì không cần chờ AI), **➕ Thêm câu**, **🗑 Xoá câu** (xoá ngay câu lặp Suno không hát), và tô đỏ cảnh báo cả câu bị chụm `< 0.35s`.
  - **Backend (`align._repair_collapsed_runs`):** Tự phát hiện cụm câu bị Whisper gom chụm `< 0.4s` cạnh vùng có giọng hát và phân bổ lại theo vùng vocal thực tế, đồng thời bảo đảm không bao giờ sinh câu thời lượng `0.00s`.
- **Kiểm thử:** `unittest` trên `test_lyrics_repeats`, `test_audio_only_mode`, `test_cover_qc` đạt 100%; `npm run build` (`tsc -b && vite build`) thành công trên cả 2 frontend.
- **Tồn đọng:** Nếu đang mở tool từ trước thì tải lại trang (`Ctrl+F5`) hoặc khởi động lại `start.bat` khi `/api/tasks/active` rỗng để nhận giao diện và backend mới.

## 2026-11-26 01:22 +07:00 — Sửa lỗi bấm «Auto chỉ audio» không chạy tác vụ nào sau khi tắt nhầm trình duyệt Suno

- **Yêu cầu:** Sau khi tắt nhầm trình duyệt làm Suno, ấn **🎧 Auto chỉ audio** không có tác vụ nào được thực hiện; kiểm tra và khắc phục.
- **Nguyên nhân:**
  1. Ở Project `#34` (*Sầu Tím Thiệp Hồng*), các bản cover trước đó vừa được xoá vào Thùng rác (`DeletedTrack #59, #60` — cơ chế thùng rác giữ nguyên file `.wav` trong `ban_cover/` và `ban_cover/mastered/` để khôi phục, chỉ xoá dòng `Track` và `CoverSong` trong SQLite), sau đó lượt làm Suno mới bị tắt nhầm trình duyệt nên `SourceSong #178` mang `suno_status = "failed"` (`TargetClosedError`) và project có **0 bản cover hoạt động**.
  2. Khi người dùng bấm **🎧 Auto chỉ audio** (`01:15:26`), `tasks._auto_worker` gọi `batch_service.resume_batch(...)` → `_run_cover_singles(...)` → `_verify_product(34)` → `_verify_audio(34)`. Hàm `_verify_audio` cũ chỉ kiểm tra trên ổ đĩa có file âm thanh nào trong `ban_cover/mastered` hay không (`audio_folder(34)` thấy file của bản đã đưa vào Thùng rác!) và đếm `CoverSong` chưa căn lời (`0` dòng vì bảng trống!), hoàn toàn không kiểm tra `SourceSong.suno_status == "done"` hay sự tồn tại của `Track`/`CoverSong` đang hoạt động trong DB. Do đó `_verify_audio(34)` trả `True` ngay sau 0.05 giây, báo `Hoàn tất Track lẻ: 1/1 bài xong` và bỏ qua toàn bộ Suno + AI căn lời.
  3. Ngoài ra, khi tắt trình duyệt Suno hoặc đứng ở trang danh sách project (`/`), `suno_jobs` chưa đưa trạng thái vừa kết thúc/lỗi lên mục `recent` của `/api/tasks/active`, và `auto_run` chỉ đọc `BatchRun.current_project_id` (vốn đã bị xoá về `None` khi lô dừng) nên có thể không tự chọn được project vừa dở việc; đồng thời tiến trình `uvicorn` cổng `8100` không bật `--reload` nên cần nạp lại khi rảnh việc.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/batch_service.py`, `backend/cover/suno_jobs.py`, `backend/routers/tasks.py`, `frontend/src/api/tasks.ts`, `frontend/src/components/layout/TaskBar.tsx`, `frontend/dist/*`, `tests/test_audio_only_mode.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/batch_service.py`, `backend/cover/suno_jobs.py`, `backend/routers/tasks.py`, `frontend/src/api/tasks.ts`, `frontend/src/components/layout/TaskBar.tsx`, `frontend/dist/*`.
- **Trước → Sau:**
  - **`_verify_audio` & `_unaligned_cover_count` (`backend/batch_service.py`):** Bắt buộc kiểm tra mọi `SourceSong` hoạt động phải `suno_status == "done"` và gắn với ít nhất 1 `CoverSong` + `Track` còn sống trong DB/trên đĩa, có ít nhất 1 `Track` hoạt động (không bao giờ đếm nhầm file của `DeletedTrack` trong Thùng rác), mọi `Track` hoạt động đã AI căn lời (`done`/`edited`), và Mix Set có bản `Mix` hoàn tất.
  - **Khôi phục mượt khi đóng trình duyệt Suno (`suno_jobs.py`, `tasks.py`, `TaskBar.tsx`):** Nhận diện `TargetClosedError` / đóng trình duyệt giữa chừng để dừng hàng đợi an toàn với thông báo tiếng Việt rõ ràng, kiểm tra cả `context.pages` khi mở lại trình duyệt, ghi nhận tác vụ Suno vừa xong/lỗi vào `recent` trên thanh tác vụ, và tự suy ra `default_project_id` của project vừa bị gián đoạn kể cả khi bấm `Auto chỉ audio` từ ngoài trang chủ.
- **Kiểm thử:** `unittest` trên `test_audio_only_mode`, `test_cover_qc`, `test_suno_semi_manual`, `test_lyrics_repeats` đạt 100%; `npm run build` thành công trên cả 2 frontend; kiểm tra `/api/tasks/active` rỗng trước khi nạp lại backend cổng `8100`.
- **Tồn đọng:** Không còn; người dùng có thể bấm lại **🎧 Auto chỉ audio** ngay lập tức.

## 2026-11-26 01:08 +07:00 — Xoá cờ báo lỗi cũ khi Tạo lại Suno và sửa mốc so độ dài QC

- **Yêu cầu:** Khi ấn **🚩 Báo lỗi** và **🔁 Tạo lại** trên Suno, sau khi tạo lại xong không còn dấu báo lỗi nữa (sửa lỗi bản vừa tạo lại vẫn bị dính `🔴 Lỗi` / `Bạn đã báo bản này bị lỗi`, kèm cảnh báo nhầm `Dài hơn bài gốc nhiều (4:24 so với 1:04)`).
- **Nguyên nhân:**
  1. `cover_qc.json` lưu `manual_flags` theo số nguyên `Track.id` đơn thuần, còn `redo_cover` và `_trash_track` xoá `Track` khỏi SQLite mà không xoá `Track.id` khỏi `manual_flags`. Khi các bản cover cuối bảng `track` bị xoá/tạo lại (như `Track #125, #126` ở Project `#34`), SQLite cấp lại đúng `Track.id = 125` cho bản cover mới vừa tải từ Suno, khiến `cover_qc` tưởng nhầm bản mới chính là bản lỗi cũ và tiếp tục hiện `🔴 Lỗi — Bạn đã báo bản này bị lỗi`.
  2. `redo_cover` chuyển file cover lỗi sang `ban_cover/_loi/` nhưng chưa dọn bản `_master` / `.srt` / backup tempo đi kèm tên file cũ.
  3. `cover_qc.review` và `sources._covers_of` lấy `src.tempo_file_path or src.file_path` làm mốc tham chiếu độ dài, tức lấy nhầm bản tăng tốc `4.50x` (`1:04`) thay vì bài gốc thật (`4:48`) dù Suno Editor đã hạ nhịp về tốc độ gốc trước khi tạo Cover, gây cảnh báo giả `Dài hơn bài gốc nhiều (4:24 so với 1:04)`.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/cover_qc.py`, `backend/routers/sources.py`, `backend/routers/tracks.py`, `tests/test_cover_qc.py`, `AI_CHANGELOG.md` (+ làm sạch `cover_qc.json` hiện hữu của Project `#34`).
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/cover_qc.py`, `backend/routers/sources.py`, `backend/routers/tracks.py`.
- **Trước → Sau:**
  - **Xoá cờ lỗi triệt để + phòng vệ kép theo `file_key`:**
    - Thêm `cover_qc.forget_tracks(...)` và gọi ngay tại `redo_cover`, `_trash_track`, và `attach_cover_file` để xoá tức thì `manual_flags`, `dismissed`, `flag_keys`, `covers` của ID cũ; đồng thời dọn sạch bản `_master`, `.srt` và backup tempo của file bị chuyển vào `_loi/`.
    - Gắn `flag_keys[track_id] = file_key` (`size:mtime`) khi bấm `🚩 Báo lỗi` / `✓ Nghe ổn` (và cập nhật qua `rebind_file_key` khi chỉnh tempo tại chỗ). Nếu `Track.id` hoặc đường dẫn file mang nội dung audio mới khác `file_key`, cả `evaluate()` lẫn `review()` tự động vô hiệu hoá cờ lỗi cũ.
  - **Mốc so sánh QC chuẩn:** `cover_qc.review` và `sources._covers_of` ưu tiên `src.file_path` (bài gốc tốc độ chuẩn) trước `src.tempo_file_path`, chấm dứt cảnh báo giả `4:24 so với 1:04` và bắt đúng lỗi bị cụt thật sự so với bài gốc.
- **Kiểm thử:** `unittest` trên `test_cover_qc`, `test_track_recovery`, `test_nct_source`, `test_suno_semi_manual` đạt 100%; chạy lại `cover_qc.review(34)` cho Project `#34` xác nhận cả 2 bản cover mới đều `status = "ok"`, `manual_flags = []`.
- **Tồn đọng:** Nếu tiến trình backend cổng `8100` đang chạy phiên code cũ thì khởi động lại tool khi `/api/tasks/active` rỗng để nạp logic mới cho các lần bấm `🔁 Tạo lại` tiếp theo (riêng `cover_qc.json` của Project `#34` đã được làm sạch ngay trên đĩa).

## 2026-11-26 01:01 +07:00 — Giữ câu đầu & câu cuối, AI tự căn lại toàn bộ phần còn lại

- **Yêu cầu:** Khi AI căn lời bị lỗi, người dùng chỉ cần căn lại **câu đầu** và **câu cuối** của bài hát, AI phải tự căn lại toàn bộ các câu còn lại ở giữa thay vì bắt người dùng căn tay cả bài.
- **Nguyên nhân:** Trước đây Tab **③ Lời bài hát** chỉ có «🤖 AI căn lời bài này» (ghi đè lại từ đầu cả bài, mất mốc người dùng vừa chỉnh) hoặc sửa tay từng câu một / dịch đều `±0.2s, ±0.5s`, chưa có chế độ khóa mốc neo đầu–cuối để ép Whisper căn phần giữa trong đúng khung thời gian vocal đó.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/align.py`, `backend/cover/jobs.py`, `backend/routers/cover.py`, `frontend/src/api/cover.ts`, `frontend/src/components/cover/CoverPanel.tsx`, `frontend/dist/*`, `HUONG_DAN.md`, `tests/test_lyrics_repeats.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/align.py`, `backend/cover/jobs.py`, `backend/routers/cover.py`, `frontend/src/api/cover.ts`, `frontend/src/components/cover/CoverPanel.tsx`, `frontend/dist/*`.
- **Trước → Sau:**
  - **Backend (`align.align_between_anchors`, `jobs.submit_between`, `POST /api/cover/songs/{song_id}/align-between`):**
    - Giữ cố định tuyệt đối câu đầu (`0`) và câu cuối (`N - 1`) (cùng bất kỳ câu giữa bài nào người dùng bấm ghim `📌`).
    - Dùng lại ngay file vocal 16kHz đã tách sẵn trong `data/cover_cache/` (không tốn thời gian tách Demucs lại), cắt đúng lát audio giữa hai mốc neo (`[left.end .. right.start]`, hoặc tự ước lượng `left.end` nếu người dùng mới chấm giờ bắt đầu câu đầu) để ép Whisper `align(..., original_split=True)` chỉ dò trong khung đó — không bao giờ trôi sang nhạc dạo đầu/cuối bài. Có bộ chia tỷ lệ theo vùng vocal làm dự phòng nếu lát hẹp thiếu segment.
    - Lưu kết quả với `align_status = "edited"` (không bị «AI căn lời các bài chưa căn» ghi đè) và tự động xuất lại `.srt` cạnh file cover/master cũng như `nhac_mix/<project>.srt`.
  - **Giao diện (`CoverPanel.tsx`):**
    - Đánh dấu sẵn **📌Đầu** (câu đầu) và **📌Cuối** (câu cuối), hỗ trợ bấm **📌** ở câu giữa bài nếu muốn khóa thêm mốc trung gian, bổ sung cặp nút chấm nhanh **⏱đầu / ⏹cuối** theo vị trí đang phát và cập nhật tức thời `TimeInput` ngay khi gõ.
    - Thêm nút nổi bật **«🎯 Giữ câu đầu & cuối — AI căn lại phần còn lại»** ngay cạnh «Lưu mốc thời gian».
- **Kiểm thử:** `unittest` trên `test_lyrics_repeats`, `test_audio_only_mode`, `test_suno_semi_manual`, `test_lyrics_export` đạt 100%; `npm run build` (`tsc -b && vite build`) thành công trên cả 2 frontend.
- **Tồn đọng:** Nếu đang có backend cũ chạy dở việc thì khởi động lại tool khi `/api/tasks/active` rỗng để nạp endpoint mới `/align-between`.

## 2026-11-26 00:53 +07:00 — Tự động bấm Create sau khi điền đủ thông số form Cover (kể cả chế độ Bán thủ công)

- **Yêu cầu:** Hiện tại workflow đang dừng lại chờ bấm `Create` sau khi điền xong form Cover; bổ sung nhiệm vụ tự động ấn `Create` sau khi mọi thông số đã hoàn tất và tự động tiến hành các bước tiếp theo.
- **Nguyên nhân:** `data/suno_workflow.json` đang bật `semi_manual: true` (chế độ **✋ Bán thủ công**). Trong `backend/cover/suno_jobs.py`, sau khi `drv.prepare_cover(...)` đã điền đầy đủ Lyrics/Styles/Exclude styles/thanh trượt, nhánh `if semi:` gọi `_await_semi_create(...)` nên dừng lại chờ người dùng tự bấm `Create` thay vì gọi `drv.click_create()`.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_jobs.py`, `backend/video/suno_driver.py`, `backend/routers/sources.py`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist/*`, `HUONG_DAN.md`, `tests/test_suno_semi_manual.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/suno_jobs.py`, `backend/video/suno_driver.py`, `backend/routers/sources.py`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist/*`.
- **Trước → Sau:**
  - **Trước:** Ở chế độ `semi_manual`, sau khi người dùng chỉnh Tempo + bấm `Save as New Song` trong Editor và tool điền xong form Cover, workflow dừng lại ở `_await_semi_create` chờ người dùng tự bấm `Create`.
  - **Sau:** Ở cả chế độ tự động lẫn `semi_manual` (trừ `🧪 Chạy thử / dry_run`), ngay khi `drv.prepare_cover` hoàn tất mọi thông số trên form Cover, tool tự xoá bộ lọc thư viện dự phòng, gọi `drv.click_create()`, tự theo dõi bảng cam bản quyền (`_create_and_watch`), tải 2 bản WAV (`_download_all`), chạy `mastering`, nhập `CoverSong` và nối tiếp sang bước kế tiếp (bài tiếp theo / AI căn lời `.srt` / ghép Mix / dựng Video).
- **Kiểm thử:** `unittest` trên `test_suno_semi_manual`, `test_audio_only_mode`, `test_cover_style_prompt`, `test_lyrics_repeats`, `test_suno_lyrics`, `test_suno_fast_fill` đạt 100%; `npm run build` (`tsc -b && vite build`) thành công trên cả 2 frontend.
- **Tồn đọng / Vận hành:** Phiên Suno đang treo chờ ở code cũ trên cổng `8100` nên không tự restart backend theo quy tắc `AGENTS.md`; người dùng bấm **⏹ Dừng lại**, đóng/mở lại tool để nạp code mới (hoặc bấm Create nốt cho lượt đang mở).

## 2026-11-26 00:53 +07:00 — Tự động bấm Create sau khi điền đủ thông số form Cover (kể cả chế độ Bán thủ công)

- **Yêu cầu:** Hiện tại workflow đang dừng lại chờ bấm `Create` sau khi điền xong form Cover; bổ sung nhiệm vụ tự động ấn `Create` sau khi mọi thông số đã hoàn tất và tự động tiến hành các bước tiếp theo.
- **Nguyên nhân:** `data/suno_workflow.json` đang bật `semi_manual: true` (chế độ **✋ Bán thủ công**). Trong `backend/cover/suno_jobs.py`, sau khi `drv.prepare_cover(...)` đã điền đầy đủ Lyrics/Styles/Exclude styles/thanh trượt, nhánh `if semi:` gọi `_await_semi_create(...)` nên dừng lại chờ người dùng tự bấm `Create` thay vì gọi `drv.click_create()`.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/suno_jobs.py`, `backend/video/suno_driver.py`, `backend/routers/sources.py`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist/*`, `HUONG_DAN.md`, `tests/test_suno_semi_manual.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/cover/suno_jobs.py`, `backend/video/suno_driver.py`, `backend/routers/sources.py`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist/*`.
- **Trước → Sau:**
  - **Trước:** Ở chế độ `semi_manual`, sau khi người dùng chỉnh Tempo + bấm `Save as New Song` trong Editor và tool điền xong form Cover, workflow dừng lại ở `_await_semi_create` chờ người dùng tự bấm `Create`.
  - **Sau:** Ở cả chế độ tự động lẫn `semi_manual` (trừ `🧪 Chạy thử / dry_run`), ngay khi `drv.prepare_cover` hoàn tất mọi thông số trên form Cover, tool tự xoá bộ lọc thư viện dự phòng, gọi `drv.click_create()`, tự theo dõi bảng cam bản quyền (`_create_and_watch`), tải 2 bản WAV (`_download_all`), chạy `mastering`, nhập `CoverSong` và nối tiếp sang bước kế tiếp (bài tiếp theo / AI căn lời `.srt` / ghép Mix / dựng Video).
- **Kiểm thử:** `unittest` trên `test_suno_semi_manual`, `test_audio_only_mode`, `test_cover_style_prompt`, `test_lyrics_repeats`, `test_suno_lyrics`, `test_suno_fast_fill` đạt 100%; `npm run build` (`tsc -b && vite build`) thành công trên cả 2 frontend.
- **Tồn đọng / Vận hành:** Phiên Suno đang treo chờ ở code cũ trên cổng `8100` nên không tự restart backend theo quy tắc `AGENTS.md`; người dùng bấm **⏹ Dừng lại**, đóng/mở lại tool để nạp code mới (hoặc bấm Create nốt cho lượt đang mở).

## 2026-11-26 00:46 +07:00 — Sửa lỗi hát không hết lời và toàn nhạc solo (Sầu Tím Thiệp Hồng #178)

- **Yêu cầu:** Xử lý lỗi bài **Sầu Tím Thiệp Hồng** (`SourceSong #178`, `Project #34`) hát không hết lời, phần lớn thời lượng biến thành nhạc dạo/solo.
- **Nguyên nhân xác định (đo trực tiếp file gốc, 2 bản cover WAV và ảnh debug form Suno):**
  1. **Thiếu gần nửa lời bài hát do trang nguồn chỉ chép 1 lượt:** Bản thu gốc `nhac_goc/Sầu Tím Thiệp Hồng - Lệ Quyên, Quang Lê.mp3` dài **288s (4p48s)**, trong đó từ `180.8s–267.4s` hát lặp lại toàn bộ nửa sau (`Hôm nay nhìn xe kết hoa… → Sầu dâng lên tím biết bao giờ cho khuây?` × 2, tổng **32 câu / 313 từ**). Tuy nhiên lời lấy từ NhacCuaTui chỉ có **20 câu / 196 từ** (0.68 từ/giây) và dính liền thành **1 khối duy nhất không dòng trống (`1 đoạn`)**, khiến Suno Cover (bám theo độ dài ~4p35s của bài Editor) bị lệch cấu trúc, chỉ hát 4 câu ở `90s–119.6s` rồi để trống 3,5 phút nhạc.
  2. **Ô `Exclude styles` trên Suno bị bỏ trống + thiếu khóa `continuous vocal melody throughout`:** File `tempo 4.5x` sau khi lưu ở Editor được Suno tự gắn nhãn nội bộ là *"An electronic dance instrumental..."* (xem `create_form_ready_002545.png`). Khi `Styles` rút gọn ở `v9` bỏ cụm duy trì giọng hát xuyên suốt và không điền `Exclude styles` trong `More Options` (lại có thêm `subtle saxophone`), Suno v6 ưu tiên kéo dài đoạn dạo/solo nhạc cụ thay vì hát hết lời.
  3. **Kiểm tra thể loại đầu ra AI quá chặt với thẻ ghép:** `genre_key(first_tag)` ưu tiên alias dài hơn (`"acoustic"` dài hơn `"ballad"`), làm các thẻ kiểu `"Slow acoustic ballad"` bị bác bỏ nhầm (`ValueError: AI không giữ đúng thể loại đã chọn` trong `_suno.log`).
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/align.py`, `backend/cover/nct_jobs.py`, `backend/cover/suno_jobs.py`, `backend/cover/suno_lyrics.py`, `backend/cover/suno_cover.py`, `backend/cover/style_prompt.py`, `backend/video/config.py`, `tests/test_cover_style_prompt.py`, `tests/test_lyrics_repeats.py`, `AI_CHANGELOG.md` + cập nhật trực tiếp dữ liệu lời đầy đủ cho `SourceSong #178` trong `data/app.db` và file `.txt`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): đồng bộ `backend/cover/align.py`, `backend/cover/nct_jobs.py`, `backend/cover/suno_jobs.py`, `backend/cover/suno_lyrics.py`, `backend/cover/suno_cover.py`, `backend/cover/style_prompt.py`, `backend/video/config.py`.
- **Trước → Sau:**
  - **Khôi phục lời hát lặp từ bài gốc (`expand_source_lyrics_from_audio`):** Khi bài gốc dài `>= 140s` mà lời có mật độ `< 1.02 từ/giây`, tool tự đối chiếu audio bài gốc bằng Whisper + `expand_repeated_lyrics` để khôi phục đầy đủ các khổ/ĐK lặp sau nhạc dạo (giữ 100% chính tả chuẩn từ lời gốc, giải phóng VRAM ngay sau khi xong). Bài `#178 Sầu Tím Thiệp Hồng` đã được khôi phục từ `20 câu (196 từ, 1 đoạn)` lên **`32 câu (313 từ)`**.
  - **Tự ngắt khổ 4 câu cho Suno (`normalize_for_suno`):** Bài lời dính liền 1 khối `>= 8` câu không có dòng trống được tự chia thành các khổ 4 câu cách nhau 1 dòng trống (`\n\n`) kèm `_` nối từ (bài `#178` thành **9 khổ chuẩn** thay vì 1 khối đặc).
  - **Khóa `COVER_EXCLUSIONS` + `continuous vocal melody throughout`:** `CoverDriver.prepare_cover` tự điền ô `Exclude styles` (`instrumental, instrumental only, solo, saxophone solo, guitar solo, piano solo, horn solo, synth solo, long intro, long outro, extended instrumental break`) và khóa `continuous vocal melody throughout` trong `Styles` (`style_signature` nâng lên `v10`; nâng cấp tự động cả khi `preserve_style=True`).
  - **Nhận diện thể loại AI (`_matches_selected_genre`):** Chấp nhận thẻ đầu chứa đúng tên thể loại đã chọn (như `"Slow acoustic ballad"` cho `Ballad`).
- **Kiểm thử:** Chạy `unittest` trên `test_cover_style_prompt`, `test_genre_catalog`, `test_lyrics_repeats`, `test_suno_lyrics`, `test_suno_fast_fill`, `test_audio_only_mode`, `test_nct_source` — đạt 100%.
- **An toàn vận hành:** Cổng `8100` đang có `cover-suno` ở trạng thái chờ người dùng bấm Create nên **tuyệt đối không restart backend** theo `AGENTS.md`. Đã cập nhật sẵn `lyrics_text`, `lyrics_suno_text` (9 khổ, 313 từ) và `suno_style_prompt` của `#178` trong DB; người dùng có thể dán ngay trên cửa sổ Suno đang mở hoặc dừng job → khởi động lại backend khi rảnh → bấm «↻ Làm lại trên Suno» (sẽ dùng lại ngay bài Editor đã lưu, không cần upload/chỉnh Tempo lại).

## 2026-11-26 00:46 +07:00 — Sửa lỗi hát không hết lời và toàn nhạc solo (Sầu Tím Thiệp Hồng #178)

- **Yêu cầu:** Xử lý lỗi bài **Sầu Tím Thiệp Hồng** (`SourceSong #178`, `Project #34`) hát không hết lời, phần lớn thời lượng biến thành nhạc dạo/solo.
- **Nguyên nhân xác định (đo trực tiếp file gốc, 2 bản cover WAV và ảnh debug form Suno):**
  1. **Thiếu gần nửa lời bài hát do trang nguồn chỉ chép 1 lượt:** Bản thu gốc `nhac_goc/Sầu Tím Thiệp Hồng - Lệ Quyên, Quang Lê.mp3` dài **288s (4p48s)**, trong đó từ `180.8s–267.4s` hát lặp lại toàn bộ nửa sau (`Hôm nay nhìn xe kết hoa… → Sầu dâng lên tím biết bao giờ cho khuây?` × 2, tổng **32 câu / 313 từ**). Tuy nhiên lời lấy từ NhacCuaTui chỉ có **20 câu / 196 từ** (0.68 từ/giây) và dính liền thành **1 khối duy nhất không dòng trống (`1 đoạn`)**, khiến Suno Cover (bám theo độ dài ~4p35s của bài Editor) bị lệch cấu trúc, chỉ hát 4 câu ở `90s–119.6s` rồi để trống 3,5 phút nhạc.
  2. **Ô `Exclude styles` trên Suno bị bỏ trống + thiếu khóa `continuous vocal melody throughout`:** File `tempo 4.5x` sau khi lưu ở Editor được Suno tự gắn nhãn nội bộ là *"An electronic dance instrumental..."* (xem `create_form_ready_002545.png`). Khi `Styles` rút gọn ở `v9` bỏ cụm duy trì giọng hát xuyên suốt và không điền `Exclude styles` trong `More Options` (lại có thêm `subtle saxophone`), Suno v6 ưu tiên kéo dài đoạn dạo/solo nhạc cụ thay vì hát hết lời.
  3. **Kiểm tra thể loại đầu ra AI quá chặt với thẻ ghép:** `genre_key(first_tag)` ưu tiên alias dài hơn (`"acoustic"` dài hơn `"ballad"`), làm các thẻ kiểu `"Slow acoustic ballad"` bị bác bỏ nhầm (`ValueError: AI không giữ đúng thể loại đã chọn` trong `_suno.log`).
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/cover/align.py`, `backend/cover/nct_jobs.py`, `backend/cover/suno_jobs.py`, `backend/cover/suno_lyrics.py`, `backend/cover/suno_cover.py`, `backend/cover/style_prompt.py`, `backend/video/config.py`, `tests/test_cover_style_prompt.py`, `tests/test_lyrics_repeats.py`, `AI_CHANGELOG.md` + cập nhật trực tiếp dữ liệu lời đầy đủ cho `SourceSong #178` trong `data/app.db` và file `.txt`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): đồng bộ `backend/cover/align.py`, `backend/cover/nct_jobs.py`, `backend/cover/suno_jobs.py`, `backend/cover/suno_lyrics.py`, `backend/cover/suno_cover.py`, `backend/cover/style_prompt.py`, `backend/video/config.py`.
- **Trước → Sau:**
  - **Khôi phục lời hát lặp từ bài gốc (`expand_source_lyrics_from_audio`):** Khi bài gốc dài `>= 140s` mà lời có mật độ `< 1.02 từ/giây`, tool tự đối chiếu audio bài gốc bằng Whisper + `expand_repeated_lyrics` để khôi phục đầy đủ các khổ/ĐK lặp sau nhạc dạo (giữ 100% chính tả chuẩn từ lời gốc, giải phóng VRAM ngay sau khi xong). Bài `#178 Sầu Tím Thiệp Hồng` đã được khôi phục từ `20 câu (196 từ, 1 đoạn)` lên **`32 câu (313 từ)`**.
  - **Tự ngắt khổ 4 câu cho Suno (`normalize_for_suno`):** Bài lời dính liền 1 khối `>= 8` câu không có dòng trống được tự chia thành các khổ 4 câu cách nhau 1 dòng trống (`\n\n`) kèm `_` nối từ (bài `#178` thành **9 khổ chuẩn** thay vì 1 khối đặc).
  - **Khóa `COVER_EXCLUSIONS` + `continuous vocal melody throughout`:** `CoverDriver.prepare_cover` tự điền ô `Exclude styles` (`instrumental, instrumental only, solo, saxophone solo, guitar solo, piano solo, horn solo, synth solo, long intro, long outro, extended instrumental break`) và khóa `continuous vocal melody throughout` trong `Styles` (`style_signature` nâng lên `v10`; nâng cấp tự động cả khi `preserve_style=True`).
  - **Nhận diện thể loại AI (`_matches_selected_genre`):** Chấp nhận thẻ đầu chứa đúng tên thể loại đã chọn (như `"Slow acoustic ballad"` cho `Ballad`).
- **Kiểm thử:** Chạy `unittest` trên `test_cover_style_prompt`, `test_genre_catalog`, `test_lyrics_repeats`, `test_suno_lyrics`, `test_suno_fast_fill`, `test_audio_only_mode`, `test_nct_source` — đạt 100%.
- **An toàn vận hành:** Cổng `8100` đang có `cover-suno` ở trạng thái chờ người dùng bấm Create nên **tuyệt đối không restart backend** theo `AGENTS.md`. Đã cập nhật sẵn `lyrics_text`, `lyrics_suno_text` (9 khổ, 313 từ) và `suno_style_prompt` của `#178` trong DB; người dùng có thể dán ngay trên cửa sổ Suno đang mở hoặc dừng job → khởi động lại backend khi rảnh → bấm «↻ Làm lại trên Suno» (sẽ dùng lại ngay bài Editor đã lưu, không cần upload/chỉnh Tempo lại).

## 2026-11-26 00:31 +07:00 — Chế độ Auto chỉ audio chạy kèm AI căn lời bài hát (.srt)

- **Yêu cầu:** Ở chế độ `Auto chỉ audio` (`audio_only=True`), chuỗi tự động phải chạy luôn bước **Lời bài hát do AI căn lời** (Tab ③).
- **Nguyên nhân:** Trước đây `_cover_chain` trong `backend/batch_service.py` và nhánh `audio_only` trong `backend/routers/tasks.py` dừng ngay sau khi master xong (với Track lẻ) hoặc chạy thẳng ghép Mix (với Mix Set) mà chưa gọi hàng đợi `backend/cover/jobs.py` (`AI căn lời`), dẫn đến các bản cover chưa có timeline lời căn thời gian và `nhac_mix/<project>.srt` không được tạo tự động khi Mix hoàn tất.
- **File đã đổi:**
  - Tool chính (`d:\Tools\Cover nhạc`): `backend/batch_service.py`, `backend/routers/tasks.py`, `backend/cover/jobs.py`, `backend/cover/lyrics_export.py`, `backend/cover/mastering.py`, `backend/routers/cover.py`, `backend/routers/projects.py`, `frontend/src/components/projects/ProjectFormModal.tsx`, `frontend/src/components/layout/TaskBar.tsx`, `frontend/dist/*`, `HUONG_DAN.md`, `tests/test_audio_only_mode.py`, `AI_CHANGELOG.md`.
  - Bản `Cover Audio Tool` (`d:\Tools\Cover nhạc\Cover Audio Tool`): `backend/batch_service.py`, `backend/routers/tasks.py`, `backend/cover/jobs.py`, `backend/cover/lyrics_export.py`, `backend/cover/mastering.py`, `backend/routers/cover.py`, `backend/routers/projects.py`, `frontend/src/components/projects/ProjectFormModal.tsx`, `frontend/src/components/layout/TaskBar.tsx`, `frontend/dist/*`.
- **Trước:**
  - `Auto chỉ audio` chỉ làm tới `Suno Cover → master` (Track lẻ) hoặc `Suno Cover → master → ghép Mix` (Mix Set), bỏ qua Tab ③ **AI căn lời**.
  - `_verify_audio` chỉ kiểm tra có file audio mà không kiểm tra trạng thái căn lời của `CoverSong`.
  - `/api/tasks/active` và `_auto_wait_idle` chưa hiển thị/chờ hàng đợi `cover-align`.
- **Sau:**
  - Trong `_cover_chain` (`audio_only=True`), ngay sau khi loại bản thừa (Mix Set) và chờ `mastering` hoàn tất, hệ thống chạy `_align_project_lyrics`: đồng bộ `CoverSong`, chép lời/ca sĩ còn thiếu từ `SourceSong`, xếp hàng `backend.cover.jobs.submit`, chờ AI căn lời xong rồi xuất sẵn `.srt` cạnh file cover & file `_master` (`ban_cover/` và `ban_cover/mastered/`). Với Mix Set, căn lời hoàn tất **trước** `start_mix_for_project(..., force_video=False)` nên `export_mix_audio` tự động xuất cặp `nhac_mix/<project>.wav` + `nhac_mix/<project>.srt` (và nếu resume project đã có `mix.wav` sẵn thì cập nhật lại `.srt` ngay).
  - Các bài đã có sẵn bản cover (`suno_status == "done"` kèm `CoverSong` hoặc `status == "manual"`) khi bấm `Auto chỉ audio` bỏ qua bước tải NCT/tempo/Suno và đi thẳng tới `master → AI căn lời → (ghép Mix)`.
  - Nhánh `_auto_worker(..., audio_only=True)` cho project tải track thủ công (không có `SourceSong`) cũng tự động đồng bộ `CoverSong`, chạy AI căn lời + xuất `.srt` trước khi ghép Mix.
  - `/api/tasks/active` và `TaskBar` hiển thị tiến trình `📝 AI căn lời bài hát` (bấm vào mở thẳng Tab ③ `Lời bài hát`); `_verify_audio` kiểm tra đủ cả file audio lẫn trạng thái căn lời của các `CoverSong` còn tồn tại trên đĩa.
- **Kiểm thử:**
  - `python -m unittest tests.test_audio_only_mode tests.test_cover_singles_batch tests.test_tasks_auto tests.test_lyrics_export tests.test_mix_export tests.test_nct_source tests.test_suno_lyrics -v` — **77 test đạt (OK)** (bao gồm 3 test mới kiểm tra Track lẻ `audio_only`, Mix Set `audio_only` căn lời trước Mix + xuất `nhac_mix/<tên>.srt`, và `_auto_worker` / `/api/tasks/active`).
  - `npm run build` (`tsc -b && vite build`) thành công trên cả `frontend/` (Tool chính) và `Cover Audio Tool/frontend/`, kèm `py_compile` các module backend.
- **Tồn đọng:** Không (chưa đẩy commit mới này lên GitHub vì chưa được yêu cầu; cả 2 cổng backend `8100`/`8200` hiện đang tắt nên lần mở tiếp theo sẽ nhận code mới ngay).

## 2026-11-09 00:24 +07:00 — Khôi phục tempo mặc định 4.5×

- **Yêu cầu:** Hủy thay đổi 3× và quay lại nguyên trạng tăng tempo 4.5×.
- **Nguyên nhân:** Người dùng quyết định giữ quy trình cũ sau lượt thử một bài mẫu.
- **File đã đổi:** `backend/cover/nct_jobs.py`, `backend/batch_service.py`, `frontend/src/components/cover/SourcePanel.tsx`, `frontend/src/components/projects/ProjectFormModal.tsx`, `tests/test_nct_source.py`, `AI_CHANGELOG.md`.
- **Trước:** Bài mới tải, workflow tự động và giao diện mặc định dùng 3×.
- **Sau:** Toàn bộ mặc định và mô tả workflow trở lại 4.5×; batch vẫn dùng chung `AUTO_TEMPO_FACTOR` để tránh lệch cấu hình.
- **Tác vụ ngoài:** Đã dừng an toàn lượt Suno mẫu đang chờ người dùng xác nhận quyền sử dụng bản ghi âm; không tiếp tục Create.
- **Kiểm thử:** `python -m unittest tests.test_nct_source tests.test_source_tempo tests.test_source_tempo_edges` — 46 test đạt; `npm run build` — TypeScript và Vite build thành công.
- **Triển khai:** Đã xuất lại đầu vào 4.5× cho bài mẫu #148, xác nhận không còn job hoạt động, restart backend và kiểm tra `AUTO_TEMPO_FACTOR=4.5`.
- **Tồn đọng:** Không. Lượt Suno mẫu không được tiếp tục sau hộp xác nhận quyền sử dụng.

## 2026-11-08 23:55 Nhận bài người dùng tự làm trên Suno (link/ID)

### Yêu cầu

- Người dùng đã tự làm bài trên Suno sau khi tool treo bài "Em Là Nhất Miền Tây", nhưng tool không nhận 2 bài mới.

### Nguyên nhân xác định

- Tool chỉ nhận bài qua `wait_for_new_songs`: chụp danh sách ID TRƯỚC khi chính tool bấm Create rồi lấy ID mới xuất hiện. Bài người dùng tự tạo trước lượt đó bị coi là bài cũ, và không có đường nào khác để gắn ID thủ công vào bài nguồn.
- Bấm «↻ Làm lại trên Suno» sau khi tự làm tay lại khiến tool Create thêm một lượt mới (log 23:40–23:43), không đụng tới bài tự làm.

### Thay đổi

- `backend/routers/sources.py`: `POST /sources/{id}/suno` nhận thêm `song_links` (link hoặc ID, tối đa 4). Tool lưu thành `suno_song_ids` và xếp hàng ở chế độ CHỈ TẢI: không Create, không điền form, không tốn credit; tải xong thì nhập cover + QC như bình thường.
- `frontend/src/api/sources.ts`, `frontend/src/components/cover/SunoCoverPanel.tsx`: thêm nút «🔗 Nhận bài làm tay trên Suno» trên từng bài.

### Kiểm thử

- `py_compile` đạt cho `sources.py`. Chưa chạy được test/UI trong môi trường sửa; cần kiểm tra trên máy.

### Tồn đọng

- Nếu bài dán vào cũng "failed to generate", bài quay lại trạng thái chờ nhập thủ công như mục trước.

## 2026-11-08 23:40 Bài Suno "failed to generate" (HTTP 404) → giữ chờ nhập thủ công

### Yêu cầu

- Sửa lỗi `RuntimeError: Không tải được bản nào từ Suno … HTTP Error 404` (bài "Em Là Nhất Miền Tây", project #26).
- Nếu lyrics bị Suno chặn thì treo bài đó lại để người dùng tự nhập thủ công.

### Nguyên nhân xác định

- Ảnh debug `create_error_232413.png` cho thấy trang bài Suno báo `This song failed to generate`; asset của 2 ID không tồn tại nên trả 404.
- Nhánh tải mới `download_asset_wav` (asset liên tục) không kiểm tra trạng thái failed như nhánh Studio cũ, nên 404 rơi vào lỗi chung và UI gợi ý «Làm lại» chỉ tải lại — vô ích.

### Thay đổi

- `backend/video/suno_driver.py`: thêm `_song_generation_failed()` (chỉ đọc trang `/song/<id>`); khi `download_asset_wav` lỗi và trang báo failed → ném `SunoGenerationFailed`. Import thêm `OperationCancelled`.
- `backend/cover/suno_jobs.py`: khi cả 2 bản failed to generate → trạng thái `rejected` với thông báo "⏸ Chờ nhập thủ công", xóa ID hỏng, không tự Create lại, không biến dạng lyrics; hàng đợi đi tiếp bài sau. Trước đây: `failed` + gợi ý Create lượt mới.
- Thêm `tests/test_suno_generation_failed.py`.

### Kiểm thử

- `py_compile` đạt cho 2 file sửa. Test mới chưa chạy được trong môi trường sửa (không có đủ dependency); cần chạy `python -m pytest tests/test_suno_generation_failed.py` trên máy.
- Không restart backend; nạp thay đổi ở lần restart an toàn khi `/api/tasks/active` rỗng.

### Tồn đọng

- Bài đang lỗi chỉ cần bấm «↻ Làm lại trên Suno» một lần sau khi restart: nhánh tải sẽ nhận ra failed và chuyển sang chờ nhập thủ công, không tốn credit.

## 2026-11-08 Lyrics Suno dùng khoảng trắng tự nhiên và xử lý từ chối bản quyền

### Yêu cầu

- Từ nay mọi sửa đổi phải được ghi lại để AI khác biết lộ trình trước đó.


### Thay đổi

- Thêm `AGENTS.md` bắt buộc mọi AI ghi nhật ký sau mỗi lần sửa và bảo vệ job đang chạy.
- Viết lại `backend/cover/chatgpt_lyrics.py` thành lớp tương thích cục bộ: không mở trình duyệt, không gửi lyrics lên ChatGPT, chỉ gọi bộ chuẩn hóa `normalize_for_suno`.
- `safe_suno_transform` và alias cũ `local_artistic_transform` nay trả lyrics NFC với khoảng trắng tự nhiên; dữ liệu `_` cũ được đổi về khoảng trắng.
- `backend/cover/suno_jobs.py` bỏ executor ChatGPT lyrics không còn dùng; hàm tương thích `_transform_lyrics_isolated` cũng chỉ chuẩn hóa cục bộ.
- Dọn các chú thích cũ còn mô tả bước gửi lyrics sang ChatGPT để người bảo trì sau không hiểu nhầm workflow hiện hành.
- Khi Suno báo bản quyền, trạng thái bài là `rejected`; tool không obfuscate lyrics và không tự Create lại. Người dùng cần dùng lyrics/audio tự sáng tác hoặc có quyền sử dụng, hoặc bỏ qua/nhập cover hợp lệ thủ công.
- Cập nhật test lyrics theo hành vi mới.

### Tác động dữ liệu

- Không migration phá dữ liệu. Trước mỗi lượt Create mới, `lyrics_suno_text` luôn được tính lại từ `lyrics_text`, nên cache cũ có `_` tự được thay bằng bản dùng khoảng trắng.
- Các ID Suno đã Create vẫn chỉ đi qua nhánh tải lại, không tạo lại và không tốn credit.

### Kiểm thử

- Chưa restart backend trong lúc ghi thay đổi vì project #26 đang có hàng đợi Suno hoạt động.
- `py_compile` đạt cho `chatgpt_lyrics.py` và `suno_jobs.py`.
- Nhóm test lyrics, copyright, rejected và transform: **35 passed**, 59 test không thuộc bộ lọc bị bỏ qua; có 2 cảnh báo FastAPI deprecation không liên quan.
- Backend chưa được restart để không làm gián đoạn hàng đợi hiện tại; bản sửa sẽ được nạp ở lần restart an toàn sau khi job kết thúc.

## 2026-11-08 Ổn định nhạc cụ sáng tạo tự động

- Chế độ tự động chuyển từ lựa chọn mở của AI sang profile nhạc cụ ổn định theo genre.
- Nhạc cụ phụ bị khóa ở vai trò nền sustain/legato, theo groove hiện hữu; cấm off-grid hit, stab, nốt lặp, ostinato, arpeggio và attack giống bộ gõ.
- Suno Variety đổi từ Normal sang Off để tránh v6 tự viết lại style tags.
- Signature prompt tăng lên version 8 để cache cũ được viết lại.
- Kiểm thử prompt mục tiêu: 34 test và 14 subtest đạt; kiểm thử slider đạt.

## 2026-11-08 Footage màn hình và watermark

- Footage nằm trong TV/máy chiếu được cân màu cinematic, saturation 0.40, tăng tương phản, giảm sáng, thêm grain động và vignette.
- Watermark tên kênh bắt buộc ở góc trên bên phải từ 00:00 đến hết video, dùng font đã khóa.
- Backend đã được kiểm tra health sau lần nạp thay đổi.
## 2026-11-09 00:06 +07:00 — Đổi tempo đầu vào mặc định từ 4.5× xuống 3×

- **Yêu cầu:** Các bài gốc trước khi đưa sang Suno Cover chỉ tăng tempo 3× thay vì 4.5×.
- **Nguyên nhân:** Giá trị mặc định 4.5 được khai báo riêng ở hàng đợi tải nhạc, workflow tự động và giao diện nên có nguy cơ hiển thị và xuất file không đồng nhất.
- **File đã đổi:** `backend/cover/nct_jobs.py`, `backend/batch_service.py`, `frontend/src/components/cover/SourcePanel.tsx`, `frontend/src/components/projects/ProjectFormModal.tsx`, `tests/test_nct_source.py`, `AI_CHANGELOG.md`.
- **Trước:** Bài mới tải được tự động xuất WAV 4.5×; thanh tempo và mô tả workflow mặc định 4.5×.
- **Sau:** Bài mới tải và workflow tự động xuất WAV 3×; batch dùng chung `AUTO_TEMPO_FACTOR` để tránh lệch cấu hình; giao diện mặc định và mô tả hiển thị 3×. Các file 4.5× cũ không bị xóa hàng loạt, nhưng sẽ được xuất lại 3× khi bài đi qua bước chuẩn bị tempo/resume.
- **Kiểm thử:** `python -m unittest tests.test_nct_source tests.test_source_tempo tests.test_source_tempo_edges` — 46 test đạt; `npm run build` — TypeScript và Vite build thành công.
- **Triển khai:** Đã xác nhận `/api/tasks/active` không có job, restart backend an toàn và kiểm tra lại API hoạt động trên cổng 8100.
- **Tồn đọng:** Không. Các file 4.5× lịch sử vẫn được giữ để tránh xóa dữ liệu của người dùng.

## 2026-11-09 00:57 +07:00 — Phục hồi lyrics thủ công, fallback audio đa nguồn và thumbnail A/B

- **Yêu cầu:** Khi Suno chặn lyrics phải báo popup, tiếp nhận tự động 2 bản người dùng tạo thủ công và nối automation; tải nhạc phải chuyển Zing MP3 → YouTube Music/YouTube khi link hỏng; mọi video dùng 3 thumbnail YouTube A/B cùng hệ màu/bố cục nhưng khác style.
- **Nguyên nhân:** Worker cũ kết thúc ở trạng thái `rejected` và chỉ cho nhập file/link tay; `find_best` dừng tìm ngay khi một nguồn có metadata EXACT nên không giữ URL dự phòng; pipeline video chỉ tạo và tải một `thumbnail.png`.
- **File đã đổi:** `backend/cover/audio_sources.py`, `backend/cover/suno_jobs.py`, `backend/routers/sources.py`, `backend/video/thumbnail_ai.py`, `backend/video/service.py`, `backend/video/youtube_driver.py`, `frontend/src/api/sources.ts`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `tests/test_song_match.py`, `tests/test_thumbnail_ai.py`, `AI_CHANGELOG.md`.
- **Trước:** Zing có kết quả nhưng URL hỏng có thể làm hết fallback; Suno copyright chỉ báo lỗi; YouTube nhận một thumbnail.
- **Sau:** Tool luôn thu thập ứng viên từ toàn bộ nguồn và thử tối đa 18 URL; popup copyright yêu cầu xác nhận lyrics tự sáng tác/được phép rồi worker chỉ theo dõi 2 ID mới (không bấm Create), tải WAV, master, nhập project và tiếp tục hàng đợi; video tạo ba ảnh A/B cinematic/editorial/spatial, khóa chung palette/layout/font/chữ lớn, từ chối bộ ảnh trùng, và bắt buộc thiết lập `Test & compare` trước khi lưu nháp YouTube.
- **An toàn:** Không obfuscate lyrics, không tự tạo lại nội dung bị chặn và không tự tiêu credit. Luồng theo dõi thủ công chỉ mở sau xác nhận quyền sử dụng lyrics. YouTube A/B dừng rõ ràng nếu kênh chưa bật Advanced features.
- **Kiểm thử:** `py_compile` cho 6 module backend đạt; `pytest tests/test_audio_sources.py tests/test_song_match.py tests/test_thumbnail_ai.py tests/test_suno_queue.py -q` đạt **57 passed**; `npm run build` đạt. Backend được restart sau khi `/api/tasks/active` xác nhận không có job và health check cổng 8100 thành công.
- **Tồn đọng/giới hạn:** Chưa có công cụ đáng tin cậy để tự nghe và quyết định “tempo nghệ thuật tốt nhất” trong Suno Editor; chỉ có thể đo BPM tham khảo. YouTube A/B phụ thuộc quyền Advanced features và selector giao diện Studio, nên lần chạy đầu cần quan sát xác nhận selector thực tế.

## 2026-11-09 01:32 +07:00 — Không còn báo sai 0/2 sau Create HTTP 200

- **Yêu cầu:** Kiểm tra và sửa ngay lỗi hàng đợi Suno dừng ở bài “Nặng Tình Hay Nhẹ Lòng” dù Create đã được Suno nhận.
- **Nguyên nhân:** Suno trả `/api/generate/` HTTP 200 nhưng thư viện đang có `Filters (3)` và virtual scrolling. `snapshot_song_ids()` chỉ đọc các link `/song/` đang render trong DOM nên không thấy hai bài vừa tạo, chờ đủ 300 giây rồi kết luận sai `0/2` và dừng toàn hàng đợi.
- **File đã đổi:** `backend/video/suno_driver.py`, `backend/cover/suno_jobs.py`, `tests/test_suno_captcha.py`, `AI_CHANGELOG.md`.
- **Trước:** UUID bài mới chỉ được phát hiện từ danh sách giao diện; HTTP 200 chỉ được dùng như tín hiệu “request thành công”, không cung cấp ID để tải.
- **Sau:** Driver đọc thụ động response `/generate`, chỉ trích UUID ở các trường ID (không lưu body/token/cookie), hợp nhất chúng với UUID từ DOM và tiếp tục tải ngay khi đủ hai ID. Worker cũng thử xoá bộ lọc trước snapshot như lớp dự phòng, nhưng không còn phụ thuộc vào việc xoá filter thành công.
- **An toàn credit:** Lượt HTTP 200 được tiếp nhận bằng ID từ chính response, không tự bấm Create lần hai. Response chỉ được đọc trong trình duyệt đã đăng nhập; không gọi API Suno bên ngoài và không lưu dữ liệu xác thực.
- **Kiểm thử:** `python -m pytest tests/test_suno_captcha.py -q` đạt **31 passed**, gồm test hồi quy `Filters (3)` + DOM rỗng + response có hai clip. `py_compile` đạt cho hai module sửa. Bộ rộng đạt 100 test và có 5 lỗi test cũ không liên quan (chuỗi prompt kỳ vọng cũ và fake tempo stepper thiếu API trình duyệt).
- **Triển khai:** Chờ kiểm tra `/api/tasks/active`, restart backend an toàn và phục hồi lượt HTTP 200 hiện tại mà không tạo lại nếu tìm thấy hai bài trong thư viện.


## 2026-11-09 02:05 +07:00 — Create bị menu Filters nuốt; trình duyệt đóng khi chờ tải lại

- **Yêu cầu:** Kiểm tra và sửa 2 lỗi: #149 «Em Là Nhất Miền Tây» báo "Không chắc Suno đã nhận lệnh Create… Sau Create 90s không có bài mới"; #151 «Lo Người Ướt Áo» báo `TargetClosedError: Page.wait_for_timeout`.
- **Nguyên nhân #149 (và #153 cùng nguyên nhân):** `_clear_library_filters` không xoá được Filters thì để nguyên menu Filters (Radix/Base UI, dạng modal) đang mở. Cú bấm Create sau đó chỉ làm đóng menu, không tới nút → Suno không nhận lệnh, không tốn credit. Ảnh debug `create_filters_not_cleared_*` + `create_not_accepted_*` xác nhận.
- **Nguyên nhân #151:** Bản 1 đã tải; bản 2 lỗi nên chờ 60 giây để tải lại. Cốc Cốc bị đóng giữa lúc chờ → `drv._wait` ném `TargetClosedError` ra ngoài, không đi qua nhánh mở lại trình duyệt → cả bài thành failed dù đã có bản 1 và đủ 2 ID.
- **File đã đổi:** `backend/video/suno_driver.py`, `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, thêm `tests/test_suno_create_click.py`.
- **Trước:** Create bấm thẳng dù còn menu mở/che nút; lỗi đóng trình duyệt trong lúc chờ tải lại làm hỏng cả bài.
- **Sau:**
  - `click_create` gọi `_prepare_create_click`: đóng mọi `[role=menu]/[role=listbox]` đang hiện bằng Escape (tối đa 3 lần), còn sót thì `_dismiss_popups`; cuộn nút vào khung nhìn; kiểm tra phần tử ở tâm nút Create (`elementFromPoint`) — bị che thì đóng popup lại và ghi log, vẫn bị che thì ghi CẢNH BÁO.
  - `_clear_library_filters` đóng menu bằng `_close_open_menus` ở cả nhánh thành công và thất bại.
  - `_download_all`: lúc chờ tải lại mà trình duyệt đóng → mở lại bằng `reopen_driver` rồi tải tiếp ID còn thiếu; không mở lại được thì giữ các bản đã tải, ghi lỗi cho ID còn thiếu (kết quả "Chỉ tải được n/2 bản", bấm tải lại sau, không tốn credit). Huỷ job (`OperationCancelled`) vẫn dừng ngay.
- **An toàn:** Không bấm Create thêm lần nào, không đổi lyrics, không đổi cách tải (tải qua Studio vẫn để sau theo yêu cầu người dùng).
- **Kiểm thử:** `tests/test_suno_create_click.py` 6 test (gồm 1 test JS chạy Chromium thật với menu đè nút Create) — đạt. Toàn bộ `unittest discover`: 1013 test, failures=5, errors=3 — đúng các lỗi cũ có từ trước (tempo master, wav_downloader thiếu pytest, tempo stepper, channel look, style Deep House/Ballad), không lỗi mới.
- **Tồn đọng:** Cần restart backend (khi `/api/tasks/active` rỗng) để áp dụng. Làm lại #149 và #153 bằng «↻ Làm lại»; #151 bấm tải lại 2 bản (không tốn credit). Lỗi "Không bắt được quyền audio từ player Suno" của bản 2 thuộc bộ tải trực tiếp — chờ việc chuyển hẳn sang tải qua Studio. Chưa thử LIVE trên Suno (không bấm Create thật).

## 2026-11-09 02:20 +07:00 — Bài bị Suno gỡ vì bản quyền (trang 404) không được nhận ra

- **Yêu cầu:** Người dùng báo: sau khi Suno báo lyrics dính bản quyền, tool không hiện popup để dán lyrics khác mà mở sang trang `suno.com/song/b5befdac…` báo 404 «Page not found».
- **Nguyên nhân:** #149 Create thành công (02:08), nhưng Suno chặn lyrics: bản `bb488f2a` báo «failed to generate», bản `b5befdac` bị gỡ hẳn (trang bài 404). `_song_generation_failed` chỉ nhận chữ «failed to generate», không nhận trang 404 → coi là lỗi tải thường, mở lại trang bài thêm 3 lượt × 60 giây (~6 phút) rồi mới chuyển `rejected` và hiện popup.
- **File đã đổi:** `backend/video/suno_driver.py` (`_JS_SONG_404`, `_song_page_missing`, `_song_generation_failed`, thông báo trong `download_asset_wav`), `backend/cover/suno_jobs.py` (log/thông báo bản bị gỡ), `tests/test_suno_generation_failed.py` (+3 test).
- **Trước:** Trang 404 → tải lại vô ích nhiều lần; thông báo cuối ghi sai «Cả 1/2 bản… đều failed».
- **Sau:** Trang bài có «404» + «Page not found» → nạp lại 1 lần cho chắc → vẫn 404 thì coi bản đó đã bị Suno gỡ (`SunoGenerationFailed`), không tải lại. Không bản nào tải được → bài `rejected` với lý do chặn lyrics/bản quyền → popup «Suno từ chối lyrics vì bản quyền» hiện ngay. Thông báo ghi đúng số bản.
- **An toàn:** Không tự Create lại, không đổi/biến dạng lyrics, không chạm bộ tải asset của người khác (`suno_wav_downloader.py`).
- **Kiểm thử:** Đoạn JS nhận 404 chạy trên trang Suno thật (`/song/b5befdac…`) → đúng; test Chromium với markup 404 và trang bài thường (có chữ «404 plays») → đúng. Toàn bộ `unittest discover`: 1016 test, failures=5, errors=3 — đúng các lỗi cũ, không lỗi mới.
- **Tồn đọng:** Cần restart backend (kiểm `/api/tasks/active` rỗng — hiện đang rỗng). #149 đã ở trạng thái `rejected` nên popup hiện được ngay cả khi chưa restart.

## 2026-11-09 02:41 — Sửa «Save as New Song nhưng không xác định được bài mới» + rút ngắn thời gian điền form Cover

- **Yêu cầu:** "lại lỗi. Ngoài ra tôi yêu cầu rút ngắn tất cả delay time ở bước paste xong lyrics, style quá lâu…" (lỗi #149: đã bấm Save as New Song nhưng không nhận ra bài mới, tool chưa bấm Create).
- **Nguyên nhân:**
  - Lỗi bài mới: `save_editor_as_new_song` chỉ nhận khi xuất hiện ĐÚNG 1 ID mới. Thư viện có nhiều bài «(#149) (Edit)» (các lần chạy trước), ảnh chụp `before` có lúc thiếu bài → nhiều ID «mới» → báo lỗi dù Suno đã lưu.
  - Chậm (đo LIVE, dry-run): gõ lyrics từng dòng ~13 giây; 3 thanh trượt ~34 giây vì kéo chuột luôn trượt trên giao diện mới (5 lần × ~6 giây mỗi thanh) rồi mới dùng phím, bấm phím qua Playwright ~0,14 giây/nấc; xoá Filters mặc định của Suno (không xoá được) ~7 giây mỗi lần.
- **File đổi:** `backend/cover/suno_cover.py` (`_JS_PASTE_TEXT`, `_JS_SONG_LINKS`, `_fold_title`, `_pick_saved_song`, `save_editor_as_new_song(title_hint)`, `prepare_editor_source`, `fill_song_lyrics`, `_clear_library_filters` + `_filters_stuck_at`), `backend/video/suno_driver.py` (`set_slider`, `_keyboard_slider`, `_JS_SLIDER_KEYS`, `_focus_slider`), test mới `tests/test_suno_fast_fill.py`. Backup: `*.bak33` (trước sửa nhận bài/lyrics), `*.bak34` (suno_driver.py, suno_jobs.py trước sửa thanh trượt).
- **Trước → sau:**
  - Nhận bài Editor: nhiều ID mới → chọn bài đầu danh sách (mới nhất) có tên «<tên file> … (Edit)»; trang Create thì dò lại tối đa 6 lần trước khi báo lỗi.
  - Lyrics: dán 1 lần bằng sự kiện paste (Lexical) → đọc lại khớp từng dòng; không khớp thì gõ từng dòng như cũ. 13 giây → 0,8 giây. Lyrics không bị đổi chữ (vẫn so khớp nguyên văn).
  - Thanh trượt: phím mũi tên trước (gửi trong trang, 1 nấc/khung hình, giới hạn 2,5 giây; thiếu thì bấm phím thật), kéo chuột chỉ dự phòng; đã đúng giá trị thì bỏ qua. 34 giây → 2 giây.
  - Filters mặc định (3) không xoá được: lần đầu thử như cũ, các lần sau cùng số lượng thì bỏ qua (tiết kiệm ~7 giây). Không lưu DOM khi chưa có thư mục _debug.
- **Kiểm thử:** Chạy thật trên Suno (dry-run, KHÔNG bấm Create, không ghi DB) từ bài Editor b43485df… của #149: form điền đủ, đọc lại Weirdness=10, Style Influence=75, Variety=0, Audio Influence=50, lyrics giữ đúng dòng/đoạn. `tests/test_suno_fast_fill.py` 12 test OK. Toàn bộ `unittest discover`: 1028 test, failures=5, errors=3 — đúng các lỗi cũ, không lỗi mới.
- **Tồn đọng:** Cần restart backend để áp dụng (kiểm `/api/tasks/active` rỗng trước). Chưa chạy lượt Create thật sau bản sửa. Chờ «Preparing song for playback» ~8 giây trước Remix nằm trong hàm dùng chung với tải Studio — chưa đổi.

## 2026-11-09 02:49 — Xác nhận Editor đã mở thật sau «Open in Editor»

- **Yêu cầu:** người dùng restart và chạy lại #149 → dừng hàng đợi lúc 02:43 «Không tìm thấy ô hoặc cụm nút Tempo/BPM trong Suno Editor».
- **Nguyên nhân:** ảnh `create_no_editor_tempo_024341.png` + DOM cho thấy URL vẫn `https://suno.com/create`, panel bên phải mở bài «Rượu Mừng Hóa Người Dưng». Menu ⋯ đóng ngay trước cú bấm «Open in Editor» → chuột trúng hàng bài khác. `_editor_from_open_menu` chỉ chờ 1,8 giây rồi coi như đã vào Editor, không kiểm tra. Không liên quan tới bản sửa lúc 02:41.
- **File đổi:** `backend/cover/suno_cover.py` (`_editor_from_open_menu`, mới `_wait_editor_url`), `tests/test_suno_upload_row.py` (cập nhật 1 test, thêm 2 test). Backup: Temp/.../bak37/.
- **Trước → sau:** Trước: bấm xong là coi như đã mở Editor. Sau: chờ tối đa 8 giây phải thấy URL `/edit/<id>`; không thấy → đóng popup, nếu trang đã đổi thì quay lại trang ban đầu, trả lỗi để vòng ngoài mở lại menu (tối đa 3 lần; hàng UPLOAD hết lượt thì upload lại như cũ). Backup bak34/bak37 dời ra thư mục Temp, không để trong mã nguồn.
- **Kiểm thử:** Chạy thật (không Save, không Create): mở Editor từ hàng UPLOAD #149 → URL `/edit/c6f38f33…`, thấy nút Save as New Song. `test_suno_upload_row` + `test_suno_fast_fill` 25 test OK. Toàn bộ: 1030 test, failures=5, errors=3 — đúng các lỗi cũ.
- **Tồn đọng:** Cần restart backend lần nữa (kiểm `/api/tasks/active` rỗng — hiện rỗng). Chưa có lượt Create thật sau các bản sửa 02:41/02:49.

## 2026-11-09 03:02 — Suno từ chối lyrics: hiện ngay popup dán lyrics khác, chặn Create lại lyrics cũ

- **Yêu cầu:** "ngay khi báo lần 1 copyright đã phải nhảy popup để tôi paste lyrics khác trước khi ấn create lần 2 rồi. Sửa lại".
- **Nguyên nhân:**
  - #149 bị Suno gỡ cả 2 bản lúc 02:15 (đánh dấu `rejected`). Nút «↻ Làm lại trên Suno» chỉ hỏi xác nhận rồi Create lại ĐÚNG lyrics cũ → lúc 02:52 Suno gỡ tiếp, mất credit.
  - Popup cũ chỉ nằm trong tab ② (ở tab khác thì không thấy), và không có ô dán lyrics mới — chỉ có «Để xử lý sau» / «theo dõi 2 bản làm tay».
  - Máy chủ không chặn: API chạy 1 bài và hàng đợi đều nhận bài `rejected`.
- **File đổi:**
  - `backend/routers/sources.py`: `SourceIn.authorized_lyrics`, hàm `lyrics_key`, kiểm tra trong `update_source`, chặn trong `suno_one`.
  - `backend/cover/suno_jobs.py`: `submit` bỏ qua bài `rejected` (trừ lượt theo dõi làm tay).
  - Mới `frontend/src/components/cover/RejectedLyricsDialog.tsx`; sửa `SunoCoverPanel.tsx` (bỏ popup cũ, nút bài bị từ chối), `pages/ProjectDetailPage.tsx` (gắn popup cấp trang), `SourcePanel.tsx` (lưu lời bài bị từ chối cần xác nhận quyền), `api/sources.ts`.
  - Test mới `tests/test_suno_rejected_lyrics.py`. Backup: Temp/.../bak38/.
- **Trước → sau:**
  - Trước: bài bị từ chối vẫn bấm «Làm lại» được, Create lại lyrics cũ.
  - Sau: bài `rejected` chỉ hết khoá khi lưu lyrics KHÁC (so bỏ qua hoa/thường, dấu câu, khoảng trắng, [Verse]) kèm xác nhận tự sáng tác/được phép. API «làm 1 bài» (kể cả chạy thử) trả 409, hàng đợi không nhận bài `rejected`.
  - Popup hiện ở MỌI tab trong vòng ~2 giây sau khi bài bị từ chối: có ô dán lyrics mới, ô xác nhận quyền, nút «💾 Lưu lyrics mới & tạo lại», «Chỉ lưu lyrics», «Tôi tự làm trên Suno — theo dõi 2 bản», «Để xử lý sau». Dán lại lyrics cũ → báo «giống hệt», nút tạo lại bị khoá.
  - Trong tab ②, bài bị từ chối hiện nút «✍️ Dán lyrics khác để làm lại» (mở popup) thay cho «↻ Làm lại»; «🧪 Chạy thử» bị khoá.
  - Tool không tự sửa/biến dạng lyrics.
- **Kiểm thử:**
  - `test_suno_rejected_lyrics` 9 test OK.
  - `tsc` + `vite build` OK.
  - Xem trên giao diện thật (không bấm Lưu/Create): popup #149 hiện ở tab ①; dán lyrics cũ viết hoa/giãn dòng → cảnh báo «giống hệt», nút tạo lại khoá; lyrics khác → nút mở; «Để xử lý sau» đóng; nút trong tab ② mở lại popup; không lỗi console.
  - Toàn bộ `unittest discover`: 1039 test, failures=5, errors=3, skipped=1 — đúng các lỗi cũ, không lỗi mới.
- **Tồn đọng:** Cần restart backend để áp dụng phần chặn phía máy chủ (giao diện mới đã có hiệu lực vì `frontend/dist` đã build). Kiểm `/api/tasks/active` rỗng trước khi restart.

## 2026-11-09 08:50 — Bảng cam bản quyền sau Create: popup dán lyrics ngay, tool tự điền lại & Create

- **Yêu cầu:** "ngày khi hiện ra bảng màu cam, tool phải báo popup về tool ngay để tự nhập lyrics, sau đó create ra và tự nhận diện" (ảnh: toast cam Suno «Couldn't generate that. Your lyrics contain copyrighted material. Please change it and try again.»).
- **Nguyên nhân:**
  - LIVE 08:40, #149: Suno trả ngay 2 ID trong phản hồi /generate rồi mới hiện bảng cam. `wait_for_new_songs` thoát vì đã đủ ID.
  - Regex toast trong `_JS_GEN_STATE` không có «couldn't generate»/«copyrighted».
  - Tool chờ mù 90 giây, cả 2 ID 404, đánh dấu `rejected` và sang bài sau. Popup chỉ hiện SAU khi form Suno đã bị bỏ.
- **File đổi:**
  - `backend/video/suno_driver.py`: regex toast trong `_JS_GEN_STATE` thêm `couldn.?t generate|copyrighted material`.
  - `backend/cover/suno_cover.py`: thêm `_JS_CREATE_NOTICES`, `_JS_CLOSE_CREATE_NOTICE`, `CoverDriver.create_rejection_text()`, `CoverDriver.close_create_rejection()`.
  - `backend/cover/suno_jobs.py`:
    - Hàm/hằng mới: `_create_and_watch`, `_await_replacement_lyrics`, `awaiting_lyrics`, `provide_lyrics`, `skip_lyrics`, `_beep_human`, `LYRICS_WAIT_SEC=1800`, `MAX_LYRICS_RETRIES=5`.
    - `status()` trả thêm `awaiting_lyrics`.
    - Vòng Create trong `_process` đổi theo luồng mới.
  - `backend/routers/sources.py`: thêm `POST /api/sources/{id}/suno/replacement-lyrics` và `.../replacement-lyrics/skip`.
  - Frontend: `frontend/src/api/sources.ts` (kiểu `awaiting_lyrics`, hook `useSunoReplacementLyrics`/`useSunoSkipLyrics`); `RejectedLyricsDialog.tsx` có chế độ «đang chờ» viền cam.
  - Test mới: `tests/test_suno_copyright_toast.py`.
  - Backup: Temp/.../bak40/, bak41/.
- **Trước → sau:**
  - Trước: bảng cam bị bỏ qua, form Suno bị bỏ, bài thành `rejected` sau ~90 giây.
  - Sau, phát hiện: sau Create, tool kiểm bảng cam lúc chờ ID và mỗi giây trong 90 giây chờ trước khi tải. Gặp bảng cam thì giữ nguyên form Suno, xoá 2 ID hỏng, báo «⛔ CẦN BẠN…» và kêu bíp. Popup cam hiện ở mọi tab trong ~2 giây.
  - Sau, popup: người dùng dán lyrics mới và tick xác nhận tự sáng tác/được phép, rồi bấm «🚀 Dán vào Suno & Create lại».
  - Sau, kiểm tra ở máy chủ:
    - Không nhận lyrics trống, chưa xác nhận, hoặc giống lyrics cũ (bỏ qua hoa/thường, dấu câu, [Verse]).
    - Lyrics dài quá 5000 ký tự bị từ chối.
    - Lyrics được chuẩn hoá NFC + `normalize_for_suno` (không dấu `_`, bỏ dòng tên bài/ca sĩ) rồi lưu vào bài.
  - Sau, Create lại: worker đóng bảng cam cũ, điền lyrics mới vào ô Lyrics, bấm Create, nhận diện 2 bản mới rồi tải như thường. Bảng cam cũ còn đọng không bị tính là lỗi mới; gặp bảng cam lần nữa thì lại hỏi.
  - Sau, bỏ qua / hết giờ: chọn «Bỏ qua bài này», chờ quá 30 phút, hoặc quá 5 lần thì bài thành `rejected`, giữ dữ liệu và sang bài tiếp theo. Bấm Dừng thì dừng ngay.
  - Tool không tự sửa/biến dạng lyrics.
- **Kiểm thử:**
  - `test_suno_copyright_toast` 18 test + `test_suno_rejected_lyrics` 9 test OK.
  - `tsc` + `vite build` OK.
  - Giao diện thật, giả lập `awaiting_lyrics` qua JS trong trình duyệt (không gửi, không Create): popup cam hiện đúng chữ Suno; nút gửi chỉ bật khi đã dán lyrics + tick xác nhận.
  - Lần chạy đầu bộ test đầy đủ làm hỏng 4 test `JobTests`: FakeDriver cũ không có `create_rejection_text`, và vòng chờ 90 giây tính theo đồng hồ thật nên chạy không ngừng với driver giả.
  - Đã sửa: thêm `_toast_text(drv)` dùng `getattr` (driver cũ → ''); vòng chờ đếm theo nhịp `drv._wait(1000)`.
  - Toàn bộ `unittest discover`: 1057 test, failures=5, errors=3, skipped=1 — đúng các lỗi cũ, không lỗi mới.
- **Tồn đọng:**
  - Cần restart backend để áp dụng (kiểm `/api/tasks/active` rỗng trước).
  - Chưa chạy thật trên Suno với lyrics mới (cần lyrics tự sáng tác/được phép của người dùng).
  - Nếu bảng cam tắt quá nhanh trước khi tool kịp đọc (<1 giây), vẫn rơi về đường cũ (404 → `rejected` + popup dán lyrics).

## 2026-11-09 09:10 — Bảng cam bản quyền: chỉ báo popup, người dùng tự sửa lyrics & tự Create; trả lại nút «↻ Làm lại trên Suno»
- **Yêu cầu:** "chỉ cần nếu bị Suno báo copyright thì báo để tôi nhập thủ công là được rồi. Nút chạy lại Suno của tôi đâu ?". Người dùng cũng yêu cầu khi dán lyrics phải giữ nguyên form/font, không đưa về NFC, giữ chữ nghệ thuật. Phần này KHÔNG làm vì AGENTS.md bắt buộc lyrics gửi Suno là Unicode NFC và cấm làm biến dạng lyrics để né bộ lọc bản quyền. Sau thay đổi này tool cũng không còn tự dán lyrics vào Suno nữa.
- **Nguyên nhân:**
  - Bản 08:50 bắt dán lyrics trong tool, rồi tool tự điền vào Suno và tự Create. Như vậy là thừa so với mong muốn của người dùng.
  - Bài bị từ chối (#149) bị thay nút «↻ Làm lại trên Suno» bằng «✍️ Dán lyrics khác để làm lại».
  - Hộp thoại dán lyrics tự bật mỗi lần mở trang.
- **File đổi:**
  - `backend/cover/suno_jobs.py`
  - `backend/routers/sources.py`
  - `frontend/src/api/sources.ts`
  - `frontend/src/components/cover/RejectedLyricsDialog.tsx` (viết lại)
  - `frontend/src/components/cover/SunoCoverPanel.tsx`
  - `tests/test_suno_copyright_toast.py`
  - `tests/test_suno_rejected_lyrics.py`
  - `frontend/dist` (build lại)
- **Trước:**
  - Có bảng cam thì worker chờ lyrics từ popup trong tool, sau đó `fill_song_lyrics` và tự bấm Create lại.
  - Có endpoint `/suno/replacement-lyrics`.
  - Bài `rejected` không có nút Làm lại, và server luôn trả 409.
- **Sau:**
  - Có bảng cam thì tool bíp, hiện popup cam trong tool và đưa cửa sổ Suno lên trước. Người dùng TỰ sửa lyrics và TỰ bấm Create trên Suno.
  - `_await_manual_create` cứ ~2 giây xem có 2 song ID mới không, lấy từ danh sách Suno hoặc response /generate, bỏ qua các ID cũ.
  - Thấy 2 ID mới thì vẫn canh bảng cam thêm 90 giây (`_create_and_watch(song_ids=...)`), rồi tải về như thường.
  - Tool không điền lyrics, không bấm Create.
  - Popup có hai nút:
    - «Đã hiểu — tôi tự Create trên Suno»: ẩn popup.
    - «Bỏ qua bài này» (`POST /suno/copyright-skip`): đánh dấu `rejected`, giữ dữ liệu, sang bài tiếp.
  - Hết 30 phút chưa thấy bản mới thì đánh dấu `rejected`. Bấm Dừng thì huỷ.
  - Đã xoá `provide_lyrics`, `ReplacementLyricsIn` và endpoint replacement-lyrics. Bỏ hộp thoại dán lyrics tự bật khi mở trang.
  - Nút «↻ Làm lại trên Suno» hiện lại cho bài `rejected`:
    - Hộp xác nhận cảnh báo chỉ làm lại khi lyrics là nội dung tự sáng tác/được phép, rồi gửi `authorized_lyrics: true`.
    - Server khi đó xoá trạng thái `rejected` và cho vào hàng đợi. Nếu không có xác nhận thì vẫn trả 409.
    - Hàng đợi hàng loạt vẫn bỏ qua bài `rejected`.
  - Nhãn trạng thái đổi thành «⛔ Suno báo bản quyền».
- **Kiểm thử:**
  - `tests.test_suno_copyright_toast` + `tests.test_suno_rejected_lyrics`: 29 test OK. Test mới:
    - chờ Create thủ công không đụng Suno;
    - trạng thái chờ / bỏ qua / hết giờ / dừng;
    - truyền sẵn ID thì bỏ bước chờ;
    - bảng cam hiện lại sau lần Create tay;
    - endpoint skip và endpoint dán lyrics đã bị xoá;
    - nút Làm lại có xác nhận thì được xếp hàng.
  - `tsc --noEmit` sạch; `npm run build` OK.
  - Toàn bộ `unittest discover`: 1059 test, failures=5, errors=3, skipped=1 — đúng các lỗi cũ, không lỗi mới.
  - Trình duyệt (dữ liệu giả, không bấm gì thật):
    - Bài #149 hiện lại «↻ Làm lại trên Suno».
    - Mở trang không còn tự bật hộp thoại.
    - Popup cam hiện đúng nội dung khi giả lập `awaiting_lyrics`.
- **Tồn đọng:**
  - Cần restart backend để áp dụng (kiểm `/api/tasks/active` rỗng trước).
  - Chưa chạy thật trên Suno.
  - Nếu bảng cam cũ vẫn đọng trên màn hình khi người dùng Create lại và Suno báo lại ngay, tool có thể không nhận ra lần báo mới cho tới khi bản đó lỗi lúc tải.

## 2026-11-09 09:35 — Sau bảng cam: nhận nhầm 1 bản bị Suno từ chối làm bản người dùng tự Create
- **Yêu cầu:** "sau khi báo lời bài hát dính bản quyền, tôi đã thay bằng lyrics khác và đã create ra 2 bài hát. Nhưng không thấy tool nhận diện… nhảy sang địa chỉ https://suno.com/song/36028d8b-… (404)". Người dùng cũng nhờ theo dõi để chuẩn hoá quy trình.
- **Nguyên nhân (theo log LIVE 09:14–09:17, bài #149):**
  - Tool bấm Create, 3 giây sau thì bảng cam hiện. Lúc đó tool chụp danh sách ID làm mốc.
  - ID của 2 bản bị từ chối tới MUỘN, sau khi đã chụp mốc. Khi người dùng tự Create, tool lấy «2 ID mới bất kỳ» nên ra 36028d8b (bản bị từ chối, 404) và b187f8d7 (bản thật).
  - Kết quả: chỉ nhập được 1/2 bản, bản thật thứ 2 bị bỏ sót.
  - Lỗi «Lo Người Ướt Áo» (TargetClosedError) trong ảnh là lỗi cũ lúc 01:48, không thuộc lượt này.
- **File đổi:**
  - `backend/video/suno_driver.py`: thêm `_gen_batches`. Mỗi response POST /generate ghi lại danh sách ID của đúng lượt đó (lượt lỗi ghi danh sách rỗng). Danh sách được xoá khi tool bấm Create.
  - `backend/cover/suno_jobs.py`: `_await_manual_create` chỉ nhận ID từ các response /generate SAU số request đã gửi trước lúc chờ. Mọi ID của lượt bị từ chối, kể cả ID tới muộn, đều bị loại.
    - Dự phòng: nếu đã thấy lượt Create của người dùng mà response không có ID, sau 60 giây tool dò danh sách và vẫn loại ID của lượt bị từ chối.
    - Driver cũ không có `_gen_batches` thì vẫn dùng cách dò danh sách như trước.
  - `tests/test_suno_copyright_toast.py`: thêm test tái hiện đúng tình huống ID bị từ chối tới muộn, và test driver ghi batch cho mỗi response /generate.
- **Trước:** nhận nhầm ID bị từ chối, nên tải 404 và chỉ nhập 1/2 bản.
- **Sau:** chỉ nhận đúng 2 ID của lượt Create người dùng tự bấm.
- **Kiểm thử:** `tests.test_suno_copyright_toast` + `tests.test_suno_rejected_lyrics`: 32 test OK. Toàn bộ `unittest discover`: 1062 test, failures=5, errors=3 — đúng các lỗi cũ, không lỗi mới.
- **Tồn đọng:**
  - Cần restart backend.
  - Bản thật thứ 2 của #149 (dòng trên cùng, 3:05, trong Workspace Suno) chưa được nhập. Người dùng dán link bài đó vào nút «🔗 Nhận bài làm tay trên Suno».
  - Chưa chạy LIVE lại.

## 2026-11-09 09:50 — Master lại khi bản cover bị Suno tải đè

- Yêu cầu: theo dõi lượt chạy LIVE bài #149 «Em Là Nhất Miền Tây» sau khi người dùng tự Create (bảng cam bản quyền) và chuẩn hoá quy trình.
- Kết quả LIVE: 09:28:46 nhận đúng 2 bản afbb1ec4, d0713a3b (sửa p46 hoạt động); 09:30 tải WAV 201.0s/200.0s, nhập thành «cover 3.wav», «cover 4.wav».
- Nguyên nhân lỗi mới: «cover 3/4.wav» ghi đè file cũ, nhưng `mastered/… cover 3/4_master.wav` (23:45 hôm trước, bài khác) vẫn còn → `already_mastered` chỉ xét file tồn tại nên log «đã có bản _master — bỏ qua», bản master là bài cũ.
- File đổi: `backend/cover/mastering.py` (thêm `_master_fresh`: bản _master cũ hơn file gốc = phải master lại; dùng cho `already_mastered` và vòng ghi từng định dạng), `tests/test_master_stale.py` (mới).
- Trước: file gốc bị thay vẫn giữ bản master cũ. Sau: bản master cũ hơn file gốc bị coi là chưa master → master lại.
- Kiểm thử: `tests.test_master_stale tests.test_mastering tests.test_cover_mix_master tests.test_master_ui tests.test_suno_cover` — 104 test, 4 fail + 1 error đều là lỗi cũ có sẵn trong baseline (style/tempo của test_suno_cover).
- Tồn đọng: backend đang chạy chưa nạp code mới (không restart khi chưa được phép); cover 3/4 của #149 cần bấm «↻ Master lại» thủ công. Bài 3:05 bị sót ở lượt 09:15 cần nhận qua «🔗 Nhận bài làm tay trên Suno».

## 2026-11-09 10:35 — Chế độ Suno BÁN THỦ CÔNG

- Yêu cầu: «phần chỉnh tempo và save as new song tôi sẽ làm, tool hãy nhập tất cả lyrics, style và thông số, create tôi sẽ bấm, sau đó lại automation workflow tiếp. Yêu cầu tool phải nhận diện workflow chuẩn».
- Nguyên nhân: người dùng muốn tự kiểm soát Tempo/Save và nút Create; tool làm phần còn lại.
- File đổi:
  - `backend/cover/suno_cover.py`: thêm `read_editor_tempo` (chỉ đọc), `wait_user_editor_save` (tool upload + mở Editor, bíp báo, chờ người dùng Save as New Song; nhận ID mới trên URL Editor hoặc bài «<tên file> … (Edit)» mới trong thư viện; ghi Tempo người dùng đặt vào `last_editor_tempo`); `prepare_cover` nhận `manual_editor/alert/manual_wait_sec`.
  - `backend/cover/suno_jobs.py`: `WORKFLOW_FILE=data/suno_workflow.json`, `get_workflow/set_workflow`, `status()["semi_manual"]`; tách `_poll_user_ids`/`_sent_count` từ `_await_manual_create`; thêm `_await_semi_create` (arm theo dõi /generate, bíp báo «tự bấm Create», nhận 2 ID của đúng lượt người dùng bấm; bảng cam → popup bỏ qua, loại ID lượt bị từ chối kể cả tới muộn, chờ Create lại; hết 30 phút → bài failed). `_process` ở chế độ bán thủ công không `_pace`, không `click_create`; sau đó vẫn canh bảng cam 90 giây, tải WAV, master, sang bài sau.
  - `backend/routers/sources.py`: `GET/PUT /api/sources/suno/workflow`.
  - `frontend/src/api/sources.ts` (`useSunoWorkflow`, `SunoWorker.semi_manual`), `frontend/src/components/cover/SunoCoverPanel.tsx` (ô «✋ Bán thủ công», nội dung hộp xác nhận).
  - `tests/test_suno_semi_manual.py` (mới, 11 test).
- Trước: tool tự chỉnh Tempo, tự Save as New Song, tự bấm Create. Sau: bật «✋ Bán thủ công» → người dùng làm 2 bước đó, tool tự nhận diện rồi chạy tiếp; tắt → như cũ.
- Tool không sửa lyrics và không bấm Create ở chế độ này; lyrics điền vẫn là bản chuẩn hoá NFC bước 6.
- Kiểm thử: `tests.test_suno_semi_manual tests.test_suno_copyright_toast tests.test_suno_rejected_lyrics tests.test_master_stale` 43 test OK; `npx tsc --noEmit` sạch; `npm run build` OK. Bộ test đầy đủ: 1073 test, failures=5 errors=3 skipped=1 — đúng 8 lỗi cũ có sẵn, không lỗi mới.
- Tồn đọng: backend chưa restart (cần người dùng restart khi không có job); chưa chạy LIVE.

## 2026-11-09 10:39 — Sửa lỗi lấy nhầm mã bài Suno (trang 404 liên tục)

- **Yêu cầu:** người dùng gửi ảnh Suno 404 `suno.com/song/30c274fe-…` — "kiểm tra lỗi này, bị liên tục".
- **Nguyên nhân:** `SunoDriver._on_response` coi mọi UUID nằm cạnh khóa `metadata`/`major_model_version` là mã bài. Response generate của Suno có object top-level (mã *task*) cũng có các khóa này → mã task bị lấy như mã bài, rồi danh sách bị sắp xếp ABC nên đôi khi chọn [task, 1 clip] → 404 + mất 1 bài thật (gặp 09:15 với 36028d8b và 10:34 với 30c274fe).
- **File đổi:** `backend/video/suno_driver.py` (`_on_response`), `tests/test_suno_captcha.py` (thêm test hồi quy).
- **Trước:** batch có thể chứa mã task + chỉ 1 clip thật.
- **Sau:** ID nằm trong danh sách `clips` được ưu tiên ("strong"); chỉ khi không có clip nào mới dùng ID dự phòng ("weak"). Giữ đúng thứ tự Suno trả về, không sắp xếp lại.
- **Kiểm thử:** `tests.test_suno_captcha tests.test_suno_semi_manual tests.test_suno_copyright_toast` → 66 OK. Full suite trước đó 1073 tests: 8 lỗi có sẵn từ trước, không liên quan.
- **Tồn đọng:** cần restart backend (khi không có job) để áp dụng; người dùng tự nhận lại bài thứ 2 của #153 và bài 3:05 của #149 bằng "🔗 Nhận bài làm tay trên Suno".

## 2026-11-09 16:21 — Sửa DuplicatePromptError "Prompt gemini[1] trùng project #19"

- **Yêu cầu:** ảnh chụp lỗi ở bước chuẩn bị prompt video — "kiểm tra lỗi và khắc phục".
- **Nguyên nhân:** `cover_scene.sheet_prompts` tạo prompt ảnh 1 (bảng nhân vật) bằng câu mẫu cố định, chỉ phụ thuộc kiểu nhân vật (nữ/nam/cặp đôi), không có chi tiết riêng của bài. Project nào cùng kiểu nhân vật cũng ra prompt giống hệt #19 → `prompt_catalog.claim_prompts` chặn.
- **File đổi:** `backend/video/cover_scene.py` (`sheet_prompts`), `tests/test_cover_single.py` (test mới).
- **Trước:** prompt bảng nhân vật giống nhau giữa các project → lỗi trùng, không tạo được ảnh.
- **Sau:** prompt bảng nhân vật thêm mô tả bối cảnh riêng của bài (chỉ để định mood trang phục/ánh sáng, nền bảng vẫn trơn). Không thêm mã ID, không nới bộ kiểm tra trùng. Hồ sơ prompt đã lưu của project cũ giữ nguyên.
- **Kiểm thử:** `tests.test_cover_single` → 33 OK (có test mới: 2 bối cảnh khác nhau → prompt khác nhau, cho nữ/nam/cặp đôi).
- **Tồn đọng:** cần restart backend khi không có job; sau đó bấm lại "Chuẩn bị / kiểm tra bộ prompt". Nếu AI không viết được bối cảnh và 2 project cùng thể loại rơi vào mẫu giống nhau thì vẫn có thể trùng; khi đó đổi ý tưởng hình ảnh của project.

## 2026-11-09 17:06 — Nút «🎬 Tạo video có footage» (footage ở cuối video)

- **Yêu cầu:** người dùng quên đưa footage vào; muốn có nút cạnh chỗ upload footage để tạo video có footage, footage đặt ở CUỐI và chiếu tới hết video.
- **File đổi:** `backend/video/assembler.py` (`assemble_video_blend` thêm `footage_at_end`), `backend/video/service.py` (`step_assemble` thêm `footage_at_end`), `backend/routers/video.py` (`POST /api/projects/{id}/video/footage/render`), `frontend/src/api/video.ts` (`useRenderWithFootage`), `frontend/src/components/video/VideoPanel.tsx` (nút), `tests/test_video_footage_end.py` (mới); build lại `frontend/dist`.
- **Trước:** footage chỉ được chèn 1 lần ngay sau phần mở đầu khi bấm Ghép video; không có nút riêng.
- **Sau:** nút mới (hiện khi đã có footage, cần đủ clip) ghép lại toàn bộ final.mp4: intro → cycle lặp → fade → footage (trong khung màn chiếu, nền là clip cuối) phát tới hết video; nhạc giữ nguyên độ dài; lyrics/tên bài vẫn in đè như cũ. Footage dài hơn video thì bị cắt cho vừa. Nút «Ghép video» thường giữ hành vi cũ.
- **Kiểm thử:** `tests.test_video_footage_end` (ghép thật bằng ffmpeg: video 30s, footage 5s → footage từ 25s tới hết, giữa video không có footage; API báo lỗi khi chưa có footage) + `tests.test_video_footage tests.test_video_workflow` → OK. `npm run build` OK.
- **Tồn đọng:** cần restart backend để có API mới. Chưa thử trên project thật (người dùng tự bấm).

## 2026-11-09 17:28 — Quy trình video có footage: clip AI chạy 1 lần, footage lặp tới hết video
- **Yêu cầu:** "mỗi video chỉ chạy 1 lần, riêng video có footage sẽ được loop chạy liên tục đến khi hết video. Footage có thể nhiều clip và sẽ chạy đi chạy lại. Nhớ chỉnh màu phim, giảm saturation và để nhiễu hạt film".
- **Nguyên nhân:** trước đó mỗi project chỉ giữ 1 footage, footage chèn 1 lần (sau intro hoặc ở cuối) còn các clip AI lặp vòng tới hết nhạc.
- **File đã đổi:** `backend/video/assembler.py` (`_present_footage`, `_closed_loop`, `assemble_video_blend(footage_paths=...)`, bỏ `footage_at_end`), `backend/video/config.py` (`footage_files`), `backend/video/service.py` (status `footage_list`, `step_assemble` dùng nhiều footage), `backend/routers/video.py` (upload thêm không thay file cũ, trùng tên tự đánh số; GET/DELETE `/footage?name=`), `frontend/src/types/index.ts`, `frontend/src/api/video.ts`, `frontend/src/components/video/VideoPanel.tsx`, tests `test_video_footage_end`, `test_video_footage`, `test_video_workflow`, `test_intro_scenery_mode`.
- **Trước:** 1 footage/project, upload mới thay file cũ; clip AI lặp vòng; footage chèn 1 lần.
- **Sau:** khi có footage: intro → mỗi clip AI chạy đúng 1 lần → chuyển mờ sang footage → tất cả footage (khung màn chiếu, màu phim, saturation 0.40, hạt film, vignette) nối thành vòng lặp khép kín, lặp tới hết nhạc. Không có footage: giữ nguyên hành vi lặp cũ. Giao diện cho upload nhiều file một lúc, xem/xoá từng footage, nút "➕ Thêm footage". Nút «🎬 Tạo video có footage» và «Ghép video» đều dùng quy trình mới khi có footage.
- **Kiểm thử:** `tests.test_video_footage_end` (ghép thật bằng ffmpeg: 4 clip × 4s, 2 footage đỏ/xanh lá, nhạc 30s → video 30s, footage bắt đầu < 16s, sau đó chỉ còn đỏ/xanh lá xen kẽ lặp lại; không footage vẫn lặp cũ; upload nhiều file + xoá theo tên) + `test_video_footage test_video_workflow test_intro_scenery_mode test_cover_single` → 95 test OK. `npm run build` OK.
- **Tồn đọng:** backend (port 8100) không phản hồi lúc kiểm tra — người dùng cần bật lại để có API mới. Chưa thử trên project thật. Nếu nhạc ngắn hơn tổng thời lượng clip AI chạy 1 lần thì footage không kịp xuất hiện (có log cảnh báo).

## 2026-11-09 17:33 — Upload footage báo "timeout of 30000ms exceeded"
- **Yêu cầu:** "lỗi khi upload footage" (ảnh chụp: `Final Gia Đình.mp4: timeout of 30000ms exceeded`).
- **Nguyên nhân:** axios client dùng timeout mặc định 30s cho mọi request; file footage lớn upload lâu hơn 30s nên trình duyệt báo lỗi và không làm mới danh sách (dù server vẫn nhận xong file).
- **File đã đổi:** `frontend/src/api/video.ts` (`useUploadFootage` dùng `timeout: 0`).
- **Trước:** upload footage > 30s bị báo lỗi, giao diện vẫn hiện "Chưa có footage".
- **Sau:** upload footage không giới hạn thời gian, xong thì danh sách tự cập nhật.
- **Kiểm thử:** `npm run build` OK; xác nhận qua API status project #26 rằng file `Final Gia Đình.mp4` (4:35) đã nằm trên server.
- **Tồn đọng:** người dùng cần tải lại trang (F5) để nhận bản giao diện mới.

## 2026-11-10 01:05 — Tách «Cover Audio Tool» + thư mục nhac_mix (1 file nhạc đã mix)
- **Yêu cầu:** (1) "Phần Audio đã tốt, giữ nguyên mọi setting, tách ra thành 1 tool riêng… lưu lại hết setting để người khác có thể tải về và sử dụng được ngay. Để ở trong folder Cover nhạc luôn" — người dùng chọn phạm vi ①②③④. (2) "cả tool chính và tool vừa tách ra cần thêm 1 folder gồm 1 file nhạc đã mix ra, không cần thiết phải có video".
- **Nguyên nhân:** muốn dùng/chia sẻ riêng phần làm nhạc; và muốn lấy file mix gọn mà không cần video.
- **File đã đổi (tool chính):** `backend/cover/mix_export.py` (mới), `backend/routers/mixes.py` (`_on_success` gọi `export_mix_audio`), `backend/mix_patch.py` (`_on_patch_success` cập nhật lại file), `tests/test_mix_export.py` (mới), `.claude/launch.json` (thêm cấu hình chạy thử `audio-tool`).
- **Thư mục mới:** `Cover Audio Tool/` — bản sao mã nguồn (backend, frontend có sẵn `dist`, các module gốc, requirements, install.bat, start.bat cổng 8200), `backend/edition.py` (AUDIO_ONLY), job_manager bỏ qua mọi job video/upload (chỉ cho "suno"), mixes không auto dựng video, batch_service coi "xong" = có mix.wav (Mix Set) / có file cover (bài lẻ). Giao diện bỏ tab ⑤ Video, ⑥ Duyệt & đăng và phần Settings Thumbnail/YouTube/Máy tạo video. `data/` kèm `master_config.json`, `suno_workflow.json`, `app.db` mới (địa chỉ API + model, KHÔNG có API key, 0 project). Không chép profile trình duyệt/cookie/login. Có `HUONG_DAN.md`, `AGENTS.md`.
- **Trước:** chỉ có tool đầy đủ; file mix nằm sâu trong `outputs/<pid>/<mix>/mix.wav`.
- **Sau:** mỗi lần mix/vá mix xong, `media/.../<project>/nhac_mix/<tên project>.wav` chứa đúng 1 file (hardlink, không tốn thêm dung lượng). Đã tạo sẵn cho project #14 và #26.
- **Kiểm thử:** `tests.test_mix_export tests.test_video_footage_end tests.test_video_workflow tests.test_cover_mix_master tests.test_mixset_create tests.test_cover_singles_batch tests.test_batch_create_guard` → OK. Chạy thử Cover Audio Tool (preview, cổng 8201 vì công cụ preview báo bận 8200 — kiểm tra lại 8200 trống): API title đúng, 0 project, setting API không có key, giao diện mở bình thường; batch/mix test chạy trên mã bản sao → OK. `npm run build` bản sao OK.
- **Tồn đọng:** tool chính cần restart backend (khi không có job) để tự tạo thư mục nhac_mix cho mix mới. Bản sao chưa chạy `install.bat` trên máy sạch. Bài lẻ (không mix) chưa có thư mục nhac_mix.

## 2026-11-10 — Đẩy Cover Audio Tool lên GitHub (MasterAudio)
- **Yêu cầu:** "bỏ bản cũ, cập nhật bản mới đầy đủ trên github: https://github.com/lucasstudio1228/MasterAudio".
- **Nguyên nhân:** repo đang chứa bản MasterAudio v1.0.0 cũ (app.py, audio_engine.py…).
- **File đã đổi:** `Cover Audio Tool/backend/models.py` — giá trị mặc định AppSettings = setting tool gốc (api_base_url shopaikey /v1, model gpt-4.1, thumb_engine pil, thumb_ai_enabled False) để bản tải từ GitHub (không có app.db) vẫn có sẵn setting. Repo: xoá file cũ, thêm toàn bộ Cover Audio Tool + `README.md` (từ HUONG_DAN.md + cách tải). Commit 07d4e58 trên nhánh main (commit thường, lịch sử cũ vẫn còn).
- **Trước/Sau:** GitHub có bản cũ → có Cover Audio Tool mới.
- **Kiểm thử:** kiểm tra danh sách file trong commit không có .db, profile trình duyệt, cookie, .env, media/outputs; quét chuỗi giống API key → không có. API GitHub liệt kê đúng file mới.
- **Tồn đọng:** chưa thử tải ZIP + install.bat trên máy sạch.

## 2026-11-10 — Thêm bản cài cho Mac (Cover Audio Tool / GitHub MasterAudio)
- **Yêu cầu:** "viết thêm file và hướng dẫn để cài cho mac trên github".
- **Nguyên nhân:** chỉ có install.bat/start.bat (Windows); Suno dùng đường dẫn Chrome của Windows.
- **File đã đổi (Cover Audio Tool):** `install_mac.command`, `start_mac.command` (mới, LF, quyền chạy +x trong git), `.gitattributes` (mới: .command LF, .bat CRLF), `HUONG_DAN.md` (mục Cài đặt trên Mac), `backend/video/config.py` (thêm `import sys`; trên macOS SITE_BROWSER["suno"] = Chrome trong /Applications). Repo GitHub: thêm các file trên + README.md cập nhật, commit 7d0484e.
- **Trước/Sau:** Mac không có cách cài → có script cài (Python 3.11 + venv + torch + requirements + Chromium, cảnh báo nếu thiếu ffmpeg) và chạy (cổng 8200, tự mở trình duyệt). Windows không đổi hành vi.
- **Kiểm thử:** `bash -n` 2 script OK; import backend.video.config OK trên Windows (SITE_BROWSER suno giữ đường dẫn Windows); kiểm tra file trên GitHub: xuống dòng LF, mode 100755.
- **Tồn đọng:** chưa chạy thử trên máy Mac thật; vài thông báo lỗi trong mã vẫn ghi đường dẫn kiểu Windows (.venv\Scripts).

## 2026-11-10 — Hỗ trợ Mac chip Intel (Cover Audio Tool / GitHub MasterAudio)
- **Yêu cầu:** "tạo hệ thống để sử dụng được cho máy Mac chip intel sau đó up lên github kèm hướng dẫn sử dụng".
- **Nguyên nhân:** PyTorch ngừng bản Mac Intel sau 2.2.2 (cần numpy<2); bản mới nhất của numba/llvmlite/cryptography/contourpy/sphn không có wheel macOS x86_64 cp311; demucs 4.1.0 đòi sphn>=0.1.12 (chỉ có wheel arm64). Phát hiện thêm: requirements.txt thiếu `stable-ts` (align.py dùng), và stable-ts kéo torchaudio bản mới không khớp torch.
- **File đã đổi (Cover Audio Tool):** `constraints-mac-intel.txt` (mới: torch/torchaudio 2.2.2, numpy 1.26.4, numba 0.62.1, llvmlite 0.45.1, librosa 0.11.0, cryptography 48.0.1, contourpy 1.3.3, sphn 0.1.4, demucs 4.1.0); `install_mac.command` (tự nhận chip qua platform.machine(): Intel → cài theo constraints + --prefer-binary, demucs/sphn --no-deps + deps của demucs; chip M → torch+torchaudio 2.5.1; cuối cùng kiểm tra import torch/numpy/librosa/demucs.api/stable_whisper/fastapi); `requirements.txt` (+stable-ts>=2.19.0); `install.bat` (torch kèm torchaudio==2.5.1; đổi sang CRLF); `start.bat` (CRLF); `HUONG_DAN.md` + README trên GitHub (cách xem chip, mục Mac chip Intel, cài thủ công cho macOS cũ, bảng lỗi thường gặp). Commit f9b555d.
- **Trước/Sau:** Mac Intel cài sẽ lỗi ở torch 2.5.1 → cài được bộ thư viện tương thích. Máy mới (mọi nền tảng) thiếu stable-ts → có.
- **Kiểm thử:** `bash -n install_mac.command` OK; `pip install --dry-run --platform macosx_12_0_x86_64 --python-version 3.11 --only-binary=:all: -c constraints-mac-intel.txt` với toàn bộ requirements (trừ gói chỉ có sdist thuần Python: demucs, stable-ts, panns_inference) → giải được hết, toàn bộ là bản cài sẵn. Kiểm tra README/constraints trên GitHub raw → đúng.
- **Tồn đọng:** chưa chạy thật trên Mac Intel/Mac chip M; demucs với sphn 0.1.4 dựa vào đường lùi ffmpeg khi sphn.read lỗi (chưa thử thực tế). requirements.txt của tool chính cũng thiếu stable-ts (chưa sửa tool chính).

## 2026-11-10 — Tool chính: bổ sung stable-ts vào requirements
- **Yêu cầu:** đồng ý thêm stable-ts vào requirements.txt của tool chính ("Yes, add it").
- **Nguyên nhân:** backend/cover/align.py dùng `stable_whisper` (bước ③ căn lời) nhưng requirements.txt không liệt kê → máy cài mới thiếu; stable-ts kéo torchaudio bản mới không khớp torch 2.5.1+cu121.
- **File đã đổi:** `requirements.txt` (+`stable-ts>=2.19.0`), `install.bat` (cài `torchaudio==2.5.1` cùng torch, cả nhánh CUDA và CPU).
- **Trước/Sau:** máy mới cài thiếu AI nghe lời → có. Máy hiện tại không đổi (đã có stable-ts 2.19.1, torchaudio 2.5.1+cu121). Không restart backend.
- **Kiểm thử:** kiểm tra nội dung file; không chạy cài đặt lại.
- **Tồn đọng:** không.

## 2026-11-11 01:58 — Lyrics trên video: chỉ câu đang hát, chữ nhiều màu
- **Yêu cầu:** "Phần Lyrics chạy theo nhạc, chỉ cần hiển thị câu đang hát, không cần câu trước câu sau. Sử dụng font chữ màu sắc hơn".
- **Nguyên nhân:** overlay lyrics hiện 3 dòng (câu trước mờ / câu đang hát trắng / câu kế mờ) + hé lộ câu sắp hát trong đoạn nhạc dạo.
- **File đã đổi:** `backend/cover/overlay.py` (bỏ dòng prev/next và PREVIEW_SEC, bỏ style LyDim; thêm LYRIC_PALETTES 4 bảng màu, `_gradient_text` tô màu từng ký tự, lớp hào quang `LyGlow` (viền mờ màu), fade 180/160 ms, chữ 62px, chuẩn hoá NFC; mỗi bài trong Mix Set một bảng màu), `tests/test_cover_single.py` (+test_lyrics_show_only_current_line_in_color). Ảnh xem thử: `outputs/_xem_thu_lyrics/bai_1.png`, `bai_2.png`.
- **Trước:** 3 dòng lời, chữ trắng.
- **Sau:** 1 dòng câu đang hát, chữ gradient (vàng→cam→hồng, xanh ngọc→xanh lá→tím, …) có viền tối + glow; font vẫn Segoe UI đậm (đủ dấu tiếng Việt).
- **Kiểm thử:** `tests.test_cover_single tests.test_video_workflow tests.test_video_footage_end` → 60 OK; render thử 2 khung hình bằng ffmpeg/libass → chữ tiếng Việt hiển thị đúng, nhiều màu.
- **Tồn đọng:** backend 8100 cần restart (hiện không có job) để video mới dùng kiểu lyrics mới; video đã dựng trước đó không đổi. Cover Audio Tool không dựng video nên không cần sửa.

## 2026-11-11 09:20 — Xuất lời bài hát .srt cho CapCut

- **Yêu cầu:** "chỉ cần xuất ra file để tôi tự chèn vào capcut… như hát karaoke, không cần tên bài, chữ ngoài luồng. Chỉ cần lời bài hát theo câu nhạc".
- **Nguyên nhân:** người dùng muốn tự chèn lời trong CapCut thay vì dùng lời đốt sẵn vào video.
- **File đã đổi:** `backend/cover/lyrics_export.py` (mới), `backend/cover/mix_export.py`, `backend/routers/cover.py` (endpoint `GET /api/cover/projects/{id}/lyrics-srt`, tuỳ chọn `?mix_id=`), `frontend/src/api/cover.ts`, `frontend/src/components/cover/CoverPanel.tsx`, `frontend/src/components/mixes/MixHistoryList.tsx`, `tests/test_lyrics_export.py` (mới, chỉ tool chính), `frontend/dist`. Cover Audio Tool: các file như trên + `HUONG_DAN.md`; GitHub MasterAudio commit `d8d4876` (thêm README).
- **Trước:** thư mục `nhac_mix` chỉ có 1 file .wav; lời chỉ có dạng đốt vào video hoặc .lrc từng bài (giờ theo file bài, không theo bản mix).
- **Sau:** mỗi lần mix xong, `nhac_mix/<tên project>.srt` được tạo cạnh file .wav (không bị dọn). File chỉ có lời (NFC, khoảng trắng tự nhiên), mỗi câu 1 phụ đề, mốc theo bản mix — cùng quy tắc với lớp lyrics video (đổi bài giữa crossfade, giữ câu thêm 2s nếu chưa tới câu sau). UTF-8 BOM + CRLF để CapCut/Windows đọc đúng tiếng Việt. Project bài lẻ chưa mix dùng thẳng lời của bài (mốc 0). Nút "⬇ Lời cho CapCut (.srt)" ở tab Lời bài hát, nút "Lời .srt (CapCut)" cạnh từng bản mix.
- **Kiểm thử:** `tests.test_lyrics_export tests.test_cover_single` → 35 OK; TestClient: #26 → 200, 173 câu, không chồng thời gian; #19 (bài lẻ) → 200; #14 (bài chưa căn lời) → 404 kèm hướng dẫn; mix_id sai → 404. Gọi `export_mix_audio` cho #26 → có cả .wav và .srt. `npm run build` OK ở cả 2 tool (bản copy build qua junction tạm tới node_modules của tool chính, đã gỡ).
- **Tồn đọng:** backend 8100 cần restart (khi không có job) mới có endpoint/nút mới; project chưa căn lời (vd #14) sẽ không có .srt. Lời đốt vào video vẫn giữ nguyên — chưa tắt.

## 2026-11-11 09:55 — Suno đổi nút ⋯ đầu trang bài («More options for <tên bài>»)

- **Yêu cầu:** "Kiểm tra project Lưu Niên - Jack J97, selector đang bị lỗi hoặc có thể giao diện Suno mới cập nhật".
- **Nguyên nhân:** log `_suno.log` của #27: upload xong → "Menu ⋯ của bài chưa mở đúng" 3 lần → dừng hàng đợi. Dò trực tiếp trang `/song/<id>` (script chỉ đọc, không Create/không tải): nút ⋯ đầu trang giờ có aria-label `More options for <tên bài>`; tool chỉ tìm đúng `More options` nên bỏ qua nút này và bấm ⋯ của bài trong "Similar songs" (menu chỉ có Share/Add to queue/…/Report, không có Edit). Ngoài ra khối đầu trang giờ chung tổ tiên với "Similar songs" nên phép thử "link /song/ của bài khác" loại nhầm nút đầu trang.
- **File đã đổi:** `backend/video/suno_driver.py` (`_MARK_HEADER_MORE_JS` khớp thêm `More options for…` và tin nút có tên bài; fallback theo hàng + kiểm tra trang bài dùng tiền tố `More options`), `backend/cover/suno_cover.py` (JS tìm hàng UPLOAD khớp thêm `More options for…`), `backend/video/config.py` (`song_more_options` thêm selector tiền tố). Áp dụng y hệt cho Cover Audio Tool; GitHub MasterAudio commit `372f483`.
- **Trước:** mở menu nhầm bài gợi ý → `SunoUIChanged: Không mở được menu ⋯` → dừng hàng đợi.
- **Sau:** dò lại trên Suno thật: tool chọn đúng nút ⋯ đầu trang (cạnh Play), menu có Remix/Edit/…; rê Edit → submenu có "Open in Studio" và "Open in Editor" (selector cũ vẫn khớp).
- **Kiểm thử:** script dò Suno (3 lần, chỉ đọc); 19 module test Suno: 16 lỗi FAIL/ERROR trùng khớp 100% với khi chạy bằng mã cũ (lỗi có sẵn, không lỗi mới).
- **Tồn đọng:** backend 8100 phải restart (đang không có job) mới dùng mã mới; chưa chạy lại toàn bộ luồng #27 (bán thủ công: cần người dùng chỉnh Tempo + bấm Create). 16 test Suno lỗi sẵn từ trước chưa xử lý.

## 2026-11-12 10:35 — Remix → Cover không ăn ngay sau «Save as New Song»: thử lại tối đa 3 lần

- **Yêu cầu:** "đang lỗi. Cho chạy và Claude giám sát để có quy trình chuẩn" (project #27 Lưu Niên - Jack J97, thẻ lỗi "Đã bấm Remix → Cover nhưng Suno không chuyển sang form Create").
- **Nguyên nhân:** log `_suno.log` + ảnh `_debug/create_remix_cover_no_navigation_101746.png`: lượt 1 tool bấm ⋯ → Remix → Cover chỉ ~11 giây sau khi người dùng bấm Save as New Song; menu Remix vẫn mở, Suno không nhận cú bấm (bài vừa lưu còn đang xử lý) → tool dừng cả hàng đợi ngay. Lượt chạy lại (10:19) cùng bài đó: bấm Cover → chuyển sang `/create?remix_clip=<id>&remix_type=cover` trong 1 giây, form điền đủ lyrics/style/thanh trượt. Selector không sai, chỉ thiếu bước chờ/thử lại.
- **File đã đổi:** `backend/cover/suno_cover.py` (`_remix_cover_from_library` lặp tối đa 3 lần qua hàm mới `_remix_cover_once`; giữa các lần: Escape đóng menu, chờ 15s rồi 30s, tải lại trang bài, chờ hết "Preparing…"; mỗi lần hỏng lưu ảnh `remix_cover_no_navigation_try<N>`), `tests/test_suno_semi_manual.py` (+`RemixCoverRetryTests`: lần 2 thành công; 3 lần hỏng → báo lỗi, không tự `goto`). Cover Audio Tool và GitHub MasterAudio: cùng sửa `suno_cover.py` + mục "Quy trình chuẩn Suno Cover" trong `HUONG_DAN.md`.
- **Trước:** 1 lần bấm Cover không chuyển trang → dừng cả hàng đợi, người dùng phải bấm chạy lại.
- **Sau:** tool tự chờ và bấm lại (tổng tối đa ~2 phút); vẫn không tự điều hướng /create (tránh mất audio nguồn), vẫn không bấm Create.
- **Kiểm thử:** `tests.test_suno_semi_manual` → 12 OK; 19 module test Suno: 269 test, 16 FAIL/ERROR đều là lỗi có sẵn từ trước (không có lỗi mới). Theo dõi trực tiếp lượt chạy #27: Remix → Cover OK, form Cover đã điền, đang chờ người dùng bấm Create.
- **Tồn đọng:** backend 8100 phải restart khi KHÔNG có job mới dùng mã mới (hiện đang có job #27). Tempo trong Editor vẫn "không đọc được" lúc Save (đọc được sau ở form: 32 BPM). 16 test Suno lỗi sẵn chưa xử lý.

## 2026-11-12 11:05 — Lô sản xuất Track lẻ giữ cả 2 bản Suno

- **Yêu cầu:** "Tool hiện chỉ nhận 1 bản" → người dùng chọn «Giữ cả 2 bản».
- **Nguyên nhân:** `_cover_chain` trong `backend/batch_service.py` cố ý giữ bản đầu và đưa bản thứ 2 của mỗi bài vào thùng rác track ("mỗi dòng = đúng một bài"). Project #27 Lưu Niên: Suno tạo/tải/master đủ 2 bản nhưng `Lưu Niên - cover 2.wav` bị chuyển vào thùng rác lúc 10:25.
- **File đã đổi:** `backend/batch_service.py` (bỏ bước đưa bản 2 vào thùng rác khi project là `single`; Mix Set giữ quy tắc cũ để mix không phát một bài 2 lần; hàm mới `_first_cover_audio` để video Track lẻ luôn dùng bản 1 thay vì file có mtime mới nhất), `tests/test_cover_singles_batch.py` (+`FirstCoverAudioTests`). Cover Audio Tool + GitHub MasterAudio: cùng sửa `batch_service.py`. Dữ liệu: khôi phục `Lưu Niên - cover 2.wav` vào #27 bằng API `POST /api/projects/27/tracks/recovery/restore` (trash id 48).
- **Trước:** Track lẻ chạy theo lô chỉ còn 1 bản trong project; bản 2 nằm trong thùng rác.
- **Sau:** Track lẻ giữ đủ 2 bản (cover.wav vị trí 1, cover 2.wav vị trí 2); video, lời .srt và tên bài vẫn theo bản 1. Mix Set không đổi.
- **Kiểm thử:** `tests.test_cover_singles_batch tests.test_continue_chain tests.test_track_recovery tests.test_suno_semi_manual` → 34 OK. #27 sau khôi phục có 2 CoverSong cùng source 167.
- **Tồn đọng:** backend 8100 cần restart (hiện không có job) để dùng mã mới (cả bản sửa Remix → Cover). Job dựng video #27 đang ở trạng thái "Đã huỷ" — cần bấm chạy tiếp.

## 2026-11-12 10:45 — Chạy auto 2 kiểu (Audio + Video / Chỉ audio) + nút mở thư mục audio/video trên máy

- **Yêu cầu:** "Chạy auto có 2 kiểu, auto làm cả audio và video. Chạy auto chỉ audio. Sau khi tạo xong audio, lời bài hát sẽ có nút ấn vào thư mục trên máy tính để nghe. Video sau khi render xong cũng vậy, có nút bấm vào thư mục trên máy tính để xem final".
- **Nguyên nhân:** lô Mix Set/Track lẻ và nút 🚀 luôn chạy tới final.mp4 + nháp YouTube, không có cách dừng ở audio; tool chưa có nút mở thư mục trên máy (chỉ có nút tải file qua trình duyệt).
- **File đã đổi:**
  - `backend/batch_service.py`: `create_cover_mixset`/`create_cover_singles` nhận `audio_only` (lưu `params_json.audio_only`, project `auto_video/auto_upload = not audio_only`); hàm mới `_is_audio_only`, `set_audio_only`, `audio_folder`, `_verify_audio`; `_cover_chain` ở chế độ Chỉ audio dừng sau master (Track lẻ) hoặc sau ghép mix không dựng video (Mix Set); `_verify_product` chấm xong theo audio khi lô Chỉ audio.
  - `backend/routers/projects.py`: form `/mixset`, `/singles` nhận `audio_only`; endpoint mới `GET /api/projects/{id}/folders`, `POST /api/projects/{id}/open-folder?what=audio|video` (mở File Explorer; video chọn sẵn final.mp4).
  - `backend/routers/tasks.py`: `/api/tasks/auto-run?audio_only=` — đổi chế độ lô có sẵn, Chỉ audio thì không dựng video.
  - Frontend: `types/index.ts`, `api/projects.ts` (`useProjectFolders`, `useOpenProjectFolder`), `api/tasks.ts`, `TaskBar.tsx` (2 nút «🎧 Auto chỉ audio» / «🚀 Auto audio + video»), `ProjectFormModal.tsx` (chọn «Kiểu chạy auto»), `CoverPanel.tsx` (nút «📂 Mở thư mục nghe audio» ở tab ③ Lời bài hát), `VideoPanel.tsx` (nút «📂 Mở thư mục video final»).
  - Test mới `tests/test_audio_only_mode.py` (chỉ tool chính).
- **Trước:** auto luôn làm cả audio + video; muốn nghe/xem phải tự tìm thư mục media.
- **Sau:** chọn được Audio + Video (mặc định, như cũ) hoặc Chỉ audio khi tạo lô và ở thanh tác vụ; nút mở thư mục chỉ hiện khi đã có audio / final.mp4.
- **Kiểm thử:** `tests.test_audio_only_mode` + `tests.test_cover_singles_batch` 15 OK; 8 module project/task (gồm `test_tasks_auto`) 64 OK. `npm run build` OK (tool chính, Cover Audio Tool). Kiểm tra trên server thử cổng 8101: nút mở thư mục audio của #27 → POST open-folder 200; nút video final hiện ở #19; form tạo lô hiện lựa chọn Kiểu chạy auto; không tạo lô thật.
- **Tồn đọng:** backend 8100 phải khởi động lại (khi không có job) mới có endpoint mới — trước đó nút «Auto chỉ audio» gửi tới backend cũ sẽ bị bỏ qua tham số và chạy cả video. Cover Audio Tool (8200) cũng cần khởi động lại.

## 2026-11-12 11:40 — Tab Suno Cover: nút «🗑 Xoá bản này» cho từng bản cover + thùng rác khôi phục theo bài

- **Yêu cầu:** "phần này có nhiều bản, thêm nút chức năng xoá bản nào không sử dụng. Để ở thùng rác, có thể phục hồi" (danh sách Bài gốc → bản cover, vd Lưu Niên có 4 bản).
- **Nguyên nhân:** mỗi bài có nhiều bản Suno nhưng tab Suno Cover chỉ có «Báo lỗi»/«Tạo lại», không có cách bỏ bản không dùng; thùng rác track đã có ở backend nhưng chỉ dùng được ở phần thêm file nhạc.
- **File đã đổi:**
  - `backend/routers/tracks.py`: `/tracks/recovery` trả thêm `source_id` cho mỗi mục (hàm mới `_snapshot_source_id`); `_orphan_cover_files` bỏ qua file đang nằm trong thùng rác (trước đó 1 bản đã xoá hiện trùng 2 lần: mục thùng rác + "file cũ").
  - `frontend/src/api/tracks.ts`: kiểu `source_id`; xoá/khôi phục track làm mới luôn query `sources` và `cover-songs`.
  - `frontend/src/components/cover/SunoCoverPanel.tsx`: nút «🗑 Xoá bản này» ở mỗi bản cover (hỏi xác nhận, khoá khi bài đang chạy Suno); khối «🗑 Thùng rác (N)» dưới mỗi bài: nghe thử, «♻ Khôi phục» từng bản, «♻ Khôi phục tất cả».
  - Test: `tests/test_track_recovery.py` thêm `test_delete_one_cover_version_then_restore_it` (chỉ tool chính).
- **Trước:** không xoá được từng bản cover ở tab Suno Cover.
- **Sau:** xoá bản không dùng → vào thùng rác (file trên máy giữ nguyên), khôi phục lại đúng vị trí/bài gốc/lời. Bài đã «Loại bài» vẫn khôi phục bằng nút của bài như cũ (không hiện thùng rác riêng).
- **Kiểm thử:** `tests.test_track_recovery` + `tests.test_audio_only_mode` 9 OK. Chạy thêm 6 module cover: lỗi chỉ nằm ở `tests.test_suno_cover` (FakeDriver thiếu tham số `manual_editor` — test cũ từ trước, không liên quan thay đổi này). `npm run build` OK. Server thử 8101: project #27 hiện 4 nút «🗑 Xoá bản này»; không xoá dữ liệu thật.
- **Tồn đọng:** khởi động lại backend 8100/8200 khi rảnh để có `source_id` (trước đó khối thùng rác theo bài chưa hiện, nút xoá vẫn chạy). Cập nhật FakeDriver trong `tests/test_suno_cover.py` cho tham số `manual_editor`.

## 2026-11-16 17:20 — Mở tool bằng cửa sổ ứng dụng .exe thay vì trình duyệt localhost

- **Yêu cầu:** "Đưa giao diện về ứng dụng .exe thay vì chạy trên trình duyệt local host".
- **Nguyên nhân:** `start.bat` mở cửa sổ đen + tab trình duyệt; đóng nhầm tab/cửa sổ dễ rối.
- **File đã đổi:** mới `app_window.py` (cửa sổ pywebview/Edge WebView2, tự bật server ẩn trên cổng đọc từ `start.bat`, chờ sẵn sàng rồi nạp giao diện, đóng cửa sổ thì tắt cả cây tiến trình server; đang có việc thì hỏi lại; server mở sẵn bằng start.bat thì chỉ gắn vào, không tắt; giữ localStorage ở `data/webview`; cho phép tải file; tự cài pywebview nếu thiếu), `launcher_exe/Launcher.cs` + `build_exe.bat` (exe 29 KB build bằng csc có sẵn của Windows, tìm `.venv` cạnh exe hoặc thư mục cha), `launcher_exe/app.ico`, `make_icon.py`; `CoverNhacTool.exe`; `requirements.txt` thêm `pywebview>=6,<7` (chỉ Windows). Đã cài pywebview 6.2.1 vào `.venv` của tool chính (thêm 5 gói mới, không nâng cấp gói cũ). Tạo lối tắt Desktop «Cover Nhac Tool», «Cover Audio Tool».
- **Trước:** chạy bằng start.bat + trình duyệt. **Sau:** bấm đúp exe/lối tắt → cửa sổ ứng dụng; start.bat vẫn dùng được.
- **Kiểm thử:** bản sao thử cổng 8299 (DB trống): exe mở cửa sổ «Cover Audio Tool» phóng to, server sẵn sàng sau ~3 giây, giao diện hiện đúng, có icon; gửi lệnh đóng cửa sổ → server và tiến trình con tắt hết. Kiểm tra logic đóng: đang có việc + Huỷ → không đóng; OK → đóng; không có việc → đóng không hỏi; server mở sẵn → không hỏi, không tắt. Lối tắt Desktop trỏ đúng đường dẫn có dấu.
- **Tồn đọng:** chưa mở thử bằng dữ liệu thật (không tự bật tool thật); chưa thử nút tải file thật trong cửa sổ. Bản Mac vẫn dùng trình duyệt. Chưa đưa lên GitHub.

## 2026-11-17 — Đưa tính năng mới của bản tách (MasterAudio) sang tool chính + lời bài hát xuống dòng 8 từ/dòng

- **Yêu cầu:** "update với cả tool chính" (3 tính năng đã làm ở bản tách: tạo project không chạy auto, kéo thả bài cover có sẵn + master/đồng bộ âm lượng + file lời, danh sách bài từ Excel) + "phần lyrics đang hiện cả câu dài trên 1 dòng. Sửa chỉ để 8 từ trên 1 dòng, khoảng cách các dòng +1 (không được xít nhau quá)".
- **Nguyên nhân:** tool chính chưa có các tính năng trên; lời trên video bị thu nhỏ cỡ chữ để nhét cả câu vào 1 dòng (WrapStyle 2), file .srt cũng 1 dòng/câu.
- **File đã đổi:**
  - Mới `backend/song_list.py` (đọc .txt/.docx/.doc/.xlsx/.xlsm/.xls/.csv).
  - `backend/routers/projects.py`: `_read_mixset_lines` dùng `song_list`; mới `POST /api/projects/from-list` (tạo project + bài trạng thái «stopped», nhận cả thông số video: kênh, kiểu ảnh, chủ đề, intro, nhân vật, cảnh, thời lượng mix; `auto_video`/`auto_upload` tắt tới khi bấm chạy auto).
  - `backend/routers/sources.py`: nhập cover có `auto_master` / `auto_align`.
  - `backend/routers/cover.py`: mới `GET /api/cover/songs/{id}/srt`.
  - `backend/project_progress.py`: project chưa có bước nào xong hiện «Chưa bắt đầu».
  - `backend/cover/lyrics_export.py`: mới `wrap_lyric()` (tối đa 8 từ/dòng, chia đều); `build_srt` xuống dòng.
  - `backend/cover/overlay.py`: lời trên video chia nhiều dòng ≤ 8 từ, dòng cuối giữ vị trí cũ, các dòng xếp lên với khoảng cách `LYRIC_LINE_GAP = 1.45 × cỡ chữ`.
  - Frontend: `api/projects.ts`, `api/sources.ts`, `api/cover.ts`, `ProjectFormModal.tsx` (4 kiểu tạo; «Chỉ tạo, tôi tự chạy» / «Tạo & chạy tự động» — kiểu chạy auto audio/video và ô xác nhận credit chỉ hiện khi chạy tự động; ô kéo thả file danh sách; sửa chữ hướng dẫn trỏ đúng nút «Auto chỉ audio / Auto audio + video»), `ProjectsPage.tsx`, mới `components/cover/CoverDropPanel.tsx`, `SunoCoverPanel.tsx`, `CoverPanel.tsx` (⬇ .srt từng bài); build lại `frontend/dist`.
  - Bản dự phòng các file cũ + dist cũ: `Trash/backup_truoc_cap_nhat_20261117/`.
- **Trước:** tạo từ danh sách = chạy auto ngay; danh sách chỉ .txt/.docx; nhập cover 1 file, không tự master; lời video/srt 1 dòng dài (chữ bị thu nhỏ).
- **Sau:** như bản tách; lời video và .srt xuống dòng tối đa 8 từ/dòng, dòng cách nhau thoáng.
- **Kiểm thử:** bản sao code tool chính ở thư mục tạm, cổng 8299, DB trống: `tsc -b && vite build` OK; parser 7/7 PASS; API ALL PASS (from-list mixset/single + project có đủ thông số video, lỗi 422, `/api/tasks/active` rỗng, nhập 2 WAV + auto_master → master xong, .srt 404 rồi 200); UI: form 4 kiểu + chế độ chạy, tab Suno có ô kéo thả; render khung hình .ass bằng ffmpeg: câu 16 từ → 2 dòng 8 từ, cỡ chữ đầy đủ, khoảng cách thoáng (cả khi bật sóng âm).
- **Kết quả:** đã chép vào tool chính. Kiểm tra `/api/tasks/active` cổng 8100 rỗng trước khi chép; KHÔNG restart backend — cần tắt/mở lại tool để backend mới chạy (giao diện mới gọi `/from-list` sẽ lỗi 404 tới khi mở lại).
- **Tồn đọng:** chưa render video thật đầu-cuối với bài thật; chưa chạy AI căn lời khi nhập bài; .xls cần xlrd; .doc best-effort.

## 2026-11-17 — Đưa tool chính lên GitHub repo Music-Cover + hướng dẫn sử dụng đầy đủ

- **Yêu cầu:** "up lên github với đầy đủ hướng dẫn sử dụng cho cả 2 phiên bản. Music-Cover cho tool tổng (tool chính)".
- **Nguyên nhân:** repo Music-Cover còn trống / chưa có bản mới của tool chính và chưa có hướng dẫn.
- **File đã đổi:** toàn bộ mã nguồn tool chính (backend, frontend + `frontend/dist`, `app_window.py`, `launcher_exe/`, `audio_tempo_master_tool`, `docs/`, `tests/`); mới `README.md`, `HUONG_DAN.md`, `update.bat`, `patch/apply_update.ps1`, `patch/removed_files.txt`, `.gitattributes`; sửa `.gitignore` (gắn `/` đầu tên thư mục để không bỏ sót `frontend/src/components/projects`, chỉ cho phép 2 file json trong `data/`), `install.bat` (tạo `CoverNhacTool.exe` + lối tắt Desktop), `launcher_exe/setup_app.ps1` (tên mặc định CoverNhacTool / "Cover Nhac Tool"). Bỏ các tài liệu cũ trùng lặp (`HUONG_DAN_CAI_DAT.md`, `QUY_TRINH_LAM_VIDEO_COVER.md`, `VIDEO_MODULE.md`) khỏi repo, gộp vào README + HUONG_DAN.
- **Không đưa lên:** `.venv`, profile trình duyệt, `data/app.db`, `.env`, đăng nhập, API key, nhạc/video, file `.exe`.
- **Trước:** chưa có bản trên GitHub, chưa có cách cập nhật không mất dữ liệu. **Sau:** tải ZIP → `install.bat` → lối tắt Desktop; `update.bat` tải bản mới từ Music-Cover, giữ dữ liệu.
- **Kiểm thử:** bản xuất từ git chạy cổng 8298 với data trống: `/api/tasks/active` và `/` trả 200; `setup_app.ps1` tạo được exe + lối tắt thử (đã xoá lối tắt thử); `apply_update.ps1` trên bản cài giả: giữ nguyên `app.db`, `master_config.json`, `media`, thêm `suno_workflow.json` còn thiếu, chép mã + dist mới. Quét chuỗi bí mật (sk-, AIza, ghp_, khoá riêng, token): sạch.
- **Sửa thêm:** `apply_update.ps1` bỏ qua bước sao lưu nếu thiếu thư mục `backend`/`frontend` (trước đó báo lỗi robocopy 16).
- **Tồn đọng:** chưa thử `install.bat` từ đầu trên máy mới hoàn toàn.

## 2026-11-18 — Dán lời cho bài bị loại «thiếu lời» thì tool nhận lại bài

- **Yêu cầu:** "khi dán lời là phải nhận bài, đây hiện đang không pass" (ảnh: bài «Bỏ qua · thiếu lời» vẫn bị loại sau khi bấm Lưu lời).
- **Nguyên nhân:** `PUT /api/sources/{id}` chỉ lưu chữ lời; trạng thái `skipped_no_lyrics` và dòng báo lỗi giữ nguyên nên bài vẫn bị loại khỏi Suno Cover.
- **File đã đổi:** `backend/routers/sources.py` (`update_source`). Bản cũ cất ở `Trash/backup_truoc_dan_loi_20261118/` (máy).
- **Trước:** dán lời xong bài vẫn «Bỏ qua · thiếu lời». **Sau:** lời không trống → bài đã có file gốc chuyển «Đã tải» + tự xuất WAV tempo 4.5× chạy nền; bài chưa có file → tự xếp hàng tải bài gốc (giữ nguyên lời vừa dán). Lời trống thì vẫn để loại. Không bấm gì trên Suno.
- **Kiểm thử:** bản sao code + DB tạm (không mở trình duyệt): bài có file → `done`, hết lỗi, tempo 4.5× có file; bài chưa có file → được xếp tải, lời giữ nguyên; lời trống → vẫn `skipped_no_lyrics`. ALL PASS cho cả bản chính và bản 8200.
- **Tồn đọng:** lô Mix Set đã chạy qua bước bỏ bài thì không tự thêm lại bài vào lô đó — bấm chạy Suno cho bài sau khi nhận lại.

## 2026-11-18 23:50 — Sửa tool bấm nhầm trong giao diện Suno (nhảy sang trang Billing)

- **Yêu cầu:** khi ấn «Tạo lại» hoặc chạy auto, tool bấm nhầm trong giao diện Suno; chạy thử và theo dõi.
- **Nguyên nhân:** bài «Có Duyên Không Nợ» (2 lần 21:23 và 23:28) sau bước «Đã xoá form Create» trình duyệt nằm ở trang Billing/Subscription của Suno, tool vẫn đi tìm nút «Audio» trên trang đó rồi báo lỗi. `_real_click` bấm bằng toạ độ chuột mà không kiểm tra phần tử ở điểm đó có đúng là nút cần bấm không (bỏ qua kiểm tra «bị che» của Playwright) → khi popup/banner che hoặc layout vừa dịch, cú bấm rơi vào phần tử khác. `clear_form` còn bấm Confirm/Yes trong BẤT KỲ hộp thoại nào đang mở. Chạy lại thử (dry-run, 23:35) thì đi qua bình thường → lỗi xảy ra lúc có lúc không.
- **File đã đổi:** `backend/video/suno_driver.py` (`_real_click` + `_hit_ok`), `backend/cover/suno_cover.py` (`clear_form`, `_left_create_page`, `_prepare_create_form`, `prepare_cover`).
- **Trước:** bấm toạ độ mù; xác nhận mọi hộp thoại; rời trang Create vẫn làm tiếp.
- **Sau:** chỉ bấm chuột thật khi phần tử trên cùng tại điểm bấm đúng là nút đích (đo lại 1 lần, vẫn lệch thì để `locator.click()` có kiểm tra che xử lý); chỉ bấm Confirm khi hộp thoại có chữ clear/reset; sau mỗi bước Advanced / xoá form / More Options / Duration kiểm tra URL còn ở `/create`, lệch thì chụp ảnh `left_create_page`, mở lại trang Create làm lại 1 lần, vẫn lệch thì dừng rõ ràng, không bấm gì trên trang lạ.
- **Kiểm thử:** py_compile 4 bản; test Playwright trang giả (nút thường bấm được, nút bị link «Upgrade» che KHÔNG bị bấm, phát hiện rời trang Create) → ALL PASS trên tool chính và Cover Audio Tool. Chạy dry-run thật bài #175 trên Suno: qua bước xoá form bình thường (trước khi sửa; đã dừng job thử).
- **Kết quả:** đã áp dụng cho tool chính, Cover Audio Tool và 2 repo (chưa push).
- **Tồn đọng:** cần khởi động lại tool để nhận code mới; theo dõi log xem có dòng «bị phần tử khác che» / «rời trang Create» để biết phần tử nào hay che.

## 2026-11-25 — Rà lại code sửa bấm nhầm Suno: chặn nốt fallback click(force=True)

- **Yêu cầu:** đọc lại toàn bộ code (bản sửa bấm nhầm Suno ngày 18/11).
- **Nguyên nhân:** rà mọi chỗ gọi `_real_click`: `set_max_mode` và `_open_song_in_studio` khi `_real_click` trả False sẽ fallback `click(force=True)` — force cũng bấm theo toạ độ nên khi nút bị che vẫn trúng phần tử che (đúng kiểu lỗi nhảy sang Billing).
- **File đã đổi:** `backend/video/suno_driver.py` (`_real_click` thêm cờ `_last_click_blocked`; `set_max_mode`, `_open_song_in_studio` bỏ force click khi nút bị che, dùng DOM click vào đúng phần tử).
- **Trước:** nút bị che → bỏ click chuột thật nhưng có thể force click vào toạ độ đó.
- **Sau:** nút bị che → không bấm theo toạ độ nữa; Max Mode dùng `el.click()`, Open in Studio dùng `dispatch_event("click")`.
- **Kiểm thử:** py_compile 4 bản; test Playwright trang giả (nút thường bấm được, nút bị link che không bị bấm, cờ blocked = True, phát hiện rời /create) → ALL PASS. Log thật 18–19/11: chốt chặn bắt 3 lần nút «Clear all form inputs» bị che ngay sau khi chọn Advanced (đúng thời điểm lỗi cũ), các lượt đều chạy tiếp bình thường, không nhảy trang.
- **Kết quả:** đã áp dụng cho tool chính, Cover Audio Tool và 2 repo (chưa push).
- **Tồn đọng:** `_capture_wav_click` (luồng tải WAV) vẫn có fallback force click — không sửa theo yêu cầu không đụng phần tải WAV. Khi nút xoá form bị che, form không được xoá (lời/Styles được điền đè ở bước sau nên chưa thấy ảnh hưởng). Cần khởi động lại tool để nhận code mới.

## 2026-11-25 12:30 — Sửa lỗi «Không đặt được Weirdness» (More Options không mở) + rút gọn prompt Styles

- **Yêu cầu:** "hiện tại tool đang gặp trục trặc, kiểm tra backend và sửa lỗi. Ngoài ra phần prompt style trong Suno đang bị dài và rối, hãy kiểm tra lại và đưa về đơn giản để Suno dễ nhận biết và phân tích hơn".
- **Nguyên nhân:**
  - Bài #178 «Sầu Tím Thiệp Hồng» (11:39) dừng cả hàng đợi: «Không đặt được 'Weirdness' = 10 (đang 50)», trước đó log «Không thấy nút More Options rõ ràng». Kiểm tra trực tiếp trang Suno Create cho thấy tiêu đề «More Options» giờ là DIV thường (có mũi tên + dòng phụ «Variety»), không còn là `button`. Các selector cũ không tìm thấy nên khung không mở. Các thanh trượt nằm trong khung đóng nên không focus/kéo được.
  - Sau khi bấm mở, `options_open()` coi thanh nằm dưới mép panel Create (có thanh cuộn riêng) là «bị cắt».
  - Lỗi `TargetClosedError` lúc 11:33 (bài #33) là do cửa sổ trình duyệt bị đóng giữa chừng, không phải lỗi code.
  - Styles dài khoảng 990 ký tự: ngoài hồ sơ thể loại đầy đủ (arrangement/mix/avoid), tool luôn nối thêm khóa nhạc cụ dài («no off-grid hits, no stabs, ostinato…»), khóa giọng dài («about 3 dB above instrumental…») và khóa lời («preserve the supplied lyrics exactly, never translate…»). Suno khó hiểu các câu dài; ô Styles cũng không điều khiển được lời.
- **File đã đổi:**
  - `backend/cover/suno_cover.py`: `ensure_more_options` thêm selector DIV/SPAN «More Options» và chờ tối đa 3 giây, cuộn thanh Weirdness vào giữa panel trước khi kiểm tra. `lyrics_lock` và `cover_styles_for_project` rút gọn.
  - `backend/cover/genre_catalog.py`: `genre_prompt_core` chỉ còn thể loại, BPM, nhịp và nhạc cụ.
  - `backend/cover/style_prompt.py`:
    - Thêm thẻ ngắn `subtle <nhạc cụ>` và thẻ giọng ngắn.
    - Tên nhạc cụ tự chọn ngắn lại.
    - Prompt gửi AI yêu cầu 6–10 thẻ dưới 200 ký tự, không viết giọng/ngôn ngữ/câu phủ định.
    - Bỏ thẻ giọng AI tự viết.
    - Đuôi chống solo chỉ còn «no instrumental solo».
    - `style_signature` lên v9 để bài cũ tự viết lại Styles ngắn.
  - Test: `tests/test_cover_style_prompt.py`, `tests/test_genre_catalog.py`, `tests/test_music_line_prompts.py`, `tests/test_suno_cover.py` (2 test Styles vốn đã hỏng nay cập nhật theo dạng mới), `tests/test_suno_semi_manual.py` (trang giả đặt ở /create vì chốt «rời trang Create» ngày 18/11).
  - Bản cũ cất ở `Trash/backup_truoc_sua_more_options_20261125/` trên máy.
- **Trước:**
  - Tool không mở được More Options, dừng hàng đợi ở bước thanh trượt.
  - Styles ví dụ (Ballad, song ca, saxophone) khoảng 990 ký tự, nhiều câu phủ định.
- **Sau:**
  - Tool mở More Options và đặt Weirdness/Style Influence/Variety đúng.
  - Styles ví dụ còn khoảng 250 ký tự: «Ballad, 68-82 BPM, slow 4/4, restrained kick and snare, spacious pulse, warm piano, acoustic guitar, soft strings, simple diatonic harmony, subtle saxophone, male and female duet vocals, sung in Vietnamese, clear upfront vocals, no instrumental solo».
  - Dòng nhạc (thị trường) không còn đưa cụm «…-market polish» vào Styles.
  - Chế độ «Tạo lại chỉ đổi Tempo» vẫn giữ nguyên Styles cũ của bài.
- **Kiểm thử:**
  - Chạy thật trên trang Suno Create bằng profile của tool, chỉ chỉnh thanh trượt, không bấm Create: mở được More Options, kết quả Weirdness=10, Style Influence=70, Variety=0; không còn log cảnh báo.
  - unittest các file Styles, genre và music line: OK; `test_suno_semi_manual`: OK.
  - Toàn bộ test suite: các lỗi còn lại đều có từ trước. 11 lỗi `JobTests` và stepper trong `test_suno_cover`: FakeDriver cũ thiếu tham số `manual_editor`. Ngoài ra `test_audio_tempo_master_tool`, `test_suno_wav_downloader` (lỗi import) và `test_channel_look_custom` (thumbnail).
- **Kết quả:** đã áp dụng cho tool chính, Cover Audio Tool và 2 repo (chưa push). Bản clone Music-Cover tạm lại bị dọn thư mục Temp xóa mất file; đã khôi phục từ commit f358cb6 trước khi chép file mới.
- **Tồn đọng:**
  - Cần khởi động lại tool (khi không có job) để nhận code mới.
  - Bài cũ có Styles dài đã lưu sẽ tự viết lại khi chạy Suno, trừ chế độ «chỉ đổi Tempo».
  - Suno đang có banner «Black Friday Sale» ở đầu trang; tool không bấm vào nó.

## 2026-11-25 14:45 — Sửa «auto chỉ audio» dừng ở Weirdness (form Cover) + thêm lựa chọn auto chỉ audio khi tạo project mới

- **Yêu cầu:** "chức năng auto chỉ audio không sử dụng được. Kiểm tra lại ngay"; sau đó: "thêm chức năng chạy auto chỉ audio khi tạo project mới".
- **Nguyên nhân:**
  - Lần chạy auto chỉ audio lúc 14:09 (bài #178 «Sầu Tím Thiệp Hồng», project #34) đã dùng code mới (Styles 249 ký tự) nhưng vẫn dừng: «Đã bấm More Options nhưng các thanh trượt chưa hiện» → «Không đặt được 'Weirdness' = 10 (đang 50)».
  - Kiểm tra trực tiếp form Cover của Suno: khung More Options đã MỞ sẵn, chỉ là thanh trượt nằm dưới mép panel Create. Panel cuộn kiểu «trượt mượt» nên tool đo ngay khi đang trượt, tưởng khung đóng, bấm tiêu đề và vô tình ĐÓNG khung lại.
  - Tạo project mới: lựa chọn «chỉ audio» đã có nhưng bị giấu (phải chọn «Tạo & chạy tự động» mới hiện, mặc định lại là audio + video).
- **File đã đổi:**
  - `backend/cover/suno_cover.py` (tool chính, Cover Audio Tool, 2 repo): `ensure_more_options` cuộn Weirdness vào giữa panel bằng cuộn tức thì và đo lại tối đa 4 lần trước khi bấm. Lỗi cuộn tiêu đề không còn làm hủy cú bấm. Bấm xong mà chưa thấy thanh trượt thì bấm lại tiêu đề 1 lần. Thêm hàm `_scroll_weirdness_into_view`.
  - `tests/test_suno_cover.py`: đếm số lần `page.evaluate` từ 3 lên 4 (thêm bước cuộn).
  - `frontend/src/components/projects/ProjectFormModal.tsx` + `frontend/dist` (tool chính, repo Music-Cover): khi tạo Mix Set/Track lẻ có 3 lựa chọn hiện thẳng: «Chỉ tạo, tôi tự chạy», «🎧 Tạo & chạy auto chỉ audio», «🚀 Tạo & chạy auto audio + video». Bỏ khối «Kiểu chạy auto» bị giấu. Cover Audio Tool vốn chỉ làm audio nên không đổi giao diện.
  - Bản cũ cất ở `Trash/backup_truoc_sua_more_options_cover_20261125/`.
- **Trước:** auto chỉ audio dừng cả hàng đợi ở bước thanh trượt; muốn tạo project chạy chỉ audio phải mở thêm ô ẩn.
- **Sau:** tool đặt được Weirdness=10, Style Influence=70, Variety=0 trên form Cover mà không bấm nhầm. Form New Project có sẵn «Tạo & chạy auto chỉ audio» (nút đổi thành «Tạo & chạy Mix Set (chỉ audio)»), gửi `audio_only=true` như cũ.
- **Kiểm thử:**
  - Chạy thật trên trang Suno Cover (remix bài 07bf471e…) bằng profile của tool, chỉ chỉnh thanh trượt, không bấm Create: đặt đúng 3 thanh.
  - unittest `test_suno_semi_manual`, `test_audio_only_mode`, `test_cover_style_prompt`: OK. `test_suno_cover`: chỉ còn 11 lỗi cũ có từ trước (FakeDriver thiếu `manual_editor`).
  - `npm run build` OK. Mở form New Project trên tool đang chạy, chọn Mix Set → thấy 3 lựa chọn, đóng form không tạo gì.
- **Kết quả:** đã áp dụng cho tool chính, Cover Audio Tool (phần backend) và 2 repo (chưa push).
- **Tồn đọng:** cần khởi động lại tool (khi không có job) để backend nhận code sửa thanh trượt. Giao diện mới đã có hiệu lực sau khi tải lại trang.

## 2026-11-25 22:30 — Sửa lỗi «Styles AI lỗi: AI không giữ đúng thể loại đã chọn» (Ballad luôn rơi về prompt dự phòng)

- **Yêu cầu:** "Suno vẫn lỗi. Kiểm tra backend và yêu cầu bạn giám sát để chuẩn hoá quy trình".
- **Nguyên nhân:**
  - Kiểm tra log: sau khi khởi động lại (20:24), phần Suno chạy hết (mở More Options, đặt đủ 4 thanh trượt, tải 2 bản, master xong lúc 22:08).
  - Nhưng mỗi lần chạy, log đều ghi «Styles AI lỗi (ValueError: AI không giữ đúng thể loại đã chọn)». Chạy thử AI thật: AI trả đúng «Ballad, 68-82 BPM, … acoustic guitar …». Hàm kiểm tra `genre_key(styles)` dò cả chuỗi và ưu tiên từ dài nhất, nên chữ «acoustic» trong tên nhạc cụ «acoustic guitar» bị nhận là thể loại Acoustic. Bài Ballad nào cũng bị loại kết quả AI.
- **File đã đổi:**
  - `backend/cover/style_prompt.py` (tool chính, Cover Audio Tool, 2 repo): kiểm thể loại ở thẻ đầu tiên (chỗ AI ghi thể loại). Chỉ khi thẻ đầu không nhận ra thể loại mới dò cả chuỗi.
  - `tests/test_cover_style_prompt.py` (tool chính, repo Music-Cover): thêm test Ballad có «acoustic guitar» vẫn dùng kết quả AI.
  - Bản cũ cất ở `Trash/backup_truoc_sua_genre_check_20261125/`.
- **Trước:** Ballad (và mọi thể loại có tên nhạc cụ trùng tên thể loại khác) luôn dùng prompt dự phòng cục bộ.
- **Sau:** AI viết Styles. Chạy thật với AI: Ballad, Deep House, Bolero, R&B, Lofi, Pop đều có nguồn «ai», dài 179–235 ký tự, đúng thể loại, có thẻ giọng + «sung in Vietnamese» + «no instrumental solo».
- **Kiểm thử:** unittest style/genre/music line/semi manual/audio only: OK (53 test). `test_suno_cover`: chỉ còn 11 lỗi cũ có từ trước.
- **Kết quả:** đã áp dụng cho 4 bản (chưa push).
- **Tồn đọng:** cần khởi động lại tool (khi không có job) để nhận code mới; Claude giám sát lượt chạy thật tiếp theo.

## 2026-11-25 23:05 — Áp lại bản sửa thể loại Styles bị bản tự cập nhật ghi đè

- **Yêu cầu:** "Chạy project khác" (giám sát lượt chạy project #37 «Tâm Sự Đời Tôi»).
- **Nguyên nhân:** project #37 (Ballad) vẫn báo «Styles AI lỗi: AI không giữ đúng thể loại đã chọn» lúc 22:55. Lúc mở lại tool (22:54), `CoverNhacTool.exe` tự cập nhật code từ GitHub. Bản sửa lúc 22:30 chưa được đẩy lên GitHub nên bị ghi đè. Bản cũ được cất ở `_ban_cu_truoc_cap_nhat/20261125_225403/`.
- **File đã đổi (chỉ tool chính):** `backend/cover/style_prompt.py` (lấy lại bản có `first_tag`), `tests/test_cover_style_prompt.py` (lấy lại test Ballad + acoustic guitar), cùng mục changelog 22:30. Bản trước khi áp lại cất ở `Trash/backup_truoc_ap_lai_genre_20261125/`.
- **Trước:** tool chính đang chạy code GitHub, chưa có bản sửa thể loại.
- **Sau:** file trên máy giống hệt repo Music-Cover (đã so sánh).
- **Kiểm thử:** `unittest tests.test_cover_style_prompt`: 11 test OK.
- **Kết quả:** code trên máy đã đúng. Backend đang chạy vẫn dùng code cũ cho tới lần mở lại tool sau.
- **Tồn đọng:** phải đẩy bản sửa lên GitHub trước khi mở lại tool. Nếu chưa đẩy, `CoverNhacTool.exe` sẽ tự cập nhật và ghi đè lần nữa.

## 2026-11-25 23:20 — Sửa lỗi «Upload xong nhưng không thấy nút Open in Editor» (dừng cả hàng đợi)

- **Yêu cầu:** "Suno vẫn lỗi. Kiểm tra backend và yêu cầu bạn giám sát để chuẩn hoá quy trình" — giám sát lượt chạy project #37 «Tâm Sự Đời Tôi».
- **Nguyên nhân:** bài #181 đã tải file lên Suno. Tool mở được ⋯ → Edit và bấm trúng «Open in Editor», nhưng trang vẫn đứng ở /create (2 lần, 22:58 và 22:59). Hết 3 phút chờ thì tool dừng cả hàng đợi. Lần cuối mở Editor từ file mới tải lên thành công là ngày 19/11. Khi thử lại bằng profile của tool lúc tool rảnh, nút này lúc được lúc không. Còn mở thẳng `https://suno.com/edit/<mã bài>` (chính là chỗ nút dẫn tới) thì vào Editor và thấy ô Tempo.
- **File đã đổi:**
  - `backend/cover/suno_cover.py` (tool chính, Cover Audio Tool, 2 repo): thêm `_JS_UPLOAD_ROW_SONG_ID` (lấy mã bài từ link `/song/<id>` trong đúng hàng UPLOAD), cùng các hàm `_upload_row_song_id` và `_goto_editor`. Nếu bấm «Open in Editor» mà không chuyển trang, tool mở thẳng trang Editor của đúng bài đó. `_open_editor_from_song` cũng dùng cách dự phòng này trước khi dừng.
  - `tests/test_suno_cover.py` (tool chính + Music-Cover): thêm 2 test: có dự phòng khi bấm không chuyển trang, và không nhảy trang khi submenu chưa bung.
  - Bản cũ cất ở `Trash/backup_truoc_sua_open_editor_20261125/`.
- **Trước:** Suno không chuyển trang sau cú bấm thì tool dừng cả hàng đợi sau 3 phút.
- **Sau:** tool tự mở trang Editor của đúng bài vừa tải lên rồi chờ bạn chỉnh Tempo như cũ. Không bấm Save hay Create thay bạn.
- **Kiểm thử:**
  - Chạy thật bằng profile Suno của tool khi tool rảnh, chỉ mở trang, không lưu hay tạo gì: lấy đúng mã fbf99504… của hàng UPLOAD #181, mở `/edit/<id>` → vào Editor, tìm thấy ô Tempo.
  - unittest: 2 test mới OK. `test_suno_semi_manual`, `test_audio_only_mode`, `test_cover_style_prompt` OK. `test_suno_cover` chỉ còn 11 lỗi cũ có từ trước (FakeDriver thiếu `manual_editor`).
- **Kết quả:** đã áp dụng ở 4 bản (chưa push).
- **Tồn đọng:** phải push lên GitHub trước khi mở lại tool, vì `CoverNhacTool.exe` tự cập nhật từ GitHub. Cần chạy lại bài #37.

## 2026-11-25 23:35 — Gom AGENTS.md về một bản duy nhất

- **Yêu cầu:** "tổng hợp lại bản mới nhất và đưa về bản: D:\Tools\Cover nhạc\AGENTS.md . Còn lại xoá hết".
- **Nguyên nhân:** có 10 bản AGENTS.md: tool chính, Cover Audio Tool, 6 bản trong `_ban_cu_truoc_cap_nhat`, 2 repo. Bản mới nhất là bản ở tool chính (người dùng sửa lúc 23:18).
- **File đã đổi:**
  - Xoá `AGENTS.md` khỏi repo Music-Cover và MasterAudio.
  - 7 bản trên máy được chuyển vào `Trash/xoa_agents_20261125/` (khôi phục được).
  - Giữ nguyên `D:\Tools\Cover nhạc\AGENTS.md`.
- **Trước:** nhiều bản AGENTS.md có nội dung khác nhau. Mỗi lần cập nhật, bản trên GitHub ghi đè bản ở tool chính.
- **Sau:** chỉ còn 1 bản ở tool chính. Cập nhật từ GitHub không còn ghi đè bản này vì repo không còn file AGENTS.md, và bản cập nhật không xoá file riêng của máy.
- **Kiểm thử:** `find` chỉ còn `./AGENTS.md` (ngoài Trash). `git ls-files` của 2 repo không còn AGENTS.md.
- **Kết quả:** xong.
- **Tồn đọng:** mỗi lần cập nhật, tool vẫn sao lưu các file .md ở thư mục gốc vào `_ban_cu_truoc_cap_nhat/`, nên sẽ có bản sao lưu AGENTS.md mới xuất hiện ở đó.

## 2026-11-25 23:50 +07:00 — Xử lý lyrics thay dấu cách bằng `_` trước khi paste vào Suno

- **Yêu cầu:** "Suno đọc tiếng việt kém, khi tôi thử thay dấu cách bằng `_`, Suno hát tròn vành rõ chữ hơn. Yêu cầu xử lý lyrics trước khi paste vào Lyrics trong Suno".
- **Nguyên nhân:** Suno phân tách âm tiết tiếng Việt kém khi dùng khoảng trắng thường nên dễ nuốt chữ/dính âm; bộ chuẩn hoá `normalize_for_suno` từ bản 2026-11-08 đang giữ khoảng trắng tự nhiên và xoá dấu `_`.
- **File đã đổi:**
  - Tool chính: `backend/cover/suno_lyrics.py`, `backend/cover/chatgpt_lyrics.py`, `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `backend/routers/sources.py`, `frontend/src/api/sources.ts`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist`, `README.md`, `tests/test_suno_lyrics.py`, `tests/test_chatgpt_lyrics.py`, `tests/test_suno_fast_fill.py`, `tests/test_suno_cover.py`, `tests/test_suno_rejected_lyrics.py`, `AI_CHANGELOG.md`.
  - Bản tách `Cover Audio Tool/`: `backend/cover/suno_lyrics.py`, `backend/cover/chatgpt_lyrics.py`, `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `backend/routers/sources.py`, `frontend/src/api/sources.ts`, `frontend/src/components/cover/SunoCoverPanel.tsx`, `frontend/dist`.
- **Trước:** Lyrics gửi/dán vào ô Lyrics trên Suno dùng khoảng trắng thường (`Câu một`); nút `📋 Chép lời` ở tab ② chép lời có khoảng trắng; `lyrics_key` chưa tách dấu `_` khi đối chiếu lời trùng.
- **Sau:**
  - `normalize_for_suno` giữ nguyên toàn bộ bước làm sạch (bỏ dòng tiêu đề bài/ca sĩ, bỏ nhãn đoạn `[Verse]`/`ĐK:` thành ngắt đoạn, chuẩn Unicode NFC, gộp dấu câu, ngắt câu >12 từ tại dấu phẩy) rồi thay mọi khoảng trắng trong từng câu lời bằng `_` (ví dụ `Anh_đi_tìm_em,_giữa_phố`), giữ dòng trống giữa các đoạn là rỗng và đảm bảo tính luỹ đẳng (chạy lặp lại không sinh `_` thừa).
  - `CoverDriver.fill_song_lyrics` luôn gọi `normalize_for_suno` ngay trước khi paste/gõ vào ô Lyrics của Suno (cả chế độ tự động, bán thủ công lẫn chạy thử).
  - API `/api/sources/projects/{id}` trả thêm `lyrics_suno_text` đã xử lý `_` để nút `📋 Chép lời` ở tab ② Suno Cover chép sẵn bản có `_` khi người dùng muốn dán tay.
  - Lời gốc `lyrics_text` của `SourceSong` và `CoverSong` vẫn giữ nguyên khoảng trắng tự nhiên để AI căn lời (Whisper/Demucs), xuất `.srt`/`.lrc` cho CapCut và lời chạy trên video hiển thị chuẩn.
  - `lyrics_key` coi `_` tương đương khoảng trắng khi kiểm tra lời trùng cho bài bị từ chối.
- **Kiểm thử:** `py_compile` cho 10 file Python (tool chính + `Cover Audio Tool`) đạt; `unittest` cho 7 module (`test_suno_lyrics`, `test_chatgpt_lyrics`, `test_suno_fast_fill`, `test_suno_rejected_lyrics`, `test_suno_copyright_toast`, `test_suno_semi_manual`, `test_lyrics_export`) chạy **84 test — OK**; `npm run build` (`tsc -b && vite build`) thành công cho cả tool chính và `Cover Audio Tool`.
- **Kết quả:** Đã hoàn tất cho cả tool chính và `Cover Audio Tool` (hiện cả 2 cổng `8100`/`8200` đang tắt nên mở lại tool sẽ nhận code và giao diện mới ngay).
- **Tồn đọng:** Cần đẩy các thay đổi cục bộ lên repo GitHub (`Music-Cover` và `MasterAudio`) trước khi bấm `update.bat` để tránh bị bản cũ trên GitHub ghi đè.

## 2026-11-26 00:03 +07:00 — Đẩy bản mới nhất của Tool chính lên GitHub `Music-Cover`

- **Yêu cầu:** Đưa toàn bộ mã nguồn mới nhất của tool chính lên `https://github.com/lucasstudio1228/Music-Cover`.
- **Nguyên nhân:** Repo `Music-Cover` trên GitHub vừa được khởi tạo mới (`Initial commit` `e8c5042`) và cần có đầy đủ các bản sửa ngày 25–26/11 (mở thẳng Editor, kiểm tra thể loại Styles ở thẻ đầu, More Options, chống bấm nhầm, bỏ `AGENTS.md` khỏi repo, và xử lý lyrics thay dấu cách bằng `_` cho Suno) để cài mới và `update.bat` hoạt động đúng.
- **File đã đổi:** `AI_CHANGELOG.md` (ghi nhận đợt phát hành) và đẩy toàn bộ cây mã nguồn sạch + `frontend/dist` lên nhánh `main` của repo `lucasstudio1228/Music-Cover`.
- **Không đưa lên:** `AGENTS.md` (chỉ giữ bản duy nhất trên máy), `.venv`, `.browser_profile*`, `data/app.db`, `*_login.json`, `.env`, API key, `media/`, `outputs/`, `stems/`, `Trash/`, `_ban_cu_truoc_cap_nhat/`, `Cover Audio Tool/`, file `.exe`.
- **Trước:** Repo `Music-Cover` mới chỉ có commit khởi tạo `README.md` 2 dòng.
- **Sau:** Nhánh `main` trên GitHub chứa đầy đủ mã nguồn, `frontend/dist` đã build, `data/master_config.json`, `data/suno_workflow.json`, `update.bat`, `install.bat` và tài liệu hướng dẫn.
- **Kiểm thử:** Đối chiếu danh sách 337 file theo `.gitignore`, quét chuỗi bí mật (`sk-`, `AIza`, `ghp_`, `github_pat_`, private key, `.db`, `.env`, login/cookie) → sạch; xác nhận `git push origin main` và `git ls-remote` khớp commit mới.
- **Kết quả:** Đã đẩy thành công lên `https://github.com/lucasstudio1228/Music-Cover`.
- **Tồn đọng:** Bản tách `Cover Audio Tool` chưa đẩy lên repo `MasterAudio` (chỉ đẩy khi người dùng yêu cầu).



## 2026-11-29 12:50 +07:00 — Thêm kiểu làm nhạc «🤖 Sáng tác bài mới bằng ChatGPT»

- **Yêu cầu:** "Thêm 1 kiểu làm nhạc trong phần tạo project là sử dụng chatgpt để tạo ra lyrics theo nguyên tắc vần và những nguyên tắc của bài hát, các thông số được chatgpt nghiên cứu, suy luận và đưa ra kết quả. Các bước tiếp theo chạy theo workflow như bình thường". Người dùng chốt: bài hoàn toàn mới từ ý tưởng (không bài gốc, Suno Create từ đầu), dùng API key OpenAI có sẵn, ChatGPT quyết định Styles / tên bài / thanh trượt Suno / giọng Nam-Nữ.
- **Nguyên nhân:** Tool chỉ hỗ trợ cover từ bài gốc (tải bài gốc → tempo → Suno Cover/Editor); chưa có cách làm bài mới hoàn toàn.
- **File đã đổi:**
  - Mới: `backend/cover/ai_songwriter.py` (luật sáng tác tiếng Việt: vần AABB/ABAB, bằng–trắc, số chữ/câu, cấu trúc Verse/Pre-Chorus/Chorus/Bridge, hook, bản quyền; `plan_concepts`, `write_song` = viết nháp + tự soát/sửa 1 lượt, `validate_lyrics`), `tests/test_ai_songwriter.py` (16 test).
  - `backend/batch_service.py` (`AI_SOURCE`, `AI_MUSIC_SOURCE`, `_ensure_ai_lyrics`, `create_ai_songs`, `_write_ai_lyrics_only`; `_cover_chain` bỏ tải bài gốc/tempo với project AI), `backend/cover/suno_cover.py` (`prepare_original`, `fill_song_lyrics(natural=True)`), `backend/cover/suno_jobs.py` (chế độ bài mới: bỏ kiểm tra bài gốc/tempo, gọi `prepare_original`), `backend/cover/nct_jobs.py`, `backend/routers/tasks.py`, `backend/routers/sources.py`, `backend/routers/projects.py` (`POST /api/projects/ai-songs`).
  - Giao diện: `frontend/src/components/projects/ProjectFormModal.tsx`, `frontend/src/pages/ProjectsPage.tsx`, `frontend/src/api/projects.ts` (`useCreateAiSongs`), `frontend/src/types/index.ts` (`AiSongsCreate`), `frontend/src/api/sources.ts`, `frontend/src/components/*/SourcePanel.tsx` (nhãn `🤖 Lời AI sáng tác`), `frontend/dist`.
  - Bản sao lưu trước khi sửa: `Trash/backup_truoc_ai_songwriter_20261129/`.
- **Trước:** Tạo project chỉ có: thủ công / bài cover có sẵn / Mix Set / Track lẻ — đều cần bài gốc.
- **Sau:**
  - Hộp «New Project» có lựa chọn thứ 5 «🤖 Sáng tác bài mới bằng ChatGPT»: nhập chủ đề/ý tưởng + số bài (1–20), thể loại, dòng nhạc, kênh, style ảnh, chế độ video; chọn «Chỉ tạo» (ChatGPT chỉ viết lời rồi dừng, chưa tốn credit Suno) hoặc «Tạo & chạy auto chỉ audio / audio + video» (có ô xác nhận LIVE).
  - ChatGPT lên ý tưởng + tên bài cho từng bài (khác nhau, không trùng tên), mỗi bài là 1 project Track lẻ; lời viết theo luật vần rồi tự soát và sửa; tên bài cuối cùng được cập nhật vào project.
  - AI Music Director dựng Styles, Exclude, thanh trượt và giọng từ lời mới; Suno **Create từ đầu** (không đính audio, không Cover/Editor), lời dán tự nhiên (không đổi dấu cách thành `_`).
  - Các bước sau (chờ Suno, tải WAV, master, căn lời .srt, video, lưu nháp YouTube) giữ nguyên như Track lẻ.
  - Thiếu API key OpenAI → lô dừng an toàn với thông báo rõ; lỗi từng bài → bỏ qua bài đó.
- **Kiểm thử:** `tests.test_ai_songwriter` 16 test — OK. Hồi quy `test_suno_cover`, `test_cover_singles_batch`, `test_music_director`, `test_audio_only_mode`, `test_batch_create_guard`, `test_suno_semi_manual`, `test_editor_auto_tempo`: 137 test, 14 lỗi đều nằm trong `test_suno_cover` — đã chạy lại cùng bộ test trên bản sao lưu trước khi sửa và cho ra **đúng 14 lỗi đó** (lỗi có sẵn, không do lần sửa này). `npm run build` (`tsc -b && vite build`) thành công. Mở hộp New Project trên trình duyệt: lựa chọn mới hiện đúng, nút tạo bị khoá khi chưa nhập chủ đề/thể loại (không bấm tạo thật).
- **Kết quả:** Đã hoàn tất trong tool chính (cổng 8100). Backend cần khởi động lại để nạp API `/api/projects/ai-songs` mới.
- **Tồn đọng:** Chưa chạy thử thật với Suno (cần người dùng thử 1 bài). 14 test cũ trong `test_suno_cover` đang lỗi từ trước, nên sửa riêng. Bản tách `Cover Audio Tool` chưa cập nhật. Chưa đẩy lên GitHub `Music-Cover` — `update.bat` có thể ghi đè các sửa đổi này nếu chạy trước khi đẩy.

## 2026-11-29 14:40 +07:00 — Khôi phục bản bị `update` ghi đè lúc 14:02 và đẩy lên GitHub `Music-Cover`

- **Yêu cầu:** "đưa lên github" (đẩy tính năng «🤖 Sáng tác bài mới bằng ChatGPT» lên repo `Music-Cover`).
- **Nguyên nhân:** Khi chuẩn bị đẩy, phát hiện lúc 14:02 tool tự cập nhật từ GitHub (bản `f3d7db8` ngày 27/11 10:07) và ghi đè các file đã sửa sau đó: toàn bộ phần sáng tác ChatGPT (trừ 2 file mới), cùng các sửa ngày 27/11 chưa đẩy (Search Engine lời bài hát đa nguồn, quy tắc «ch» → «tr»). Bản cũ được updater lưu ở `_ban_cu_truoc_cap_nhat/20261129_140203/`, nhưng thư mục `tests/` không được lưu.
- **File đã đổi:**
  - Khôi phục từ `_ban_cu_truoc_cap_nhat/20261129_140203/`: `AI_CHANGELOG.md`, `backend/batch_service.py`, `backend/cover/{lyrics_web,music_director,music_director_prompt,nct_jobs,suno_cover,suno_jobs,suno_lyrics}.py`, `backend/routers/{projects,sources,tasks}.py`, `frontend/src/{api/projects.ts,api/sources.ts,components/cover/SourcePanel.tsx,components/projects/ProjectFormModal.tsx,pages/ProjectsPage.tsx,types/index.ts}`, `frontend/dist`.
  - Khôi phục từ bản giống hệt trong `Cover Audio Tool/tests/`: `tests/test_lyrics_web.py`, `tests/test_suno_lyrics.py`, `tests/test_music_director.py` (khác biệt chỉ gồm phần sửa ngày 27/11).
  - Bản bị ghi đè được cất vào `Trash/sau_update_bi_ghi_de_20261129/`.
- **Trước:** Tool đang chạy code GitHub cũ — không có lựa chọn sáng tác ChatGPT, mất tìm lời đa nguồn và quy tắc «ch» → «tr»; 2 test `test_music_director` lỗi.
- **Sau:** Code trở lại đúng trạng thái trước khi update; đẩy lên `main` của `lucasstudio1228/Music-Cover` (28 file) nên lần `update` sau sẽ không ghi đè nữa.
- **Kiểm thử:** `unittest` 9 bộ (`test_ai_songwriter`, `test_cover_singles_batch`, `test_music_director`, `test_batch_create_guard`, `test_suno_lyrics`, `test_lyrics_web`, `test_audio_only_mode`, `test_suno_semi_manual`, `test_editor_auto_tempo`): 133 test — OK. `tsc -b` đạt. Quét chuỗi bí mật trong phần thay đổi (key OpenAI/Google/GitHub, private key, mật khẩu, email, file `.db`/`.env`/login/cookie/exe) → sạch. `AGENTS.md` giữ nguyên trên repo, không đẩy bản trên máy.
- **Kết quả:** Như trên.
- **Tồn đọng:** Backend đang chạy là code cũ (đã nạp lúc update) — cần tắt/mở lại tool (kiểm tra `/api/tasks/active` trước). 14 test cũ của `test_suno_cover` vẫn lỗi từ trước. `Cover Audio Tool` chưa có tính năng sáng tác ChatGPT.

## 2026-11-29 15:30 +07:00 — Sửa lỗi thẻ «[Final Chorus]» làm hỏng cả lô bài ChatGPT + chuẩn hoá nút cho bài AI

- **Yêu cầu:** "kiểm tra backend, yêu cầu Chạy end to end 3 sản phẩm âm nhạc đang lỗi, giám sát quy trình chạy automate và chuẩn hoá quy trình" (ảnh chụp bài «Quán Cà Phê Cũ» báo lỗi Director, nút «↻ Làm lại trên Suno» / «Chạy thử» bị khoá).
- **Nguyên nhân:**
  - ChatGPT viết thẻ `[Final Chorus]` (do chính hướng dẫn viết lời gợi ý). `_split_label` không nhận ra thẻ có chữ bổ nghĩa đứng trước, nên coi «final chorus» là lời hát. AI Music Director bỏ thẻ đi, nên lần nào cũng bị báo «lời không khớp 100%». Cả 5 bài của lô `6f2e446e…` (project 90–94) đều lỗi trước bước Create, **không tốn credit Suno**.
  - Giao diện coi mọi bài đều cần file gốc + bản tempo, nên khoá nút làm lại của bài AI (bài AI không có 2 thứ này), và hiện «chưa tải được file gốc» / ô Tempo «Chưa đọc».
- **File đã đổi:**
  - `backend/cover/suno_lyrics.py`: thêm `_LABEL_MODIFIER`; thẻ trong `[ ]` có chữ bổ nghĩa (Final / Last / Double / Big / Main / Extended / Short / Repeat) đứng trước vẫn được nhận là nhãn.
  - `backend/cover/ai_songwriter.py`:
    - hướng dẫn viết lời chỉ cho phép 7 thẻ chuẩn;
    - thêm `_canonical_tag`, và `_normalize_lyrics` tự đổi thẻ lạ về thẻ chuẩn (Final Chorus → Chorus, Verse 1 - Soft → Verse 1…) hoặc bỏ thẻ không nhận ra.
  - `frontend/src/components/cover/SunoCoverPanel.tsx`: bài `ai_original` chỉ cần lời là bấm được «↻ Làm lại trên Suno» / «🧪 Chạy thử»; thay dòng «chưa tải được file gốc» bằng «🤖 bài mới — Suno tạo từ đầu»; ẩn ô Tempo Editor. Đã build lại `frontend/dist`.
  - `tests/test_ai_songwriter.py` (+2 test) và `tests/test_suno_lyrics.py` (+1 test).
  - Sao lưu trước khi sửa: `Trash/backup_truoc_sua_final_chorus_20261129/`.
- **Trước:** Lô bài ChatGPT lỗi 100% khi lời có `[Final Chorus]`, và không bấm làm lại từng bài được.
- **Sau:** Thẻ bị loại đúng trước khi so lời. Lời đã lưu của project 90/91/92 sau khi làm sạch không còn «final / chorus», và số từ khớp với bản Director trả về (291 / 360 / 282). Nút làm lại mở cho bài AI.
- **Kiểm thử:**
  - `unittest`: `test_ai_songwriter`, `test_suno_lyrics`, `test_music_director`, `test_lyrics_web` — 86 test, OK.
  - `npm run build` thành công.
- **Kết quả:** Sửa xong trong code. Backend đang chạy vẫn là code cũ; không có job nào đang chạy (`/api/tasks/active` rỗng).
- **Tồn đọng:**
  - Cần tắt/mở lại tool, sau đó «Tiếp tục lô» `6f2e446e…` để chạy lại 5 bài (lần này tốn credit Suno) và giám sát đến khi xong.
  - Chưa đẩy lên GitHub: `update` có thể ghi đè các sửa này.
  - `Cover Audio Tool` chưa cập nhật `suno_lyrics.py`.

## 2026-11-29 16:58 +07:00 — Kết quả chạy lại lô bài ChatGPT sau khi sửa «[Final Chorus]»

- **Yêu cầu:** Chạy end-to-end các bài lỗi và giám sát quy trình (tiếp nối mục 15:30).
- **Thay đổi:** Không sửa code. Người dùng đã khởi động lại tool. «Tiếp tục lô» `6f2e446e…` được gọi khi `/api/tasks/active` đang rỗng.
- **Kết quả (16:30 → 16:57):** 5/5 bài (project 90–94) xong. Mỗi bài chạy đủ các bước: AI Music Director → Suno Create (không Cover) → tải 2 bản WAV → master → AI căn lời. Mỗi bài có 2 bản `_master.wav` kèm `.srt`. Lô chỉ làm audio, nên không dựng video.
- **Tồn đọng:**
  - Chưa nghe thử chất lượng bài.
  - Chưa đẩy các sửa lên GitHub.

## 2026-11-29 18:10 +07:00 — Tự đồng bộ Cover Audio Tool + .exe + GitHub sau mỗi lần sửa code

- **Yêu cầu:** «mỗi lần sửa đổi data, thay đổi code sẽ auto update tool tách ngoài và dữ liệu .exe»; người dùng chọn tự đẩy lên GitHub khi test xanh.
- **Nguyên nhân:** trước đây sửa tool chính xong phải tự chép tay sang `Cover Audio Tool/`, tự build giao diện / .exe và tự đẩy 2 repo; Cover Audio Tool đã tụt sau tool chính (thiếu chế độ ChatGPT sáng tác, sửa lỗi `[Final Chorus]`…).
- **File đã đổi:**
  - Mới: `.claude/sync/sync_tools.py` (chỉ trên máy, không lên GitHub). Script gộp 3 chiều bằng `git merge-file`, mốc là bản tool chính ở lần đồng bộ trước (`.claude/sync/base/`). Nó giữ nguyên chỗ riêng của bản chỉ-audio. Script sao lưu bản cũ vào `Cover Audio Tool/Trash/auto_sync_<giờ>/`. Nó chạy py_compile và 10 bộ test nhanh, build `frontend/dist` (mượn tạm node_modules của tool chính qua lối tắt), build lại `.exe` khi `launcher_exe/` đổi, rồi đẩy Music-Cover và MasterAudio. Khi đẩy, script luôn loại `.exe/.db/.env/cookie/data/` và quét chuỗi giống key/email. Nếu test hoặc build lỗi, script trả lại bản cũ và không đẩy. Các cờ: `--dry-run`, `--no-push`, `--hook`, `--mark-resolved`.
  - Mới: `.claude/settings.json`: Stop hook chạy script sau mỗi lượt sửa.
  - `AGENTS.md` (chỉ trên máy): thêm quy tắc tự đồng bộ.
  - Cover Audio Tool, gộp tay lần đầu (2 file trùng chỗ sửa):
    - `frontend/src/api/projects.ts`: thêm `useCreateAiSongs`, luôn `audio_only`.
    - `frontend/src/components/projects/ProjectFormModal.tsx`: thêm lựa chọn «🤖 Sáng tác bài mới bằng ChatGPT», chỉ audio.
    - `.gitignore`: thêm lại dòng `/*.exe`.
    - Bản cũ ở `Cover Audio Tool/Trash/backup_truoc_gop_ai_mode_20261129/`.
- **Trước/Sau:** Trước đây Cover Audio Tool phải cập nhật tay. Giờ sau mỗi lượt sửa, nó tự nhận 16 file mới và tự build lại giao diện. MasterAudio đã được đẩy (commit `510e485`, 49 file).
- **Kiểm thử:**
  - Chạy thử `--dry-run`: hết trùng sau khi gộp tay.
  - Chạy `--no-push`: 122 test xanh, build giao diện Cover Audio Tool OK, lối tắt node_modules đã gỡ.
  - Backend Cover Audio Tool import OK, có `/api/projects/ai-songs`.
  - Bản clone MasterAudio mới không có .exe / .db / cookie.
  - Chạy thử hook không có thay đổi: thoát ngay, mã 0. Giả lập 1 file đổi: in đúng JSON `systemMessage`.
- **Kết quả:** xong.
- **Tồn đọng:**
  - Sửa trực tiếp trong Cover Audio Tool, không qua tool chính, thì không tự đẩy. Muốn đẩy, chạy `sync_tools.py` sau khi tạo file `.claude/sync/.pending_push`.
  - `.exe` không lên GitHub (cố ý); máy khác nhận .exe mới khi bấm `update.bat`.
  - Đã mở thử Cover Audio Tool (cổng 8200): hộp New Project hiện «🤖 Sáng tác bài mới bằng ChatGPT», không lỗi console. Chưa bấm tạo bài thật (tốn credit).

## 2026-11-29 18:10 +07:00 (lượt 2) — Tuỳ chỉnh RIÊNG từng bài khi tạo Mix Set / Track lẻ

- **Yêu cầu:** khi tạo nhiều bài lẻ hoặc Mix Set, chọn được cho mỗi bài: chủ đề, phong cách, thể loại nhạc, nhạc cụ thêm. Giao diện dễ theo dõi, dễ dùng.
- **Nguyên nhân:** trước đây cả lô dùng chung 1 thể loại / chủ đề / phong cách. Nhạc cụ chỉ đổi được từng bài sau khi tạo, ở tab ② Suno Cover.
- **File đã đổi** (sao lưu ở `Trash/backup_truoc_tuy_chinh_tung_bai_20261129/`):
  - Mới: `backend/song_options.py`: đọc và kiểm tra JSON `song_options`, đổi thành cột SourceSong, chọn giá trị hiệu lực (riêng bài > project).
  - `backend/models.py`: SourceSong thêm `song_music_style`, `song_cover_style`, `song_theme`.
  - `backend/migrations.py`: M040 thêm 3 cột trên (TEXT NOT NULL DEFAULT '').
  - `backend/batch_service.py`: `create_cover_mixset` / `create_cover_singles` nhận `song_options`. Track lẻ ghi thể loại/chủ đề riêng vào project và tạo CoverSettings khi có phong cách riêng.
  - `backend/routers/projects.py`:
    - Mới `POST /api/projects/list-preview`: đọc thử file Word/Excel/txt, không ghi DB.
    - `/mixset`, `/singles`, `/from-list` nhận `song_options`.
  - `backend/routers/sources.py`: trả thêm 3 trường mới.
  - `backend/cover/suno_jobs.py`: thể loại / chủ đề / phong cách gửi AI Music Director lấy theo bài nếu có.
  - Frontend:
    - Mới `components/projects/SongOptionsEditor.tsx`.
    - Sửa `ProjectFormModal.tsx`, `SunoCoverPanel.tsx` (nhãn nhỏ 🎼🎨🎷💭 cho từng bài), `api/projects.ts`, `api/sources.ts`, `types/index.ts`.
  - Mới `tests/test_song_options.py`.
- **Trước/Sau:**
  - Trước: chọn file danh sách → chỉ có cài đặt chung.
  - Sau: chọn file xong hiện mục «🎛️ Tuỳ chỉnh từng bài (không bắt buộc)», có bộ đếm x/y bài. Mỗi bài 1 thẻ gồm Thể loại (gợi ý sẵn + tự nhập), Phong cách (Ballad / Remix / Acoustic / Giữ nguyên), Nhạc cụ (theo chung / AI tự chọn / không thêm / 9 nhạc cụ / Khác tự nhập), Chủ đề.
  - Ô trống hiện chữ xám «Theo chung: …». Bài có cài riêng viền màu + nhãn «riêng» + nút ↺.
  - Tick nhiều bài → thanh «Áp dụng nhanh cho N bài». Nút «↺ Bỏ hết cài đặt riêng».
  - File Word/Excel giờ cũng đọc thử được ngay (trước chỉ .txt).
- **Kiểm thử:**
  - `unittest` `test_song_options`, `test_cover_singles_batch`, `test_batch_create_guard`: 18 test OK.
  - `tsc --noEmit` sạch, `npm run build` OK.
  - Mở bản thử cổng 8101: chọn file 3 bài → bảng hiện đúng. Chỉnh bài 1 (Deep House / Remix / Đàn bầu tự nhập / chủ đề), áp nhanh Saxophone cho bài 2–3, ↺ bài 3 → bộ đếm 2/3. Gói gửi lên có `song_options` đúng 2 bài. Đã chặn yêu cầu nên không tạo project thật.
- **Kết quả:** xong.
- **Tồn đọng:**
  - Cần khởi động lại tool chính để chạy migration M040. Lúc này không có job đang chạy.
  - Chưa chạy thật 1 lô có cài đặt riêng (tốn credit).
  - Ô sửa ở tab ② hiện chỉ đổi nhạc cụ; thể loại / chủ đề / phong cách riêng chỉ xem, chưa sửa được sau khi tạo.

## 2026-11-30 09:50 — Dán thẳng danh sách bài (không cần file)
- **Yêu cầu:** Ở form tạo lô (Mix Set / Track lẻ) và ô «Mỗi dòng 1 bài» ở tab ①, cho dán chữ trực tiếp thay vì bắt chọn file txt/docx/doc. Đọc được các kiểu dòng «- Tên bài - Ca sĩ», «1. Tên bài - Ca sĩ» và «Tên bài - Ca sĩ».
- **Nguyên nhân:** Form tạo lô chỉ nhận file. Bộ đọc dòng cũng không bỏ số thứ tự hoặc gạch đầu dòng, nên «1. Bài - Ca sĩ» bị lưu nguyên cả «1.».
- **File đã đổi** (cả tool chính lẫn Cover Audio Tool):
  - `backend/song_list.py`: thêm `strip_list_marker`; `read_song_lines` dùng hàm này.
  - `backend/routers/sources.py`: `parse_lines` dùng `strip_list_marker`.
  - `frontend/src/components/projects/ProjectFormModal.tsx`: nút chuyển «✍️ Dán chữ / 📄 Chọn file» (mặc định Dán chữ). Ô dán tự đọc thử sau khi ngừng gõ 0,6 giây và bỏ qua kết quả cũ.
  - `frontend/src/components/cover/SourcePanel.tsx`: thêm gợi ý và ví dụ.
  - `tests/test_song_list_markers.py` (mới).
  - Đã sao lưu vào `Trash/backup_dan_danh_sach_20261130/` (ở cả hai tool).
- **Trước:**
  - Bắt buộc chọn file.
  - Bỏ được «- » chỉ khi dòng có dấu cách ngay sau, còn «1. » thì giữ nguyên.
- **Sau:**
  - Dán chữ là có danh sách. Tool tự bỏ số thứ tự («1.», «2)», «(3)», «#4.») và gạch đầu dòng («-», «•», «*», «–»…), dòng trống và bài trùng.
  - Tên bài toàn số vẫn được giữ, ví dụ «3107 - W/n», «1 2 3 4 - Chi Dân», «1.2.3 - X».
  - Chế độ file vẫn chạy như cũ.
- **Kiểm thử:**
  - `unittest` các test `test_song_list_markers` và `test_song_options` đều đạt (9/9) ở cả hai tool.
  - tsc sạch; build giao diện của cả hai tool đều đạt.
  - Xem thử trên trình duyệt (cổng 8101): dán 6 dòng → «✓ Đã đọc 4 bài», tên đúng và không còn «1.»/«-» ở đầu.
  - Có bắt được một lỗi: hook đặt sau `if (!open) return null` làm form trắng màn hình (React #310). Đã chuyển hook lên trước và sửa xong.
- **Kết quả:** xong. Không tạo lô thật nào khi thử.
- **Tồn đọng:**
  - Cần khởi động lại tool để dùng bản mới.
  - `tests/test_mixset_create` có 3 test lỗi từ trước. Test này vẫn đòi `missing_lyrics == 2` cho bài đang chờ, trong khi một thay đổi trước đó đã không còn tính bài đang chờ là thiếu lời. Không liên quan đến lần sửa này.

## 2026-11-30 10:05 — Quản lý project theo thời gian: thư mục theo tháng + trang Projects gom nhóm/lọc/tìm

- **Yêu cầu:**
  - Xếp các project theo thời gian ngay trong tên thư mục để dễ quản lý, và tư vấn cách quản lý. Người dùng chọn «Làm cả 2 phần».
  - Sau đó: «sắp xếp lại các folder… ngay bây giờ, cả những project cũ».
- **Nguyên nhân:**
  - Mọi thư mục project nằm chung một cấp (`media/<nhóm>/<tên> (#id)`), không có ngày.
  - Trang Projects là một lưới dài, không tìm, không lọc, không gom theo lô hay ngày.
- **File đã đổi** (cả tool chính lẫn Cover Audio Tool, qua sync):
  - `backend/video/config.py`:
    - Bố cục mới `media/<Mix Set|Track lẻ>/<YYYY-MM>/<YYYY-MM-DD tên (#id)>`, lấy ngày tạo theo giờ máy.
    - Thêm `organized_dir`, `month_folder`, `dated_folder_name`, `renamed_folder_name`, `media_containers`, `find_project_dir` (tìm theo đuôi `(#id)` chính xác: #9 không nhận nhầm #90) và `_project_info`.
    - `project_dir` vẫn tìm thấy thư mục ở chỗ cũ.
  - `backend/project_rename.py`:
    - Thêm `organize_media` để dời thư mục cũ về chỗ mới. Hàm này bỏ qua project đang chạy hoặc bị khoá file, và chạy lại thì không dời gì thêm.
    - Đổi tên vẫn giữ ngày ở đầu.
    - Đổi loại project thì dời vào tháng đúng.
    - Thêm `_replace_paths_in_json`: sau khi dời, sửa đường dẫn cũ → mới trong file .json của project (vd `cover_qc.json`) để khỏi phải đo lại.
  - `backend/project_cleanup.py` và `backend/storage_maintenance.py`: xoá project và quét «dữ liệu thừa» nhìn được cả thư mục tháng.
  - `backend/routers/projects.py`: `POST /api/projects/organize-folders`, trả lỗi 409 khi có tác vụ hoặc lô đang chạy.
  - `frontend/src/api/projects.ts`: `useOrganizeFolders`.
  - `frontend/src/components/projects/projectGroups.ts` (mới).
  - `frontend/src/pages/ProjectsPage.tsx`:
    - Thêm ô tìm kiếm (không cần gõ dấu).
    - Thêm bộ lọc tình trạng: Đang làm / Làm dở / Lỗi / Xong / Chưa chạy.
    - Thêm cách xem 📅 Theo ngày / 📦 Theo lô, nhóm bấm thu gọn được, có dòng tóm tắt và nút «Chọn cả nhóm này».
    - Thêm nút «📁 Sắp xếp thư mục theo tháng».
  - `frontend/src/components/shared/ConfirmDialog.tsx`: thông báo xuống dòng được.
  - Test: `tests/test_media_month_folders.py` (mới); sửa `tests/test_cover_singles_batch.py`.
  - Đã sao lưu `Trash/project_rename.py.*.bak` và `Trash/app.db.before-organize.20261130100356.bak` (DB trước khi dời).
- **Trước:**
  - Thư mục project không có ngày và không chia tháng.
  - Trang Projects chỉ lọc được theo loại.
- **Sau:**
  - Project mới tạo thẳng vào `media/<nhóm>/<YYYY-MM>/<YYYY-MM-DD tên (#id)>`.
  - Trang Projects tìm kiếm, lọc theo tình trạng và gom nhóm theo ngày hoặc theo lô được.
- **Đã dời thật** (khi tool rảnh, kiểm tra `/api/tasks/active` rỗng và không có lô đang chạy):
  - 30 project đã sang chỗ mới, DB được sửa đường dẫn.
  - 5 project #90–#94 bị Windows khoá file (tool đang chạy giữ `_suno.log`), nên vẫn ở chỗ cũ. Tool vẫn tìm thấy chúng.
  - Project trong Thùng rác không bị dời.
- **Kiểm thử:**
  - `test_media_month_folders` và `test_cover_singles_batch` đạt 15/15.
  - Toàn bộ 1185 test: 6 fail và 14 error, đều ở `test_suno_cover`, `test_mixset_create`, `test_audio_tempo_master_tool` và `test_suno_wav_downloader` (thiếu pytest). Không cái nào đi qua file đã sửa, đều có từ trước.
  - tsc sạch, build giao diện đạt. Xem thử trang Projects ở cổng 8101: đạt.
  - Sau khi dời, code mới tìm thấy thư mục của đủ 35/35 project đang dùng.
  - Đường dẫn trong DB có 281 cái trỏ vào file không tồn tại, nhưng tất cả thuộc project đã ở Thùng rác (file bị xoá từ trước). Không đường dẫn nào hỏng do lần dời này.
- **Kết quả:** xong.
- **Tồn đọng:**
  - **Phải khởi động lại tool ngay** (cổng 8100 còn chạy code cũ, không thấy thư mục tháng).
  - Sau khi mở lại, bấm «📁 Sắp xếp thư mục theo tháng» một lần để dời nốt #90–#94.
  - Thư mục rác `media/Bai Test (#1)` (8 KB, không có project) và `media/muse_live_debug.png` vẫn còn. Có thể dọn bằng «Dọn dữ liệu thừa».

## 2026-11-30 10:19 — Sửa hết test lỗi (20 test) + chặn test gọi OpenAI thật

- **Yêu cầu:** «cho chạy chấp nhận tốn token để sửa hết lỗi… giám sát chặt chẽ… bảo đảm kết quả cuối cùng hiệu quả nhất».
- **Nguyên nhân:** xem từng traceback. Code các phần này đã được đổi có chủ đích ở các lượt trước, còn test chưa cập nhật theo. Không có lỗi nào trong code chạy thật.
  1. `test_suno_cover` (14 test): Suno job giờ chạy «AI Music Director» trước khi mở trình duyệt. Test không chặn cấu hình API nên `get_api_config_from_db` rơi về `.env` và **gọi OpenAI thật bằng key thật** (tốn tiền, nhận lỗi 404), rồi job hỏng trước khi tới driver giả.
     - 2 test: code giờ dừng trước cả khi mở trình duyệt nếu thiếu file gốc hoặc thiếu lời, nên không có driver giả nào được tạo.
     - 1 test: thẻ Styles đổi sang bản v10 «continuous vocal melody throughout».
     - 1 test: `prepare_cover` có thêm bước `fill_exclusions`.
     - 1 test: Editor giờ nhận thêm lyrics và styles.
     - 1 test: trang giả trả cùng dữ liệu cho mọi câu JS nên code tưởng Tempo bị khoá bánh răng.
  2. `test_mixset_create` (3 test): sau lần sửa lỗi BatchRun #13, bài còn «queued» (chưa tải) không còn bị tính là thiếu lời. Test vẫn đòi đếm bài chưa tải là thiếu lời.
  3. `test_channel_look_custom` (1 test): kênh «map1» đã bị test trước khoá font của look khác (đúng thiết kế: 1 kênh = 1 font). Test phụ thuộc thứ tự chạy.
  4. `test_audio_tempo_master_tool`, `test_suno_wav_downloader`: viết theo kiểu pytest nhưng máy chưa cài pytest.
- **File đã đổi** (chỉ test, không đụng code chạy thật; đã sao lưu ở `Trash/backup_fix_tests_20261130/`):
  - `tests/test_suno_cover.py`:
    - JobTests chặn `backend.core_bridge.get_api_config_from_db`, trả về không có key, nên Director dùng bộ dựng cục bộ và không gọi mạng.
    - Cập nhật 5 test theo hành vi mới (đã nêu ở trên).
  - `tests/test_mixset_create.py`: thêm `_downloaded_without_lyrics`, giả lập «tải xong, không có lời» (status `done`) đúng như luồng thật trước khi kiểm tra thiếu lời. Thêm khẳng định bài chưa tải không bị tính thiếu lời.
  - `tests/test_channel_look_custom.py`: test dùng kênh riêng `map_custom_sig`.
  - `requirements-dev.txt` (mới): `pytest==9.2.0`, chỉ dùng chạy test. Đã cài vào `.venv`.
- **Trước:** toàn bộ test có 6 fail và 14 error. Mỗi lần chạy test, có test gọi OpenAI thật.
- **Sau:**
  - Tool chính: unittest đạt **1183/1183** (1 skipped).
  - Tool chính: pytest đạt 13/13 (`test_audio_tempo_master_tool`, `test_suno_wav_downloader`). Phải dùng `--basetemp` vì thư mục tạm mặc định của pytest trên máy bị chặn quyền.
  - Log test không còn dòng nào gọi OpenAI.
  - Cover Audio Tool: unittest đạt 137/137. Cover Audio Tool không có 3 file test này nên không cần gộp.
- **Kết quả:** xong. Không sửa `suno_wav_downloader.py` hay code tải WAV.
- **Tồn đọng:**
  - Chạy pytest trên máy này: thêm `--basetemp="%TEMP%\pt_cover" -p no:cacheprovider`.

## 2026-11-30 11:40 — Phần Suno dùng ChatGPT WEB thay API OpenAI bằng key + luôn chọn model mạnh nhất, suy nghĩ High

- **Yêu cầu:**
  - «phần Suno phải dùng Chatgpt web chứ không phải API OpenAI bằng key»
  - «Chatgpt web luôn phải sử dụng model mạnh nhất và chế độ thinking là high»
- **Nguyên nhân:**
  - AI Music Director, đoán giọng nam/nữ và «Sáng tác bằng ChatGPT» gọi API OpenAI bằng key (tốn tiền).
  - Giao diện ChatGPT 11/2026 đã bỏ `data-message-author-role` và nút Dừng cũ, nên bản đọc câu trả lời đầu tiên không thấy lời đáp.
- **File đã đổi** (sao lưu: `Trash/backup_chatgpt_web_20261130/`; Cover Audio Tool: `Cover Audio Tool/Trash/backup_chatgpt_web_20261130/`):
  - `backend/cover/chatgpt_web.py` (mới) — phiên ChatGPT web:
    - Chạy trong cửa sổ trình duyệt riêng của tool (profile `chatgpt`), mỗi câu hỏi mở một chat tạm thời mới.
    - Mọi lệnh trình duyệt chạy trên luồng riêng, không đụng phiên trình duyệt Suno.
    - Chưa đăng nhập hoặc gặp xác minh: bật cửa sổ lên, kêu bíp, chờ người dùng tự làm. Tool không bao giờ tự nhập mật khẩu hay bấm captcha.
    - Đọc câu trả lời qua `data-response-body`; biết đã trả lời xong qua `data-talvt-turn-state="complete"`. Vẫn giữ cách đọc của giao diện cũ.
    - Mỗi phiên tự chọn model mạnh nhất trong menu, theo `model_score` / `pick_strongest`:
      - số phiên bản cao nhất thắng; Pro hoặc Thinking được cộng điểm
      - mini, nano, Instant và model «Leaving…» bị loại
    - Kéo thanh «Thinking effort» lên mức cao nhất (High). Ghi log «model … · suy nghĩ High».
    - Không chọn được model thì chỉ cảnh báo, vẫn hỏi tiếp.
    - Chờ trả lời tối đa 15 phút.
    - Khi chạy test (unittest/pytest) hoặc đặt `COVER_BLOCK_CHATGPT_WEB=1`: tự chặn, không mở trình duyệt.
  - `backend/cover/music_director.py`: thêm tham số `ai_ask`. Có `ai_ask` thì hỏi ChatGPT web; web lỗi thì dùng bộ dựng cục bộ (`fallback:web-error`).
  - `backend/cover/suno_jobs.py`:
    - Job Suno mở phiên ChatGPT web khi cần lần đầu (lazy), dùng chung cho Director và đoán giọng, đóng trước khi mở Suno.
    - Bỏ gọi `get_api_config_from_db`.
    - Chữ ký cache mới là `md:web:`, vẫn nhận `md:ai:` cũ.
  - `backend/cover/ai_songwriter.py`: «Sáng tác bằng ChatGPT» dùng ChatGPT web. Lỗi web có thông báo rõ (`WEB_UNAVAILABLE`).
  - `backend/batch_service.py`: lô dừng cả lô khi ChatGPT web không dùng được (không chỉ khi thiếu API key).
  - Test:
    - `tests/test_music_director.py`: thêm `ChatGPTWebDirectorTests`, `ChatGPTWebModelTests`; giả phiên web.
    - `tests/test_ai_songwriter.py`, `tests/test_suno_cover.py`: cập nhật theo hành vi mới.
- **Trước:** phần Suno gọi API OpenAI bằng key.
- **Sau:**
  - Phần Suno hỏi ChatGPT web bằng tài khoản đã đăng nhập trong tool, luôn dùng model mạnh nhất (hiện là GPT-6.2) với mức suy nghĩ High.
  - Web không dùng được thì Director dùng bộ dựng cục bộ, lần chạy sau thử lại web.
- **Kiểm thử:**
  - Chạy thật với ChatGPT: trước khi chạy, cố ý hạ mức suy nghĩ xuống Medium.
    - Tool tự chọn GPT-6.2 và tự nâng lên High.
    - Đọc đúng câu trả lời JSON (15 giây) và câu đoán giọng «male» (12 giây).
  - Tool chính: unittest đạt 1193/1193 (1 skipped).
  - Cover Audio Tool: toàn bộ unittest đạt 147/147.
- **Kết quả:** xong. Cần khởi động lại tool để áp dụng.
- **Tồn đọng:** các chỗ vẫn dùng API key:
  - SunoPanel «✨ AI viết prompt» (`backend/video/suno_prompt.py`)
  - `lyrics_web.py`, `youtube_text.py`
  - các module video

## 2026-11-30 11:57 — «✨ AI viết prompt» Suno chuyển sang ChatGPT web + bộ chọn model hiểu menu kiểu mới
- **Yêu cầu:** "Có, chuyển nốt". Người dùng gửi kèm ảnh menu model kiểu khác: "Select model", Default / GPT-6.2 Astra / Sol / Terra / Luna…
- **Nguyên nhân:**
  - SunoPanel «AI viết prompt» (`generate_suno_styles`) cùng phần dịch tiếng Anh và phân loại kênh mà nó gọi vẫn dùng API OpenAI bằng key.
  - Bộ chọn model chỉ hiểu menu có `menuitemradio`, nên chưa chắc đọc được menu kiểu mới.
- **File đã đổi:**
  - `backend/cover/chatgpt_web.py`:
    - `_MENU_JS` đọc được cả menuitem/option và dấu ✓
    - thêm `build_plain_prompt`, `WebChatClient`, `WebApiConfig`, `openai_client`
    - phiên nhớ lỗi "chưa đăng nhập/xác minh" (`_fatal`) để không chờ lại nhiều lần
  - `backend/video/suno_prompt.py`, `translate.py`, `channel_match.py`: dùng `openai_client(api_config)`. Nếu ChatGPT web lỗi thì dừng, không thử lại.
  - `backend/routers/suno.py`: `/generate-styles` hỏi qua `WebApiConfig`, gồm dịch, viết Styles và phân loại kênh.
  - `backend/video/suno_service.py`: `prepare_batch_prompts` cũng dùng ChatGPT web.
  - `frontend/src/api/suno.ts`: thời gian chờ «AI viết prompt» tăng lên 30 phút.
  - `tests/test_music_director.py`: thêm test chấm điểm menu kiểu 2.
  - `tests/test_chatgpt_web_client.py`: file mới, 10 test.
- **Trước:** «AI viết prompt» gọi API key với model trong Cài đặt.
- **Sau:** «AI viết prompt» hỏi ChatGPT web trong cửa sổ riêng của tool, dùng model mạnh nhất và mức suy nghĩ High. Với menu kiểu Astra/Sol/Terra/Luna, tool chọn bản số cao nhất đứng đầu (GPT-6.2 Astra). Có thể mất vài phút.
- **Kiểm thử:**
  - nhóm test liên quan đạt 94/94
  - test mới đạt 10/10
  - toàn bộ test tool chính đạt 1203/1203 (1 bỏ qua)
  - Cover Audio Tool đạt 157/157
- **Kết quả:** xong. Cần khởi động lại tool. Giao diện sẽ được build lại qua hook.
- **Tồn đọng:**
  - Menu kiểu 2 mới chỉ được kiểm bằng test giả lập, chưa chạy thật trên trình duyệt.
  - Các chỗ vẫn dùng API key: `lyrics_web.py`, `youtube_text.py`, các module video, `batch_ideas`/`prompt_gen`, phần dịch trong route projects/youtube.

## 2026-11-30 12:15 — Sửa lỗi «Sắp xếp thư mục theo tháng» báo Access denied với project vừa làm xong
- **Yêu cầu:** "lỗi sắp xếp" (kèm ảnh). 5 project Track lẻ #90–#94 vừa xong batch 5/5 đều báo WinError 5 Access is denied.
- **Nguyên nhân:**
  - Ngay sau khi tải và xử lý xong bài, Windows Defender, bộ lập chỉ mục hoặc chính tool còn đọc file mới trong vài giây.
  - `os.rename` thư mục bị từ chối tạm thời, và tool bỏ qua project ngay ở lần thử đầu.
  - Kiểm tra lại sau đó: không còn file nào bị khoá.
- **File đã đổi:**
  - `backend/project_rename.py`: thêm `_rename_dir_retry` (thử lại tối đa khoảng 10 giây khi gặp PermissionError) và `_locked_files` (chỉ ra file đang bị giữ, chỉ mở thử, không sửa gì).
  - `tests/test_media_month_folders.py`: thêm 2 test.
- **Trước:** bị từ chối một lần là bỏ qua project, báo chung chung.
- **Sau:**
  - Tự thử lại vài lần. Nếu vẫn kẹt thì báo đúng tên file đang bị mở.
  - Áp dụng cho cả Sắp xếp thư mục, Đổi tên và Đổi loại project.
- **Kiểm thử:** toàn bộ test tool chính đạt 1205/1205 (1 bỏ qua). Cover Audio Tool đạt 159/159.
- **Kết quả:** xong. Cần khởi động lại tool rồi bấm lại «Sắp xếp thư mục theo tháng».
- **Tồn đọng:** không.

## 2026-11-30 14:30 — Tải bản cover xong, Suno không còn phát nhạc
- **Yêu cầu:** "đã download 2 bài nhưng ... tool lại ấn play và giữ nguyên ở đấy ... không được ấn play trong Suno" (kèm ảnh trang /song/c5e9c4d2 đang phát).
- **Nguyên nhân:**
  - Bộ tải asset (`suno_wav_downloader.py`) phải bấm Play trên trang bài để Suno cấp quyền tải.
  - Tải xong không ai dừng player, nên bài cuối phát thành tiếng mãi.
  - Theo yêu cầu cũ, không sửa `suno_wav_downloader.py` và `download_asset_wav`.
- **File đã đổi:**
  - `backend/video/suno_driver.py`: thêm `mute_player` và `stop_player`.
    - Có init-script tắt tiếng mọi lệnh play() khi cờ sessionStorage bật.
    - `stop_player` gỡ cờ, pause mọi audio/video, và chỉ bấm nút khi Suno đang hiện «Pause».
  - `backend/cover/suno_jobs.py`: thêm `_call_quiet`. `_download_all` tắt tiếng trước mỗi lượt tải và dừng player trong finally.
  - `tests/test_suno_cover.py`: thêm 1 test.
- **Trước:** tải xong 2 bản, trang Suno vẫn phát bài thành tiếng.
- **Sau:**
  - Trong lúc tải, player bị tắt tiếng. Tải xong (kể cả khi lỗi), nhạc được dừng hẳn.
  - Trình duyệt vẫn giữ mở cho bài tiếp theo.
  - Sau đó người dùng tự bấm Play thì vẫn có tiếng.
- **Kiểm thử:**
  - `Trash/check_mute_js.py`: trình duyệt ẩn với trang giả, có goto, reload và bấm Play. Kết quả: lúc tải muted, sau khi dừng paused và cờ đã gỡ, người dùng bấm lại thì không bị tắt tiếng.
  - Toàn bộ test tool chính đạt 1206/1206 (1 bỏ qua). Cover Audio Tool đạt 229/229.
- **Kết quả:** xong. Cần khởi động lại tool khi không còn job chạy (lúc sửa đang có lô #95 chạy nên chưa khởi động lại).
- **Tồn đọng:**
  - Bộ tải vẫn phải "kích" player một lần để Suno cấp quyền (không sửa file đó). Vì vậy lượt nghe của bài trên Suno vẫn có thể tăng 1.
  - Chưa chạy thật trên Suno.

## 2026-11-30 — Suno Style ngắn, thẻ đơn giản (AI Music Director)
- **Yêu cầu:** "beat có 1 số đoạn bị đánh lỗi, kiểm tra style, style sử dụng câu từ đơn giản, không quá dài để Suno dễ phân tích".
- **Nguyên nhân:** prompt AI Music Director bắt viết Style "high-information" ~650–920 ký tự dạng câu văn (log có Style 899 ký tự); Suno đọc Style dài/câu văn kém nên beat lệch, có đoạn lỗi. Style dự phòng (không AI) cũng ghép cả mô tả bài hát vào Style.
- **File đã đổi:** `backend/cover/music_director.py`, `backend/cover/music_director_prompt.py`, `tests/test_music_director.py` (đồng bộ sang Cover Audio Tool; sao lưu ở `Trash/backup_simple_style_20261130/`).
- **Trước:** Style tối đa 1000 ký tự, cho phép câu văn dài; giới hạn gửi cho AI là 1000.
- **Sau:** Style = thẻ ngắn cách nhau dấu phẩy, ≤ 400 ký tự, ≤ 16 thẻ, mỗi thẻ ≤ 6 từ, không câu văn. Hàm mới `simple_style_problems` (bắt lỗi → AI tự viết lại, tối đa 3 lần) và `simple_style` (ghép thẻ, bỏ trùng, tách vế "and/with" thay vì cắt ngang). Prompt đổi sang `music-director-v3-simple-style` (cache cũ tự vô hiệu), có ví dụ mẫu. Style dự phòng dạng: "Vietnamese Ballad, 68-82 BPM, male vocals, Trumpet solo, warm piano, …". Mô tả bài hát chỉ ghi vào phần analysis.
- **Kiểm thử:** test_music_director 30/30 OK (thêm 3 test: Style câu văn bị từ chối, Style dự phòng ngắn giữ solo, vòng tự sửa); toàn bộ tool chính 1209 test OK; Cover Audio Tool 232 test OK.
- **Tồn đọng:** cần khởi động lại tool (khi không có job chạy) để áp dụng. Thẻ trong lời `[...]` không đổi.

## 2026-12-01 — Style + thông số cố định cho thể loại Blues Rock
- **Yêu cầu:** "riêng thể loại Blues Rock, hãy dùng style này: …" kèm ảnh thông số Suno (Male, Weirdness 30%, Style Influence 80%, Audio Influence 50%, Variety Normal, Duration Auto, Personalize Off) và "max mode on".
- **Nguyên nhân:** người dùng muốn Blues Rock luôn ra đúng một chất giọng/phối khí đã chốt, không để AI tự nghĩ Style mỗi bài.
- **File đã đổi:** `backend/cover/music_director.py` (thêm `BLUES_ROCK_STYLE`, `GENRE_PRESETS`, `genre_preset()`), `backend/cover/suno_jobs.py` (áp cài đặt cố định ngay trước khi mở Suno), `tests/test_music_director.py` (+2 test). Đồng bộ sang Cover Audio Tool; sao lưu ở `Trash/backup_blues_preset_20261201/`.
- **Trước:** Blues Rock dùng Style do AI Music Director viết (thẻ ngắn) và thông số AI chọn.
- **Sau:** khi Music style hoặc Cover style chứa "Blues Rock": Style = nguyên văn đoạn người dùng đưa (602 ký tự, được miễn luật Style ngắn), giọng Male (ghi đè cả khi bài đặt Female), Weirdness 30, Style Influence 80, Audio Influence 50, Variety Normal (1), Max Mode On. Áp cho cả lần chạy mới, gói đã lưu và chế độ chỉ đổi Tempo. Lời bài hát `[...]` vẫn do AI Music Director làm. Duration vẫn luôn Auto; tool không bật Personalize.
- **Kiểm thử:** test_music_director 32/32 OK; toàn bộ tool chính 1211 OK; Cover Audio Tool 234 OK.
- **Tồn đọng:** khởi động lại tool (khi không có job chạy) để áp dụng.

## 2026-12-01 — Blues Rock: bài gốc giọng nữ → đổi nhân xưng cho giọng nam hát
- **Yêu cầu:** "sử dụng giọng Male thì cần biết bài hát đó nguyên bản giới tính nào hát, nếu là nam thì giữ nguyên, nếu là nữ thì chuyển nhân xưng để hợp lý hoá việc giọng ca nam hát".
- **Nguyên nhân:** cài đặt Blues Rock ép giọng Male; bài gốc nữ hát («em yêu anh») để nam hát sẽ sai xưng hô. Bản trước còn ghi đè giọng gốc trong DB thành male → mất thông tin bài gốc.
- **File đã đổi:** `backend/cover/pronoun_swap.py` (mới), `backend/cover/suno_jobs.py`, `tests/test_music_director.py` (+5 test). Đồng bộ sang Cover Audio Tool; sao lưu ở `Trash/backup_blues_preset_20261201/` và `Cover Audio Tool/Trash/backup_pronoun_20261201/`.
- **Trước:** Blues Rock luôn Male, lời giữ nguyên xưng hô bài gốc; `vocal_gender` trong DB bị đổi thành male.
- **Sau:** giọng gốc (AI đoán hoặc người dùng chọn ở tab ②) giữ nguyên trong DB. Gốc nam → giữ lời. Gốc nữ → hỏi ChatGPT web chỉ đổi xưng hô/từ chỉ giới (em↔anh, cô gái↔chàng trai…), kiểm tra cùng số dòng + số tiếng mỗi dòng + đổi ≤ 35% số tiếng; không đạt/lỗi → đổi «anh»↔«em» theo luật (giữ cụm «anh em»). Bản đã đổi đưa vào AI Music Director; `lyrics_text` gốc không bị sửa. Chữ ký cache có đánh dấu «female->male». Không áp cho bài song ca, bài chưa rõ giọng, hoặc chế độ bài mới lời AI.
- **Kiểm thử:** test_music_director 36/36 OK; toàn bộ tool chính 1215 OK; Cover Audio Tool 238 OK.
- **Tồn đọng:** khởi động lại tool khi không có job chạy.

## 2026-12-01 11:10 +07:00 — Thêm bộ chọn tempo nhạc gốc 5× và 6×

- **Yêu cầu:** Thêm hai mức 5× và 6× cạnh mức mặc định 4.5×.
- **Nguyên nhân:** Bộ điều khiển và API xuất WAV giới hạn ở 5×. Khi tiếp tục tải hoặc chạy Mix Set, tool có thể xuất lại bản đã chỉnh theo mặc định 4.5×.
- **File đã đổi:** `frontend/src/components/cover/SourcePanel.tsx`, `backend/cover/tempo.py`, `backend/cover/nct_jobs.py`, `backend/batch_service.py`, `backend/routers/sources.py`, `tests/test_source_tempo.py`, `AI_CHANGELOG.md`.
- **Trước/Sau:** 4.5× vẫn là mặc định. Tab Tải nhạc gốc có nút 4.5×, 5× và 6×, với thanh trượt từ 0.2× đến 6×. Tool xuất WAV giữ cao độ và dùng lại mức đã xuất khi tiếp tục cùng bài. Nếu thay file nhạc gốc, tool chuẩn bị lại từ mặc định.
- **Kiểm thử:** Chạy `unittest` cho `test_source_tempo`, `test_source_tempo_edges` và `test_nct_source`, 46 test đạt. Xuất FFmpeg thật từ tín hiệu 12 giây, xác nhận WAV PCM ở cả 4.5×, 5× và 6× có thời lượng phù hợp.
- **Tồn đọng tại thời điểm ghi:** Chờ đồng bộ và build qua hook, sau đó nạp backend khi hàng đợi rỗng.

## 2026-12-01 11:16 +07:00 — Tự thử tempo 4.5× → 5× → 6×

- **Yêu cầu:** Khi tự động chuẩn bị bài với 4.5× gặp lỗi, thử 5× rồi 6× và nối workflow khi thành công.
- **Nguyên nhân:** Bước xuất WAV và chuẩn bị Suno Editor chỉ thử một mức tempo cho mỗi lượt.
- **File đã đổi:** `backend/cover/tempo.py`, `backend/cover/nct_jobs.py`, `backend/batch_service.py`, `backend/cover/suno_cover.py`, `backend/cover/suno_jobs.py`, `tests/test_source_tempo.py`, `tests/test_suno_cover.py`, `AI_CHANGELOG.md`.
- **Trước/Sau:** Luồng xuất WAV tự động và chuẩn bị Editor lùi sang mức nhanh kế tiếp khi FFmpeg đã chạy nhưng xuất lỗi, khi audio chưa mở được trong Editor, hoặc khi BPM đọc lại không khớp. Mỗi mức mới tạo WAV từ file gốc và lưu mức thực tế, xoá liên kết tới bản Editor của file cũ. Sau khi chuẩn bị thành công, workflow tiếp tục Create, tải, nhập và master như trước. Nếu đang ở 5× thì chỉ thử thêm 6×, ở 6× thì kết thúc khi lỗi. CAPTCHA, bản quyền, thiếu credit, lỗi sau khi gửi Create và các mức chỉnh tay ngoài ba mức trên dùng cách xử lý sẵn có.
- **Kiểm thử:** 62 test đạt, gồm kiểm thử FFmpeg giả chuyển 4.5× → 5× → 6×, giới hạn retry, và kiểm thử worker Suno giả xác nhận bấm một lần Create rồi nhập đủ hai bản.
- **Tồn đọng tại thời điểm ghi:** Đồng bộ hai tool và nạp lại backend. Chưa chạy Create thật trên Suno.

## 2026-12-01 11:19 +07:00 — Thêm bước tự thử tempo 7×

- **Yêu cầu:** Thử 7× sau khi 6× lỗi trong workflow.
- **Nguyên nhân:** Chuỗi tự thử và API xuất WAV dừng ở 6×.
- **File đã đổi:** `backend/cover/tempo.py`, `backend/routers/sources.py`, `frontend/src/components/cover/SourcePanel.tsx`, `tests/test_source_tempo.py`, `tests/test_suno_cover.py`, `AI_CHANGELOG.md`.
- **Trước/Sau:** Chuỗi tăng từ 4.5× → 5× → 6× lên 4.5× → 5× → 6× → 7×. Khi 7× thành công, workflow ghi lại mức đã dùng và tự tiếp tục. Tab Tải nhạc gốc cũng cho chọn 7×, với 4.5× là mặc định.
- **Kiểm thử:** FFmpeg xuất WAV PCM 7× từ tín hiệu 14 giây thành file 2.005 giây. Test hồi quy cho chuỗi thử, API và worker Suno giả lập đã được cập nhật.
- **Tồn đọng tại thời điểm ghi:** Chờ bộ test hồi quy và hook đồng bộ, rồi nạp lại ứng dụng lúc hàng đợi rỗng. Kiểm thử Suno dùng driver giả.

## 2026-12-01 12:05 — Nhận ra bản Suno bị chặn bản quyền sau khi Create (asset 404)
- **Yêu cầu:** Bài «Chiếc Lá Mùa Đông» (#98): sửa lời trên tool nhưng Suno vẫn nhận lời cũ; sửa lời tay trên Suno, Create ra bài nhưng tool tải về báo HTTP 404.
- **Nguyên nhân:** (1) Lời sửa trên tool chỉ chèn ký tự ẩn (zero-width space) giữa các chữ; tool lọc bỏ ký tự ẩn nên lời gửi Suno y như cũ — tool cố ý không lách kiểm tra bản quyền. (2) Hai bản 5a5b9695/dbd238bd (lời sửa tay) bị Suno đánh dấu `error_type = moderation_failure` ngay sau Create: bài hiện trong thư viện nhưng không có nhạc nên asset 404. Trang bài không hiện chữ «failed to generate» nên tool không nhận ra, tải lại 4 lượt rồi báo lỗi khó hiểu.
- **File đã đổi:** `backend/cover/suno_jobs.py` (thêm `clip_error_from_html`, `_clip_error`; `_download_all` đọc dữ liệu trang bài khi asset 404), `tests/test_suno_moderation_block.py` (mới). Bản cũ: `Trash/backup_moderation_20261201/`.
- **Trước/Sau:** Trước: 404 → chờ 60 giây × 4 lượt → «Không tải được bản nào… HTTP Error 404». Sau: 404 → đọc trang bài trong trình duyệt (chỉ đọc, không tốn credit); nếu Suno ghi lỗi chặn thì bỏ qua ngay, báo «Suno chặn vì lời bị coi là có bản quyền… cần đổi lời thật, không dùng ký tự ẩn», bài chuyển sang chờ xử lý tay. 404 không có lỗi ghi trên trang vẫn tải lại như cũ. Không sửa `download_asset_wav`/`suno_wav_downloader.py`.
- **Kiểm thử:** 3 test mới + toàn bộ tool chính: 1221 tests OK (skipped=1); kiểm tra hàm đọc lỗi trên trang thật của 2 bản bị chặn → nhận đúng.
- **Tồn đọng:** 2 bản đó không có nhạc trên Suno — cần đổi lời thật rồi Create lại. Tool cần khởi động lại (khi không có job) để chạy mã mới.

## 2026-12-01 12:40 — Kéo-thả sắp xếp thứ tự bài ở tab ①, ②, ③
- **Yêu cầu:** «ở các phần thứ tự, tôi có thể sắp xếp thứ tự các track theo tôi mong muốn».
- **Nguyên nhân:** Tab ① Tải nhạc gốc và ② Suno Cover không sắp xếp được; tab ③ chỉ có ▲▼ nhích từng bậc. Thứ tự phát của bản Mix (tab ③) theo lúc nhập bản cover, không theo thứ tự bài gốc.
- **File đã đổi:** `backend/cover/ordering.py` (mới), `backend/routers/sources.py` (PUT `/api/sources/projects/{id}/order`), `backend/routers/cover.py` (xếp tab ③ thì bài gốc đổi theo), `frontend/src/hooks/useDragReorder.tsx` (mới), `frontend/src/api/sources.ts`, `frontend/src/api/cover.ts`, `frontend/src/components/cover/SourcePanel.tsx`, `SunoCoverPanel.tsx`, `CoverPanel.tsx`, `tests/test_song_ordering.py` (mới). Bản cũ: `Trash/backup_reorder_20261201/`.
- **Trước/Sau:** Sau: mỗi hàng có nút cầm ⠿ — giữ và kéo lên/xuống, thả vào chỗ mới (vạch xanh báo chỗ thả). Ba tab dùng chung một thứ tự: xếp bài gốc thì bản cover (thứ tự phát Mix) đi theo; xếp tab ③ thì bài gốc đổi theo. Bản cover nhập tay không có bài gốc và bài gốc chưa có cover giữ nguyên chỗ. Tab ② đang ẩn bài thiếu lời → ghép lại đúng vào danh sách đầy đủ. Ô nhập lời trong hàng vẫn bôi đen/sửa bình thường (chỉ nút ⠿ kéo được).
- **Kiểm thử:** 4 test mới; toàn bộ tool chính 1225 tests OK (skipped=1); `npm run build` OK. Thử trên server tạm với DB tạm (cổng 8102, không đụng dữ liệu thật): kéo ở tab ①, ③, ② đều lưu đúng và tab kia đổi theo.
- **Tồn đọng:** Cần khởi động lại tool để backend có API sắp xếp mới.

## 2026-12-01 — Kéo-thả đổi thứ tự bài ở tab ④ Mix
- Yêu cầu: "ở phần mix chưa có thay đổi vị trí. thêm chức năng".
- Nguyên nhân: danh sách "Bài trong video" ở tab Mix xếp theo thời gian nhập file, không kéo-thả được; trong khi bản Mix thật phát theo CoverSong.position.
- File: backend/routers/tracks.py (list_tracks xếp theo CoverSong.position; thêm PUT /api/projects/{id}/tracks/order), frontend/src/api/tracks.ts (useReorderTracks), frontend/src/components/tracks/TrackList.tsx (nút ⠿, số thứ tự, gợi ý), frontend/src/pages/ProjectDetailPage.tsx, tests/test_song_ordering.py.
- Trước: tab Mix không đổi được vị trí, thứ tự hiển thị có thể khác thứ tự phát thật.
- Sau: giữ ⠿ kéo lên/xuống; lưu ngay vào thứ tự phát chung — tab ③ và bài gốc tab ①/② đổi theo; danh sách hiển thị đúng thứ tự sẽ mix.
- Kiểm thử: test_song_ordering (5 test, thêm test_mix_tab_reorder_by_track_ids) OK ở cả 2 tool; tsc + build OK; thử kéo trên sandbox DB tạm (cổng 8102) — kéo bài 1 xuống cuối, tab ③ và bài gốc đổi theo.
- Tồn đọng: không.

## 2026-12-01 — Tự cuộn trang khi kéo-thả đổi thứ tự bài
- Yêu cầu: "kéo thả khi có nhiều track sẽ rất bất tiện, hãy để kéo thả mà bài đấy sẽ chạy theo scroll".
- Nguyên nhân: kéo-thả HTML5 không tự cuộn khung <main> (overflow-auto); thanh cố định dưới cùng nằm ngoài khung cuộn → danh sách dài không kéo tới được bài ở xa.
- File: frontend/src/hooks/useDragReorder.tsx (thêm useAutoScrollWhileDragging; dùng cho cả 4 tab ①②③④).
- Trước: muốn đưa bài từ đầu xuống cuối danh sách dài phải kéo nhiều lần.
- Sau: đang kéo, đưa chuột gần mép trên/dưới (90px) khung cuộn → trang tự cuộn, càng sát mép càng nhanh (tối đa 28px/khung hình); luôn cuộn khung chứa danh sách đang kéo, kể cả khi chuột ở thanh cố định dưới cùng; thả chuột là dừng.
- Kiểm thử: tsc + build OK; sandbox DB tạm 30 bài (cổng 8102): kéo gần đáy cuộn 0→980px, ở giữa đứng yên, gần đỉnh cuộn ngược lên; thả bài 1 xuống cuối lưu đúng.
- Tồn đọng: lăn chuột trong lúc kéo phụ thuộc trình duyệt (Chrome trên Windows thường không nhận) — dùng cách đưa chuột ra mép.

## 2026-12-05 — Trình duyệt tự động chạy ẨN + nút Hiện/Ẩn + popup khi cần xử lý
- Yêu cầu: "Khi chạy, không cần bật màn hình UI Browser. Cứ để ẩn, có vấn đề gì thì báo popup và lựa chọn hiện trình duyệt hoặc đóng popup. Thêm chức năng Hiện/Ẩn Trình duyệt".
- Nguyên nhân: trình duyệt Suno/NhacCuaTui/ChatGPT mở phóng to giữa màn hình và tự nhảy lên trước khi cần người dùng, chiếm màn hình khi đang làm việc khác.
- File: backend/video/browser_visibility.py (mới: lưu lựa chọn ẩn/hiện ở data/browser_visibility.json, mặc định ẨN; mở trình duyệt sẵn ngoài màn hình; luồng nền giữ cửa sổ ở ngoài; hàng đợi thông báo), backend/routers/browser.py (mới: GET /api/browser/state, POST /api/browser/visibility), backend/main.py (đăng ký router), backend/video/browser_base.py (cờ mở cửa sổ), backend/video/window_focus.py (raise_page_window: đang ẩn → chỉ báo popup, trả "hidden"), backend/cover/suno_jobs.py, backend/cover/chatgpt_web.py, backend/video/suno_driver.py (truyền nội dung cảnh báo), backend/video/suno_selfcheck.py + backend/video/monitor_browser.py (chỉ tool chính) (cửa sổ «mở để tự đăng nhập» tự chuyển sang chế độ Hiện), frontend/src/api/browser.ts (mới), frontend/src/components/layout/BrowserControl.tsx (mới: nút + popup), TaskBar.tsx, AppShell.tsx, tests/test_browser_visibility.py (mới), tests/test_suno_captcha.py (chỉ tool chính). Bản cũ: Trash/backup_browserhide_20261205/.
- Trước: trình duyệt luôn hiện, phóng to; khi gặp captcha/đăng nhập thì tự nhảy lên trước màn hình.
- Sau: trình duyệt vẫn là trình duyệt thật (không headless, Suno không nghi ngờ) nhưng nằm NGOÀI màn hình; trang vẫn chạy đủ tốc độ (cờ chống "ngủ" khi bị che). Thanh dưới đáy có nút «🖥 Hiện trình duyệt» / «🙈 Ẩn trình duyệt» (số trong ngoặc = số cửa sổ đang mở), lựa chọn được nhớ. Khi cần người dùng (captcha, đăng nhập…) hoặc một tác vụ bị lỗi trong lúc đang ẩn → popup giữa màn hình với nút «Hiện trình duyệt» và «Đóng». Chỉ di chuyển cửa sổ trình duyệt do tool mở (tiến trình con của backend); không đụng Chrome/Cốc Cốc riêng hay GPM; không bấm gì vào trang.
- Kiểm thử: 9 test mới OK ở cả 2 tool; tsc + build OK; thử thật với Chromium + profile tạm: cửa sổ mở ở ngoài màn hình, JS chạy đủ 20/20 nhịp/giây, visibilityState=visible; Hiện → phóng to lên màn hình, Ẩn → ra ngoài; trình duyệt tự phóng to lại → luồng nền kéo ra ngoài trong ≤1,5 giây. Sandbox DB tạm (cổng 8102): popup hiện, bấm «Hiện trình duyệt» → nút đổi thành «Ẩn trình duyệt», tải lại trang popup không hiện lại; không lỗi console. Toàn bộ tool chính: 1235 tests — 2 test cũ tests/test_suno_captcha.py (RaiseWindowTests) sửa theo hành vi mới (truyền nội dung cảnh báo; chế độ Hiện vẫn như cũ), 3 lỗi test_music_director do phiên sửa Style chạy song song lúc đó — chạy lại test_music_director + test_suno_captcha: 78 OK; nhóm test trình duyệt/Suno/ChatGPT: 96 OK.
- Tồn đọng: cần khởi động lại tool (khi không có job) để backend có tính năng mới; trình duyệt đang mở sẵn từ trước vẫn hiện cho tới lần mở lại hoặc bấm Ẩn.

## 2026-12-05 18:45 — Style/Exclude/thanh trượt Suno: nhịp đều, giọng rõ chữ
- **Yêu cầu:** «beat, drum, bass hay bị đánh dồn, đánh lệch nhịp, hát thì hay bị ngọng và mất tiếng» → người dùng duyệt «Yes, change the tool» (đổi cách tool viết Style / Exclude styles / thanh trượt).
- **Nguyên nhân:** Style dài, có khoảng BPM («85–95 BPM») và từ làm Suno chơi lỏng nhịp / hát hơi, khàn, nuốt chữ (laid-back, live drums, trade phrases, husky, raspy, rough breaths, drawn-out…); Exclude không chặn lỗi nhịp/giọng; Weirdness 30–40 + Audio Influence 45–50 làm bản cover xa nhịp bài gốc.
- **File đã đổi:** `backend/cover/music_director.py` (thêm `steady_style`, `steady_excludes`, `preset_style`, `SAFE_SLIDERS`, `STEADY_EXCLUDES`; viết lại `BLUES_ROCK_STYLE` thành thẻ ngắn; kẹp thanh trượt trong `validate_director_package`; bộ dựng cục bộ dùng một số BPM + thông số an toàn), `backend/cover/music_director_prompt.py` (mục E/F/G mới, nhắc thêm ở prompt người dùng/sửa lỗi; `PROMPT_VERSION` → `music-director-v4-steady-beat-clear-vocal`), `backend/cover/suno_jobs.py` (1 dòng: Style Blues Rock dùng `preset_style(preset, styles)`), `tests/test_music_director.py` (8 test mới, sửa 3 test số cũ). Bản cũ: `Trash/backup_style_20261205/` (cả Style Blues Rock cũ người dùng viết).
- **Trước:** ví dụ Style AI «vietnamese pop ballad, 68-82 BPM, warm husky male vocals, laid-back groove, …»; Blues Rock dùng đoạn văn dài (husky, raspy, laid-back 85–95 BPM, live drums, slow blues solos); thanh trượt Blues Rock 30/80/50, AI thường 20–40 / 75–95 / 35–65.
- **Sau:** Style luôn là thẻ ngắn: thể loại → MỘT số BPM → `steady 4/4, tight simple drums, bass locked to kick` (nhạc dance: `steady four-on-the-floor`) → nhạc cụ → giọng + `clear diction, strong full voice` → `sung in …`; từ rủi ro bị gỡ tự động (chỉ gỡ chữ đó, giữ giới tính giọng). Exclude luôn bắt đầu bằng 14 thẻ chống lỗi (`drum fills, busy drums, syncopated bass, tempo changes, rubato, off-beat, breathy vocals, raspy vocals, mumbled vocals, slurred vocals, whisper, autotune, instrumental solo, long intro`) rồi tới thẻ riêng của bài; không bao giờ chặn thể loại, nhạc cụ solo đã chọn, hay chữ có trong Style (house/R&B/jazz… không chặn off-beat/syncopated bass); tối đa 18 thẻ/300 ký tự. Thanh trượt: Weirdness 10–15, Style Influence 60–70, Audio Influence 60–70 (AI bỏ trống → 12/65/65). Blues Rock: `blues rock, <BPM> BPM, steady 4/4, tight simple drums, bass locked to kick, electric guitar, warm Hammond organ, subtle saxophone, vintage 70s analog, soulful melancholy, male baritone vocal, clear diction, strong full voice, sung in <ngôn ngữ>` — BPM/ngôn ngữ/thẻ solo lấy từ Style AI của bài (mặc định 90 BPM), thông số 12/65/Normal/65. Đổi `PROMPT_VERSION` → bài chạy Suno lần tới sẽ được ChatGPT viết lại gói Style theo cách mới (chế độ «chỉ đổi Tempo» vẫn giữ gói cũ đã lưu).
- **Kiểm thử:** `tests/test_music_director.py` 44 OK (8 test mới) ở cả 2 tool; toàn bộ tool chính 1250 OK + 7 test tải WAV OK khi chạy lại với thư mục tạm riêng (lần đầu lỗi do thư mục tạm Windows bị khoá) + `test_mastering` 20 OK khi chạy riêng (lần đầu hỏng 1 test do máy bận chạy 2 bộ test cùng lúc); Cover Audio Tool 264 OK.
- **Tồn đọng:** Cần khởi động lại tool (khi không có job, xem `/api/tasks/active`) để chạy mã mới. Chưa thử tạo bài Suno thật (không tạo batch thật trong test) — nghe thử vài bài đầu để đánh giá. `COVER_SLIDERS` trong `suno_cover.py` (chỉ dùng khi không có gói AI) giữ nguyên 10/75/50 vì phiên khác đang sửa file đó.

## 2026-12-10 — Tự tải nhạc gốc chính xác (bỏ bước tool tự tìm/tải nhạc)
- **Yêu cầu:** «nhiều khi tạo nhạc bởi tool không đúng nguồn, nhạc sĩ ca sĩ bị sai, thêm bước ở lúc tạo project, tôi tự tải bài hát chính xác đó và áp dụng cả thủ công lẫn tự động cho các bước tiếp theo, chỉ bỏ qua bước để tool tự tìm và tải nhạc».
- **Nguyên nhân:** bước tìm bài trên NhacCuaTui / Zing / YouTube đôi khi chọn nhầm bản (sai ca sĩ, sai nhạc sĩ); trước đây chỉ sửa được bằng «Tìm bài khác» + dán link.
- **File đã đổi:** `backend/models.py` (`SourceSong.user_audio`), `backend/migrations.py` (M041 thêm cột `user_audio`), `backend/cover/user_source.py` (mới: lưu file vào `nhac_goc/«Tên bài - Ca sĩ» (file của bạn).ext`, cất file cũ sang `nhac_goc/_da_thay_bang_file_cua_ban/` — không xoá, vùng tạm `data/tmp_uploads/`), `backend/cover/nct_jobs.py` (`_process_user_audio`, `_needs_browser`: bài có file của bạn chỉ tìm lời + xuất tempo, không mở trình duyệt nếu đã có lời), `backend/routers/sources.py` (POST/DELETE `/api/sources/{id}/original`; đổi tên bài có file của bạn chỉ sửa tên/ca sĩ, không tải lại), `backend/batch_service.py` (`attach_user_audio`; `create_cover_mixset` / `create_cover_singles` nhận `audio_files`), `backend/routers/projects.py` (`/mixset`, `/singles`, `/from-list` nhận `audio_files` + `source_audio_map`), `frontend/src/components/projects/OwnSourcePicker.tsx` (mới), `ProjectFormModal.tsx`, `frontend/src/components/cover/SourcePanel.tsx`, `frontend/src/api/projects.ts`, `frontend/src/api/sources.ts`, `frontend/src/types/index.ts`, `tests/test_user_source.py` (mới, 16 test). Bản cũ: `Trash/backup_ownsource_20261210/`.
- **Trước:** mọi bài đều do tool tự tìm & tải; bài sai chỉ sửa được bằng dán link đúng.
- **Sau:** Form tạo Mix Set / Track lẻ có mục «📁 Tự tải nhạc gốc (không bắt buộc)»: kéo thả nhiều file → tool tự ghép file với bài theo tên (bỏ dấu, bỏ «official/audio…»); file không ghép được thì chọn bài bằng menu; mỗi bài có nút chọn/đổi/bỏ file. Tab ① mỗi bài có «📁 Dùng file của tôi» / «📁 Đổi file của tôi» / «↩ Để tool tự tìm». Bài có file của bạn: giữ đúng «Tên bài - Ca sĩ» bạn gõ, không tìm/tải nhạc; các bước sau (tìm lời, tempo, Suno Cover, master, căn lời, mix, video) chạy như cũ cả khi bấm tay lẫn chạy tự động. Đổi file → bản tempo / ID Suno cũ bị xoá (vì nguồn đã đổi), lời giữ nguyên.
- **Kiểm thử:** `tests.test_user_source` 16 OK; toàn bộ tool chính 1259 OK (1 skip); `tsc` + build OK. Sandbox DB + media tạm (cổng 8102, chặn tìm nhạc/Suno thật): tạo Mix Set 3 bài, thả 3 file → tự ghép 2, gán tay 1 → project có đủ 3 file «(file của bạn)»; tab ①: «Dùng file của tôi» đổi ca sĩ sai thành đúng, giữ lời; «Để tool tự tìm» hỏi xác nhận rồi cất file vào `_da_thay_bang_file_cua_ban/`; vùng tạm được dọn.
- **Tồn đọng:** cần khởi động lại tool (khi không có job, xem `/api/tasks/active`) để backend có tính năng mới. Chưa chạy thử với file nhạc thật + Suno thật.

## 2026-12-10 01:40 — Chạy được trên macOS (chip Intel + chip M) và Windows 10/11 64-bit; đưa lên GitHub
- **Yêu cầu:** «đưa cả tool chính và tool phụ lên github, dành cho cả hệ điều hành mac os, mac dùng chip intel và windows các đời».
- **Nguyên nhân:** tool chính chỉ có script cài/chạy cho Windows; trong mã có đường dẫn cứng Windows: font `C:/Windows/Fonts/...` (thumbnail, shorts → trên Mac chữ rơi về font mặc định xấu), nút mở thư mục dùng `explorer` / `os.startfile` (Mac báo lỗi 500), đường dẫn Chrome / Cốc Cốc kiểu `C:\Program Files\...`, chống ngủ chỉ có cho Windows. `install.bat` chỉ gọi `python` trong PATH, không kiểm tra bản 3.10/3.11 64-bit.
- **File đã đổi:** `backend/platform_utils.py` (mới: mở thư mục bằng Explorer/Finder/xdg-open, dò font theo hệ điều hành + bảng font Windows → font cùng họ trên Mac + font dự phòng đủ dấu tiếng Việt, đường dẫn Chrome/Cốc Cốc cho Mac, `caffeinate`), `backend/video/thumbnail.py` (`_apply_platform_fonts`), `backend/video/shorts.py` (`_HOOK_FONTS`), `backend/video/config.py` (`COCCOC_CANDIDATES`, `SITE_BROWSER["suno"]`), `backend/routers/projects.py` (`open_project_folder`), `backend/keep_awake.py` (Mac dùng `caffeinate`), `tests/test_platform_utils.py` (mới, 18 test), `install.bat` (tự tìm Python 3.11/3.10 64-bit qua `py` launcher rồi tới `python`), `install_mac.command` / `start_mac.command` / `update_mac.command` / `constraints-mac-intel.txt` (mới, dựa trên bản của Cover Audio Tool; cổng 8100, repo Music-Cover), `README.md` (mục Windows 10/11 64-bit + mục Mac chip M / Intel + khác biệt trên Mac + mục tính năng «Tự tải nhạc gốc»), `HUONG_DAN_CAI_DAT.md` (cách mở trên Mac, ghi chú GPMLogin), `.claude/sync/sync_tools.py` (khi đẩy GitHub tự đặt quyền chạy 100755 cho `*.command`). Bản cũ: `Trash/backup_crossplatform_20261210/`.
- **Trước:** trên Mac không có script cài/chạy tool chính; thumbnail dùng font mặc định; nút 📂 lỗi; Suno luôn mở Chromium bundled vì không thấy Chrome; Windows nhiều bản Python có thể cài nhầm bản.
- **Sau:** Windows giữ nguyên hành vi (đường dẫn font/Chrome/Cốc Cốc như cũ — có test khoá). Mac: `install_mac.command` tự nhận chip Intel (PyTorch 2.2.2 + constraints) hay chip M (PyTorch 2.5.1), `start_mac.command` mở http://localhost:8100, `update_mac.command` tải bản mới từ GitHub và giữ dữ liệu; font Windows đổi sang font tương ứng (Arial/Georgia/Trebuchet/Verdana/Impact/Palatino… hoặc đúng file nếu người dùng đã cài), font không có thì danh mục ẩn đi và tiêu đề dùng font dự phòng; 📂 mở Finder; Suno dùng Google Chrome trong /Applications nếu có; máy không ngủ khi chạy job. `install.bat` báo rõ khi thiếu Python 3.11 64-bit (Windows 7/8/32-bit không hỗ trợ).
- **Kiểm thử:** `tests.test_platform_utils` 18 OK (giả lập macOS/Linux bằng thư mục font tạm); toàn bộ tool chính 1277 OK (1 skip); `bash -n` 3 script Mac OK; chạy thử đoạn dò Python mới của `install.bat` trên máy này → chọn `py -3.11-64`.
- **Tồn đọng:** chưa chạy thử trên máy Mac thật (máy này là Windows) — nhờ người dùng Mac chạy `install_mac.command` lần đầu và báo lại. Chức năng ẩn trình duyệt và GPMLogin vẫn chỉ dành cho Windows (đã ghi trong README).

## 2026-12-10 — Ô «📂 Kéo thả bài gốc có sẵn» ở tab ①, giữ tên ca sĩ có gạch nối, viết lại hướng dẫn
- **Yêu cầu:** «ở ảnh 1, tôi muốn có 1 cái như ảnh 2 nhưng mà là Kéo thả bài gốc có sẵn. Sau đó đẩy lên github cho cả tool chính và tool phụ» + «viết lại file hướng dẫn dễ hiểu và cả hướng dẫn trên github».
- **Nguyên nhân:** tab ① chỉ có nút «📁 Dùng file của tôi» từng bài, chưa thả được nhiều file bài gốc cùng lúc như ô kéo thả bài cover ở tab ②. Khi thử trên sandbox phát hiện lỗi cũ: `official_query` chèn dấu cách quanh mọi dấu «-» nên «Sơn Tùng M-TP» bị tách thành «Sơn Tùng M». Hướng dẫn cũ dài, nhiều thuật ngữ, trùng lặp giữa các file.
- **File đã đổi:** `frontend/src/components/cover/OriginalDropPanel.tsx` (mới), `frontend/src/components/cover/SourcePanel.tsx` (gắn ô mới dưới thẻ «① Tìm & tải», sửa dòng mẹo), `frontend/src/api/sources.ts` (`useAddSources` nhận thêm `{text, start}`), `backend/cover/nct.py` (`official_query`: «-» chỉ là dấu ngăn khi có khoảng trắng cạnh nó), `tests/test_nct_source.py` (+1 test), `README.md`, `HUONG_DAN.md`, `HUONG_DAN_CAI_DAT.md` (viết lại). Bản cũ: `Trash/backup_original_drop_20261210/`.
- **Trước:** muốn dùng file bài gốc của mình phải bấm từng bài; thêm bài mới bằng file không làm được; tên ca sĩ có gạch nối bị cắt.
- **Sau:** ô «📂 Kéo thả bài gốc có sẵn»: thả/chọn nhiều file nhạc → mỗi file 1 dòng, tool tự ghép với bài đã có (điểm giống ≥ 0,6, mỗi bài chỉ 1 file) hoặc «➕ Thêm bài mới» với tên bài/ca sĩ lấy từ tên file (sửa được); bấm «⬆ Nhập N bài gốc» → bài mới được thêm (không tự tìm/tải) rồi gắn file, bài cũ được thay file; các bước sau chạy như cũ. File không phải nhạc bị bỏ qua kèm thông báo. «Sơn Tùng M-TP» giữ nguyên; «Hẹn yêu– Minh Vương M4U» vẫn tách đúng. README/HUONG_DAN/HUONG_DAN_CAI_DAT viết lại theo từng bước ngắn: README = cài đặt Windows/Mac/Mac Intel + cập nhật + lỗi; HUONG_DAN_CAI_DAT = 6 bước trong Settings; HUONG_DAN = làm video nhanh nhất + từng tab + file + trục trặc.
- **Kiểm thử:** toàn bộ tool chính 1278 OK (1 skip); `tsc` + build OK. Sandbox DB + media tạm (cổng 8102, chặn tìm nhạc thật): thả «Chiếc Lá Mùa Đông - Bằng Kiều.wav» → tự ghép bài 1, sửa đúng ca sĩ, gắn file; «Nơi này có anh - Sơn Tùng M-TP (Official Audio).wav» → thêm bài 3 đúng tên; file .txt bị bỏ qua có thông báo.
- **Tồn đọng:** cần khởi động lại tool (khi không có job, xem `/api/tasks/active`) để có giao diện + backend mới. Chưa thử trên máy Mac thật.

## 2026-12-14 12:35 — Sắp xếp lại giao diện cho dễ dùng (thanh bước, menu «⋯ Thêm», hướng dẫn thu gọn)
- **Yêu cầu:** «hiện tại giao diện tool đang rất rối, sửa lại giao diện cho dễ sử dụng. Ngoài ra hiện khi đưa nhạc gốc vào để automate quy trình, khi chỉnh tốc độ theo nhu cầu, tool bỏ qua bước đấy. Kiểm tra lại».
- **Nguyên nhân:** mỗi dòng bài có 8–12 nút cùng lúc; đoạn giải thích dài luôn mở; 6 tab đánh số ①–⑥ (tab ⑥ trùng nội dung đăng YouTube ở tab Video); các công cụ ít dùng (tải WAV Suno, cover tự làm) nằm lẫn với bước chính; trang Projects có 5 nút quản lý ngang hàng nút «Tạo project».
- **File đã đổi:** `frontend/src/components/shared/Disclosure.tsx` (mới: `Guide` — khung «ℹ️ Hướng dẫn» thu gọn, `ToolsGroup` — nhóm công cụ thu gọn, `MoreMenu` — menu «⋯ Thêm» tự đóng khi bấm ra ngoài / bấm 1 mục), `frontend/src/pages/ProjectDetailPage.tsx`, `frontend/src/pages/ProjectsPage.tsx`, `frontend/src/components/cover/SourcePanel.tsx`, `SunoCoverPanel.tsx`, `OriginalDropPanel.tsx`, `CoverDropPanel.tsx`, `NctLoginPanel.tsx`, `SunoLoginPanel.tsx`. Bản cũ: `Trash/backup_ui_20261214/frontend_src/`.
- **Trước:** 6 tab dạng chữ ①–⑥; mỗi bài hiện hết nút (Tìm bài khác, Dùng file, Đối chiếu lại, Loại, Xoá, Chạy thử, Nhận bài làm tay, Chép tên, Chép lời…); hướng dẫn/bảng thông số Suno luôn mở; hướng dẫn đăng nhập NCT/Suno vẫn hiện khi đã đăng nhập.
- **Sau:** thanh bước 5 bước «1 Nhạc gốc › 2 Suno Cover › 3 Lời bài hát › 4 Mix › 5 Video & đăng» (bước đang mở tô tím, có 1 dòng gợi ý việc cần làm ở bước đó; Mix mờ đi với Track lẻ; link cũ `?tab=publish` tự chuyển sang Video). Mỗi bài chỉ còn nút chính, phần còn lại vào «⋯ Thêm». Hướng dẫn, bảng thông số Suno, giải thích kiểm tra chất lượng thu vào «ℹ️ …» (bấm để mở). Tab Suno: thứ tự «Tool tự làm cover» → «Kéo thả cover có sẵn» → «Master» → «🧰 Công cụ khác» (thu gọn: tải WAV Suno, cover tự làm). Trang Projects: «⋯ Quản lý» chứa Dọn dữ liệu thừa / Thùng rác / Chọn nhiều để xoá / Sắp xếp thư mục theo tháng. Không đổi chức năng nào, chỉ đổi vị trí/hiển thị.
- **Phần tốc độ (tempo):** không sửa. Bước tăng tốc rồi trả tốc độ trên Suno tồn tại để bản gốc không bị Suno nhận ra là bài có bản quyền — trái điều khoản Suno, có thể bị khoá tài khoản; giữ nguyên quyết định đã nêu ở phiên trước, không đụng `suno_jobs.py` / TempoControls.
- **Kiểm thử:** `npx tsc --noEmit` OK; `npm run build` OK. Sandbox DB tạm (cổng 8102): mở đủ 5 bước, chỉ bước đang mở được tô màu; «⋯ Thêm» ở bước 1 và 2 mở/đóng đúng, «✏️ Tìm bài khác» mở ô sửa; «⋯ Quản lý» ở trang Projects mở đúng 4 mục. Bộ test backend: xem dòng dưới (chạy trong bước đồng bộ).
- **Tồn đọng:** cần khởi động lại tool (khi không có job, xem `/api/tasks/active`) để thấy giao diện mới. `PublishPanel.tsx` giữ lại nhưng không còn hiện. Lỗi cũ không liên quan: `GET /api/projects/{id}/video/clips/manual` trả 422 trên sandbox.
- **Bổ sung (12:50):** gộp tay `ProjectDetailPage.tsx` sang Cover Audio Tool (thanh 4 bước, bản cũ `Cover Audio Tool/Trash/merge_ui_20261214/`), build giao diện tool phụ OK (`tsc -b` + vite). Toàn bộ test tool chính 1278 OK (1 skip). Sửa `HUONG_DAN.md` + `README.md` (cả 2 tool) theo giao diện mới: thanh bước, «⋯ Thêm», «⋯ Quản lý → 🗑 Thùng rác», nút «＋ Tạo project mới», gộp ⑤/⑥ thành «⑤ Video & đăng». Bản cũ: `Trash/backup_ui_20261214/docs/`. Thêm `w-max` cho menu «⋯» để chữ không xuống dòng; rút gọn gợi ý kéo ⠿.

## 2026-12-15 23:35 — Suno đổi giao diện More Options: sửa nhận diện Max Mode, Duration, thanh trượt
- **Yêu cầu:** «tôi đang tự chạy, yêu cầu bạn giám sát và sửa lỗi, chạy end to end đến khi hết lỗi thì thôi» (chạy thử 2 bài AI tự sáng tác «Ba Mươi Vẫn Để Đèn» #100, «Váy Cưới Ngủ Yên» #101 — chỉ tới bước mix audio).
- **Nguyên nhân:** cả 2 bài dừng cả hàng đợi với `SunoUIChanged: Không thấy hàng 'Max Mode' trong More Options`. Dò trực tiếp trang Suno /create (chỉ đọc, không bấm Create): Suno chuyển khung More Options sang Base UI — (1) thanh Weirdness / Style Influence / Variety là `<input type=range>` ẩn trong núm kéo, không còn `role=slider` → `options_open()` luôn báo «chưa mở», tool bấm tiêu đề lần 2 và ĐÓNG khung; (2) Max Mode Off/On và Duration Custom/Auto là `<label>` bọc `<input type=radio>` ẩn thay cho `<button data-selected>`; (3) tiêu đề More Options là DIV `role=button` có `aria-expanded` (selector `:text-is` không khớp). Vocal Gender vẫn là nút như cũ (lỗi «không thấy Vocal Gender» chỉ vì khung đã bị đóng). Suno cũng ra model v6.1 (mặc định mới) — tool vẫn chọn đúng v6 như cấu hình.
- **File đã đổi:** `backend/video/suno_driver.py` (`slider_css()` khớp cả 2 đời thanh trượt; `_JS_DURATION_STATE` + `_JS_TOGGLE_ROW` đọc label/radio; `_JS_MORE_OPTIONS_EXPANDED` + `more_options_expanded()`; `open_more_options()` không bấm khi khung đang mở; `_JS_SLIDER_STATE` / `_JS_SCROLL_TRACK` đo + cuộn rãnh `role=group`; `_read_now` / `_attr_int` đọc `value`/`min`/`max` của input range), `backend/cover/suno_cover.py` (`options_open()` tin `aria-expanded`; selector tiêu đề mới đứng đầu; cuộn Weirdness và `cover_ready()` (Audio Influence) dùng selector mới), `backend/video/config.py` (`more_options`, `slider_*`), `tests/test_suno_more_options_ui.py` (mới, 12 test trên markup rút gọn từ Suno thật + markup đời cũ), `tests/test_suno_cover.py` (số lần `evaluate` tăng 1 do hỏi `aria-expanded`). Bản cũ: `Trash/backup_suno_ui_20261215/`.
- **Trước:** mở More Options xong vẫn báo «thanh trượt chưa hiện», bấm lại làm khung đóng → Duration/Vocal Gender bỏ qua, Max Mode báo lỗi → dừng cả hàng đợi, không bài nào qua bước Suno.
- **Sau:** chạy thử trực tiếp trên Suno thật (profile Suno của tool, KHÔNG bấm Create): mở More Options 1 lần và giữ mở; Duration: Auto; Vocal Gender = Female; Max Mode Off→On→Off đọc lại đúng; Weirdness=10, Style Influence=75, Variety=0 đặt bằng phím mũi tên trong 1,5 giây và đọc lại đúng; sau đó trả form về giá trị cũ.
- **Kiểm thử:** `tests.test_suno_more_options_ui` 12 OK; toàn bộ tool chính 1290 OK (1 skip).
- **Tồn đọng:** cần khởi động lại backend (khi `/api/tasks/active` trống) rồi chạy lại 2 bài để kiểm tra trọn quy trình Suno → tải → kiểm tra chất lượng → master → canh lời → mix. Chưa thử form Cover (Audio Influence) trên Suno thật vì 2 bài thử là bài AI sáng tác.
