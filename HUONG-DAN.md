# Phòng màu Fuji — hướng dẫn đưa lên Vercel

## Trong thư mục có gì

| Đường dẫn | Là gì |
|---|---|
| `index.html` | Toàn bộ trang web (giao diện + xử lý ảnh) |
| `api/suggest.js` | Hàm máy chủ cho Trợ lý màu AI, gọi Google Gemini (miễn phí) bằng khóa của bạn |
| `lib/`, `wasm/` | Thư viện MediaPipe để chạy AI tách da ngay trên trình duyệt |
| `model/` | Hai mô hình AI: tách người (selfie_multiclass) và điểm mốc khuôn mặt (face_landmarker) |
| `vercel.json` | Cấu hình Vercel (thời gian chạy hàm, cache file lớn) |

Mọi tính năng chỉnh màu, bảo vệ da, làm mịn và xóa mụn đều chạy trên máy người dùng, không tốn phí máy chủ.
Chỉ **Trợ lý màu AI** gọi Google Gemini API, dùng gói miễn phí nên không tốn tiền, nhưng số lượt mỗi ngày có giới hạn.

---

## Bước 1 — Lấy khóa Gemini API (miễn phí)

1. Vào https://aistudio.google.com/apikey và đăng nhập bằng tài khoản Google.
2. Bấm **Create API key** → sao chép khóa (bắt đầu bằng `AIza...`). Không chia sẻ khóa này với ai.
3. **Không cần** liên kết thẻ hay tài khoản thanh toán. Lưu ý: nếu sau này bạn bật thanh toán cho project đó, mọi lượt gọi sẽ tính phí theo giá trả phí.

**Về quyền riêng tư:** theo điều khoản gói miễn phí, Google có thể dùng dữ liệu gửi lên (ở đây là ảnh thu nhỏ và mô tả người dùng nhập) để cải thiện sản phẩm. Trang đã ghi rõ điều này ở chân trang. Nếu muốn ảnh người dùng không bị dùng, hãy bật thanh toán (trả phí theo lượt) hoặc dùng Claude API (xem phần cuối).

## Bước 2 — Đưa code lên GitHub (cách dễ nhất, không cần cài gì)

1. Vào https://github.com → **New repository** → đặt tên, ví dụ `phong-mau-fuji` → **Create**.
2. Trong repo mới, bấm **uploading an existing file**.
3. Kéo thả **toàn bộ nội dung bên trong** thư mục `phong-mau-fuji` (các thư mục `api`, `lib`, `model`, `wasm` và các file `index.html`, `vercel.json`) → **Commit changes**.
   - Kiểm tra lại: trong repo phải thấy `index.html` ở ngay trang đầu, không nằm trong một thư mục con nữa.

## Bước 3 — Kết nối Vercel

1. Vào https://vercel.com → đăng nhập bằng GitHub.
2. **Add New… → Project** → chọn repo `phong-mau-fuji` → **Import**.
3. Ở màn hình cấu hình:
   - **Framework Preset:** `Other`
   - Mở mục **Environment Variables**, thêm:
     - `GEMINI_API_KEY` = khóa `AIza...` ở Bước 1
4. Bấm **Deploy**. Khoảng 1 phút sau bạn có link dạng `phong-mau-fuji.vercel.app`.

Từ đó về sau, mỗi lần bạn sửa file trên GitHub, Vercel sẽ tự cập nhật trang.

## Bước 4 — Gắn tên miền riêng (không bắt buộc)

Trong project trên Vercel → **Settings → Domains** → nhập tên miền của bạn → làm theo hướng dẫn trỏ DNS.

---

## Tùy chỉnh thêm (biến môi trường, đặt ở Settings → Environment Variables)

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `GEMINI_API_KEY` | *(bắt buộc)* | Khóa Gemini API |
| `GEMINI_MODELS` | `gemini-2.5-flash,gemini-3.1-flash-lite,gemini-2.5-flash-lite` | Danh sách mô hình thử lần lượt. Mỗi mô hình có hạn mức miễn phí riêng; hết lượt mô hình đầu thì tự chuyển sang mô hình sau |
| `AI_LIMIT_PER_HOUR` | `15` | Số lượt AI mỗi người (theo IP) được dùng trong 1 giờ |
| `ANTHROPIC_API_KEY` | *(không bắt buộc)* | Chỉ dùng khi **không** đặt `GEMINI_API_KEY`: trợ lý sẽ chuyển sang Claude API (trả phí theo lượt) |
| `ANTHROPIC_MODEL` | `claude-haiku-5-5` | Mô hình Claude khi dùng Claude API |

Sau khi đổi biến môi trường, vào **Deployments** → bấm **⋯ → Redeploy** để áp dụng.

## Lưu ý

- **Hạn mức miễn phí của Gemini khá nhỏ và Google thay đổi thường xuyên.** Xem hạn mức hiện tại của khóa tại https://aistudio.google.com/usage. Khi hết lượt, trang báo "Hết lượt AI miễn phí", các tính năng chỉnh tay vẫn dùng bình thường. Vì gói miễn phí không tính tiền, bạn không lo bị phát sinh chi phí.
- **Chống lạm dụng:** giới hạn theo IP trong `api/suggest.js` giúp một người không dùng hết lượt chung của mọi người.
- **Chi phí Vercel:** gói Hobby miễn phí đủ cho dự án cá nhân. Nếu dùng cho mục đích thương mại, điều khoản của Vercel yêu cầu gói Pro.
- **Lần đầu mở tính năng da người**, trình duyệt tải khoảng 30 MB mô hình; các lần sau đã có cache nên mở nhanh.
- **Tên thương hiệu:** "Fuji/Fujifilm" và tên các kiểu phim (Classic Chrome, Velvia, Acros…) là nhãn hiệu của Fujifilm. Nếu làm sản phẩm công khai hoặc kiếm tiền, nên đổi tên trang và ghi "lấy cảm hứng từ phim Fujifilm".
- **Giấy phép:** thư viện và mô hình MediaPipe dùng giấy phép Apache 2.0, được phép dùng thương mại.

## Xem lỗi khi có trục trặc

Vercel → project → **Logs**. Nếu Trợ lý AI báo lỗi, thường là do:
- chưa đặt `GEMINI_API_KEY`, hoặc đặt xong chưa Redeploy;
- hết hạn mức miễn phí trong ngày (log ghi `Gemini ... 429`);
- tên mô hình trong `GEMINI_MODELS` không còn được Google hỗ trợ (log ghi `404`) — đổi sang tên mô hình mới trong https://ai.google.dev/gemini-api/docs/models.
