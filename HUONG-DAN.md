# site.duongminhtriet.com — hướng dẫn thiết lập (làm một lần)

Trang chiến dịch chạy trên **GitHub Pages**, tên miền phụ `site.duongminhtriet.com`.
Website chính và blog vẫn nằm trên WordPress `duongminhtriet.com` — không đụng tới.

---

## A. Bật GitHub Pages (3 cú nhấp, không cần API)

1. Mở `https://github.com/vanthuonghi/site-duongminhtriet` → tab **Settings**.
2. Cột trái chọn **Pages**.
3. Mục **Source**: chọn `Deploy from a branch` → Branch: **main** → Folder: **/ (root)** → **Save**.
4. Chờ 1–2 phút, trang sẽ báo: *"Your site is live at https://vanthuonghi.github.io/site-duongminhtriet/"*.

## B. Trỏ tên miền phụ trên Cloudflare (1 bản ghi)

1. `dash.cloudflare.com` → chọn zone **duongminhtriet.com** → **DNS** → **Records** → **Add record**.
2. Điền đúng:
   - **Type**: `CNAME`
   - **Name**: `site`
   - **Target**: `vanthuonghi.github.io`
   - **Proxy status**: **DNS only** (đám mây **xám**, KHÔNG bật cam) ← bắt buộc, nếu bật proxy GitHub không cấp được chứng chỉ HTTPS.
   - **TTL**: Auto
3. **Save**.

## C. Khai báo tên miền trong GitHub

1. Repo → **Settings** → **Pages** → mục **Custom domain**: nhập `site.duongminhtriet.com` → **Save**.
   (Tệp `CNAME` trong repo đã có sẵn nội dung này, GitHub sẽ tự điền.)
2. Đợi bản ghi DNS lan truyền (vài phút) → quay lại trang này, tick **Enforce HTTPS**.
   Nếu ô này còn xám: chờ thêm 10–30 phút rồi tải lại trang.

## D. Kiểm tra

```bash
curl -I https://site.duongminhtriet.com
# mong đợi: HTTP/2 200, server: GitHub.com
```

Mở trên điện thoại: `https://site.duongminhtriet.com` và `https://site.duongminhtriet.com/lp/`.

---

## E. Thêm một trang chiến dịch mới (làm mỗi lần chạy quảng cáo)

Cách nhanh nhất, không cần cài gì trên máy:

1. Vào repo → **Add file** → **Create new file**.
2. Đặt tên: `ten-chien-dich/index.html` (ví dụ `khoa-coaching-11/index.html`).
3. Copy nội dung từ `lp/index.html`, dán vào, sửa chữ và tiêu đề.
4. Đổi 3 dòng này cho đúng:
   - `<title>…</title>` và `<meta name="description" …>`
   - `<link rel="canonical" href="https://duongminhtriet.com/…">` → trỏ về bài viết tương ứng trên web chính
   - `action="…"` trong `<form>` → endpoint form Brevo
5. **Commit changes** → GitHub Pages tự build lại sau ~30 giây.

Đường dẫn sẽ là: `https://site.duongminhtriet.com/ten-chien-dich/`

## F. Quy ước bắt buộc (giữ SEO cho web chính)

- **Mọi trang chiến dịch đặt `noindex, follow`** + `canonical` trỏ về bài/trang tương ứng trên `duongminhtriet.com`.
  Lý do: cùng nội dung nằm 2 nơi sẽ tranh thứ hạng của nhau; trang chiến dịch chỉ để chạy quảng cáo.
- Dùng chung `assets/style.css` — muốn đổi màu/chữ thì sửa 1 tệp, mọi trang đổi theo.
- Mỗi trang là **một tệp HTML duy nhất**, không cần build, không cần npm.
- Ảnh: tải lên thư mục `assets/img/` trong repo (đặt tên không dấu, có `alt`).
- Form: dùng endpoint Brevo (miễn phí, có double opt-in) — dán vào `action`, không cần API.

## G. Những gì không nên làm trên tên miền phụ

- Không đặt bài viết/blog ở đây (đã có WordPress, tránh trùng lặp).
- Không bật proxy Cloudflare cho bản ghi `site` (mất HTTPS của GitHub).
- Không đổi tên repo sau khi đã bật Pages (đường dẫn `vanthuonghi.github.io` sẽ đổi).
