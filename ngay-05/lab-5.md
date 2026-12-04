# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Bàn 1

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1,00 | 0,14 | 0,25 | 0 báo nhầm. Bộ SDT bỏ sót số có dấu phân cách và đầu quốc tế |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1,00 | 1,00 | 1,00 | 0 báo nhầm và 0 bỏ sót trong 60 tin dev |

- STK khó nhất vì số tài khoản có thể trùng độ dài với số điện thoại, căn cước hoặc mã giao dịch. Quy tắc STK cần ngữ cảnh ngân hàng ở gần và giảm điểm khi có dấu hiệu của mã giao dịch. Quy tắc CCCD kiểm tra mã tỉnh, còn quy tắc THE kiểm tra Luhn.
- Tập dev hiện có 0 báo nhầm. Quyết định đề xuất là chấp nhận che nhầm một dãy dài có ngữ cảnh `STK` nếu thực tế đó là mã tham chiếu. Khi xuất bản cho phân tích, mất một mã ít ảnh hưởng hơn việc để lộ số tài khoản.
- Nguồn mẫu và ngưỡng: EMAIL và ngưỡng 0,5 từ mẫu đề bài. Codex đề xuất bảy bộ còn lại, cách chấm ngữ cảnh và các mức điểm. Kết quả trên chỉ đo tập dev. Giảng viên chấm sáu loại bắt buộc bằng nhãn riêng của tập kiểm.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu có quyền nối chat với chuyến | Tạo khóa nối ổn định mà không gửi số điện thoại |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu | Chỉ giữ tín hiệu rằng tin nhắn từng có căn cước |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu | Phân tích chủ đề chi trả chỉ cần nhãn |
| THE | `thay:<THE>` | Nhà khoa học dữ liệu | Phân tích lỗi thanh toán chỉ cần biết có nhắc đến thẻ |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Giữ cấu trúc hội thoại và bỏ tên |
| EMAIL, BIEN_SO, DIA_CHI | Nhãn thay thế theo từng loại | Nhà khoa học dữ liệu | Giữ ngữ cảnh và giảm khả năng nhận diện |

- Dịch vụ xử lý chuẩn hóa SDT rồi dùng HMAC với cùng khóa và cùng định dạng đầu vào ở hai nguồn. `thay` cho mọi SDT cùng một nhãn nên không thể phân biệt khóa nối. Token chỉ dùng cho SDT vì các loại khác không phục vụ phép nối.
- Quản trị viên An toàn thông tin quản lý khóa HMAC trong kho bí mật. Dịch vụ được cấp quyền sử dụng khóa, còn người nhận chỉ nhận bản đã che. Trong lab, khóa ngẫu nhiên được truyền qua biến môi trường tạm thời. Tổng đài chỉ thấy số thật trong ca, trên hồ sơ gắn với ticket hỗ trợ đang mở và được giao cho mình.
- Bản chat đã che vẫn thuộc lớp Mật. Token ổn định cho phép liên kết hồ sơ, còn văn bản tự do có thể chứa chi tiết ngoài phạm vi nhận diện. Chỉ dùng trong môi trường phân tích được cấp quyền. Công cụ AI công cộng chỉ nhận ví dụ giả lập tự tạo hoặc dữ liệu đã được duyệt công bố.
- Đã xuất 180 tin trong [bản che](../ket-qua/chat_kiem_da_che.csv). Kiểm tra tự động xác nhận 217 phát hiện đã được thay hoặc token hóa. Phép rà độc lập không tìm thấy email hoặc cụm số dài rõ ràng trong 10 dòng đầu. Phép rà này không đo độ phủ PII trên tập kiểm.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Đánh giá nghiệp vụ | Cấu hình áp dụng |
|---|---|---|---|
| Y01 | CẤP · `DAY_DU` | Phù hợp khi gọi lại khách trong ca theo ticket | Quyền Mật giới hạn theo mục đích gọi lại, ticket và ca |
| Y02 | TỪ CHỐI | Gọi lại khách không cần căn cước tài xế | Mục đích gọi lại không có trong quyền Hạn chế của tổng đài |
| Y03 | CẤP MỘT PHẦN · cước `TONG_HOP`, tọa độ `KHONG` | Dùng cước tổng hợp. Nếu cần vùng đón, dùng đặc trưng theo vùng đã duyệt | Từ chối lớp Hạn chế cho nhà khoa học dữ liệu |
| Y04 | CẤP · `TOKEN` | Nối lịch sử chuyến bằng token khách được tạo ở cả hai nguồn | Dành quyền token lớp Mật cho mục đích nối bảng |
| Y05 | TỪ CHỐI | Marketing có thể yêu cầu gửi qua hệ thống chiến dịch, nơi kiểm tra đồng ý còn hiệu lực | Không cấp email và cờ đồng ý cấp bản ghi cho vai trò Marketing |
| Y06 | TỪ CHỐI | Gửi khuyến mãi không cần tọa độ điểm đón chính xác | Từ chối lớp Hạn chế cho Marketing |
| Y07 | CẤP · `DAY_DU` | Cần ảnh và số căn cước của tài xế trong hồ sơ đang xét | Quyền Hạn chế có ticket, trong ca và đúng mục đích duyệt hồ sơ |
| Y08 | TỪ CHỐI | Xếp ca chỉ cần biết kết quả đủ điều kiện làm việc | Quyền Hạn chế cho Vận hành tài xế chỉ phục vụ duyệt hồ sơ |
| Y09 | TỪ CHỐI | Ticket có thật nhưng người yêu cầu đang ngoài ca | Quyền xem chat đã che yêu cầu đồng thời ticket và trong ca |
| Y10 | CẤP · `TONG_HOP` | Tổng doanh thu theo tuần và kênh đủ cho mục đích phân tích | Quyền Nội bộ chỉ trả số liệu tổng hợp cho mục đích phân tích kênh |

