# Lab 6 · Ghi kết quả · Nhóm NguyenKhanhDuy

> Ghi đúng kết quả máy in ra. Mỗi "…" phải được thay trước khi chạy `python3 -m labkit`.

## Chu trình 1 · Cơ sở pháp lý

- Việc nhóm cãi nhau lâu nhất (mã H7), và kết luận sau khi chữa: H7 dùng số chuyến đã gộp theo quận (không còn định danh từng cá nhân) để điều phối xe → kết luận `DUOC` (`THOA_THUAN`, nguyên tắc `TOI_THIEU;AN_TOAN`) vì đã tổng hợp ẩn danh và phục vụ trực tiếp vận hành dịch vụ.
- Một việc cùng dữ liệu nhưng khác mục đích thì khác kết luận (nêu cặp mã): H1 và H2 (hoặc H1 và H5) — đều dùng dữ liệu chuyến đi/vị trí, nhưng H1 để ghép tài xế & tính cước (`DUOC`, `THOA_THUAN`), còn H2 để gửi SMS tiếp thị khi chưa đồng ý (`KHONG`, thiếu `DONG_Y`) và H5 bán cho công ty bảo hiểm (`KHONG`, `KHONG_CO`).
- Màn hình đồng ý duy nhất hợp lệ, và điều kiện hỏng của màn hình C: Màn hình **B** là duy nhất hợp lệ; màn hình **C** hỏng điều kiện **tự nguyện (`tu_nguyen`)** vì bấm "Để sau" thì tài xế bị chặn không nhận được cuốc nào.

## Chu trình 2 · Yêu cầu của chủ thể

| Yêu cầu | Hạn thực hiện máy tính | Tình trạng máy in | Nhóm có đồng ý không |
|---|---|---|---|
| Y02 (xóa) | 05/12 (30 ngày) | phản hồi trễ 3 ngày | Đồng ý: có bên xử lý/bên thứ ba nên hạn xóa là 30 ngày (xong 04/12 kịp hạn), nhưng phản hồi 12/11 trễ 3 ngày so với hạn 09/11 (2 ngày làm việc); cần kiểm tra đã yêu cầu xóa cả `file_excel_doi_tac` và `sao_luu` chưa. |
| Y05 (phản đối dùng để huấn luyện) | 12/12 (15 ngày) | phản hồi trễ 1 ngày; CHƯA XONG · còn 4 ngày | Đồng ý: `tap_huan_luyen_goi_y` là nội bộ CaseCo nên hạn 15 ngày (12/12), phản hồi trễ 1 ngày và cần gấp rút loại dữ liệu K144 trước hạn. |
| Y06 (rút đồng ý tiếp thị) | 23/12 (20 ngày) | CHƯA PHẢN HỒI · TRỄ; CHƯA XONG · còn 15 ngày | Đồng ý: nhận qua tổng đài ngày 03/12 nhưng chưa phản hồi nên đã trễ hạn 07/12; có bên xử lý/bên thứ ba (`cong_cu_sms`, `danh_sach_quang_cao`) nên hạn thực hiện 20 ngày (23/12). |
| Y08 (xóa) | 30/12 (30 ngày) | CHƯA XONG · còn 22 ngày | Đồng ý: phản hồi đúng hạn (01/12), có bên ngoài nên hạn xóa 30 ngày (30/12), cần thực hiện xóa trên 9 hệ thống và giữ lại `he_thong_ke_toan` theo luật. |

- Bản sao mà lineage cho thấy nhưng bản đồ ban đầu không có: `file_excel_doi_tac` (một nhân viên xuất file Excel từ `kho_phan_tich` gửi cho đối tác bảo hiểm tháng 9/2026, không nằm trong danh sách hệ thống chính thức `he-thong.csv`).
- Khách Y02 đòi xóa, hệ thống nào phải giữ lại và vì sao: `he_thong_ke_toan` phải giữ lại (nhưng ngừng dùng cho mọi mục đích khác) vì pháp luật kế toán và thuế bắt buộc lưu trữ hóa đơn điện tử và chứng từ thanh toán tối thiểu 10 năm (Luật Kế toán 88/2015/QH13, Điều 41; Luật Quản lý thuế 38/2019/QH14).

## Chu trình 3 · k-ẩn danh

- Quy tắc khái quát cho bảng 12 dòng, k và l máy in: `tuoi: {"khoang": 10}`, `quan: "giu"`, `gioi_tinh: "giu"` → máy in `12 dòng · 4 nhóm · k = 3 · l = 1 · bỏ 0 dòng (0.0%)` (**ĐẠT**, ghi ra `ket-qua/cong-bo-12.csv`).
- Nhóm nào vẫn lộ dù đã 3-ẩn danh, vì sao: Nhóm **`30–39 · Quận 3 · Nữ`** (3 người) vẫn lộ thông tin nhạy cảm vì cả 3 người trong nhóm đều có cùng điểm đến là **`Bệnh viện Ung bướu`** (`l = 1`, vi phạm l-đa dạng / tấn công đồng nhất — chỉ cần biết một người là nữ 30–39 tuổi ở Quận 3 là biết chắc chắn điểm đến của họ).
- (Mở rộng, nếu làm) quy tắc cho tập 300 chuyến, k, l, tỷ lệ dòng bị bỏ: Không áp dụng (tập trung đạt mục tiêu chính cho bảng 12 dòng).

## Lab 6 · DPIA

- Số chặng ra nước ngoài máy tìm được: **3 chặng** (`app_tai_xe → facecheck_sg`, `kho_tai_xe → sao_luu_cloud_sg`, `app_tai_xe → sdk_phan_tich_ben_thu_ba` chưa rõ máy chủ) · số trường thu thừa: **2 trường** (`danh_ba_dien_thoai`, `danh_sach_ung_dung`).
- Rủi ro còn lại cao nhất sau biện pháp: **3** (`R1` – lộ dữ liệu sinh trắc học: khả năng 1 × mức hại 3) · kết luận trong `dpia.md`: **`CHAP_NHAN_CO_DIEU_KIEN`**.
- Câu hỏi nhóm muốn gửi Pháp chế: (1) Việc dùng `THOA_THUAN` (Điều 19.1.d Luật 91/2025) cho xác thực khuôn mặt FaceCheck và chấm điểm SafeScore xếp chuyến có cần bổ sung phụ lục hợp đồng hợp tác tài xế hay bắt buộc có cơ chế lựa chọn thay thế cho tài xế từ chối? (2) FaceCheck/SafeScore có thuộc hệ thống AI rủi ro cao cần đánh giá bổ sung theo Luật Trí tuệ nhân tạo 134/2025 không?

**Kết luận:** Tuân thủ quyền riêng tư không chỉ là kiểm soát truy cập mà bắt đầu từ việc xác định đúng cơ sở pháp lý cho từng mục đích, theo dõi đủ bản sao qua lineage, hiểu giới hạn của ẩn danh hóa (l-đa dạng) và lập DPIA thực chất trước khi triển khai tính năng có dữ liệu nhạy cảm hoặc chuyển ra nước ngoài. Đối với FaceCheck và SafeScore, chỉ chấp nhận triển khai có điều kiện sau khi gỡ SDK thu thừa, loại bỏ điều khoản cải thiện mô hình của FaceCheck, giới hạn thu GPS khi đang chở khách, đặt thời hạn lưu và hoàn tất hồ sơ chuyển dữ liệu ra nước ngoài gửi A05.
