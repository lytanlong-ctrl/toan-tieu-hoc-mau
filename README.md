# Luyện Toán tiểu học

Hai trò chơi tiếng Việt với ngân hàng câu hỏi mẫu tự soạn. Mỗi lớp có hai bài, 80 câu mẫu và một đề kiểm tra 30 phút.

| Lớp | Nội dung |
| --- | --- |
| Toán 1 | Cộng và trừ trong phạm vi 20 |
| Toán 3 | Nhân và chia hết với số có một chữ số |

## Cách chơi

- [Chơi thử trên trình duyệt](https://lytanlong-ctrl.github.io/toan-tieu-hoc-mau/).
- Để dùng ngoại tuyến, chọn **Code → Download ZIP**, giải nén và mở `index.html` trong trình duyệt. Giữ các tệp HTML và JavaScript cùng thư mục.
- Mỗi lượt luyện có 20 câu. Đạt 15 câu đúng để mở bài sau. Mục **Giáo viên** cho phép thử cả hai bài và đề kiểm tra trực tiếp.
- Điểm và tiến độ được lưu trong trình duyệt đang dùng. Giọng đọc chỉ hoạt động khi thiết bị cung cấp giọng tiếng Việt ngoại tuyến. Có thể làm bài bằng chữ.

## Thay câu hỏi

Sửa `cau-hoi-toan-1.js` hoặc `cau-hoi-toan-3.js`. Trong mỗi bài, `q` là câu hỏi, `o` là mảng bốn lựa chọn, `a` là vị trí đáp án đúng (từ 0 đến 3), `e` là giải thích và `d` là mức độ (`g` hoặc `xs`). Để hỗ trợ mọi chế độ luyện 20 câu, hãy giữ ít nhất 20 câu mỗi mức trong mỗi bài.

Góp ý qua **Discussions** hoặc gửi lỗi qua **Issues**. Hãy ghi lớp, bài, câu hỏi và trình duyệt khi gửi lỗi. Dự án dùng [giấy phép MIT](LICENSE).
