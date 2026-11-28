# Tài liệu yêu cầu của môn học

Thư mục này chỉ chứa tài liệu do môn học Cơ sở Dữ liệu (INT1313, TX, học kỳ 1, 2026-2027) cung cấp. Mã nguồn và tài liệu của nhóm nằm ở thư mục gốc, xem [README.md](../README.md).

| Tệp | Nội dung | Dùng ở đâu trong đồ án |
|---|---|---|
| `INT1313_TX_Đồ án Môn học.pdf` | Yêu cầu chung và danh sách 10 đề tài. Nhóm G12 làm đề tài #2 Mini-Netflix | Bối cảnh, khó khăn thiết kế: [docs/1_introduction_scope.md](../docs/1_introduction_scope.md) |
| `DoAn.png` | Trích đề tài #2 Mini-Netflix | Như trên |
| `INT1313_TX_Đồ án Môn học_Kế hoạch thực hiện và Đánh giá.pdf` | 4 giai đoạn, sản phẩm phải nộp và tiêu chí chấm điểm | Kế hoạch thực hiện, đối chiếu ở [notebook/database_evaluation.md](../notebook/database_evaluation.md) |
| `INT1313_TX_mẫu Báo cáo Đồ án Môn học.docx` | Mẫu báo cáo (mục 1 đến 5, tài liệu tham khảo APA 7) | [report/Bao_cao_Mini-Netflix.docx](../report/Bao_cao_Mini-Netflix.docx) |
| `Industrial Documentation Standards and Frameworks.pdf` | Chuẩn tài liệu: ISO/IEC/IEEE 29148, IE Crow's Foot / UML, ISO/IEC 11179, SQLStyle.guide | Cấu trúc mục 1, phụ lục ánh xạ (mục 2.2.11), từ điển dữ liệu (mục 3), quy ước viết SQL |
| `INT1313_DB_02_Data Modeling and Database Design.pdf` | Bài giảng 2: mô hình ER/EER và thiết kế CSDL | Mô hình khái niệm, ánh xạ Elmasri (mục 2.1, 2.2) |

## Đối chiếu sản phẩm theo kế hoạch đánh giá

| Giai đoạn | Sản phẩm phải nộp | Sản phẩm của nhóm |
|---|---|---|
| 1. Thiết kế khái niệm | Phát biểu vấn đề, quy tắc nghiệp vụ, sơ đồ ER/EER | `docs/1_introduction_scope.md`, `docs/2.1_conceptual_model.md`, `notebook/eer_diagram.png` |
| 2. Thiết kế logic và chuẩn hóa | Ánh xạ lược đồ quan hệ, khóa ngoại, chứng minh 3NF/BCNF | `docs/2.2_logical_mapping.md`, `docs/2.3_normalization.md`, `docs/3_data_dictionary.md`, `notebook/physical_erd.png` |
| 3. Cài đặt và truy vấn | DDL, dữ liệu mẫu (DML), 10+ truy vấn phức tạp, 2+ trigger/view | `SQL/01`–`09`, `SQL/tests/`, `docs/4_implementation.md`, `docs/5_verification_security.md` |
| 4. Tích hợp ứng dụng và báo cáo | Giao diện và backend đơn giản kết nối CSDL, thuyết trình | Báo cáo Word ở `report/`. Phần giao diện và backend đã được giảm khỏi yêu cầu, nhóm không làm; khi bảo vệ, demo trực tiếp bằng `psql` với `SQL/07_queries.sql` và `SQL/tests/` |
