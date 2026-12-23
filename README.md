# Thanh Khải · Ứng dụng web cho học tập và sự kiện

**[Mở portfolio tương tác](https://thanh-khai.github.io/)**　·　[Ôn thử TOEIC](https://thanh-khai.github.io/TOEIC_2026/)　·　[Quay số Bingo](https://thanh-khai.github.io/bingo-gala/)

Mình thích giải quyết những việc lặp lại bằng công cụ nhỏ chạy trên trình duyệt. Với TOEIC, đó là nhập lại từng từ sau mỗi buổi học. Với Bingo, đó là dò xem MC đã gọi số nào.

## Hai dự án có thể dùng thử ngay

| Dự án | Thử trong một phút | Mã nguồn |
| --- | --- | --- |
| **[TOEIC 2026](https://thanh-khai.github.io/TOEIC_2026/)** | Nghe một từ, tự đoán nghĩa rồi kiểm tra bằng trắc nghiệm. | [Python · JavaScript](https://github.com/Thanh-Khai/TOEIC_2026) |
| **[Bingo Gala](https://thanh-khai.github.io/bingo-gala/)** | Tạo thẻ in, chuyển sang màn hình MC và quay thử ba lượt bằng giao diện Việt – Nhật. | [JavaScript · CSS](https://github.com/Thanh-Khai/bingo-gala) |

## Hai quyết định kỹ thuật

**Dùng tài liệu gốc để cập nhật bộ từ.** [Chương trình Python](https://github.com/Thanh-Khai/TOEIC_2026/blob/main/scripts/build.py) đọc Word, PDF có lớp văn bản và TXT. Mỗi câu ví dụ được ghép vào mục từ ngay phía trên. [GitHub Actions](https://github.com/Thanh-Khai/TOEIC_2026/blob/main/.github/workflows/deploy.yml) tự động cập nhật trang học khi tài liệu thay đổi.

**Tách kết quả quay khỏi hiệu ứng.** [Bingo Gala](https://github.com/Thanh-Khai/bingo-gala/blob/main/index.html) chọn số từ danh sách còn lại trước khi phát hiệu ứng. Sau khi công bố, ứng dụng loại số đó khỏi danh sách. Khi cả 75 số đã xuất hiện, nút quay bị khóa.
