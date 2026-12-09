# Nhân bản Video Studio cho một brand khác

Tài liệu này dành cho agent sẽ làm phần **tạo video** cho một brand khác trong cùng công ty. Brand đó đã có app chỉnh ảnh (giống phần Ảnh của Vietlink) nhưng chưa có video. Việc cần làm: lấy video studio của Vietlink làm gốc rồi đổi theo brand và concept của brand đó. Không viết lại từ đầu.

Mọi thứ cần dùng đều có trên GitHub, không cần máy nào khác.

## 1. Mã gốc ở đâu

| Thứ | Địa chỉ |
|---|---|
| Repo (public, bản mới nhất) | https://github.com/viethoang223/Vietlink-Hair-App-Studio |
| Mã nguồn | thư mục `source/` của repo: `source/build.py`, `source/README.md`, `source/video/src/*`, `source/src/*` (app ảnh) |
| Trang đã build | `video/index.html` (video), `index.html` (ảnh), ở gốc repo |
| Trang chạy thật | https://viethoang223.github.io/Vietlink-Hair-App-Studio/video/ (mở bằng Chrome/Edge để xem từng tính năng) |
| Tài liệu này | `NHAN-BAN-VIDEO-CHO-BRAND-KHAC.md` ở gốc repo |

Lấy về: `git clone https://github.com/viethoang223/Vietlink-Hair-App-Studio.git`. Đọc `source/README.md`, phần "Video studio" trở xuống.

## 2. Cách app chạy (tóm tắt)

- Là trang tĩnh, không có server. `build.py` ghép mọi thứ (font, logo, mã) vào một file `web/video/index.html`, rồi đưa file đó lên GitHub Pages.
- Video không bao giờ rời máy người dùng. Đọc và xuất MP4 bằng WebCodecs qua Mediabunny 1.65.2 (jsDelivr). Cần trang https; `file://` không chạy.
- Quy trình: tải 1–6 clip → tự nhận loại clip → tạo 1–6 phiên bản theo mẫu → chọn 1 → sửa (timeline, chữ, hiệu ứng, phím tắt như CapCut) → xuất MP4 hoặc "🎬 Mở trong CapCut".

| File (trong `source/video/src/`) | Việc | Gắn với brand? |
|---|---|---|
| `engine.js` | Dữ liệu mẫu (TYPES, MOVES, TRANS, LOOKS, TEXT_STYLES, INTROS/OUTROS), nội dung brand (HAIR, HASHTAGS, WATERMARK, SUBS), `generate()`, vẽ khung hình, chữ, logo, WhatsApp | **Nhiều**: đây là chỗ đổi chính |
| `media.js` | Mở clip, xem trước, xuất MP4, ghi dự án CapCut | Ít: tên dự án, khóa lưu trữ |
| `capcut.js` | Dựng file dự án CapCut | Rất ít |
| `capcut_fix.js` | 🩺 Kiểm tra / 🔧 Tự sửa dự án CapCut | Tiền tố tên dự án |
| `ui.js` | Giao diện 3 bước, thẻ "Kiểu tóc & tài khoản", logo/WA, chú thích | Nhãn, ô nhập theo sản phẩm |
| `video.html` | Khung trang, tiêu đề, menu | Tên brand |
| `classifier.json` | Trọng số AI nhận loại clip, train trên clip tóc Vietlink | Có: train lại hoặc tắt |
| `capcut_templates.json` | Mẫu cấu trúc dự án CapCut | Không |
| `source/build.py` | Ghép trang | Đường dẫn brand (xem mục 3) |
| `source/video/tools/train_classifier.py` | Train lại `classifier.json` | Dùng nếu train lại |

## 3. Build trên máy khác

`source/build.py` của Vietlink đọc hai repo cạnh nó mà **GitHub này không có**: `vietlink-wf-photo-variants` (file brand) và `vietlink-app-script` (hai hàm nhúng ảnh và font). Ở repo mới, bỏ hai chỗ phụ thuộc đó:

