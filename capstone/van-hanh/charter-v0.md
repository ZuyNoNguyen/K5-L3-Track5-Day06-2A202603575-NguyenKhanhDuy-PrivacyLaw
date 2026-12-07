# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã nộp ở Checkpoint 1 (Ngày 2–5) từ fork Ngày 5, kể cả phần sửa theo phản hồi. Ngày 6 điền mục "Bảo vệ dữ liệu cá nhân". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

- Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): (1) Ghép tài xế, tính cước và vận hành chuyến đi dùng `THOA_THUAN` (Điều 19 khoản 1 điểm d); (2) Lưu trữ hóa đơn điện tử và chứng từ thanh toán dùng `LUAT_KHAC` (Điều 19 khoản 1 điểm đ, theo Luật Kế toán 88/2015 Điều 41); (3) Gửi SMS tiếp thị, tạo tệp quảng cáo và huấn luyện mô hình gợi ý điểm đến dùng `DONG_Y` (Điều 9).
- Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): Xin đồng ý riêng biệt cho từng mục đích bằng ô chưa tick sẵn (như Màn hình B), thông báo rõ loại dữ liệu, mục đích, bên nhận và cách rút trước khi tick; không ép đồng ý mới được đặt xe; lưu nhật ký bằng chứng gồm mã người dùng, thời điểm, phiên bản nội dung thông báo; cho phép tắt/rút lại ngay trong Cài đặt ứng dụng dễ như lúc bật.
- Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: Tiếp nhận qua mục Quyền riêng tư trên app, tổng đài và email `dpo@caseco.vn`; xác minh danh tính qua tài khoản đăng nhập/OTP trước khi xử lý; **Giám đốc Vận hành Khách hàng** chịu trách nhiệm theo dõi hạn trên toàn bộ hệ thống và bản sao trong [ban-do-muc-dich.csv](../../ngay-06/ban-do-muc-dich.csv) (kể cả bản sao phát hiện qua lineage); tuân thủ thời hạn Nghị định 356 Điều 5: phản hồi trong **2 ngày làm việc**, thực hiện trong **10/15 ngày** (xem, sửa, cung cấp), **15/20 ngày** (rút đồng ý, phản đối, hạn chế) và **20/30 ngày** (xóa, giữ lại `he_thong_ke_toan` theo luật).
- Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: (1) `danh_sach_quang_cao` (nền tảng quảng cáo nước ngoài) và `sao_luu` (đám mây Singapore) của app khách; (2) `app_tai_xe → facecheck_sg` (API FaceCheck Singapore) và `kho_tai_xe → sao_luu_cloud_sg` (Singapore) của tính năng FaceCheck/SafeScore; (3) `app_tai_xe → sdk_phan_tich_ben_thu_ba` (chưa rõ vị trí máy chủ, đề xuất gỡ bỏ). Tình trạng: đang lập Hồ sơ đánh giá tác động chuyển dữ liệu ra nước ngoài (Mẫu 09 kèm 01a/01b theo Nghị định 356 Điều 18) để nộp A05 – Bộ Công an đúng hạn 60 ngày (Luật 91 Điều 20) và có lộ trình đưa sao lưu về vùng Việt Nam.
- DPIA đã làm, kết luận, rủi ro còn lại và người ký: Đã hoàn thành DPIA cho FaceCheck & SafeScore tại [dpia.md](../../ngay-06/dpia.md) với kết luận **`CHAP_NHAN_CO_DIEU_KIEN`** (6 điều kiện bắt buộc trước khi triển khai, rủi ro còn lại cao nhất mức 3/9 do bản chất sinh trắc học, người ký: Giám đốc Vận hành Tài xế & DPO) và bản nháp DPIA cho tính năng chia sẻ lịch sử chuyến với đối tác bảo hiểm tại [dpia-nhap.md](../dpia-nhap.md) với kết luận **`DUNG`** phương án chia sẻ dữ liệu thô/Excel.
- Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): Áp dụng khái quát hóa thuộc tính gần định danh theo [khai-quat.json](../../ngay-06/khai-quat.json) (đạt k ≥ 3 cho bảng mẫu 12 dòng; mục tiêu k ≥ 5, l ≥ 2 và tỷ lệ bỏ dòng ≤ 5% cho tập công bố lớn), luôn kiểm tra **l-đa dạng** để tránh lộ thông tin nhạy cảm theo nhóm đồng nhất và chỉ chia sẻ dữ liệu tổng hợp khi không cần định danh cá nhân.
- Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: **Trưởng bộ phận Pháp chế và Tuân thủ (DPO)** là đầu mối bảo vệ dữ liệu cá nhân (`dpo@caseco.vn`), chịu trách nhiệm tiếp nhận báo cáo sự cố từ nội bộ và bên xử lý (trong 24 giờ), thông báo cho chủ thể bị ảnh hưởng trong **72 giờ** đối với dữ liệu nhạy cảm/vị trí/sinh trắc, báo cáo A05 theo Mẫu 08 và lưu hồ sơ vi phạm tối thiểu **5 năm** (Nghị định 356 Điều 28–29).
