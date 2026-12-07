# DPIA · FaceCheck và SafeScore · Nhóm NguyenKhanhDuy

> Mẫu cho Lab 6. Thay mọi "…" bằng nội dung thật. Các bảng chi tiết nằm trong `luong-du-lieu.csv`, `muc-dich.csv`, `rui-ro.csv`;
> ở đây chỉ viết phần máy không tính được. Chạy `python3 scripts/kiem_dpia.py` để soát.
>
> Thứ tự các mục bám nội dung báo cáo đánh giá tác động (Mẫu số 10; Nghị định 356/2025, Điều 19 khoản 3):
> thông tin các bên → mô tả mục đích, loại dữ liệu, hoạt động xử lý, sơ đồ luồng → đánh giá tuân thủ → rủi ro, hậu quả
> → biện pháp giảm thiểu → kết luận. Hồ sơ thật gửi cơ quan chuyên trách trong 60 ngày kể từ khi bắt đầu xử lý (Luật 91, Điều 21), kèm Mẫu 02a/02b, hợp đồng xử lý dữ liệu và
> các chính sách liên quan; lab chỉ làm phần báo cáo.

## 1 · Mô tả

- Tính năng làm gì, cho ai, từ khi nào: **FaceCheck** (quét khuôn mặt tài xế đối chiếu CCCD để chống cho mượn tài khoản) và **SafeScore** (thu thập GPS, tốc độ, gia tốc để tính điểm an toàn hằng tuần, xếp mức ưu tiên chuyến đi và xét thưởng/kỷ luật), áp dụng cho toàn bộ tài xế trên app tài xế CaseCo, dự kiến triển khai từ Quý 4/2026 (sau vụ 41 trường hợp cho mượn tài khoản và 3 khiếu nại lái xe nguy hiểm Quý 3/2026).
- Bên kiểm soát dữ liệu: Công ty CaseCo · Bên xử lý (nhà cung cấp): FaceCheck Pte. Ltd. (Singapore), nhà cung cấp dịch vụ đám mây sao lưu (vùng Singapore) · Bên thứ ba: nhà cung cấp SDK phân tích trên app tài xế.
- Số tài xế bị ảnh hưởng (ước lượng): Toàn bộ đội ngũ tài xế đang hoạt động của CaseCo (ước tính hàng nghìn đến hàng chục nghìn tài xế, dữ liệu xử lý liên tục hằng ngày).

## 2 · Mục đích, loại dữ liệu và luồng

- Bảng mục đích ở `muc-dich.csv`, luồng ở `luong-du-lieu.csv`, sơ đồ máy sinh ở `ket-qua/dpia-tom-tat.md`.
- Dữ liệu cá nhân nhạy cảm trong luồng (chép dòng máy in) và vì sao mỗi loại là nhạy cảm: `anh_cccd`, `anh_khuon_mat`, `danh_sach_ung_dung`, `toa_do_gps`, `vector_khuon_mat`. Trong đó: `anh_khuon_mat` và `vector_khuon_mat` là dữ liệu sinh trắc học đặc thù không thể thay đổi; `anh_cccd` là hình ảnh giấy tờ tùy thân; `toa_do_gps` là dữ liệu vị trí cá nhân xác định qua dịch vụ định vị thời gian thực; `danh_sach_ung_dung` là dữ liệu theo dõi hành vi trên không gian mạng.

## 3 · Cần thiết và cân xứng