1. **File brand:** dùng file brand của app ảnh của brand mới, hoặc tạo `brand.json` trong repo mới cùng dạng:
   ```json
   {"brand": {"name": "...", "website": "...", "whatsapp": "+84 ..."},
    "font": "fonts/<Heavy>.ttf", "font_bold": "fonts/<Bold>.ttf",
    "colors": {"primary": "#...", "accent": "#...", "stroke": "#...", "whatsapp_icon": "#25D366"},
    "placement": {"logo": {"file": "assets/logo-white.png", "left": 80, "top": 110, "width": 220, "opacity": 0.75},
                  "whatsapp": {"icon": "assets/whatsapp-icon.png", "right": 80, "top": 110, "size": 32, "opacity": 0.6}}}
   ```
2. **Hai hàm nhúng:** chép thẳng vào `build.py` thay cho `main_build.png_uri` / `main_build.font_face` (cần `pip install pillow fonttools`):
   ```python
   import base64, io
   from PIL import Image

   def png_uri(path, width):
       img = Image.open(path).convert("RGBA")
       img = img.resize((width, round(img.height * width / img.width)), Image.LANCZOS)
       buf = io.BytesIO(); img.save(buf, "PNG", optimize=True)
       return "data:image/png;base64," + base64.b64encode(buf.getvalue()).decode()

   def font_face(path, family, weight):
       from fontTools import subset
       from fontTools.ttLib import TTFont
       font = TTFont(path)
       s = subset.Subsetter(subset.Options(flavor="woff2", layout_features=["kern"], hinting=False))
       s.populate(text="ABCDEFGHIJKLMNOPQRSTUVWXYZ abcdefghijklmnopqrstuvwxyz0123456789+-.,&·%")
       s.subset(font); font.flavor = None
       buf = io.BytesIO(); font.save(buf)
       return f"@font-face{{font-family:{family};font-weight:{weight};src:url(data:font/ttf;base64,{base64.b64encode(buf.getvalue()).decode()}) format('truetype');}}"
   ```
3. Trang video dùng chung style với trang ảnh (`src/style.html`). Nếu brand mới đã có app ảnh, lấy style của app đó. Nếu chỉ làm video, chép `source/src/style.html` rồi đổi màu.
4. Chỉ cần phần video của `build.py` (đoạn từ `# Video studio` trở xuống), cùng `BRAND`/`ASSETS`/font như trên.

## 4. Việc cần làm cho brand mới

**Trước tiên, hỏi người dùng** (không đoán):
1. Tên brand, và repo/link app ảnh của brand đó (để lấy logo, font, màu, số WhatsApp, website).
2. Concept video: sản phẩm là gì, các dòng/loại sản phẩm (tương đương 9 kiểu tóc), loại clip thường quay (tương đương lắc tóc / cận sản phẩm / lia toàn cảnh / xưởng), tông chữ, hashtag, watermark, intro/outro mong muốn.
3. Đưa lên đâu: thêm thư mục `/video/` vào repo app ảnh của brand đó (giống Vietlink), hay một repo GitHub Pages mới. Repo phải public để GitHub Pages miễn phí chạy.

**Rồi làm theo thứ tự:**
1. Chép `source/video/` và phần video của `source/build.py` vào repo của brand mới. Không sửa repo Vietlink.
2. **Brand:** làm như mục 3.
3. **Nội dung trong `engine.js`:**
   - `HAIR` → danh mục sản phẩm của brand (mỗi mục: `name`, `title`, `desc`, `mood`). Đổi tên hằng và nhãn "Kiểu tóc" trong `ui.js` cho hợp (`HAIR_OPTS`, `hairFields`, `hairCard`, `applyHairTexts`).
   - `HASHTAGS`, `WATERMARK`, `SUBS` (website, dòng phụ), chữ `vietlinkhair.com` trong outro.
   - `TITLE_YELLOW` và font tiêu đề (`fontFor`), nếu concept dùng màu/kiểu chữ khác.
   - `TYPES`: loại clip và chuyển động/chuyển cảnh/hiệu ứng ưa dùng cho từng loại. Đổi tên loại theo cách brand quay.
   - `INTROS`/`OUTROS`, `LOOKS`: giữ, thêm hoặc bỏ theo concept.
