# Charter quản trị dữ liệu CaseCo · v0 · Bàn 1

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  |  | A | C | I | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I | C | A | C | C |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C |  |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | C | I | C | I | R | C | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

Nguồn RACI [Lab Hội đồng Ngày 2](https://github.com/VOX304/K5-L3-Track5-Day02-NhomFirstTable-GovernanceCouncil/blob/4831d135cbfb0980fd3418d47fad0cba9b7fcfee/ngay-02/lab-hoi-dong.md#raci-5-quyết-định). Xem [bảng soát chéo owner](../checkpoint-1.md#soát-chéo-owner) để đối chiếu quyền quyết định về cước với phạm vi sở hữu trường dữ liệu.

## Glossary & catalog

- **Ai sở hữu chương trình catalog (chức danh):** Chủ tịch hội đồng dữ liệu chịu trách nhiệm bảo trợ và phê duyệt chuẩn chung; Steward dữ liệu trưởng (Lead Data Steward) sở hữu vận hành hằng ngày của catalog và glossary.
- **Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`):** 8/11 dòng (72,7%) tại mốc cuối buổi Lab 3 ngày 02/12/2026 (3 bảng tài xế chưa điền owner), và nâng lên 11/11 dòng (100%) sau khi hoàn thiện golden record tài xế ngày 02/12/2026.
- **Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm):** Đạt 100% độ phủ "đủ cả ba" cho toàn bộ bộ dữ liệu thuộc nhóm CDE và báo cáo Ban điều hành (hạn 02/03/2027), đồng thời duy trì ít nhất 95% bảng trong nhóm này vượt qua kiểm tra lấy mẫu chất lượng mô tả định kỳ hằng quý (không sai đơn vị, không sai nguồn, không còn nhãn `[AI, chưa duyệt]`).
- **Quy tắc mô tả do AI viết:** Mọi mô tả do AI soạn chưa qua người kiểm tra bắt buộc mở đầu bằng `[AI, chưa duyệt]` và không được tính vào chỉ số độ phủ; Steward của miền dữ liệu phải đọc, đối chiếu dữ liệu thực tế (đặc biệt đơn vị tiền tệ và quy tắc lọc), chỉnh sửa rồi mới bỏ tiền tố để nhận trách nhiệm. AI tuyệt đối không tự chọn owner, steward, cột dữ liệu cá nhân hay CDE, và không được đưa giá trị thật của cột chứa PII (họ tên, số điện thoại, tài khoản ngân hàng) vào prompt.
- **Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào):** Bất kỳ khối nghiệp vụ hoặc steward nào có thể tạo đề xuất ở trạng thái `Nháp` (`Draft`), gửi Steward miền rà soát ba thành phần (sự kiện, khoảng thời gian, hệ thống nguồn) sang trạng thái `Chờ duyệt` (`Pending Review`). Thuật ngữ dùng trong một khối do Trưởng khối sở hữu duyệt; thuật ngữ dùng chung nhiều khối do Chủ tịch hội đồng dữ liệu ký duyệt sang trạng thái `Đã duyệt` (`Approved`) kèm số phiên bản và ngày hiệu lực; thuật ngữ cũ chuyển sang `Ngừng dùng` (`Deprecated`) có ghi chú ánh xạ.
- **Nhịp rà lại catalog và glossary:** Rà soát nhanh hằng tháng đối với các bảng phát sinh mới hoặc thay đổi schema/SQL (kèm chạy lại `scripts/lineage.py --ghi`); rà soát toàn diện hằng quý trước kỳ họp Hội đồng dữ liệu để kiểm tra owner còn đương nhiệm, mô tả khớp thực tế và thuật ngữ không bị lỗi thời.
- **Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào:** Độ phủ có thể bị làm đẹp bằng cách dùng AI sinh hàng loạt mô tả trôi chảy nhưng sai ngữ nghĩa (ví dụ ghi `so_tien` là VND trong khi có dòng `nghin_VND`), điền mô tả chung chung, hoặc gán đại một chức danh/IT làm owner để đủ số lượng. Nhóm chặn bằng 3 cơ chế: (1) chỉ tính mô tả đã bỏ nhãn `[AI, chưa duyệt]` có ghi nhận người duyệt; (2) tự động từ chối owner là phòng ban/IT/Data Engineering qua `labkit`; (3) kết hợp chỉ số chất lượng lấy mẫu ngẫu nhiên 10% bảng mỗi quý và đối chiếu trực tiếp với báo cáo thực tế.

[Nguồn Ngày 3](https://github.com/congcoderht/K5-L3-Track5-Day03-Nhom1B-MetadataCatalog/blob/86984f095cb6464756164179c5d21f82a90098c4/capstone/van-hanh/charter-v0.md)

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng khối Vận hành
- CDE trọng yếu và số quy tắc của mỗi CDE: 5 CDE trọng yếu (14 quy tắc tổng cộng trong `capstone/chat-luong/quy-tac-cde.md` và `capstone/chat-luong/dq_rules.sql`, phủ đủ 6 chiều): `chuyen_di.gia_cuoc_vnd` (3 quy tắc: DQ-R01, DQ-R02, DQ-R07; Owner: Trưởng khối Tài chính), `chuyen_di.trang_thai` (2 quy tắc: DQ-R03, DQ-R04; Owner: Trưởng khối Vận hành), `chuyen_di.tai_xe_id` (2 quy tắc: DQ-R05, DQ-R06; Owner: Trưởng khối Vận hành), `chuyen_di.kenh` (1 quy tắc: DQ-R09; Owner: Trưởng khối Kinh doanh), `thanh_toan.so_tien` & `thanh_toan.don_vi` (2 quy tắc: DQ-R12, DQ-R13; Owner: Trưởng khối Tài chính), cùng 4 quy tắc khóa/thời gian bổ trợ (`DQ-R08`, `DQ-R10`, `DQ-R11`, `DQ-R14`).
- Mức sự cố 1/2/3 và SLA khoanh vùng: Mức 1 = 2 giờ (lỗi làm sai trực tiếp báo cáo doanh thu, đối soát tiền hoặc thưởng tài xế diện rộng); Mức 2 = 8 giờ (lỗi ảnh hưởng một phần báo cáo kênh, đặc trưng mô hình ML hoặc có thể cách ly); Mức 3 = 24 giờ (lỗi chậm trễ nhẹ hoặc tác động hẹp chưa làm sai quyết định ngay) theo `capstone/chat-luong/sla.csv`.
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: Chặn pipeline với 4 quy tắc mức 1 có tác động tiền bạc/đếm trùng diện rộng (`DQ-R02` giá âm, `DQ-R03` sai `trang_thai` làm mất dòng khi lọc bước 1, `DQ-R08` trùng `chuyen_id` làm nhân đôi doanh thu khi JOIN, `DQ-R12` sai `don_vi = 'nghin_VND'`); cách ly 7 quy tắc (`DQ-R01`, `DQ-R04`, `DQ-R05`, `DQ-R07`, `DQ-R11`, `DQ-R13`, `DQ-R14`) để giữ luồng dữ liệu sạch đi tiếp trong khi khoanh vùng dòng lỗi; chỉ cảnh báo 3 quy tắc (`DQ-R06` mã tài xế `-B`, `DQ-R09` tên kênh chưa chuẩn, `DQ-R10` trễ > 2 giờ) để tránh làm dừng pipeline hằng ngày dẫn đến tắt cảnh báo.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: Chi tiết 21 cạnh lineage tại [lineage-cot.md](https://github.com/rollingthunder02/K5-L3-Track5-Day04-2A202603718-NguyenTheHoang-DataQuality/blob/5084ec6109b0c113cbf5013a2f322a44bd46b66b/capstone/chat-luong/lineage-cot.md); hai thay đổi nguồn nguy hiểm nhất là hệ thống thanh toán đổi đơn vị `thanh_toan.so_tien` sang `nghin_VND` (làm hụt trực tiếp `doanh_thu_theo_kenh.doanh_thu_vnd` dù kiểu dữ liệu vẫn là INTEGER) và ứng dụng thêm giá trị `chuyen_di.trang_thai` mới (lọt qua cạnh `INDIRECT/FILTER` bước 1 làm mất doanh thu và cạnh `INDIRECT/CONDITIONAL` bước 4 làm sai `dac_trung_tai_xe`).
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: 14 ngày theo `capstone/chat-luong/hop-dong-chat-luong.md`; khi vi phạm hợp đồng, Trưởng khối Tài chính quyết định chặn pipeline.
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): Với lỗi đối tác `HK02` gửi `don_vi = 'nghin_VND'` ở tuần 48 — (1) Chặn ở nguồn bằng validation cổng tích hợp tốn khoảng 1 triệu đồng (2 giờ công kỹ sư cấu hình kiểm tra); (10) Sửa sau khi đã vào kho dữ liệu tốn khoảng 10 triệu đồng (20 giờ công Data Engineering, Kế toán đối soát lại 15 giao dịch và chạy lại pipeline); (100) Để lọt tới quyết định kinh doanh/tài chính có thể gây thiệt hại ước tính 100 triệu đồng (báo cáo sai hụt doanh thu kênh đối tác nhiều tuần liên tiếp, ra quyết định sai về ngân sách ưu đãi và tranh chấp đối soát đối tác).
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): Trợ lý AI chỉ tạo bản nháp thẻ quy tắc (mọi ngưỡng đều gắn nhãn đề xuất, không được bịa owner hay dùng Data Engineering/IT) và bản nháp nhật ký sự cố 5 lần vì sao (phải dừng khi thiếu dữ kiện); mọi bản nháp bắt buộc có dòng Nguồn minh bạch và chỉ có hiệu lực sau khi Owner nghiệp vụ trong `owners.md` duyệt ngưỡng, xác nhận nguyên nhân gốc và ký chốt.
- Nhịp rà quy tắc và ngưỡng: Rà soát định kỳ hằng tháng giữa Owner nghiệp vụ, Steward và Data Engineering, đồng thời rà ngay sau mỗi sự cố Mức 1 hoặc trước khi bên cung cấp thay đổi schema/đơn vị (theo thông báo trước 14 ngày).

[Nguồn Ngày 4](https://github.com/rollingthunder02/K5-L3-Track5-Day04-2A202603718-NguyenTheHoang-DataQuality/blob/5084ec6109b0c113cbf5013a2f322a44bd46b66b/capstone/van-hanh/charter-v0.md)

## Phân loại, truy cập và vòng đời

- **Bốn lớp dữ liệu.** Công khai dùng kênh công bố đã duyệt và được phép dùng với AI công cộng. Nội bộ lưu trên kho công ty, truyền qua kênh xác thực và chia sẻ cho nhân sự có nhiệm vụ. Mật lưu và truyền mã hóa, chia sẻ theo mục đích đã duyệt. Hạn chế lưu ở vùng kiểm soát chặt, truyền mã hóa, cấp theo hồ sơ và ghi nhật ký. Dữ liệu Nội bộ, Mật và Hạn chế chỉ dùng với công cụ AI đã được phê duyệt phù hợp cho lớp đó.
- **Đối chiếu pháp lý.** Dữ liệu cá nhân cơ bản được xếp theo rủi ro, ví dụ số căn cước xếp Hạn chế do hậu quả lạm dụng. Dữ liệu cá nhân nhạy cảm trong lab xếp Hạn chế. Khi một tập có dấu hiệu thuộc danh mục dữ liệu quan trọng hoặc cốt lõi, áp dụng biện pháp Hạn chế trong khi Pháp chế đối chiếu danh mục. [Nghị định 356/2025/NĐ-CP, Điều 3 và 4](https://vanban.chinhphu.vn/?docid=216387&pageid=27160) · [Quyết định 20/2025/QĐ-TTg](https://vanban.chinhphu.vn/?classid=1&docid=214354&orggroupid=3&pageid=27160)
- **Duyệt trường mới.** Steward đề xuất lớp và căn cứ. Owner nghiệp vụ duyệt trong 5 ngày làm việc sau khi nhận đủ thông tin, tham vấn Pháp chế và người phụ trách bảo vệ dữ liệu cá nhân nếu có dữ liệu cá nhân. Trường chưa duyệt chỉ dùng trong môi trường hạn chế để thẩm định.
- **Mô hình truy cập.** RBAC cấp mức quyền theo vai trò và lớp. ABAC kiểm tra mục đích, ticket và ca. Ví dụ quyền xem ảnh căn cước chỉ có hiệu lực trên hồ sơ được giao trong ca để duyệt hồ sơ. [Ma trận truy cập](../../ngay-05/ma-tran-truy-cap.csv)
- **Quyền Hạn chế.** Owner duyệt phạm vi và thời hạn, tham vấn người phụ trách bảo vệ dữ liệu cá nhân khi cần. Quản trị viên IAM cấp quyền và ghi nhật ký. Rà quyền hằng tháng và thu hồi khi hết ticket, đổi vai trò hoặc nghỉ việc.
- **Bảo vệ khi lưu, hiển thị và phân tích.** Công khai dùng kho xuất bản và giao diện đã duyệt. Nội bộ dùng kho xác thực, giao diện theo vai trò và bản tổng hợp cho phân tích. Mật mã hóa khi lưu, che theo người nhận khi hiển thị và chỉ token hóa trường cần nối. Hạn chế dùng khóa mã hóa riêng, giới hạn trường hiển thị theo ticket và đưa vào phân tích dưới dạng tổng hợp đã kiểm tra nguy cơ tái nhận diện.
- **Quản lý khóa.** An toàn thông tin quản lý khóa HMAC và khóa mã hóa độc lập trong kho bí mật và KMS. Tài khoản dịch vụ chỉ được sử dụng khóa theo mục đích. Người nhận bản xuất không truy cập khóa.
- **Lịch lưu và giữ pháp lý.** Owner ký lệnh xóa sau khi Pháp chế xác nhận không còn nghĩa vụ giữ. Custodian thi hành và đưa biên bản cùng kết quả xử lý bản sao lưu vào kho kiểm toán. Trưởng ban Pháp chế hoặc người được ủy quyền đặt và gỡ lệnh giữ bằng văn bản. [Lịch lưu giữ](../../ngay-05/lich-luu-giu.csv)
- **Câu hỏi dự thảo cho Pháp chế.** Khi điểm GPS từ app trở thành chứng cứ, CaseCo có thể trích và giữ riêng đoạn liên quan rồi xóa bản thô còn lại theo lịch 3 tháng không? Cần xác nhận trước khi vận hành lịch xóa.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
