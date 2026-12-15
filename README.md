# taotrangdelta — Code Space

Web IDE một tệp: soạn HTML/CSS/JS (Monaco), xem kết quả ngay, trợ lý AI nhiều nhà cung cấp, lấy code từ web, đẩy code lên GitHub (Boss Bot), tạo app/PWA, lưu 5 bản dự án trong trình duyệt.

## Các tệp

| Tệp | Việc |
|---|---|
| `index.html` | Toàn bộ ứng dụng (~530 KB, không cần build, không cần server) |
| `test-tinh-nang.html` | **Bộ kiểm tra tự động 75 mục** — mở tệp này để biết tính năng nào còn chạy tốt |
| `kiem-tra-moi-truong.html` | Chẩn đoán môi trường: localStorage, clipboard, CORS, iframe, secure context |
| `phan-tich-index-html.md` | Bản phân tích kỹ thuật chi tiết (cấu trúc, điểm mạnh, lỗi, đề xuất) |

## Chạy thử trên máy

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```

Nên chạy qua HTTP thay vì nháy đúp tệp (`file://`): chế độ `file://` có origin `null` nên trình duyệt chặn `fetch` ra API ngoài, chặn clipboard/Service Worker, có trình duyệt chặn cả `localStorage`.

## Chạy kiểm tra tự động

Mở `test-tinh-nang.html` (trên máy hoặc trên GitHub Pages). Trang sẽ mở `index.html` trong một khung ẩn, bấm thử từng tính năng, in ra **PASS/FAIL** theo 8 nhóm, rồi **tự khôi phục lại code + cài đặt** của bạn.

## Nhật ký sửa lỗi — 15/12/2026

| # | Lỗi | Ảnh hưởng | Trạng thái |
|---|---|---|---|
| 1 | `<meta charset>` nằm ở byte 5.225 (chuẩn cần < 1.024) | Vỡ font tiếng Việt khi hosting không gửi header charset | ✅ đã sửa (byte 44) |
| 2 | Code dán vào bị cắt khi chứa chuỗi `</script>` / `</style>` | "Một số code chạy, một số không" | ✅ đã sửa (render bằng DOM) |
| 3 | Tài liệu HTML có comment trước `<!DOCTYPE>` bị coi là đoạn rời | Mất `<head>`, `<title>`, `<meta>` | ✅ đã sửa |
| 4 | Cầu nối console + CSS quảng cáo bị chèn 2 lần ở đầu tệp | Log bị nhân đôi, thừa 4 KB | ✅ đã sửa |
| 5 | `decodeQuotedPrintable` giải mã từng ký tự thay vì theo byte | Nhập `.mhtml` bị lỗi dấu tiếng Việt ("Xin chÃ o") | ✅ đã sửa |
| 6 | `requestFullscreen()` không kiểm tra tồn tại | Nút Toàn màn hình ném lỗi trên Safari/iPad | ✅ đã sửa |
| 7 | `localStorage` đọc trần ở cấp cao nhất | Chặn storage → cả ứng dụng dừng ngay khi khởi động | ✅ đã bọc try/catch |

Kết quả sau khi sửa: **75/75 mục kiểm tra đạt**, bấm thử toàn bộ 222 nút không còn lỗi nào, số nút/modal/hàm tính năng giữ nguyên so với bản gốc.

## Còn tồn tại (chưa sửa vì cần đổi kiến trúc)

- Hộp xem kết quả chưa có `sandbox`; listener `message` chưa kiểm `event.origin` → code lạ dán vào có thể đọc `localStorage` (chứa GitHub PAT, API key AI).
- Toàn bộ CSS/JS nằm chung một tệp 530 KB nên không cache riêng được.
- 273 `!important`, 278 style inline, 0 CSS variable.
