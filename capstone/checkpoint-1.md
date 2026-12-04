# Checkpoint 1 · Data Governance Charter · Bàn 1

Các liên kết Ngày 2–4 trỏ tới commit đã đối chiếu với nhánh `main` của từng fork.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | [RACI Ngày 2](https://github.com/VOX304/K5-L3-Track5-Day02-NhomFirstTable-GovernanceCouncil/blob/4831d135cbfb0980fd3418d47fad0cba9b7fcfee/ngay-02/lab-hoi-dong.md#raci-5-quyết-định) | Mỗi quyết định trong năm quyết định có một chức danh giữ vai trò A. |
| Glossary và catalog (Ngày 3) | [Glossary](https://github.com/congcoderht/K5-L3-Track5-Day03-Nhom1B-MetadataCatalog/blob/86984f095cb6464756164179c5d21f82a90098c4/capstone/thuat-ngu.md), [Catalog](https://github.com/congcoderht/K5-L3-Track5-Day03-Nhom1B-MetadataCatalog/blob/86984f095cb6464756164179c5d21f82a90098c4/capstone/catalog/README.md) | Charter nguồn ghi độ phủ tăng từ 8/11 lên 11/11, còn owner hiện được công bố theo bảng. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | [Quy tắc](https://github.com/rollingthunder02/K5-L3-Track5-Day04-2A202603718-NguyenTheHoang-DataQuality/blob/5084ec6109b0c113cbf5013a2f322a44bd46b66b/capstone/chat-luong/quy-tac-cde.md), [SLA](https://github.com/rollingthunder02/K5-L3-Track5-Day04-2A202603718-NguyenTheHoang-DataQuality/blob/5084ec6109b0c113cbf5013a2f322a44bd46b66b/capstone/chat-luong/sla.csv), [Lineage](https://github.com/rollingthunder02/K5-L3-Track5-Day04-2A202603718-NguyenTheHoang-DataQuality/blob/5084ec6109b0c113cbf5013a2f322a44bd46b66b/capstone/chat-luong/lineage-cot.md) | Charter nguồn ghi 14 quy tắc, 21 cạnh lineage và SLA khoanh vùng 2/8/24 giờ theo mức sự cố. |
| Phân loại trường (Ngày 5) | [Phân loại 20 trường](../ngay-05/phan-loai-truong.csv) | Tất cả trường có lớp và chức danh owner, các trường nhạy cảm được xếp Hạn chế. |
| Ma trận truy cập (Ngày 5) | [Ma trận](../ngay-05/ma-tran-truy-cap.csv), [Kết quả theo yêu cầu](../ngay-05/lab-5.md#chặng-3--ma-trận-truy-cập-trên-10-yêu-cầu) | Đã kiểm 10 yêu cầu, điều kiện ticket và ca giới hạn quyền với lớp Hạn chế. |
| Lịch lưu giữ (Ngày 5) | [Lịch lưu giữ](../ngay-05/lich-luu-giu.csv) | Đủ 10 tập, cả hai ngày mô phỏng đều giữ nguyên 1.989.000 dòng thuộc lệnh giữ pháp lý đang hiệu lực. |

## Soát chéo owner

Bảng ghi phạm vi của bằng chứng khi tài liệu nguồn chỉ nêu owner theo bảng hoặc người quyết định theo nghiệp vụ.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| `gia_cuoc_vnd` | Trưởng khối Vận hành duyệt hệ số cước theo tuyến. Trưởng khối Tài chính duyệt đơn vị tiền và tổng hợp doanh thu. | Trưởng khối Vận hành ở cấp bảng `chuyen_di` | Trưởng khối Tài chính ở cấp CDE | Trưởng khối Tài chính ở cấp trường, theo Ngày 4 | Cần xác nhận cách ghi owner cấp trường trong Catalog và RACI. |
| `trang_thai` | Trưởng khối Vận hành phụ trách miền chuyến đi, RACI không có quyết định riêng về trạng thái. | Trưởng khối Vận hành ở cấp bảng `chuyen_di` | Trưởng khối Vận hành ở cấp CDE | Trưởng khối Vận hành sở hữu tập `chuyen_di` trong lịch lưu giữ. Trường này nằm ngoài 20 trường của mẫu phân loại. | Khớp trong các bằng chứng có chỉ rõ phạm vi. |
| `tai_xe_id` / hồ sơ tài xế | Trưởng khối Vận hành phụ trách miền chuyến đi, RACI không có quyết định riêng về eKYC. | Trưởng khối Vận hành sở hữu `tai_xe_ho_so`. Trưởng khối Tài chính sở hữu `tai_xe_thanh_toan`. | Trưởng khối Vận hành cho `chuyen_di.tai_xe_id` | Trưởng khối Vận hành cho CCCD và hồ sơ nhận dạng. Trưởng khối Tài chính phụ trách tài khoản nhận tiền. Mẫu không có dòng `tai_xe_id`. | Khớp về hồ sơ tài xế ở các mốc có dẫn chứng trực tiếp. |

## Điểm yếu nhất nhóm tự thấy

Cách ghi owner của `gia_cuoc_vnd` theo bảng và theo trường có thể khiến yêu cầu chỉnh dữ liệu được chuyển nhầm người. Đề xuất Trưởng khối Vận hành và Trưởng khối Tài chính xác nhận bằng biên bản phạm vi quyết định hệ số cước, sở hữu bảng và sở hữu CDE tài chính. Sau khi chốt, bổ sung owner cấp trường vào Catalog Ngày 3 và dẫn cùng biên bản từ Charter, sổ owner Ngày 4 và RACI Ngày 2.
