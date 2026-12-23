# Thanh Khải · Ứng dụng web cho học tập và sự kiện

Mình xây dựng ứng dụng web cho những việc quen thuộc, từ ôn từ vựng mỗi ngày đến điều hành một buổi Bingo bằng tiếng Việt và tiếng Nhật.

**[Dùng thử ứng dụng ôn từ](https://thanh-khai.github.io/TOEIC_2026/)** · **[Mở bàn quay Bingo](https://thanh-khai.github.io/bingo-gala/)** · [Tất cả kho mã](https://github.com/Thanh-Khai?tab=repositories)

## Dự án nổi bật

### 01　TOEIC 2026 · Từ tài liệu đến bài luyện tập

Khi có tài liệu mới, người học có thể thêm tệp Word, PDF có lớp văn bản hoặc TXT vào thư mục `inbox/`. GitHub Actions xử lý tệp và cập nhật trang học trên GitHub Pages.

- **Trải nghiệm học** — Nghe phát âm, ôn bằng thẻ từ, đánh dấu từ đã thuộc và làm trắc nghiệm.
- **Chi tiết kỹ thuật** — Mỗi dòng theo dạng `từ: nghĩa` tạo một mục từ. Dòng ví dụ đi kèm được ghép vào mục ngay phía trên.

[Ôn thử](https://thanh-khai.github.io/TOEIC_2026/) · [Cách Python xử lý tài liệu](https://github.com/Thanh-Khai/TOEIC_2026/blob/main/scripts/build.py) · [Quy trình triển khai](https://github.com/Thanh-Khai/TOEIC_2026/blob/main/.github/workflows/deploy.yml)

### 02　Bingo Gala · Điều hành trò chơi song ngữ Việt – Nhật

Ban tổ chức có thể tạo và in thẻ trước sự kiện, sau đó chuyển sang màn hình cho MC để quay số và theo dõi kết quả.

- **Trải nghiệm tại sự kiện** — Các nút điều khiển có nhãn tiếng Việt và tiếng Nhật. Âm thanh báo hiệu khi quay và khi dừng.
- **Cách tránh quay trùng** — Mỗi lượt chỉ chọn trong danh sách số còn lại. Sau khi công bố kết quả, ứng dụng loại số vừa chọn và khóa nút quay khi đã dùng hết 75 số.

[Dùng thử](https://thanh-khai.github.io/bingo-gala/) · [Xem mã nguồn](https://github.com/Thanh-Khai/bingo-gala)

## Công nghệ trong hai dự án

`HTML`　`CSS`　`JavaScript`　`Python`　`GitHub Actions`　`GitHub Pages`