4. **Nhận loại clip:** `CENTROIDS` (trong `engine.js`) và `classifier.json` học từ clip tóc Vietlink, sai với sản phẩm khác. Cách làm: train lại bằng `train_classifier.py` trên clip đã gắn nhãn của brand mới, hoặc tạm để người dùng tự chọn loại clip (tắt AI).
5. **Đổi mọi tên riêng "Vietlink"** (bắt buộc, xem mục 5): tiền tố tên dự án CapCut `Vietlink `, `VL_PREFIX` trong `capcut_fix.js`, file ghi chú `vietlink.json`, đuôi backup `.bak-vietlink`, tên IndexedDB `vietlink-studio`, các khóa `localStorage` `vl_*`, tên file xuất `vietlink_<seed>.mp4`, tiêu đề trang, chữ mẫu "Jimmy Vietlink Hair", nút "Dùng lại logo Vietlink", câu báo cáo. Tìm bằng: `grep -rn -i "vietlink\|'vl_" video/src`.
6. Build, đưa lên GitHub Pages, thử trên trang thật (mục 6).

## 5. Bẫy đã gặp (đọc kỹ trước khi sửa)

- **Khóa lưu trữ trùng nhau:** mọi repo của cùng một tài khoản GitHub chạy chung một origin (`<tài khoản>.github.io`). Nếu brand mới vẫn dùng `vl_wa`, `vl_logo`, `vietlink-studio`... thì số WhatsApp, logo, thư mục CapCut của hai brand sẽ đè lên nhau. Phải đổi tiền tố (ví dụ `xx_wa`, `xx-studio`).
- **Tiền tố dự án CapCut:** nút Tự sửa chỉ đụng tới dự án có tên bắt đầu bằng tiền tố của app. Mỗi brand phải có tiền tố riêng để hai app không sửa nhầm dự án của nhau, và không bao giờ sửa dự án người dùng tự làm.
- **Đòi cập nhật CapCut (9.9.5 beta):** các nguyên nhân đã xử lý, đừng bỏ đi:
  - Chỉ ghi đúng một file nội dung mà CapCut trên máy đó dùng: `draft_content.json` (Windows) hoặc `draft_info.json` (Mac/bản mới).
  - `new_version` chép theo dự án do CapCut trên máy đó tạo, không ghi mới hơn.
  - `platform` chép từ máy đó.
  - Chuyển cảnh, hiệu ứng, bộ lọc, hoạt ảnh chữ là mục thư viện online. Chỉ dùng những mục máy đó đã có (`machineLibrary`, mặc định bật, công tắc `vl_cclib`). Mục lạ sẽ bị bỏ qua. Bản này chưa được kiểm chứng trên Mac thật.
- **Chrome chặn thư mục AppData:** trên Windows phải đổi CapCut → Cài đặt → Bản nháp → "Lưu vào" sang thư mục thường. Sau khi đổi, `root_path` trong `root_meta_info.json` có thể còn đường dẫn cũ: dùng `realRootPath()`.
- **Mac:** Safari không có `showDirectoryPicker`, nên phải dùng Chrome/Edge. Địa chỉ thư mục dừng ở `.../Projects/com.lveditor.draft`, không đi sâu hơn. Xuất MP4 trên Mac có danh sách cấu hình dự phòng (`VCFGS`), chưa được xác nhận chạy trên Mac thật.
- **Chế độ dòng thời gian mới trong dự án có sẵn:** phải ghi `timeline_layout.json` (`dockWith`) để dòng thời gian mới thành một tab ở khung chính, không bị chẻ đôi màn hình. Luôn sao lưu `project.json` và `timeline_layout.json` trước khi ghi.
- **Repo public:** trước mỗi lần đẩy, quét dữ liệu riêng: tên user máy, đường dẫn cá nhân, email, ID Google Sheet. Phải ra 0 kết quả.
- **Clip không tiếng:** không bỏ clip câm; nhạc không dùng (để im hoặc tiếng nền nhỏ).

## 6. Thử như thế nào

- Phải thử trên trang https thật (GitHub Pages). Trang `data:`/`file://` không có WebCodecs. Có thể tạo clip thử ngay trong trình duyệt nếu chưa có clip thật.
- Các bài thử CapCut bằng Node của Vietlink không có trên GitHub. Nếu cần, viết lại: chạy `checkCapcut` / `buildCapcutDraft` trên một bản sao thư mục dự án CapCut, không bao giờ trên thư mục thật của người dùng.
- Với CapCut: tắt hẳn CapCut trước khi tạo hoặc sửa dự án. Thử cả hai chế độ (dự án mới, dòng thời gian mới), rồi 🩺 Kiểm tra → 🔧 Tự sửa.
- Báo kết quả trung thực: phần nào chưa thử trên máy thật (nhất là Mac) thì ghi rõ.
