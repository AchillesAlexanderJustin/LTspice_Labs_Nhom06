# LTspice Labs – Nhóm 06 (L01, HK 261)

File mô phỏng LTspice đi kèm **Tài liệu thực hành Mạch Điện tử với LTspice**, môn Mạch điện – Điện tử (CO2103), Trường Đại học Bách Khoa – ĐHQG TP.HCM.

GVHD: TS. Nguyễn Văn Hiếu · Nhóm biên soạn: Huỳnh Thiện Trí · Diệp Quốc Thịnh · Lê Đình Anh Tài

## Quy ước đặt tên

| Dạng tên | Ý nghĩa |
|---|---|
| `LabNExK.asc` | Bài tập chính thứ K của Lab N |
| `LabNAdvK.asc` | Bài tập nâng cao thứ K của Lab N |
| `...a.asc`, `...b.asc` | Bài có hai mạch (ví dụ `Lab4Ex7a.asc`, `Lab4Ex7b.asc`) |
| `.plt` cùng tên | Cấu hình đồ thị mặc định, LTspice tự mở kèm |

## Thư mục

| Thư mục | Nội dung |
|---|---|
| `Lab1/` | Mạch điện một chiều (Kirchhoff, biến đổi mạch, nguồn phụ thuộc) |
| `Lab2/` | Mạch diode (chỉnh lưu, kẹp, hạn chế biên độ, Zener) |
| `Lab3/` | Transistor lưỡng cực (BJT) |
| `Lab4/` | Khuếch đại thuật toán (Op-amp) |
| `Lab5/` | Transistor hiệu ứng trường (FET) |
| `Lab6/` | Ôn tập tổng hợp |
| `Bia/` | Mạch khuếch đại E chung trên bìa tài liệu |

Lab 1 có file cho 10 bài tập chính (bài nâng cao dùng mạch do sinh viên tự chọn). Lab 2 có thêm 3 mạch hướng dẫn (`Lab2Tutorial`, `Lab2TutSine`, `Lab2TutTemp`).

Các file của Lab 1 – Lab 6 đã chạy thử trên LTspice 26.1.1 bản offline; mô hình linh kiện khai báo ngay trong file bằng lệnh `.model`, không cần tải thêm thư viện.
