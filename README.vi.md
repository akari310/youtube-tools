<div align="center">

<img src="assets/logo.svg" alt="Logo YouTube Ultimate Tools" width="84" height="84" />

# YouTube Ultimate Tools

**Tải video/nhạc, ánh sáng nền Ambilight, dịch bình luận và hơn 20 tuỳ chọn — dùng cho cả YouTube và YouTube Music, lưu cài đặt riêng cho từng trang.**

[![Greasy Fork](https://img.shields.io/greasyfork/v/576162?label=Version&color=red&style=for-the-badge)](https://greasyfork.org/scripts/576162)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/akari310/youtube-tools?style=for-the-badge)](https://github.com/akari310/youtube-tools)

[![English](https://img.shields.io/badge/English-555555?style=for-the-badge)](README.md)
[![Tiếng Việt](https://img.shields.io/badge/Ti%E1%BA%BFng_Vi%E1%BB%87t-red?style=for-the-badge)](README.vi.md)

[**Cài đặt từ Greasy Fork →**](https://greasyfork.org/scripts/576162/code/YouTube%20Ultimate%20Tools.user.js)

</div>

---

<div align="center">
  <img src="assets/yt_preview.png?v=2" alt="Trang xem YouTube với Ambilight toả ánh sáng xanh từ video ra thanh tiêu đề, trình phát và phần bình luận. Bên dưới trình phát là thanh công cụ tải xuống được chèn thêm. Bên phải, bảng danh sách phát Mix được làm kính mờ, phía dưới là bảng Lịch sử xem gần đây của script" width="49%">
  <img src="assets/ytm_preview.png?v=2" alt="YouTube Music với Ambilight toả ánh sáng xanh lá từ ảnh bìa ra toàn trang, cùng bảng hàng đợi kính mờ bên phải và các biểu tượng công cụ ở tiêu đề bảng" width="49%">
</div>

<p align="center"><sub>Ambilight lấy màu từ hình ảnh, thanh công cụ chèn thêm và bảng danh sách phát kính mờ — cùng một script trên cả hai trang.</sub></p>

---

## Cài đặt

Bạn cần một trình quản lý userscript, sau đó cài script.

| Trình quản lý | Chrome | Firefox |
|---|---|---|
| **Tampermonkey** *(khuyên dùng)* | [cài](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) | [cài](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/) |
| **Violentmonkey** | [cài](https://chromewebstore.google.com/detail/violentmonkey/jinjacbljjnnnndkhlebbnbiomkhpnih) | [cài](https://addons.mozilla.org/en-US/firefox/addon/violentmonkey/) |

[![Cài đặt](https://img.shields.io/badge/Install-YouTube_Ultimate_Tools-FF0000?style=for-the-badge&logo=tampermonkey&logoColor=white)](https://greasyfork.org/scripts/576162/code/YouTube%20Ultimate%20Tools.user.js)

Sau đó **tải lại (F5) tab YouTube đang mở** — mở tab mới cũng được, nhưng nút bánh răng cài đặt chỉ hiện sau khi trang tải xong.

| | Vị trí nút bánh răng |
|---|---|
| **youtube.com** | Góc trên bên phải thanh tiêu đề, ngay bên trái nút **Create** (Tạo) |
| **music.youtube.com** | Góc trên bên phải trang, ngay bên trái nút **Cast** (Truyền) |

## Trước khi bắt đầu

Có ba điểm dễ vướng ở lần chạy đầu tiên. Cả ba đều có hướng dẫn xử lý ở bên dưới.

1. **Bật tăng tốc phần cứng (Hardware Acceleration)** nếu muốn dùng Ambilight hoặc sóng nhạc (Wave visualiser). Kiểm tra tại `chrome://gpu` — xem [bên dưới](#xử-lý-sự-cố).
2. **Đưa các server tải về vào danh sách cho phép** trong trình chặn quảng cáo, nếu không việc tải sẽ lỗi.
3. **Tải file đi qua server trung gian bên thứ ba.** Script gửi yêu cầu tới `savenow.to` / `lbserver.xyz` / `dubs.io` để lấy link tải trực tiếp và tải FFmpeg core từ `cdn.jsdelivr.net`. Yêu cầu tải video của bạn đi qua các server đó, không đi thẳng tới YouTube. Cài đặt, bookmark và lịch sử xem vẫn lưu cục bộ trong trình duyệt.

---

## Tính năng chính

### Tải xuống

| | Định dạng | Ghi chú |
|---|---|---|
| **Video** | `144p`–`1080p` **MP4** · `1440p` `2160p` `4320p` **WEBM** | Trên 1080p chỉ có WEBM |
| **Âm thanh** | `FLAC` `WAV` `WEBM` (lossless) · `MP3` `M4A` `AAC` `OPUS` `OGG` (lossy) | Lossless hiển thị là UHQ trong menu |

File được **gắn thẻ metadata ngay trong trình duyệt** — tiêu đề, nghệ sĩ, album và ảnh bìa được ghi thẳng vào file (ID3v2 cho MP3, Vorbis Comments cho FLAC) trước khi tải về.

### Cài đặt

Mọi tuỳ chọn chính nằm trong tab **General**. Mục nào không ghi *(bật sẵn)* đều **tắt theo mặc định**.

<div align="center">
  <img src="assets/settings-general.png?v=1" alt="Bảng cài đặt YouTube Tools, tab General. Gồm 22 hộp kiểm chia 2 cột: Active Themes, Ambilight, Audio-only mode, Audio-only this tab, Bookmarks, Cinematic Mode, Save Mix as playlist, Continue watching, Disable Annotations, Disable Autoplay, Disable Subtitles, Download avatars, Hide Comments, Hide Sidebar, Like vs Dislike bar, Nonstop playback, Reverse mode, Royal Purple Timeline, Shorts channel name, Show Dislikes, Translate comments và Wave visualizer Beta. Có 3 mục được tích sẵn. Phía dưới là 4 danh sách thả xuống chọn kiểu giao diện, hiệu ứng sóng nhạc, chất lượng phát mặc định và ngôn ngữ dịch, cùng thanh trượt kích thước trình phát video." width="300">
</div>

<p align="center"><sub>Dựng lại trực tiếp từ markup và stylesheet của chính script.</sub></p>

| Giao diện | Phát lại | Cộng đồng |
|---|---|---|
| Active Themes | Nonstop playback *(bật sẵn)* | Show Dislikes *(bật sẵn)* |
| Ambilight | Audio-only mode | Like vs Dislike bar |
| Cinematic Mode | Audio-only this tab | Translate comments |
| Royal Purple Timeline | Reverse mode | Download avatars |
| Wave visualizer Beta *(bật sẵn)* | Disable Autoplay | Bookmarks (mốc thời gian) |
| Shorts: show channel name | Disable Subtitles | Save Mix as playlist |
| UI style | Disable Annotations | Continue watching |
| | Hide Comments | |
| | Hide Sidebar | |

Phía dưới lưới tuỳ chọn có thêm 5 mục điều chỉnh: **UI style**, **Effect wave visualizer**, **Default video player quality**, **Language for translate comments** (12 ngôn ngữ) và **Video Player Size** kèm nút *Reset*.

> Có ba nhãn ghi `Disable ...`. Đó là tên gốc trên menu — nghĩa là *"tắt hành vi này của YouTube"*, không phải *"ngừng tắt nó"*.

### Kiểu giao diện (Interface style)

**Settings → General → UI style.** YouTube và YouTube Music lưu lựa chọn này riêng biệt, nên hai trang có thể dùng hai giao diện khác nhau cùng lúc.

| Kiểu | Hiển thị |
|---|---|
| `Standard` | Không ghi đè gì. Thanh tiêu đề, ô tìm kiếm và các bảng giữ nguyên gốc của YouTube. |
| `Blur` | Kính mờ nhẹ cho bảng danh sách phát khi xem và bảng hàng đợi YT Music. |
| `Liquid Glass` | Hiệu ứng kính đậm hơn — mờ hơn, bão hoà màu cao hơn, kèm dải chuyển sắc nhẹ trên bảng danh sách phát. |
| `Transparent` | Trong suốt hoàn toàn, không phủ màu hay làm mờ. **Chỉ có trên `youtube.com`.** |

Màu sắc và ảnh nền nằm ở tab **Themes**:

<div align="center">
  <img src="assets/settings-themes.png?v=1" alt="Bảng cài đặt YouTube Tools, tab Themes. Gồm mục chọn ảnh nền, tiếp theo là Choose a Theme với Custom hoặc Selected Themes, và các bộ chọn màu cho thanh tiến trình, nền, màu chính, màu phụ, thanh tiêu đề, biểu tượng, menu và đường viền." width="300">
</div>

### Các nút dưới trình phát

Script cũng thêm một hàng nút riêng — và **hai trang không có bộ nút giống nhau**.

<div align="center">
  <img src="assets/toolbar.png?v=1" alt="Hai hàng nút trình phát trên nền tối. Hàng youtube.com có 8 nút: image video, repeat video, add bookmark, show bookmarks, history, tải MP4/MP3, picture to picture và screenshot. Hàng music.youtube.com có 6 nút: image video, MP4, MP3, close, picture to picture và screenshot." width="440">
</div>

<p align="center"><sub>Trái: <code>youtube.com</code>, 8 nút. Phải: <code>music.youtube.com</code>, 6 nút.</sub></p>

| youtube.com | music.youtube.com |
|---|---|
| Image video | Image video |
| Repeat video | MP4 |
| Add bookmark | MP3 |
| Show bookmarks | Close |
| History | Picture to picture |
| MP4 / MP3 download | Screenshot video |
| Picture to picture | |
| Screenshot video | |

Nút lặp lại video (Repeat video) và các nút bookmark/lịch sử được bọc bởi `if (!isYTMusic)`, nên không bao giờ được tạo trên YouTube Music.

---

## Xử lý sự cố

| Hiện tượng | Nguyên nhân |
|---|---|
| Cài xong không thấy nút bánh răng | Chưa F5 lại tab, hoặc trình quản lý chưa cấp quyền |
| Báo `Network Error` khi tải | Trình chặn quảng cáo chặn API tải xuống |
| Mở được cài đặt nhưng đổi tuỳ chọn không có tác dụng | Dữ liệu cài đặt chưa kịp tải xong |
| Hiệu ứng giật, CPU lên 100% | Chưa bật tăng tốc phần cứng |
| Không thấy nút "Save Mix as playlist" | Sai trang, hoặc chưa đăng nhập |

Gặp lỗi khác? [Mở issue mới →](https://github.com/akari310/youtube-tools/issues/new)

<details>
<summary><b>Cài xong không thấy nút bánh răng</b></summary>

1. **Tải lại (F5) tab đang mở sẵn.** Tab đã mở trước lúc cài sẽ tiếp tục chạy phiên bản cũ cho tới khi bạn reload.
2. **Kiểm tra quyền trong trình quản lý.** Bấm icon Tampermonkey → script này → cho phép truy cập `youtube.com` và `music.youtube.com`.
3. **Kiểm tra script đang bật** — trong bảng điều khiển Tampermonkey có công tắc riêng cho từng script.
4. **Kiểm tra loại trang.** Trang xem video, Shorts và YouTube Music đều hoạt động; trình phát nhúng (embed) và hầu hết các trang phụ khác của `youtube.com` không gắn UI của script.

</details>

<details>
<summary><b>Lỗi Network Error khi tải xuống</b></summary>

Thêm các dòng sau vào cuối **uBlock Origin → Dashboard → My filters**:

```text
@@||savenow.to^
@@||lbserver.xyz^
@@||dubs.io^
@@||cdn.jsdelivr.net^
```

`@@` nghĩa là "không chặn". `dubs.io` là server dự phòng; `cdn.jsdelivr.net` cung cấp FFmpeg core dùng để chuyển đổi và gắn tag file — cả hai đều cần thiết ngay cả khi server chính hoạt động bình thường.

Dòng cuối mở chặn cả một CDN. Nếu muốn giữ phạm vi hẹp, có thể bỏ qua trước và chỉ thêm vào khi bước chuyển đổi hoặc gắn tag bị lỗi.

**Vẫn lỗi?** Mở DevTools (`F12`) → Console rồi thử tải lại. Script sẽ log `SaveNow provider did not return success/progress_url` hoặc `All SaveNow providers failed`, cho biết chính xác host nào đang gặp sự cố.

</details>

<details>
<summary><b>Cài đặt không áp dụng</b></summary>

Trên mạng chậm, timeout có thể nổ trước khi cài đặt kịp nạp xong. **Tải lại trang (F5)** — đa số trường hợp sẽ hết ngay.

Nếu vẫn không được, mở Console trong DevTools và chạy:

```js
GM_deleteValue('ytSettingsMDCM');
```

⚠️ Lệnh này xoá **toàn bộ** cài đặt đã lưu. Nếu muốn sao lưu trước để khôi phục sau, chạy: `copy(GM_getValue('ytSettingsMDCM'))`

</details>

<details>
<summary><b>Ambilight cần tăng tốc phần cứng</b></summary>

Nếu tắt tăng tốc phần cứng, trình duyệt sẽ rơi về render bằng phần mềm (SwiftShader), shader WebGL chạy trên CPU và hiệu ứng bị giật. Máy laptop dùng GPU tích hợp chịu ảnh hưởng rõ nhất.

Kiểm tra tại `chrome://gpu` → dòng **WebGL**:

- `Hardware accelerated` → ổn
- `SwiftShader` hoặc `Software only` → đây chính là nguyên nhân

Bật lại tại `chrome://settings/system` → *Use graphics acceleration when available* (Sử dụng chế độ tăng tốc đồ hoạ khi khả dụng) → **khởi động lại trình duyệt**. Chỉ F5 tab là chưa đủ. Ambilight, sóng nhạc và hiệu ứng sáng nền của YT Music đều phụ thuộc vào phần này.

</details>

<details>
<summary><b>Không hiện nút "Save Mix as playlist"</b></summary>

Nút này chỉ hiện trên trang Mix và chỉ trên YouTube thường (`youtube.com`). Mix là bất kỳ trang nào có tham số `list` bắt đầu bằng `RD`; trong các ví dụ dưới đây `<token>` đại diện cho chuỗi ký tự bất kỳ:

```text
list=RDMM                      mix không tên
list=RDMM<token>               mix có tên (tab Mixes)
list=RD<videoId>&start_radio=1 mix tạo từ một video đơn lẻ
```

Kiểm tra Console xem có dòng bắt đầu bằng `[YT Tools] mixPlaylist` — log sẽ in ra tính năng đang bật hay tắt và `list` id nào được tìm thấy.

Việc tạo playlist dùng endpoint nội bộ của YouTube nên cần bạn đã đăng nhập. Nếu chưa đăng nhập, request sẽ trả về `401`.

</details>

> Script khai báo `@connect *` vì URL tải file cuối cùng do API trả về tại thời điểm chạy, không thể liệt kê trước toàn bộ danh sách domain có thể phát sinh.

---

## Build từ mã nguồn

Cần Node.js 18 trở lên (đã kiểm thử trên 24.x). Chỉ dùng một dependency: `fs-extra`.

```bash
git clone https://github.com/akari310/youtube-tools.git
cd youtube-tools
npm install
npm run build      # → tạo file youtube-tools.user.js ở thư mục gốc
```

<details>
<summary><b>Cấu trúc thư mục và thứ tự build</b></summary>

Gồm 16 module nằm trong 5 thư mục, **nối thẳng vào một IIFE duy nhất** — không dùng `import`/`export`.

| Thư mục | Số file | Nội dung |
|---|---|---|
| `src/core/` | 3 | Header userscript, khởi tạo dùng chung & DOM helper, chính sách DOM/bảo mật |
| `src/ui/` | 5 | Thành phần kính mờ, DOM helper UI, stylesheet, menu cài đặt, các nút chèn thêm |
| `src/features/` | 3 | WebGL Ambilight, Cinema mode, lưu Mix thành playlist |
| `src/main/` | 3 | DOM observer, trình quản lý tính năng, khởi chạy |
| `src/utils/` | 2 | Wrapper tải xuống/API, module theo dõi URL & cài đặt |

> **Lưu ý vị trí file:** trình tải xuống nằm trong `src/utils/`, không nằm trong `src/features/`. Sóng nhạc (wave visualiser) và bộ đếm dislike cũng nằm ngoài `src/features/`.

`scripts/build.js` nối file theo mảng **`FILE_ORDER` chỉ định sẵn** — không theo bảng chữ cái hay thứ tự thư mục. Thứ tự khai báo chính là thứ tự thực thi, nên đặt sai vị trí có thể làm hỏng toàn bộ bundle: `core/meta.js` đầu tiên, kế tiếp `core/init.js` (mở IIFE), và `main/final.js` cuối cùng (chạy khởi tạo).

</details>

<details>
<summary><b>Các lệnh npm</b></summary>

| Lệnh | Tác dụng |
|---|---|
| `npm run build` | Nối `src/` thành `youtube-tools.user.js` |
| `npm run bump` | Tăng version ở tất cả các file liên quan |
| `npm run release` | Tăng version, commit và **force-push** lên `main` |
| `npm run push` | Commit và push không tăng version |

⚠️ **Không chạy bừa `npm run release` hoặc `npm run push`.** Cả hai đều stage bằng `git add .` — mọi file untracked sẽ bị kéo vào — và push kèm `--force`. Hãy stage tường minh:

```bash
git add -- src/ youtube-tools.user.js package.json
git commit -m "feat: ..."
git push origin main
```

`npm run bump` tự nó không đụng tới Git. Nhưng **một lần push có chứa `youtube-tools.user.js` đã tăng version** sẽ kích hoạt workflow phát hành, tự động tạo GitHub Release công khai ngay khi thấy version mới. Chỉ bump khi thật sự muốn phát hành — release đã xuất bản không rút lại được, và xoá tag sau đó chỉ khiến lần bump tiếp theo bị trùng tag.

</details>

---

## Ghi nhận & Đóng góp

| | |
|---|---|
| [**Akari**](https://github.com/akari310) | Tối ưu hoá & phát triển |
| [**DeveloperMDCM**](https://github.com/DeveloperMDCM) | Tác giả dự án gốc |
| [**nvbangg**](https://github.com/nvbangg/Nonstop_Audio_Only_for_Youtube_YTMusic) | Audio-only & phát liên tục (nonstop playback) |
| [**WesselKroos**](https://github.com/WesselKroos/youtube-ambilight) | WebGL Ambilight — [tiện ích gốc](https://chromewebstore.google.com/detail/ambient-light-for-youtube/paponcgjfojgemddooebbgniglhkajkj) |

[GPL-3.0](LICENSE) © Akari, DeveloperMDCM, nvbangg