- Quét mặt mỗi ca có cần không, hay mỗi tuần, hay chỉ khi có dấu hiệu bất thường? Vì sao: **Không cần quét mỗi ca.** Với 41 vụ cho mượn tài khoản trong cả một quý, việc ép toàn bộ tài xế quét sinh trắc học đầu mỗi ca là không cân xứng. Phương án ít xâm phạm hơn: chỉ quét xác thực ngẫu nhiên theo rủi ro (ví dụ khi đổi thiết bị, đăng nhập bất thường, có khiếu nại hành khách không khớp tài xế) hoặc định kỳ thưa hơn (mỗi 1–2 tuần).
- Có cần gửi `anh_cccd` sang nhà cung cấp không, hay chỉ lần đầu: **Không cần gửi `anh_cccd` lặp lại mỗi ca.** Chỉ cần đối chiếu `anh_cccd` một lần duy nhất lúc đăng ký/kích hoạt để tạo `vector_khuon_mat` gốc được mã hóa; các lần xác thực sau chỉ so khớp với vector gốc đã lưu, giảm rủi ro lộ giấy tờ tùy thân.
- GPS mỗi giây kể cả lúc không chở khách có cần không: **Không cần và vi phạm nghiêm trọng nguyên tắc tối thiểu hóa.** Khi tài xế không chở khách (ngoài giờ làm hoặc đang nghỉ), CaseCo không có cơ sở để giám sát vị trí cá nhân. Chỉ được thu `toa_do_gps`, `toc_do` và `gia_toc` (ở tần suất hợp lý, ví dụ 1–5 Hz thay vì 50 lần/giây) **trong thời gian đang nhận/chở khách**.
- Những trường máy báo "thu thừa", nhóm xử lý thế nào: Hai trường thu thừa là `danh_ba_dien_thoai` (chứa dữ liệu cá nhân của người thứ ba không liên quan) và `danh_sach_ung_dung` (dữ liệu nhạy cảm về hành vi) do SDK phân tích bên thứ ba bật mặc định. **Xử lý:** Tắt ngay cấu hình mặc định hoặc gỡ bỏ hoàn toàn SDK này trước khi phát hành, đồng thời yêu cầu bên cung cấp SDK xóa dữ liệu đã thu (nếu có).
- Điều khoản "nhà cung cấp dùng ảnh để cải thiện mô hình": chấp nhận, đàm phán lại hay từ chối: **Từ chối và bắt buộc đàm phán loại bỏ khỏi hợp đồng.** FaceCheck chỉ là Bên xử lý dữ liệu cho CaseCo, không có quyền tự ý dùng ảnh sinh trắc học của tài xế cho mục đích thương mại riêng (cải thiện mô hình AI), kể cả dưới danh nghĩa "ẩn danh hóa" vì dữ liệu khuôn mặt rất khó ẩn danh triệt để và không có sự đồng ý tự nguyện của tài xế.

## 4 · Chuyển ra nước ngoài

- Các chặng ra nước ngoài nhóm tìm được: (1) `app_tai_xe` → `facecheck_sg` (API FaceCheck Pte. Ltd. tại Singapore: truyền `anh_khuon_mat`, `anh_cccd`); (2) `kho_tai_xe` → `sao_luu_cloud_sg` (sao lưu đám mây hằng đêm vùng Singapore: chứa toàn bộ dữ liệu sinh trắc, CCCD, GPS, điểm an toàn); (3) `app_tai_xe` → `sdk_phan_tich_ben_thu_ba` (chưa rõ vị trí máy chủ, tạm xếp là nước ngoài và đề xuất gỡ bỏ).
- Hồ sơ cần lập, gửi ai, hạn bao lâu: Phải lập **Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài** (báo cáo Mẫu số 09, nộp kèm Mẫu 01a/01b và hợp đồng xử lý dữ liệu/thỏa thuận ràng buộc trách nhiệm với bên nhận tại nước ngoài theo Nghị định 356/2025/NĐ-CP, Điều 18), gửi **Cục An ninh mạng và phòng, chống tội phạm sử dụng công nghệ cao (A05) – Bộ Công an** trong thời hạn **60 ngày** kể từ ngày đầu tiên chuyển dữ liệu ra nước ngoài (Luật 91/2025/QH15, Điều 20).

## 5 · Quyền của tài xế

