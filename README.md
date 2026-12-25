<<<<<<< HEAD
# CNTT K23D

**Trường Đại học Công nghệ Thông tin & Truyền thông - Đại học Thái Nguyên**

Thư mục nộp bài tập và đồ án của sinh viên lớp **Phát triển ứng dụng phân tán** (K23.K1.D2.2627.CNTT K23D).

📢 Thông báo – Bài 6: RabbitMQ và Worker Service (cập nhật 18/12/2026)
Hạn nộp (lớp CNTT K23D): đến 11h25 ngày 18/12/2026. Nộp sau 11h25 tối đa 8 điểm. Các bài nộp sau ngày 18/12/2026 tính 0 điểm. Không nộp: 0 điểm. Các bài cũ (Bài 1–5) không chấm.

Cách nộp
Tạo Pull Request mới, tiêu đề: Bai6 - MSSV - Họ tên. Bài nộp lại: đóng PR cũ.
Bài nằm trong <Họ tên> - dtc<MSSV>/Bai6/, chỉ sửa thư mục của mình, KHÔNG có bin/, obj/, .vs/ (thêm .gitignore .NET).
Đủ 4 project: MessageSender, TaskProcessor, Submission.Api, Grading.Worker. requests.http từ 6 ca (mỗi request có dòng # Mong đợi: ...). README.md trả lời 3 câu giải thích kèm bảng phá thử. Từ 8 commit.
Ảnh minh chứng (căn cứ chấm điểm) – đặt trong Bai6/anh/, nhúng vào cột Ảnh của bảng phá thử: ![PT1](anh/PT1.png)

Ảnh chạy đúng: CD1.png, CD2.png (terminal API và worker, trang quản trị RabbitMQ http://localhost:15672 tab Queues thấy Ready, Unacked).
4 ca phá thử, mỗi ca ít nhất 1 ảnh PT1.png … PT4.png (ca so sánh: PT3a/PT3b, PT4a/PT4b): PT1 gửi thiếu answerText (API vẫn 202, worker lỗi, Unacked 1); PT2 tắt RabbitMQ rồi POST (500 BrokerUnreachableException); PT3 tắt Grading.Worker giữa lúc chấm, bật worker khác (Unacked 1 sang Ready 1, in GIAO LAI); PT4 tắt worker, nộp 3 bài, bật lại (Ready 3 về 0).
Mỗi ảnh phải thấy: thao tác, kết quả, đường dẫn thư mục có MSSV của em, và mã commit ngắn (git rev-parse --short HEAD). Chụp cả cửa sổ (Win+Shift+S), chữ đọc được, PNG/JPG ≤ 1 MB, không chụp bằng điện thoại. Kết quả trong bảng phải khớp ảnh.
Thang điểm (tối đa 10): Chạy được 4 (chấm theo ảnh, giảng viên chạy thử một số bài để đối chiếu) · Phá thử có ảnh 2 (4 ca × 0,5) · Giải thích 2 · requests.http 1 · Git & PR 1 · bài nâng cao đúng cộng tối đa 0,5.

Ca phá thử không có ảnh, ảnh không đọc được hoặc không khớp bảng: 0 điểm ca đó. Dùng ảnh của bạn khác, ảnh trong slide hoặc tài liệu giảng viên: 0 điểm tiêu chí phá thử. Giảng viên có thể yêu cầu chạy lại hoặc quay video ngắn để đối chiếu. Phúc khảo trong 3 ngày sau khi công bố điểm, bằng bình luận trên PR.
## Hướng dẫn nộp bài (Fork + Pull Request)
> Sinh viên chỉ có quyền **xem** repo này, **không push trực tiếp** được. Mọi bài nộp đều gửi qua **Pull Request (PR)**; giảng viên kiểm tra rồi mới gộp vào.

1. **Fork repo:** bấm nút **Fork** (góc trên bên phải) → **Create fork**. Bạn sẽ có bản sao riêng: `<tài-khoản-github>/CNTTK23D`.
2. **Thêm bài vào fork của mình:** trong thư mục `[Họ và tên] - [Mã sinh viên]` của mình, tạo thư mục bài (`Bai1/`, `BaiTap1/`, `BTL/`, ...) rồi đưa bài vào.
   - Trên web: vào thư mục của mình → **Add file → Upload files** → **Commit changes**.
   - Hoặc dùng git:
     ```bash
     git clone https://github.com/<tài-khoản-github>/CNTTK23D.git
     cd CNTTK23D
     # chép bài vào thư mục "<Họ và tên> - <Mã sinh viên>/Bai1/"
     git add .
     git commit -m "Bai1 - <Mã sinh viên> - <Họ và tên>"
     git push
     ```
3. **Tạo Pull Request:** ở trang fork, bấm **Contribute → Open pull request**. Tiêu đề PR **bắt buộc** theo mẫu: `Bai1 - dtc2452xxxxx - Nguyễn Văn A` (bài 2 thì `Bai2 - ...`). Bấm **Create pull request** là xong.
4. **Sửa / bổ sung bài:** không tạo PR mới, chỉ cần commit thêm vào fork, PR cũ tự cập nhật. Trước khi làm bài mới, bấm **Sync fork** để fork có nội dung mới nhất.

### Ví dụ: tạo thư mục bài và dự án

Giả sử sinh viên **Nguyễn Văn A – dtc245200xxx**. Trong thư mục của mình, mỗi bài/dự án là một thư mục con:

```
Nguyễn Văn A - dtc245200xxx/
├── Bai1/
│   ├── README.md
│   └── (mã nguồn, báo cáo ...)
├── Bai2/
│   └── ...
└── DuAn/
    └── ...
```

Tạo thư mục và nộp bằng git:

```bash
cd "Nguyễn Văn A - dtc245200xxx"
mkdir Bai2          # dự án thì: mkdir DuAn
# chép bài vào Bai2/
git add .
git commit -m "Bai2 - dtc245200xxx - Nguyễn Văn A"
git push
```

Sau đó mở Pull Request với tiêu đề `Bai2 - dtc245200xxx - Nguyễn Văn A`.

### Cập nhật fork bằng git pull (trước khi làm bài mới)

Chỉ làm một lần, để máy biết repo gốc của lớp:

```bash
git remote add upstream https://github.com/PTUDPTK23/CNTTK23D.git
```

Mỗi lần trước khi làm bài mới:

```bash
git checkout main
git pull upstream main    # lấy nội dung mới nhất từ repo của lớp
git push origin main      # đẩy bản đã cập nhật lên fork của bạn
```

Nếu làm trên web thì bấm **Sync fork → Update branch** ở trang fork.

### Quy định
- Chỉ thêm/sửa file **trong thư mục của chính mình**. PR sửa thư mục của bạn khác hoặc file chung (README, .github, ...) sẽ bị từ chối.
- Hệ thống tự gắn nhãn theo thời điểm mở/cập nhật PR: **Đúng hạn**, **Muộn**, **Quá hạn**.
- **Bài 1:** đúng hạn trước **12:00 ngày 06/11/2026**; nộp muộn đến **23:59 ngày 06/11/2026**; sau thời điểm này **đóng link nộp**: PR mở mới sẽ bị đóng tự động.

## Danh sách sinh viên

| STT | Mã sinh viên | Họ và tên | Thư mục nộp bài |
|:---:|--------------|-----------|-----------------|
| 1 | dtc245200393 | Nguyễn Quang An | `Nguyễn Quang An - dtc245200393` |
| 2 | dtc245200117 | Tạ Hoàng Anh | `Tạ Hoàng Anh - dtc245200117` |
| 3 | dtc245200697 | Tạ Tuấn Anh | `Tạ Tuấn Anh - dtc245200697` |
| 4 | dtc245200318 | Phan Đức Anh | `Phan Đức Anh - dtc245200318` |
| 5 | dtc245200932 | Nguyễn Ngọc Anh | `Nguyễn Ngọc Anh - dtc245200932` |
| 6 | dtc245200502 | Nguyễn Tuấn Anh | `Nguyễn Tuấn Anh - dtc245200502` |
| 7 | dtc245200842 | Nguyễn Hoàng Anh | `Nguyễn Hoàng Anh - dtc245200842` |
| 8 | dtc245200405 | Lê Nguyễn Ngọc Ánh | `Lê Nguyễn Ngọc Ánh - dtc245200405` |
| 9 | dtc245200627 | Tạ Hải Đăng | `Tạ Hải Đăng - dtc245200627` |
| 10 | dtc245200724 | Nguyễn Thành Đạt | `Nguyễn Thành Đạt - dtc245200724` |
| 11 | dtc245200604 | Nguyễn Việt Đô | `Nguyễn Việt Đô - dtc245200604` |
| 12 | dtc245200730 | Đỗ Trọng Dũng | `Đỗ Trọng Dũng - dtc245200730` |
| 13 | dtc245200478 | Trần Trung Dũng | `Trần Trung Dũng - dtc245200478` |
| 14 | dtc245200873 | Đồng Minh Duy | `Đồng Minh Duy - dtc245200873` |
| 15 | dtc245200643 | Hà Yến Giang | `Hà Yến Giang - dtc245200643` |
| 16 | dtc245200551 | Nguyễn Xuân Hải | `Nguyễn Xuân Hải - dtc245200551` |
| 17 | dtc245200528 | Hoàng Đức Hiếu | `Hoàng Đức Hiếu - dtc245200528` |
| 18 | dtc245200432 | Ngô Việt Hoàng | `Ngô Việt Hoàng - dtc245200432` |
| 19 | dtc245200103 | Lãnh Thị Huệ | `Lãnh Thị Huệ - dtc245200103` |
| 20 | dtc245200279 | Dương Ngô Hùng | `Dương Ngô Hùng - dtc245200279` |
| 21 | dtc225201515 | Nguyễn Danh Hùng | `Nguyễn Danh Hùng - dtc225201515` |
| 22 | dtc245200387 | Bùi Quang Huy | `Bùi Quang Huy - dtc245200387` |
| 23 | dtc245200822 | Nguyễn Giang Huy | `Nguyễn Giang Huy - dtc245200822` |
| 24 | dtc245200686 | Triệu Văn Huy | `Triệu Văn Huy - dtc245200686` |
| 25 | dtc245200173 | Dương Quốc Huy | `Dương Quốc Huy - dtc245200173` |
| 26 | dtc245200714 | Dương Thu Huyền | `Dương Thu Huyền - dtc245200714` |
| 27 | dtc245200578 | Trần Duy Khánh | `Trần Duy Khánh - dtc245200578` |
| 28 | dtc245200841 | Đinh Văn Khu | `Đinh Văn Khu - dtc245200841` |
| 29 | dtc245200411 | Nguyễn Thị Lam | `Nguyễn Thị Lam - dtc245200411` |
| 30 | dtc245200402 | Vũ Duy Linh | `Vũ Duy Linh - dtc245200402` |
| 31 | dtc245200458 | Nguyễn Kim Thành Long | `Nguyễn Kim Thành Long - dtc245200458` |
| 32 | dtc245200634 | Nguyễn Thành Long | `Nguyễn Thành Long - dtc245200634` |
| 33 | dtc245200678 | Dương Văn Mạnh | `Dương Văn Mạnh - dtc245200678` |
| 34 | dtc245200152 | Nguyễn Đức Mạnh | `Nguyễn Đức Mạnh - dtc245200152` |
| 35 | dtc245200843 | Đinh Hà Ngọc Minh | `Đinh Hà Ngọc Minh - dtc245200843` |
| 36 | dtc245200718 | Thân Đình Nguyên | `Thân Đình Nguyên - dtc245200718` |
| 37 | dtc245200659 | Giáp Phương Nhung | `Giáp Phương Nhung - dtc245200659` |
| 38 | dtc245200722 | Nguyễn Văn Phương | `Nguyễn Văn Phương - dtc245200722` |
| 39 | dtc245200332 | Trần Thị Thu Phương | `Trần Thị Thu Phương - dtc245200332` |
| 40 | dtc245200583 | Nguyễn Thị Quế | `Nguyễn Thị Quế - dtc245200583` |
| 41 | dtc245200620 | Ngô Thị Như Quỳnh | `Ngô Thị Như Quỳnh - dtc245200620` |
| 42 | dtc245200599 | Hoàng Sơn | `Hoàng Sơn - dtc245200599` |
| 43 | dtc245200351 | Lưu Văn Thành | `Lưu Văn Thành - dtc245200351` |
| 44 | dtc245200374 | Tô Văn Thịnh | `Tô Văn Thịnh - dtc245200374` |
| 45 | dtc245200499 | Trần Văn Thưởng | `Trần Văn Thưởng - dtc245200499` |
| 46 | dtc245200314 | Trương Văn Đức Trung | `Trương Văn Đức Trung - dtc245200314` |
| 47 | dtc245200427 | Đồng Anh Tuấn | `Đồng Anh Tuấn - dtc245200427` |
| 48 | dtc245200285 | Đoàn Văn Tuyên | `Đoàn Văn Tuyên - dtc245200285` |

## Hướng dẫn nộp dự án – Phát triển ứng dụng phân tán (CNTT K23D)

### 1. Quy định chung
- Dự án kéo dài **8 tuần**. Mỗi tuần nộp vào một thư mục riêng: `Tuan1`, `Tuan2`, … `Tuan8`.
- Mỗi sinh viên làm **đúng đề tài đã đăng ký**. Tên thư mục dự án ghi trong bảng ở mục 4, **không tự đặt hoặc đổi tên**.
- **Hạn nộp Tuần 1 của lớp K23D: 23h59 thứ Năm 19/11/2026.** Sau hạn này Tuần 1 không nhận bài. Hạn các tuần sau sẽ được thông báo.

### 2. Cấu trúc thư mục
Trong thư mục cá nhân của mình, dự án nằm trong `DuAn/`, bên trong là thư mục tên dự án (theo bảng mục 4), rồi đến từng tuần:

```
Nguyễn Văn A - dtc245200xxx/
└── DuAn/
    └── DT03_HeThongDatVeSuKienPhanTan/     <- tên dự án đúng theo bảng mục 4
        ├── Tuan1/
        │   ├── README.md
        │   └── (mã nguồn, báo cáo ...)
        └── Tuan2/ ...
```

### 3. Cách nộp
1. Tạo thư mục theo đúng đường dẫn ở bảng mục 4, đặt toàn bộ bài làm Tuần 1 vào `Tuan1/`.
2. Commit, push và mở **Pull Request** vào nhánh `main` của repo này (giống cách nộp Bài 1, Bài 2).
3. Đặt tên PR: `DuAn-Tuan1 - MSSV - Họ tên`
4. Mỗi tuần chỉ **một PR**. Giảng viên yêu cầu sửa thì **push thêm commit vào chính PR đó**, không mở PR mới. Việc sửa cũng phải xong trước hạn.
5. Chỉ thêm file trong thư mục của mình. PR sửa thư mục của bạn khác hoặc sai đường dẫn sẽ bị trả lại.

### 4. Tên dự án và thư mục nộp Tuần 1 của từng sinh viên
Sinh viên không có tên trong bảng (chưa đăng ký đề tài) liên hệ giảng viên trước hạn nộp.

| STT | MSSV | Họ và tên | Đề tài | Thư mục nộp Tuần 1 |
|---|---|---|---|---|
| 1 | dtc245200393 | Nguyễn Quang An | 20 – Hệ thống thư viện đặt mượn sách phân tán | `Nguyễn Quang An - dtc245200393/DuAn/DT20_HeThongThuVienDatMuonSachPhanTan/Tuan1/` |
| 2 | dtc245200117 | Tạ Hoàng Anh | 13 – Hệ thống quản lý tồn kho đa dịch vụ | `Tạ Hoàng Anh - dtc245200117/DuAn/DT13_HeThongQuanLyTonKhoDaDichVu/Tuan1/` |
| 3 | dtc245200697 | Tạ Tuấn Anh | 07 – Hệ thống hỗ trợ yêu cầu khách hàng | `Tạ Tuấn Anh - dtc245200697/DuAn/DT07_HeThongHoTroYeuCauKhachHang/Tuan1/` |
| 4 | dtc245200318 | Phan Đức Anh | 08 – Hệ thống theo dõi bưu gửi | `Phan Đức Anh - dtc245200318/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 5 | dtc245200932 | Nguyễn Ngọc Anh | 07 – Hệ thống hỗ trợ yêu cầu khách hàng | `Nguyễn Ngọc Anh - dtc245200932/DuAn/DT07_HeThongHoTroYeuCauKhachHang/Tuan1/` |
| 6 | dtc245200502 | Nguyễn Tuấn Anh | 20 – Hệ thống thư viện đặt mượn sách phân tán | `Nguyễn Tuấn Anh - dtc245200502/DuAn/DT20_HeThongThuVienDatMuonSachPhanTan/Tuan1/` |
| 7 | dtc245200842 | Nguyễn Hoàng Anh | 20 – Hệ thống thư viện đặt mượn sách phân tán | `Nguyễn Hoàng Anh - dtc245200842/DuAn/DT20_HeThongThuVienDatMuonSachPhanTan/Tuan1/` |
| 8 | dtc245200405 | Lê Nguyễn Ngọc Ánh | 12 – Hệ thống phê duyệt tài liệu phân tán | `Lê Nguyễn Ngọc Ánh - dtc245200405/DuAn/DT12_HeThongPheDuyetTaiLieuPhanTan/Tuan1/` |
| 9 | dtc245200627 | Tạ Hải Đăng | 03 – Hệ thống đặt vé sự kiện phân tán | `Tạ Hải Đăng - dtc245200627/DuAn/DT03_HeThongDatVeSuKienPhanTan/Tuan1/` |
| 10 | dtc245200724 | Nguyễn Thành Đạt | 03 – Hệ thống đặt vé sự kiện phân tán | `Nguyễn Thành Đạt - dtc245200724/DuAn/DT03_HeThongDatVeSuKienPhanTan/Tuan1/` |
| 11 | dtc245200604 | Nguyễn Việt Đô | 13 – Hệ thống quản lý tồn kho đa dịch vụ | `Nguyễn Việt Đô - dtc245200604/DuAn/DT13_HeThongQuanLyTonKhoDaDichVu/Tuan1/` |
| 12 | dtc245200730 | Đỗ Trọng Dũng | 11 – Hệ thống gửi thông báo hàng loạt | `Đỗ Trọng Dũng - dtc245200730/DuAn/DT11_HeThongGuiThongBaoHangLoat/Tuan1/` |
| 13 | dtc245200478 | Trần Trung Dũng | 04 – Hệ thống đặt món và xử lý tại bếp | `Trần Trung Dũng - dtc245200478/DuAn/DT04_HeThongDatMonVaXuLyTaiBep/Tuan1/` |
| 14 | dtc245200873 | Đồng Minh Duy | 12 – Hệ thống phê duyệt tài liệu phân tán | `Đồng Minh Duy - dtc245200873/DuAn/DT12_HeThongPheDuyetTaiLieuPhanTan/Tuan1/` |
| 15 | dtc245200643 | Hà Yến Giang | 12 – Hệ thống phê duyệt tài liệu phân tán | `Hà Yến Giang - dtc245200643/DuAn/DT12_HeThongPheDuyetTaiLieuPhanTan/Tuan1/` |
| 16 | dtc245200551 | Nguyễn Xuân Hải | 07 – Hệ thống hỗ trợ yêu cầu khách hàng | `Nguyễn Xuân Hải - dtc245200551/DuAn/DT07_HeThongHoTroYeuCauKhachHang/Tuan1/` |
| 17 | dtc245200528 | Hoàng Đức Hiếu | 06 – Hệ thống giám sát cảm biến IoT | `Hoàng Đức Hiếu - dtc245200528/DuAn/DT06_HeThongGiamSatCamBienIot/Tuan1/` |
| 18 | dtc245200103 | Lãnh Thị Huệ | 07 – Hệ thống hỗ trợ yêu cầu khách hàng | `Lãnh Thị Huệ - dtc245200103/DuAn/DT07_HeThongHoTroYeuCauKhachHang/Tuan1/` |
| 19 | dtc245200279 | Dương Ngô Hùng | 08 – Hệ thống theo dõi bưu gửi | `Dương Ngô Hùng - dtc245200279/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 20 | dtc225201515 | Nguyễn Danh Hùng | 08 – Hệ thống theo dõi bưu gửi | `Nguyễn Danh Hùng - dtc225201515/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 21 | dtc245200387 | Bùi Quang Huy | 03 – Hệ thống đặt vé sự kiện phân tán | `Bùi Quang Huy - dtc245200387/DuAn/DT03_HeThongDatVeSuKienPhanTan/Tuan1/` |
| 22 | dtc245200822 | Nguyễn Giang Huy | 08 – Hệ thống theo dõi bưu gửi | `Nguyễn Giang Huy - dtc245200822/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 23 | dtc245200686 | Triệu Văn Huy | 11 – Hệ thống gửi thông báo hàng loạt | `Triệu Văn Huy - dtc245200686/DuAn/DT11_HeThongGuiThongBaoHangLoat/Tuan1/` |
| 24 | dtc245200173 | Dương Quốc Huy | 03 – Hệ thống đặt vé sự kiện phân tán | `Dương Quốc Huy - dtc245200173/DuAn/DT03_HeThongDatVeSuKienPhanTan/Tuan1/` |
| 25 | dtc245200714 | Dương Thu Huyền | 08 – Hệ thống theo dõi bưu gửi | `Dương Thu Huyền - dtc245200714/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 26 | dtc245200578 | Trần Duy Khánh | 08 – Hệ thống theo dõi bưu gửi | `Trần Duy Khánh - dtc245200578/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 27 | dtc245200411 | Nguyễn Thị Lam | 20 – Hệ thống thư viện đặt mượn sách phân tán | `Nguyễn Thị Lam - dtc245200411/DuAn/DT20_HeThongThuVienDatMuonSachPhanTan/Tuan1/` |
| 28 | dtc245200402 | Vũ Duy Linh | 20 – Hệ thống thư viện đặt mượn sách phân tán | `Vũ Duy Linh - dtc245200402/DuAn/DT20_HeThongThuVienDatMuonSachPhanTan/Tuan1/` |
| 29 | dtc245200458 | Nguyễn Kim Thành Long | 12 – Hệ thống phê duyệt tài liệu phân tán | `Nguyễn Kim Thành Long - dtc245200458/DuAn/DT12_HeThongPheDuyetTaiLieuPhanTan/Tuan1/` |
| 30 | dtc245200678 | Dương Văn Mạnh | 03 – Hệ thống đặt vé sự kiện phân tán | `Dương Văn Mạnh - dtc245200678/DuAn/DT03_HeThongDatVeSuKienPhanTan/Tuan1/` |
| 31 | dtc245200152 | Nguyễn Đức Mạnh | 04 – Hệ thống đặt món và xử lý tại bếp | `Nguyễn Đức Mạnh - dtc245200152/DuAn/DT04_HeThongDatMonVaXuLyTaiBep/Tuan1/` |
| 32 | dtc245200843 | Đinh Hà Ngọc Minh | 07 – Hệ thống hỗ trợ yêu cầu khách hàng | `Đinh Hà Ngọc Minh - dtc245200843/DuAn/DT07_HeThongHoTroYeuCauKhachHang/Tuan1/` |
| 33 | dtc245200718 | Thân Đình Nguyên | 03 – Hệ thống đặt vé sự kiện phân tán | `Thân Đình Nguyên - dtc245200718/DuAn/DT03_HeThongDatVeSuKienPhanTan/Tuan1/` |
| 34 | dtc245200659 | Giáp Phương Nhung | 08 – Hệ thống theo dõi bưu gửi | `Giáp Phương Nhung - dtc245200659/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 35 | dtc245200722 | Nguyễn Văn Phương | 11 – Hệ thống gửi thông báo hàng loạt | `Nguyễn Văn Phương - dtc245200722/DuAn/DT11_HeThongGuiThongBaoHangLoat/Tuan1/` |
| 36 | dtc245200332 | Trần Thị Thu Phương | 08 – Hệ thống theo dõi bưu gửi | `Trần Thị Thu Phương - dtc245200332/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 37 | dtc245200583 | Nguyễn Thị Quế | 07 – Hệ thống hỗ trợ yêu cầu khách hàng | `Nguyễn Thị Quế - dtc245200583/DuAn/DT07_HeThongHoTroYeuCauKhachHang/Tuan1/` |
| 38 | dtc245200620 | Ngô Thị Như Quỳnh | 13 – Hệ thống quản lý tồn kho đa dịch vụ | `Ngô Thị Như Quỳnh - dtc245200620/DuAn/DT13_HeThongQuanLyTonKhoDaDichVu/Tuan1/` |
| 39 | dtc245200599 | Hoàng Sơn | 04 – Hệ thống đặt món và xử lý tại bếp | `Hoàng Sơn - dtc245200599/DuAn/DT04_HeThongDatMonVaXuLyTaiBep/Tuan1/` |
| 40 | dtc245200351 | Lưu Văn Thành | 13 – Hệ thống quản lý tồn kho đa dịch vụ | `Lưu Văn Thành - dtc245200351/DuAn/DT13_HeThongQuanLyTonKhoDaDichVu/Tuan1/` |
| 41 | dtc245200374 | Tô Văn Thịnh | 12 – Hệ thống phê duyệt tài liệu phân tán | `Tô Văn Thịnh - dtc245200374/DuAn/DT12_HeThongPheDuyetTaiLieuPhanTan/Tuan1/` |
| 42 | dtc245200314 | Trương Văn Đức Trung | 08 – Hệ thống theo dõi bưu gửi | `Trương Văn Đức Trung - dtc245200314/DuAn/DT08_HeThongTheoDoiBuuGui/Tuan1/` |
| 43 | dtc245200427 | Đồng Anh Tuấn | 20 – Hệ thống thư viện đặt mượn sách phân tán | `Đồng Anh Tuấn - dtc245200427/DuAn/DT20_HeThongThuVienDatMuonSachPhanTan/Tuan1/` |
| 44 | dtc245200285 | Đoàn Văn Tuyên | 03 – Hệ thống đặt vé sự kiện phân tán | `Đoàn Văn Tuyên - dtc245200285/DuAn/DT03_HeThongDatVeSuKienPhanTan/Tuan1/` |
=======
# Báo cáo thực hành Bài 7 – Lập trình hướng sự kiện (RabbitMQ + SignalR)

- **Sinh viên thực hiện:** Nguyễn Ngọc Anh
- **MSSV:** `dtc245200932` (4 số cuối: `0932`, mã bài nộp bắt đầu từ `93201`)
- **Node RabbitMQ:** `rabbit@rmq-dtc245200932`

---

## 1. Kết quả thực hiện các bước (B1 – B6)

| Bước | Nội dung thực hiện | Ảnh minh họa |
| :--- | :--- | :--- |
| **B1** | Khởi chạy RabbitMQ với `--hostname rmq-dtc245200932` và kiểm tra trang quản trị Overview | ![B1](anh/B1.png) |
| **B2** | Chạy `PubSubDemo` với 3 subscriber (`order.*`, `user.*`, `#`) và 1 publisher phát 5 sự kiện `EVT-0932-...` | ![B2](anh/B2.png) |
| **B3** | Kiểm tra bảng Bindings của Topic Exchange `demo.events` trên RabbitMQ Management | ![B3](anh/B3.png) |
| **B4** | Chạy toàn hệ thống EduSubmit 7.3 (`Submission.Api`, `Notification.Api`, `Grading.Worker`, `RealtimeClient`) nhận điểm `score=8` qua SignalR cho bài `93201` | ![B4](anh/B4.png) |
| **B5** | Kiểm tra tab Connections trên RabbitMQ thấy rõ `Grading.Worker-dtc245200932` và `Notification.Api-dtc245200932` | ![B5](anh/B5.png) |
| **B6** | Kiểm thử `requests.http` Ca 5 (`GET /api/submissions/93201/notifications`) trả về `200 OK` (`Graded`, `score=8`) | ![B6](anh/B6.png) |

---

## 2. Kết quả 4 thí nghiệm phá thử (PT1 – PT4)

| Ca phá thử | Dự đoán trước khi chạy | Kết quả thực tế | Giải thích nguyên nhân | Ảnh minh họa |
| :--- | :--- | :--- | :--- | :--- |
| **PT1** (Khóa 3 cấp `order.created.v2`) | Subscriber `order.*` sẽ không nhận được; chỉ `order.#` và `#` nhận được. | Đúng như dự đoán: `order.*` bỏ qua, `order.#` và `#` nhận được sự kiện `EVT-0932-f7646d`. | Ký tự `*` trong Topic Exchange chỉ khớp đúng 1 từ (1 cấp), còn `#` khớp 0 hoặc nhiều từ cách nhau bởi dấu chấm. | ![PT1](anh/PT1.png) |
| **PT2** (Tắt `Notification.Api`, nộp 2 bài, bật lại) | Sự kiện chấm xong không bị mất mà nằm chờ trong hàng đợi bền; khi bật lại sẽ tự động nhận đủ 2 sự kiện. | Khi tắt `Notification.Api`, nộp 2 bài `93203` và `93204`, hàng đợi `edusubmit.notifications.submission-graded` giữ `Ready = 2`. Khi bật lại, `Notification.Api` tự nhận ngay cả 2 sự kiện. | Hàng đợi được khai báo `durable: true, autoDelete: false` và bind sẵn với exchange nên broker lưu giữ tin nhắn an toàn khi consumer tạm ngừng. | ![PT2a](anh/PT2a.png) ![PT2b](anh/PT2b.png) |
| **PT3** (Gõ sai `routingKey` thành `"submission.grade"`) | Worker vẫn phát sự kiện bình thường không báo lỗi, nhưng `Notification.Api` không nhận được nên client chờ quá 15 giây. | Worker báo đã phát sự kiện cho bài `93205` (`score=8`), nhưng client hết 15s báo `"Qua thoi gian cho thong bao SubmissionGraded."`. | Broker không tìm thấy hàng đợi nào bind với khóa `"submission.grade"` nên tự động loại bỏ thông điệp (drop) mà không báo lỗi ngược lại cho publisher. | ![PT3](anh/PT3.png) |
| **PT4** (Gửi trùng `EventId` có và không có `TryAdd`) | Khi có `TryAdd`, sự kiện trùng lần 2 bị bỏ qua; khi tắt `TryAdd`, subscriber xử lý 2 lần. | Với `TryAdd`, subscriber in `"Bo qua trung lap: EVT-0932-fe737f"`. Khi comment `TryAdd`, subscriber xử lý `EVT-0932-dd1d10` 2 lần liên tiếp. | Cơ chế *at-least-once delivery* có thể gửi lặp thông điệp; lưu `EventId` vào `ConcurrentDictionary` giúp đảm bảo tính lũy đẳng (idempotency). | ![PT4a](anh/PT4a.png) ![PT4b](anh/PT4b.png) |

---

## 3. Trả lời câu hỏi giải thích

1. **Vì sao `Submission.Api` khi gọi `GET /api/submissions/93201` vẫn trả về trạng thái `Processing` trong khi `Notification.Api` đã trả về `Graded` (`score=8`)?**
   - Theo kiến trúc hướng sự kiện (Event-Driven), `Submission.Api` chỉ làm nhiệm vụ tiếp nhận bài nộp (`93201`), đẩy lệnh chấm vào hàng đợi `edusubmit.grading.jobs` và trả về `202 Accepted` (`Processing`). Sau khi `Grading.Worker` chấm xong lúc `09:39:19`, worker phát sự kiện `SubmissionGradedEvent` lên exchange `edusubmit.submission.events` thay vì gọi ngược lại `Submission.Api`. `Notification.Api` đăng ký nhận sự kiện này nên cập nhật ngay kết quả `Graded` (`score=8`), giúp tách biệt hoàn toàn hai dịch vụ (loose coupling).

2. **Tại sao cần dùng Topic Exchange (`edusubmit.submission.events`) thay vì gửi thẳng vào hàng đợi của `Notification.Api`?**
   - Dùng Topic Exchange giúp mở rộng hệ thống dễ dàng mà không phải sửa code của `Grading.Worker`. Trong tương lai, nếu có thêm dịch vụ thống kê điểm hoặc gửi email phụ huynh, các dịch vụ mới chỉ cần tạo hàng đợi riêng và bind vào `edusubmit.submission.events` với routing key `submission.graded` (hoặc `submission.#`).

3. **Ý nghĩa của việc gọi `BasicPublishAsync` phát sự kiện TRƯỚC rồi mới gọi `BasicAckAsync` xác nhận job trong `Grading.Worker` là gì?**
   - Nhằm đảm bảo không bị mất dữ liệu nếu worker gặp sự cố sập nguồn đột ngột giữa chừng: nếu ack job trước khi phát sự kiện mà worker bị tắt ngay sau đó, bài nộp `93201` sẽ biến mất khỏi hàng đợi chấm mà sự kiện kết quả vẫn chưa được phát đi. Phát sự kiện trước rồi mới ack đảm bảo sự kiện đã tới broker an toàn trước khi xóa job.
>>>>>>> bai7_local/main
