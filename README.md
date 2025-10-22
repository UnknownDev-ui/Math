# Math

Serving useful educational content with a clean and simple UI.

**Math** phục vụ nội dung giáo dục (toán, tiếng Anh, khoa học...) và có giao diện nhẹ, dễ dùng.

![inpreview](https://github.com/UnknownDev-ui/Math/assets/0/inpreview.png)

---

## Tính năng
- Trang tĩnh nhẹ, dễ chỉnh sửa
- Hệ thống tab / menu sẵn có
- Hỗ trợ password protection nếu cần (khi chạy server)
- Hỗ trợ deploy nhanh lên GitHub Pages / Vercel / Netlify
- Hỗ trợ chuyển sang host Node (Render / Railway) nếu cần server-side

---

## Triển khai nhanh (GitHub Pages — site tĩnh)
> Lưu ý: GitHub Pages chỉ host site **tĩnh** (HTML/CSS/JS). Nếu bạn muốn chạy server Node/Express (file `index.js`), hãy dùng Render / Railway / Vercel (server).

1. Đảm bảo nội dung tĩnh nằm trong thư mục `docs/` (đã có `index.html`).
2. Commit & push:
```bash
git add docs
git commit -m "Add static site for GitHub Pages"
git push origin main
