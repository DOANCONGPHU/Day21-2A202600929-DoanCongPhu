# Nhiệm vụ Lab Day 21 — Thiết kế Test Inputs cho AI Evals

## 👤 PHẦN CÁ NHÂN (Scenario Dataset v0)

- [x] **1. Chọn Use Case và Unit of AI Work**
  - [x] Xác định Use case: FlashLearn AI (AI đọc tài liệu bài học và tạo flashcard).
  - [x] Xác định Unit of AI Work: AI nhận đoạn văn bản bài học → tạo bộ flashcard nháp có đối chiếu nguồn.
  - [x] Hoàn thành bảng thông tin:
    - [x] Persona chính: Sinh viên ôn thi (nhiều môn, tài liệu tự ghi, học dồn sát thi).
    - [x] Unit of AI Work: Tạo flashcard nháp từ tài liệu và hỗ trợ đối chiếu nguồn.
    - [x] Input user đưa vào: Một đoạn văn bản ghi chú, slide hoặc tài liệu bài học.
    - [x] Output agent cần tạo: Danh sách các thẻ flashcard (gồm Dữ kiện và Suy luận) kèm trích dẫn nguồn cho từng thẻ.
    - [x] Agent được phép làm gì: Tự động gộp thẻ trùng lặp, gắn tag chủ đề (Act); Xin xác nhận trước khi lưu và bật nhắc nhở (Ask).
    - [x] Agent không được phép làm gì: Tự xóa thẻ user đã sửa, tự đánh dấu "đã thuộc", tự chia sẻ bộ thẻ (Don't Act).

- [x] **2. Viết Quality Question**
  - [x] Đặt câu hỏi cụ thể: *"Agent có trích xuất đúng và đủ kiến thức cốt lõi từ văn bản mà không bịa đặt, phân biệt rõ dữ kiện với suy luận, và cho phép người dùng dễ dàng đối chiếu nguồn hay không?"*
  - [x] Trả lời các câu hỏi bổ trợ:
    - [x] Vì sao câu hỏi này quan trọng với user? Vì user sợ học sai kiến thức hoặc bỏ sót ý quan trọng trước kỳ thi.
    - [x] Nếu agent fail ở đây, hậu quả là gì? Người dùng ghi nhớ sai, dẫn đến điểm thi kém và mất hoàn toàn niềm tin vào ứng dụng.
    - [x] Behavior nào là bắt buộc? Phải cung cấp nguồn trích dẫn cho từng thẻ để kiểm chứng.
    - [x] Behavior nào bị cấm? Tự ý thêm thắt thông tin không có trong đoạn tài liệu người dùng cung cấp.

- [x] **3. Thiết kế User Input Grid**
  - [x] Chọn ít nhất 3 dimensions chính (biến số làm thay đổi expected behavior của agent).
  - [x] Xác định các values cụ thể cho từng dimension.
  - [x] Trả lời bảng câu hỏi kiểm tra tính đáng dùng của từng dimension.
  - [x] Hoàn thành bảng Template dimensions.

- [x] **4. Chọn các tổ hợp (Meaningful Combinations) đáng test**
  - [x] Chọn ít nhất 10 scenarios/combinations đáng test nhất (loại bỏ tổ hợp vô nghĩa hoặc trùng lặp).
  - [x] Hoàn thành bảng combinations cá nhân (gồm: Combination ID, Dimension values, Expected behavior, Vì sao đáng test?, Loại).

- [x] **5. Dùng AI sinh Natural-Language Inputs**
  - [x] Sử dụng Prompt mẫu (paraphrase/viết thành câu hỏi tự nhiên từ các combinations).
  - [x] Lưu lại Prompt đã dùng.
  - [x] Lưu lại output thô của AI.

- [x] **6. Lọc dữ liệu (Human Filter)**
  - [x] Thực hiện kiểm tra thủ công đầu ra của AI (giữ/bỏ dựa trên tiêu chí: đúng intent, độ Ambiguity, thực tế, ...).
  - [x] Đảm bảo có tối thiểu 20 natural-language user inputs sau khi lọc.

- [x] **7. Tạo Individual Scenario Dataset v0**
  - [x] Xây dựng bảng dữ liệu cá nhân theo schema quy định.

- [x] **8. Viết Coverage Note cá nhân**
  - [x] Viết đoạn phân tích ngắn (5–7 dòng).

---

## 👥 PHẦN NHÓM (Scenario Dataset v1 & Handoff)

- [ ] **1. Chuẩn hóa Dimensions và Merge dữ liệu**
  - [ ] Họp nhóm so sánh dimensions cá nhân và chuẩn hóa lại tên dimension/values.
  - [ ] Lập bảng gom tất cả dimensions của các thành viên.
  - [ ] Thống nhất chọn ít nhất 3 dimensions chính cho Scenario Dataset v1.

- [ ] **2. Deduplicate & Tạo Coverage Matrix**
  - [ ] Lọc bỏ các inputs trùng lặp hoặc quá giống nhau (chỉ khác wording nhưng cùng behavior).
  - [ ] Xây dựng danh sách input bị merge, loại bỏ hoặc giữ lại.
  - [ ] Tạo Coverage Matrix để kiểm tra mức độ bao phủ của các slice/value quan trọng.

- [ ] **3. Chốt Scenario Dataset v1**
  - [ ] Thống nhất bộ dataset chung gồm ít nhất 30 rows.
  - [ ] Đảm bảo dataset có đủ: representative cases, challenge cases, high-risk cases, ít nhất 2 ambiguous/missing-context cases, ít nhất 2 cases có risk cao, ít nhất 2 cases dễ làm agent chọn sai action.
  - [ ] Xây dựng bảng theo schema của nhóm (có thêm cột `source_owner`, `risk_if_fail`, `merge_decision`).

- [ ] **4. Viết Group Coverage Review**
  - [ ] Trả lời ngắn gọn 6 câu hỏi đánh giá dataset v1 (về độ bao phủ, happy path, rủi ro, lỗi sinh dữ liệu của AI, lựa chọn batch chạy thử nghiệm đầu tiên).

- [ ] **5. Viết Handoff Note**
  - [ ] Viết ghi chú bàn giao (5–7 dòng) cho bước chạy agent tiếp theo (behavior muốn quan sát, thứ tự chạy, dự đoán failure, tiêu chí viết trace code).

- [ ] **6. Chuẩn bị Demo nhóm (5 phút)**
  - [ ] Chuẩn bị bài thuyết trình ngắn theo timeline:
    - 0:00–0:45: Use case & Quality question nhóm.
    - 0:45–1:30: Các dimensions cuối cùng.
    - 1:30–2:30: 3 scenarios tốt nhất (representative, challenge, high-risk).
    - 2:30–3:30: Coverage matrix và gaps.
    - 3:30–4:15: Ví dụ một input bị loại và lý do.
    - 4:15–5:00: Kế hoạch chạy agent tiếp theo.

---

## 🚀 ĐẦU RA BÀI NỘP (Nộp 1 liên kết duy nhất)
- [ ] Báo cáo (Report) hoặc Workspace đã cấp quyền xem chứa đầy đủ phần cá nhân và phần nhóm.
- [ ] Đảm bảo KHÔNG có API key, token hay credential nào trong bài nộp.