- Tài xế được biết những gì trước khi bật tính năng: Thông báo minh bạch bằng tiếng Việt dễ hiểu về: loại dữ liệu thu thập (nêu rõ dữ liệu nhạy cảm: sinh trắc học, GPS), từng mục đích xử lý, cơ sở pháp lý, tên và nơi đặt máy chủ của bên xử lý (FaceCheck Pte. Ltd. tại Singapore), thời hạn lưu trữ, tác động của điểm an toàn đến xếp chuyến/thưởng/kỷ luật và cách thực hiện quyền khiếu nại.
- Tài xế khiếu nại điểm an toàn hoặc khóa tài khoản sai ở đâu, ai xem lại: Tài xế gửi khiếu nại trực tiếp trên mục Hỗ trợ/Khiếu nại của app tài xế hoặc tổng đài ưu tiên; **Đội Vận hành Tài xế** (con người, thuộc quản lý của Giám đốc Vận hành Tài xế) phải rà soát thủ công và phản hồi trong vòng 24 giờ, có quyền mở khóa tạm thời hoặc điều chỉnh điểm nếu phát hiện lỗi cảm biến/nhận diện.
- Thời hạn lưu ảnh, vector, GPS và việc khi hết hạn: Xóa `anh_khuon_mat` đầu vào ngay sau khi xác thực xong (tối đa 24 giờ, cả phía CaseCo và FaceCheck); lưu `vector_khuon_mat` trong thời gian tài xế còn hợp tác và xóa trong 30 ngày sau khi chấm dứt hợp tác; xóa `toa_do_gps`, `toc_do`, `gia_toc` chi tiết sau 90 ngày (chỉ giữ `diem_an_toan` tổng hợp trong 12 tháng phục vụ đối soát thưởng/kỷ luật). Khi hết hạn phải xóa tự động, ghi nhật ký bằng chứng xóa và đồng bộ xóa sang bản sao lưu.
- Tài xế rút đồng ý hoặc phản đối ở đâu, CaseCo phải phản hồi và thực hiện trong bao lâu (Nghị định 356, Điều 5), và việc phải báo tới FaceCheck: Tài xế gửi yêu cầu phản đối/hạn chế/xóa ngay trong mục Cài đặt quyền riêng tư trên app hoặc qua email tới Nhân sự bảo vệ dữ liệu (`dpo@caseco.vn`). Theo Nghị định 356/2025 Điều 5, CaseCo phải **phản hồi trong 2 ngày làm việc**; thực hiện trong **15 ngày** (hoặc **20 ngày** nếu có bên xử lý/bên thứ ba như FaceCheck tham gia) đối với yêu cầu phản đối/rút đồng ý/hạn chế, và **20 ngày** (hoặc **30 ngày** nếu có bên ngoài) đối với yêu cầu xóa; CaseCo có nghĩa vụ thông báo ngay cho FaceCheck Pte. Ltd. để đồng bộ xóa/ngừng xử lý.
- Nếu ảnh, vector hoặc GPS bị lộ: báo tài xế trong bao lâu, báo cơ quan nào theo mẫu nào, lưu hồ sơ vi phạm bao lâu, FaceCheck phải báo CaseCo thế nào (Nghị định 356, Điều 28–29): Khi phát hiện lộ dữ liệu sinh trắc học hoặc vị trí GPS, CaseCo phải **thông báo cho tài xế bị ảnh hưởng trong vòng 72 giờ** kể từ khi phát hiện (Nghị định 356, Điều 29.1.a); **thông báo cho cơ quan chuyên trách bảo vệ dữ liệu cá nhân (A05 – Bộ Công an) theo Mẫu số 08** (nêu tính chất vụ việc, loại và số lượng dữ liệu, đầu mối liên hệ, hậu quả và biện pháp khắc phục – Điều 28); **lưu trữ hồ sơ vi phạm tối thiểu 5 năm** sau khi khắc phục (Điều 29.1.c). Trong hợp đồng DPA, FaceCheck Pte. Ltd. (Bên xử lý) bắt buộc phải báo ngay cho CaseCo (ví dụ trong vòng 24 giờ kể từ khi phát hiện sự cố) để CaseCo kịp tuân thủ hạn 72 giờ.

## 6 · Kết luận

**Kết luận:** CHAP_NHAN_CO_DIEU_KIEN

<!-- Một trong: CHAP_NHAN · CHAP_NHAN_CO_DIEU_KIEN · DUNG -->

- Điều kiện kèm theo (nếu có): Không triển khai đại trà cho tới khi hoàn thành đủ 6 điều kiện: (1) Gỡ bỏ hoặc tắt hoàn toàn quyền thu `danh_ba_dien_thoai` và `danh_sach_ung_dung` của SDK phân tích bên thứ ba; (2) Đàm phán lại hợp đồng DPA với FaceCheck: loại bỏ điều khoản dùng ảnh cải thiện mô hình, giảm thời hạn lưu ảnh đầu vào từ 90 ngày xuống tối đa 24 giờ, ràng buộc báo sự cố trong 24 giờ; (3) Sửa luồng FaceCheck: chỉ dùng `anh_cccd` lần đầu, chuyển sang quét theo rủi ro/định kỳ thay vì mỗi ca và có phương án xác thực dự phòng; (4) Giới hạn SafeScore chỉ thu GPS/tốc độ/gia tốc khi đang nhận/chở khách và bổ sung kênh khiếu nại có con người rà soát trong 24 giờ; (5) Thiết lập lịch lưu giữ và tự động xóa dữ liệu; (6) Chuyển sao lưu về vùng Việt Nam và chuẩn bị sẵn hồ sơ DPIA (Mẫu 10) + hồ sơ chuyển dữ liệu ra nước ngoài (Mẫu 09) để nộp A05 đúng hạn 60 ngày.
- Rủi ro còn lại cao nhất và vì sao chấp nhận được hoặc không: Rủi ro còn lại cao nhất là **R1 (điểm 3 = 1 × 3)** — nguy cơ lộ dữ liệu sinh trắc học có mức hại luôn ở mức cao (3) vì khuôn mặt không thể thay đổi được; tuy nhiên sau khi đã giảm khả năng xảy ra xuống mức thấp (1) bằng mã hóa đầu cuối, xóa ảnh đầu vào sau 24 giờ, hợp đồng DPA chặt chẽ và quy trình báo vi phạm 72 giờ, mức rủi ro còn lại (3/9) là chấp nhận được nếu đáp ứng đủ các điều kiện kèm theo.
- Người ký (owner nghiệp vụ): Giám đốc Vận hành Tài xế · Nhân sự bảo vệ dữ liệu: Trưởng bộ phận Pháp chế và Tuân thủ (DPO) · Ngày: 07/12/2026
