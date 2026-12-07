# Capstone · Bản nháp DPIA · Nhóm NguyenKhanhDuy

> 35 phút trong lớp, hoàn thiện trước Ngày 7. Chọn **một** tính năng thật của CaseCo trong catalog của nhóm (không phải FaceCheck,
> SafeScore). Gợi ý: chia sẻ lịch sử chuyến với đối tác bảo hiểm; ghi âm cuộc gọi tổng đài; gợi ý điểm đến; tệp đối tượng quảng cáo.
> Dùng đúng sáu bước của Lab 6. Thay mọi "…" rồi chạy `python3 -m labkit --capstone`.

## 1 · Mô tả

- Tính năng: **Chia sẻ lịch sử chuyến đi của khách hàng với đối tác bảo hiểm** (nhằm cung cấp dữ liệu quãng đường, khung giờ và khu vực di chuyển để đối tác định giá gói bảo hiểm chuyến đi/bảo hiểm cá nhân) · Bên kiểm soát: **Công ty CaseCo** · Bên xử lý, bên thứ ba: **Công ty Bảo hiểm đối tác** (Bên thứ ba độc lập nhận dữ liệu để định giá bảo hiểm; đồng thời lưu ý rủi ro từ thực tế `lineage.csv` từng có nhân viên xuất `file_excel_doi_tac` gửi thủ công).

## 2 · Luồng dữ liệu

| Từ | Tới | Trường | Việt Nam hay nước ngoài | Bên nhận |
|---|---|---|---|---|
| `app_dat_xe` | `kho_phan_tich` | `khach_id; lich_su_chuyen; vi_tri` | Việt Nam | `CASECO` |
| `kho_phan_tich` | `cong_api_doi_tac_bao_hiem` (hiện trạng rủi ro: `file_excel_doi_tac`) | `khach_id; ho_ten; so_dien_thoai; lich_su_chuyen; vi_tri` | Việt Nam (cần xác minh máy chủ/cloud của đối tác bảo hiểm; nếu lưu ngoài lãnh thổ thì xếp `NUOC_NGOAI`) | `BEN_THU_BA` |
| `cong_api_doi_tac_bao_hiem` | `he_thong_dinh_gia_bao_hiem` | `khach_id; lich_su_chuyen; vi_tri` | Chưa rõ (tạm coi `NUOC_NGOAI` cho tới khi đối tác xác nhận bằng văn bản) | `BEN_THU_BA` |

## 3 · Mục đích và cơ sở pháp lý

| Mục đích | Cơ sở (Điều 9 hay Điều 19) | Trường cần |
|---|---|---|
| Chia sẻ dữ liệu tổng hợp chuyến đi theo yêu cầu chủ động của khách để nhận ưu đãi/gói bảo hiểm phù hợp | `DONG_Y` (Luật 91/2025/QH15, Điều 9 — bắt buộc tự nguyện, riêng biệt cho từng mục đích, không gộp vào điều khoản đặt xe, không bật sẵn, rút lại dễ dàng) | `khach_id; tong_quang_duong_thang; so_chuyen_thang` (không cần tọa độ đón/trả chi tiết) |
| Bán lịch sử chuyến đi chi tiết cho công ty bảo hiểm để thu phí dữ liệu hoặc gửi ngầm không có đồng ý | `KHONG_CO` (vi phạm nghiêm cấm mua bán dữ liệu cá nhân và sai mục đích thu thập ban đầu theo Luật 91/2025/QH15, Điều 3 & Điều 9) | Không có (cấm thực hiện) |

## 4 · Cần thiết

- Trường thu thập mà không mục đích nào cần: `vi_tri` chi tiết điểm đón/điểm trả (dữ liệu cá nhân nhạy cảm — có thể suy ra nơi ở, nơi làm việc, bệnh viện như đã thấy ở bài k-ẩn danh), `ho_ten`, `so_dien_thoai` gửi hàng loạt cho khách chưa đăng ký mua bảo hiểm, và toàn bộ bản sao thủ công `file_excel_doi_tac`.
- Cách ít xâm phạm hơn đã cân nhắc: (1) Không gửi lịch sử chuyến chi tiết hay tọa độ GPS; chỉ tính toán **chỉ số tổng hợp tại CaseCo** (tổng số km/tháng, số chuyến/tháng, tỷ lệ đi giờ cao điểm) và chỉ truyền qua API mã hóa cho những khách hàng đã chủ động bấm chọn tham gia (opt-in); (2) Không dùng file Excel xuất thủ công; (3) Cho phép khách tự xem và tải báo cáo chuyến đi để tự nộp cho bảo hiểm nếu muốn, thay vì CaseCo truyền trực tiếp.

