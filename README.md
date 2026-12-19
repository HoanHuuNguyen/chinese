# Luyện tiếng Trung

Ba app web tĩnh cho người Việt học tiếng Trung, chạy trên GitHub Pages. Không cần build, không có backend.

| Thư mục | App | Nội dung |
|---|---|---|
| `tocfl/` | Đề ôn TOCFL A1 | 100 câu nghe và đọc, chữ phồn thể |
| `nghe-noi-dich/` | Nghe, nói và dịch | 30 bài, chữ giản thể kèm pinyin |
| `bon-ky-nang/` | Nghe, nói, đọc, viết | 30 bài, không pinyin, chấm viết tay từng nét |

## Cho giáo viên

- Học sinh nộp bài sẽ nhận mã kết quả. Mở app, thêm `#giao-vien` vào cuối địa chỉ rồi dán mã để xem bảng điểm.
- Đề TOCFL: thêm `#kiem-tra` để vào thẳng chế độ kiểm tra.
- Bài làm và bảng điểm chỉ lưu trong trình duyệt của từng người.

## Chạy thử trên máy

    python3 -m http.server 8000

## Sửa nội dung

Câu hỏi và từ vựng nằm trong `data.js` của từng app.

## Giấy phép thành phần

- [Hanzi Writer](https://hanziwriter.org): MIT
- `bon-ky-nang/strokes.json`: dữ liệu nét chữ từ Make Me a Hanzi, theo `bon-ky-nang/ARPHICPL.txt`