- Tách nhiệm vụ ở Y07. Trưởng khối Vận hành duyệt yêu cầu và phạm vi hồ sơ. Quản trị viên IAM thi hành cấp quyền. Nhân viên xét hồ sơ sử dụng quyền trong ca và không tự duyệt quyền cho mình. Bộ phận kiểm soát rà nhật ký.
- Ma trận mô phỏng kiểm vai trò, lớp, mục đích và cờ ticket/ca. Khi triển khai, ứng dụng phải giới hạn theo cột và bản ghi theo ticket. Ví dụ Y07 chỉ mở ảnh và số căn cước của tài xế đang xét, còn Y04 chỉ đưa token khách làm khóa nối trên dữ liệu chuyến đã lọc trường.

## Chặng 4 · Lịch lưu giữ

| Việc | Số dòng ngày 03/12/2026 (mặc định) | Số dòng ngày 31/12/2027 |
|---|---:|---:|
| XOA | 222.868.000 | 305.115.000 |
| AN_DANH | 2.860.000 | 2.933.000 |
| LUU_TRU_LANH | 0 | 70.000 |
| GIỮ PHÁP LÝ | 1.989.000 | 1.989.000 |
| GIỮ (còn hạn) | 96.331.000 | 13.941.000 |

- Sàn vận tải trong kịch bản: hợp đồng điện tử `chuyen_di` tối thiểu 36 tháng theo điểm c khoản 2 Điều 18 Nghị định 158/2024/NĐ-CP, đối chiếu văn bản hợp nhất hiện hành. `du_lieu_gsht` tối thiểu 12 tháng và `hinh_anh_lai_xe` tối thiểu 3 tháng tại đơn vị vận tải theo khoản 5 Điều 11 Thông tư 71/2024/TT-BCA. `diem_gps_tho` là dữ liệu do app gửi để vận hành điểm đón, nằm ngoài nguồn thiết bị GSHT của đề. Mốc năm 2027 là phép mô phỏng với cùng lịch hiện tại. Cần rà lại nghĩa vụ theo Nghị định 319/2026/NĐ-CP khi văn bản có hiệu lực từ 01/07/2027. [Văn bản hợp nhất 58/VBHN-BXD](https://vanban.chinhphu.vn/?docid=218764&pageid=27160) · [Thông tư 71/2024/TT-BCA](https://vanban.chinhphu.vn/?docid=211711&pageid=27160) · [Nghị định 319/2026/NĐ-CP](https://vanban.chinhphu.vn/?docid=219202&pageid=27160&typegroupid=4)
- Chứng từ dùng ghi sổ có sàn 120 tháng theo khoản 1 Điều 13 Nghị định 174/2016/NĐ-CP. Nhật ký mô phỏng dùng 12 tháng theo mốc truy xuất quy định tại điểm c khoản 6 Điều 16 Nghị định 333/2026/NĐ-CP, chờ xác nhận phạm vi với nhật ký đăng nhập nội bộ. Tham chiếu phân loại dữ liệu cá nhân tại Điều 3, 4 Nghị định 356/2025/NĐ-CP. [Nghị định 174/2016/NĐ-CP](https://vanban.chinhphu.vn/?docid=187897&pageid=27160) · [Nghị định 333/2026/NĐ-CP](https://vanban.chinhphu.vn/?docid=219244&pageid=27160) · [Nghị định 356/2025/NĐ-CP](https://vanban.chinhphu.vn/?docid=216387&pageid=27160)
- Câu hỏi dự thảo cho Pháp chế: nếu điểm GPS từ app được trích làm chứng cứ, CaseCo có thể giữ riêng đoạn liên quan và xóa phần còn lại theo hạn 3 tháng sau cuối năm tạo không? Cần xác nhận mục đích đã thông báo, phạm vi chứng cứ và quy tắc hủy. [Luật 19/2023/QH15, Điều 16, 17 và 20](https://vanban.chinhphu.vn/?classid=1&docid=208363&orggroupid=1&pageid=27160)
- Phải giữ nguyên chứng cứ khi lệnh giữ còn hiệu lực. Cả hai lần chạy đều giữ chat, ghi âm và GSHT năm 2022 của vụ kiện đang mở. Lệnh giữ ảnh căn cước năm 2020 hết hiệu lực từ 30/06/2025. Trưởng ban Pháp chế hoặc người được ủy quyền xác nhận việc gỡ lệnh bằng văn bản và cập nhật sổ lệnh giữ.
- Owner nghiệp vụ ký lệnh xóa sau khi kiểm tra hạn lưu và xác nhận với Pháp chế. Custodian thực thi. Bằng chứng nằm trong kho nhật ký kiểm toán có kiểm soát quyền và ghi mã lệnh, phạm vi, thời điểm, người thực hiện, số dòng, kết quả và cách xử lý bản sao lưu.

**Kết luận.** Quyền xem và hành động cuối vòng đời phụ thuộc vào mục đích, lớp dữ liệu, điều kiện của người dùng và tình trạng giữ pháp lý. Bộ kiểm mô phỏng xác nhận kết quả cho 10 yêu cầu và bảo toàn 1.989.000 dòng đang giữ pháp lý ở cả hai mốc.
