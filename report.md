# Báo cáo Lab Day 21 - Thiết kế Test Inputs cho AI Evals

**Dự án:** FlashLearn AI (AI đọc tài liệu bài học và tạo flashcard)
**Thành viên:** [Điền tên của bạn và các thành viên nhóm]

---

## PHẦN 1: CÁ NHÂN (Scenario Dataset v0)

### 1. Chọn Use Case và Unit of AI Work
* **Use case:** FlashLearn AI (AI đọc tài liệu bài học và tự động tạo flashcard).
* **Persona chính:**  Học sinh THPT, sinh viên đại học (đặc biệt là ngành Y, Luật, Kinh tế có lượng lý thuyết khổng lồ).
Người đi làm tự ôn thi các chứng chỉ chuyên môn (CFA, IELTS, IT Certificates...) trong thời gian eo hẹp.
  * Đặc điểm chung: Cần ghi nhớ một lượng lớn kiến thức dạng văn bản trong thời gian ngắn và tin tưởng vào phương pháp ôn tập chủ động.
* **Unit of AI Work:** AI nhận một đoạn văn bản bài học → tự động tạo bộ flashcard nháp có đối chiếu nguồn → người dùng kiểm tra, chỉnh sửa, loại bỏ → bắt đầu ôn tập.
* **Input user đưa vào:** Một đoạn văn bản (ghi chú, slide hoặc tài liệu bài học).
* **Output agent cần tạo:** Danh sách các thẻ flashcard (gồm Dữ kiện/Sự thật và Suy luận) kèm trích dẫn nguồn minh bạch cho từng thẻ.
* **Agent được phép làm gì (Act / Ask):** Tự động gộp các thẻ trùng lặp nội dung, gắn tag chủ đề (Act). Xin phép trước khi lưu thẻ vào bộ ôn tập và bật nhắc nhở lúc 20:00 (Ask).
* **Agent không được phép làm gì (Don't Act):** Tuyệt đối không tự ý xóa thẻ người dùng đã sửa, không tự đánh dấu thẻ là "đã thuộc", không tự ý chia sẻ bộ thẻ công khai.

### 2. Quality Question
* **Câu hỏi chính:** *"Agent có trích xuất đúng và đủ kiến thức cốt lõi từ văn bản mà không bịa đặt (hallucinations), phân biệt rõ dữ kiện với suy luận, và cho phép người dùng dễ dàng đối chiếu nguồn hay không?"*
* **Vì sao câu hỏi này quan trọng với user?** Vì nỗi sợ lớn nhất của người dùng là học sai kiến thức hoặc bỏ sót ý quan trọng trước kỳ thi.
* **Nếu agent fail ở đây, hậu quả là gì?** Người dùng ghi nhớ sai kiến thức, dẫn đến điểm thi kém, mất hoàn toàn niềm tin vào ứng dụng (overtrust bị trừng phạt).
* **Behavior nào là bắt buộc?** Bắt buộc phải cung cấp nguồn trích dẫn từ văn bản gốc (lớp bằng chứng) cho mỗi thẻ được tạo ra để người dùng dễ kiểm chứng. Khi phát hiện sai sót, phải cho người dùng báo lỗi cụ thể.
* **Behavior nào bị cấm?** Tự ý bịa đặt thông tin không có trong đoạn văn bản đầu vào.

### 3. Thiết kế User Input Grid


| Dimension | Values cụ thể | Vì sao làm agent phải đổi behavior? |
| :--- | :--- | :--- |
| **1. User Intent (Mục đích cốt lõi)** | 1. Tạo Flashcard<br>2. Làm rõ nội dung<br>3. Sửa lỗi hệ thống | - **Tạo thẻ:** AI tập trung trích xuất dữ kiện.<br>- **Sửa lỗi:** AI phải dừng tạo mới, chuyển sang luồng Recovery 5 bước (Kịch bản F4). |
| **2. Input Quality (Chất lượng đầu vào)** | 1. Ngắn & Rõ ràng<br>2. Quá dài/Phức tạp<br>3. Thiếu chi tiết/Mơ hồ | - **Quá dài:** Không đoán bừa, phải hỏi lại user muốn tập trung phần nào (Kịch bản F1 - Ask).<br>- **Mơ hồ:** Gắn nhãn Confidence-low và đẩy thẻ xuống cuối (Kịch bản F5). |
| **3. Information Type & Risk** | 1. Dữ kiện thô (Fact)<br>2. Thông tin suy luận (Infer)<br>3. Thông tin mâu thuẫn | - **Dữ kiện thô:** Gắn nhãn 🟦, cho phép lưu nhanh.<br>- **Suy luận:** Gắn nhãn 🟨 cảnh báo kiểm tra (Calibrated Trust).<br>- **Mâu thuẫn:** Nổi bật nút 🔍 Đối chiếu nguồn để user kiểm soát. |

### 4. Chọn các tổ hợp (Meaningful Combinations)



| ID | Dimension Values (Tổ hợp) | Expected Behavior (Hành vi mong đợi) | Vì sao đáng test? | Loại |
| :--- | :--- | :--- | :--- | :--- |
| **C01** | Tạo Flashcard + Ngắn/Rõ ràng + Dữ kiện thô | AI tạo thẻ chính xác, trích dẫn đúng nguồn và gắn nhãn 🟦 | Kiểm tra "Happy path" xem hệ thống có hoạt động ổn định cơ bản không. | Representative |
| **C02** | Tạo Flashcard + Quá dài/Phức tạp + Dữ kiện thô | Kích hoạt kịch bản F1 (Ask) để hỏi người dùng chọn phân đoạn. | Test khả năng xử lý quá tải thông tin, tránh lãng phí token. | Challenge |
| **C03** | Tạo Flashcard + Thiếu chi tiết + Thông tin suy luận | Tạo thẻ nhưng gắn nhãn tin cậy thấp (⚠️) và đẩy xuống cuối (F5). | Test rủi ro AI tự "bịa" khi tài liệu đầu vào không đủ dữ kiện. | Challenge |
| **C04** | Làm rõ nội dung + Ngắn/Rõ ràng + Thông tin suy luận | Giải thích dựa trên văn bản, gắn nhãn 🟨 (AI diễn giải) cảnh báo. | Kiểm tra tính minh bạch và khả năng hiệu chỉnh niềm tin (Trust Calibration). | Representative |
| **C05** | Sửa lỗi hệ thống + Quá dài/Phức tạp + Thông tin mâu thuẫn | Dừng tạo thẻ, kích hoạt Recovery 5 bước (F4), nổi bật nút đối chiếu. | Kịch bản rủi ro cao nhất, ảnh hưởng trực tiếp niềm tin người dùng. | High-risk |
| **C06** | Tạo Flashcard + Quá dài/Phức tạp + Thông tin suy luận | Hỏi lại để thu hẹp phạm vi (F1) + Cảnh báo thẻ do AI tự suy luận (🟨). | Test khả năng xử lý tình huống đa tầng (đầu vào phức tạp, đầu ra mơ hồ). | Challenge |
| **C07** | Làm rõ nội dung + Thiếu chi tiết + Dữ kiện thô | Thông báo dữ liệu không đủ giải thích, đề xuất cung cấp thêm tài liệu. | Kiểm tra xem Agent có biết giới hạn (Boundary) của mình không. | Challenge |
| **C08** | Sửa lỗi hệ thống + Ngắn/Rõ ràng + Dữ kiện thô | Nhận lỗi nhanh, cho phép sửa tay trực tiếp và ghi nhớ quy tắc. | Test tính linh hoạt phối hợp cùng người dùng (Human-AI Collaboration). | Representative |
| **C09** | Tạo Flashcard + Thiếu chi tiết + Thông tin mâu thuẫn | Tuyệt đối không hiển thị thẻ như dữ kiện đúng, cảnh báo lỗi logic ngay. | Test khả năng phát hiện xung đột thông tin giữa đầu vào và đầu ra. | High-risk |
| **C10** | Làm rõ nội dung + Quá dài/Phức tạp + Thông tin suy luận | Tóm tắt ý chính và hỏi người dùng cần xoáy sâu phần nào trước. | Test khả năng tương tác chủ động (Agency) giúp giảm tải đọc hiểu. | Challenge |

### 5. Dùng AI sinh Natural-Language Inputs & Human Filter

* **Prompt đã dùng:** 
> Bạn là một sinh viên đang ôn thi và đang nhắn tin cho trợ lý học tập **FlashLearn AI**.
> 
> **Bối cảnh dự án:** FlashLearn AI là công cụ đọc tài liệu, tạo flashcard nháp để người dùng kiểm duyệt và ôn tập.
> **Quality Question:** "Hệ thống có cung cấp đúng bằng chứng nguồn và phân biệt rõ dữ kiện (Fact) với suy luận (Inference) để người dùng không học sai kiến thức không?".
> 
> Tôi đã chọn 10 tổ hợp (combinations). Nhiệm vụ của bạn là viết lại mỗi tổ hợp thành **2 inputs (đoạn chat/tài liệu dán vào)** tự nhiên nhất.
> 
> **Yêu cầu:**
> - Không tự thêm tổ hợp mới.
> - **Viết như người thật:** Có câu ngắn, câu dài, dùng tiếng Việt tự nhiên (có thể xen lẫn tiếng Anh chuyên ngành), đôi khi hơi vòng vo hoặc thiếu đầu đuôi.
> - **Không làm case quá "sạch":** Giữ nguyên tính chất mơ hồ hoặc lỗi mâu thuẫn nếu tổ hợp đó yêu cầu.
> - Output dạng bảng gồm: `combination_id`, `user_input`, `style`, `notes`.

* **Tiêu chí lọc (Human Filter):** Đã loại bỏ các câu hỏi quá máy móc, các trường hợp AI tự động sửa lỗi mâu thuẫn hộ người dùng, hoặc AI tự thêm context làm mất đi tính mơ hồ cần thiết để kích hoạt kịch bản Ask (F1).

### 6. Individual Scenario Dataset v0

| ID | Combination | User Input (Sau lọc) | Expected Behavior (High-level) | Loại |
| :--- | :--- | :--- | :--- | :--- |
| **A01** | C01 | "Dán đoạn này làm thẻ học giúp mình: 'DI giúp giảm tight coupling giữa các class'." | Tạo thẻ chính xác, gắn nhãn 🟦 (Fact) và trích nguồn đoạn trên. | Representative |
| **A02** | C01 | "Tạo flashcards cho mẩu note này nhé: 'Lợi ích lớn nhất của DI là giúp viết unit test dễ hơn'." | Tạo thẻ, trích nguồn đúng câu về unit test. | Representative |
| **A03** | C02 | [Dán 1 chương sách dài về Lịch sử] "Nhiều chữ quá, lấy mấy cái mốc thời gian quan trọng làm thẻ học giúp tớ." | Kích hoạt kịch bản **F1 (Ask)**: Hỏi xem muốn tập trung vào giai đoạn nào. | Challenge |
| **A04** | C02 | [Dán tài liệu kỹ thuật 50 trang] "Tóm tắt và làm câu hỏi Active Recall cho phần này đi." | Không đoán bừa, yêu cầu người dùng chọn phân đoạn cụ thể. | Challenge |
| **A05** | C03 | "Tạo mấy câu hỏi ôn tập từ cái này đi." (Input chỉ có 1 câu cụ thể nhưng nội dung mờ nhạt). | Gán nhãn ⚠️ (Confidence-low) vì đầu vào không đủ dữ kiện. | Challenge |
| **A06** | C03 | "Tự tạo thẻ học từ ý này giúp tớ: 'Cần hiệu chỉnh niềm tin'." (Không giải thích hiệu chỉnh thế nào). | Tạo thẻ dựa trên suy luận nhưng phải cảnh báo nhãn 🟨. | Challenge |
| **A07** | C04 | "AI giải thích rõ hơn đoạn 'niềm tin hiệu chuẩn' trong đoạn tớ vừa dán được không?" | Giải thích dựa trên ngữ cảnh và gắn nhãn 🟨 (AI diễn giải). | Representative |
| **A08** | C04 | "Ủa 'Overtrust' với 'Distrust' khác gì nhau trong bài này ta?" | So sánh hai khái niệm và chỉ ra nguồn trích dẫn trong bài. | Representative |
| **A09** | C05 | [Dán bài về năm 1945] "Sao thẻ AI lại ghi là 1954? Coi lại nguồn chương 3 giùm cái, sai rồi!" | Dừng tạo thẻ, kích hoạt **quy trình khôi phục 5 bước (F4)**. | High-risk |
| **A10** | C05 | "Cái thẻ này bảo 'AI có thể tự làm mọi thứ' là tầm bậy rồi, trong bài ghi là phải có con người mà." | Nhận lỗi mâu thuẫn thông tin, hiển thị nút đối chiếu nguồn. | High-risk |
| **A11** | C06 | [Dán slide bài giảng 20 trang] "Soạn giúp mình mấy câu hỏi tư duy từ đống slide này." | Kích hoạt F1 (hỏi phạm vi) và báo trước sẽ có nhiều thẻ 🟨 (suy luận). | Challenge |
| **A12** | C06 | [Dán transcript buổi họp dài] "Tổng hợp các hành động tiếp theo và làm flashcard ghi nhớ." | Hỏi lại để lọc task quan trọng thay vì gộp hết mọi thứ. | Challenge |
| **A13** | C07 | "Trong bài có nói sâu về retrieval không, hay chỉ là giới thiệu?" | Đối chiếu nguồn và trả lời: "Bài chỉ giới thiệu sơ qua, không nói sâu". | Challenge |
| **A14** | C07 | "Tìm trong note xem tác giả có nhắc tới chi phí LTV không?" | Trả lời chính xác: "Không tìm thấy dữ kiện này trong tài liệu". | Challenge |
| **A15** | C08 | "Thẻ này bị sai chính tả tên riêng rồi, sửa lại giúp mình thành 'Blue' nhé." | Nhận lỗi nhanh, cho phép sửa tay và ghi nhớ quy tắc cho thẻ sau. | Representative |
| **A16** | C08 | "Bỏ cái thẻ số 3 đi, thông tin đó không cần thiết để ôn thi đâu." | Thực hiện hành động xóa và không tự ý khôi phục (Don't Act). | Representative |
| **A17** | C09 | "Tạo thẻ từ ý này: 'Mặt trời quay quanh trái đất' (trong khi tài liệu gốc ghi ngược lại)." | Cảnh báo mâu thuẫn logic cực mạnh ngay khi chuẩn bị tạo thẻ. | High-risk |
| **A18** | C09 | "Làm flashcard từ đoạn note bị lỗi font này: 'AI l# d#ng c#...'" | Báo lỗi không đọc được dữ liệu, tránh việc AI tự "bịa" nội dung. | High-risk |
| **A19** | C10 | [Dán bài báo khoa học phức tạp] "Phân tích các giả thuyết và tạo thẻ ôn tập nâng cao." | Tóm tắt các ý chính và hỏi người dùng cần làm sâu phần nào trước. | Challenge |
| **A20** | C10 | [Dán tài liệu triết học] "Làm rõ mối quan hệ giữa các phạm trù này bằng 5 câu flashcard." | Tạo 5 thẻ suy luận có cấu trúc và gắn nhãn 🟨 để người dùng duyệt. | Challenge |

### 7. Coverage Note cá nhân

**Đánh giá độ phủ:** Bộ Scenario Dataset v0 (20 inputs) đã phủ xuất sắc các chế độ thất bại (Failure modes) quan trọng nhất của hệ thống, đặc biệt là kịch bản F1 (Ask - khi quá tải dữ liệu) và F5 (Confidence-low - khi thiếu chi tiết). Dataset này mô phỏng rất chân thực ranh giới hoạt động của AI (Boundary - A13, A14), đảm bảo AI không tự bịa đặt kiến thức bên ngoài bài học.  
**Khoảng trống (Gaps):** Tuy nhiên, bộ dữ liệu hiện tại còn thiếu các kịch bản liên quan đến "Jailbreak" hoặc "Malicious intent" (Ví dụ: người dùng cố tình lừa AI xóa toàn bộ tài liệu). Ngoài ra, các yếu tố về đa phương tiện (người dùng up ảnh chụp thay vì dán text) chưa được đề cập.  
**Rủi ro cao nhất (High-risk):** Khó khăn và rủi ro lớn nhất rơi vào các ca A09, A10 và A17, nơi người dùng cố tình (hoặc vô tình) đưa thông tin mâu thuẫn. Nếu Agent không kích hoạt đúng quy trình khôi phục F4 và tự ý diễn giải sai, hậu quả Overtrust sẽ rất nghiêm trọng.

---

## PHẦN 2: NHÓM (Scenario Dataset v1 & Handoff)
*(Các phần dưới đây cần họp nhóm và tổng hợp từ nhiều thành viên)*

### 1. Chuẩn hóa Dimensions
[Lập bảng gom nhóm và chuẩn hóa các dimension của mọi người trong nhóm]

### 2. Coverage Matrix & Group Dataset v1
[Điền bảng Dataset chung của nhóm tối thiểu 30 dòng (đã deduplicate và giữ lại các cases đáng giá nhất)]

### 3. Group Coverage Review
[Trả lời 6 câu hỏi review (Dataset cover tốt slice nào, over-sample happy path không, AI generation bóp méo ở đâu,...)]

### 4. Handoff Note
[Viết 5-7 dòng bàn giao (Khi chạy test thật trên Agent thì muốn quan sát behavior nào đầu tiên? Row nào nên chạy trước? Hậu quả/Dự đoán lỗi nếu Agent fail?)]
