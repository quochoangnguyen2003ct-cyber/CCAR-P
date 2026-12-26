# CCAR-P

Bảng ôn cá nhân cho kỳ thi Claude Certified Architect – Professional: 270 câu, có bảng chọn câu, chấm ngay và lọc lại câu sai.

> Giữ repo này ở chế độ **Private**. Câu hỏi lấy từ bộ luyện thi của Aevora, chỉ dùng để tự ôn.

## Mở trên máy

Trang cần chạy qua một máy chủ nhỏ, bấm đúp vào `index.html` sẽ không tải được câu hỏi.

```
git clone https://github.com/quochoangnguyen2003ct-cyber/CCAR-P
cd CCAR-P
python -m http.server 8000
```

Sau đó mở http://localhost:8000

## File

- `index.html`: trang ôn
- `bank.json`: câu hỏi, đáp án; 26 câu có sẵn bản dịch và giải thích

## Lưu ý

- Tiến độ chỉ lưu trong trình duyệt đang dùng. Xóa dữ liệu duyệt web hoặc cài lại máy là mất.
- Nút "Nhờ Claude dịch và giải thích" chỉ có trong bản mở trên Claude.