## 5 · Rủi ro cho người có dữ liệu

| Rủi ro | Khả năng (1–3) | Mức hại (1–3) | Biện pháp | Owner | Điểm sau |
|---|---:|---:|---|---|---:|
| Lộ dữ liệu vị trí/lịch sử di chuyển nhạy cảm do xuất file Excel thủ công (`file_excel_doi_tac`) hoặc truyền không mã hóa | 3 | 3 | Cấm hoàn toàn việc xuất Excel gửi đối tác; yêu cầu đối tác xóa ngay file tháng 9/2026 kèm biên bản xác nhận; chỉ truyền qua API mã hóa nếu được duyệt | Giám đốc Sản phẩm Khách hàng | 1 |
| Chia sẻ hoặc bán dữ liệu chuyến đi sai mục đích ban đầu khi chưa có sự đồng ý hợp lệ (vi phạm Điều 3, Điều 9 Luật 91/2025) | 3 | 3 | Cấm mọi hình thức bán dữ liệu; chỉ chia sẻ cho khách chủ động opt-in trên màn hình đồng ý đạt đủ 5 tiêu chí (như Màn hình B); ghi nhật ký bằng chứng đồng ý | Giám đốc Kinh doanh Đối tác | 2 |
| Đối tác bảo hiểm dùng dữ liệu lịch sử chuyến để phân biệt đối xử, tăng phí hoặc từ chối bồi thường bất lợi cho khách (ví dụ thấy khách hay đi bệnh viện) | 2 | 3 | Không truyền điểm đến/tọa độ chi tiết, chỉ truyền chỉ số tổng hợp quãng đường; ký thỏa thuận chia sẻ dữ liệu cấm dùng cho mục đích ngoài báo giá và cấm chia sẻ tiếp cho bên thứ tư | Trưởng bộ phận Pháp chế và Tuân thủ | 2 |
| Khách yêu cầu xóa hoặc rút đồng ý (Điều 5 Nghị định 356/2025) nhưng không xóa được bản sao đã gửi sang đối tác | 3 | 2 | Gắn danh sách đối tác vào `ban-do-muc-dich.csv` và `lineage.csv`; ràng buộc hợp đồng yêu cầu đối tác xóa trong vòng 15–20 ngày khi nhận thông báo từ CaseCo | Giám đốc Vận hành Khách hàng | 2 |
| Chuyển dữ liệu ra nước ngoài trái phép nếu đối tác bảo hiểm lưu trữ trên đám mây nước ngoài mà thiếu hồ sơ Mẫu 09 | 2 | 3 | Bắt buộc đối tác xác nhận vị trí máy chủ bằng văn bản; nếu có yếu tố nước ngoài phải lập hồ sơ chuyển dữ liệu ra nước ngoài (Mẫu 09) gửi A05 trong 60 ngày | Trưởng bộ phận Pháp chế và Tuân thủ | 2 |

## 6 · Kết luận

- Kết luận (chấp nhận, chấp nhận có điều kiện, dừng): **`DUNG` (Dừng triển khai)** phương án chia sẻ lịch sử chuyến chi tiết và chấm dứt ngay việc xuất `file_excel_doi_tac`. Chỉ xem xét trình DPIA lại ở phiên bản mới nếu thiết kế lại theo mô hình **opt-in tự nguyện** (không mua bán dữ liệu), chỉ truyền **chỉ số tổng hợp không chứa tọa độ/điểm đến** qua API mã hóa, có hợp đồng ràng buộc mục đích/quyền xóa với đối tác bảo hiểm và hoàn tất xác minh vị trí máy chủ.
- Soát chéo: owner trong DPIA trùng owner trong RACI, catalog, phân loại? Có — các owner đều là **chức danh nghiệp vụ** (*Giám đốc Sản phẩm Khách hàng*, *Giám đốc Kinh doanh Đối tác*, *Giám đốc Vận hành Khách hàng*, *Trưởng bộ phận Pháp chế và Tuân thủ*), thống nhất với mô hình phân tách Owner (nghiệp vụ) và Custodian (Data Engineering/IT) của CaseCo từ Ngày 2–5.
- Người ký: **Giám đốc Sản phẩm Khách hàng** (Owner nghiệp vụ) · **Trưởng bộ phận Pháp chế và Tuân thủ** (Nhân sự bảo vệ dữ liệu) · Ngày: 07/12/2026
