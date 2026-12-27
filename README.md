# CCAR-P

Bảng ôn cá nhân cho kỳ thi Claude Certified Architect – Professional: 270 câu, có bảng chọn câu, chấm ngay và lọc lại câu sai.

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
- `bank.json`: câu hỏi, đáp án, bản dịch tiếng Việt và giải thích cho cả 270 câu (do AI soạn, có thể sai sót)

## Lưu ý

- Tiến độ chỉ lưu trong trình duyệt đang dùng. Xóa dữ liệu duyệt web hoặc cài lại máy là mất.
