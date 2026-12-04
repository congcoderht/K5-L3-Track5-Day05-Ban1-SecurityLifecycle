# TEAM · Track 5 · Day 05

- **Tên nhóm** Ban1
- **Lớp** Track5-LV3
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @thangdktd |Nguyễn Hồng Thắng |2A202603829 | Thắng phụ trách bộ nhận diện PII và chính sách che. Tổng hợp nội dung Ngày 2–4 vào Charter. |
| 2 | @congcoderht | Trương Việt Công | 2A202603585 | Công phụ trách ma trận truy cập và hoàn thiện lịch lưu giữ ở Chặng 3–4. Viết mục Ngày 5 trong Charter. |
| 3 | @rollingthunder02 | Nguyễn Thế Hoàng|2A202603718 | Hoàng phụ trách lịch lưu giữ ở Chu trình 3 và chạy kiểm tra PII, che dữ liệu. Điền phiếu Checkpoint 1 và đối chiếu owner. |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | Thắng | Công | Hoàng |
| Chu trình 2 · truy cập | Công | Hoàng | Thắng |
| Chu trình 3 · bảo vệ và vòng đời | Hoàng | Thắng | Công |
| Lab 5 · Chặng 1–2 (nhận diện và che PII) | Thắng | Công | Hoàng |
| Lab 5 · Chặng 3–4 (truy cập và lưu giữ) | Công | Hoàng | Thắng |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @rollingthunder02

- **Việc đã làm.** Tôi phản biện bước kiểm tra phiếu CS-0917 lúc 18:20 trong tình huống Y09. Tôi chỉ ra rằng khách có thể lỡ hẹn 18:30 nếu Minh chưa xác nhận nhận phiếu và trưởng ca chưa giao rõ cho ai cập nhật. Tôi đề xuất trưởng ca chỉ định một người đang trực và ghi tên người đó trên phiếu.
- **Điều học được.** Khi bàn giao khiếu nại, lời nhắc giúp phát hiện việc chậm. Để giữ đúng hẹn, phiếu cần ghi rõ người chịu trách nhiệm cập nhật cho khách. Người trực có thể dùng phiếu đã che để tiếp tục xử lý theo quyền được cấp.

### @thangdktd

- Việc đã làm: Tham gia phân loại dữ liệu theo hai trục, rà soát ma trận quyền truy cập, phân tích tình huống Y09 và đề xuất phương án bàn giao phiếu khiếu nại bằng dữ liệu đã che, bảo đảm bảo mật và thời hạn phản hồi khách hàng.
- Điều học được: Phân biệt mức mật nội bộ với phân loại dữ liệu cá nhân theo pháp luật; hiểu rằng quyền truy cập phải dựa trên mục đích, đặc quyền tối thiểu và điều kiện nghiệp vụ. Từ chối quyền truy cập không đồng nghĩa với từ chối trách nhiệm xử lý công việc.

### @congcoderht

- **Việc đã làm** — Mình điền và rà ma trận truy cập cho bốn vai trò, phối hợp hoàn thiện lịch lưu giữ ở Chặng 4 và soạn mục “Phân loại, truy cập và vòng đời” trong Charter.
- **Điều học được** — RBAC xác định quyền theo vai trò. ABAC kiểm tra điều kiện của từng yêu cầu, chẳng hạn như có ticket và đang trong ca. Khi thiếu một điều kiện bắt buộc, yêu cầu bị từ chối dù người dùng có đúng vai trò.
