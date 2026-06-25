# Mô tả Đề bài và Lát cắt tính năng (FlashLearn AI)


---

## 🎯 1. Đề bài & Bài toán thiết kế (The Problem)

### 📌 Định nghĩa vấn đề (bằng chính lời người dùng)
FlashLearn AI — lát cắt tính năng: AI đọc nội dung bài học → tạo bộ flashcard nháp → người dùng kiểm tra, sửa, từ chối → học. 

* **Phát biểu của người dùng:** *"Mình có cả đống note, slide và tài liệu nhưng tới sát kỳ thi vẫn chưa ôn kịp; mình không biết bắt đầu từ đâu, và sợ học sai hoặc bỏ sót ý quan trọng."*
* **Bản chất vấn đề:** Người học bị quá tải thông tin từ nhiều tài liệu tự ghi chép (ghi chú, slide, sách) nhưng thiếu phương pháp tự kiểm chứng và ôn tập chủ động (active recall) nhanh chóng khi kỳ thi đến gần. Họ sợ học sai lệch kiến thức hoặc bỏ sót các khái niệm cốt lõi.

### 👥 Persona & Đối tượng hướng tới
* **Persona chính (SV ôn thi):**  Học sinh THPT, sinh viên đại học (đặc biệt là ngành Y, Luật, Kinh tế có lượng lý thuyết khổng lồ).
Người đi làm tự ôn thi các chứng chỉ chuyên môn (CFA, IELTS, IT Certificates...) trong thời gian eo hẹp.
  * Đặc điểm chung: Cần ghi nhớ một lượng lớn kiến thức dạng văn bản trong thời gian ngắn và tin tưởng vào phương pháp ôn tập chủ động (Active Recall).
* **Anti-persona:** Người học một chủ đề hoàn toàn mới mà không có ghi chú hoặc nguồn tài liệu đáng tin cậy để đối chiếu (dễ bị tin tưởng AI mù quáng - *overtrust*), hoặc người muốn AI học/chấm điểm thay mình.

### 💡 Động lực cốt lõi (The Why)
* Nhớ **đúng & đủ** để đạt điểm thi tốt.
* Giải tỏa lo âu về việc bỏ sót kiến thức hoặc ghi nhớ sai lệch.
* Tiết kiệm hàng giờ đồng hồ so với việc soạn thẻ flashcard thủ công (như viết tay hay tự gõ Quizlet).

---

## ✂️ 2. Lát cắt tính năng lựa chọn (Selected Slice / Scope of AI Work)

Để giải quyết vấn đề trên mà không làm lan man toàn bộ ứng dụng, lát cắt tính năng cốt lõi được định nghĩa là:
> **"AI đọc nội dung bài học (do user dán vào) → tự động tạo bộ flashcard nháp → người dùng kiểm tra, chỉnh sửa, đối chiếu nguồn hoặc loại bỏ → bắt đầu ôn tập (Active Recall) phiên ngắn."**

### 🌐 Vòng đời trải nghiệm (User Journey)
1. **Onboarding:** Đặt kỳ vọng đúng về ranh giới của AI (AI chỉ tạo bản nháp, AI có thể sai, cách đối chiếu nguồn dễ dàng).
2. **Input (During):** Người học dán đoạn tài liệu vào. Nếu tài liệu quá dài, AI sẽ hỏi (Ask) để làm rõ phân khúc cần tập trung thay vì đoán bừa.
3. **Review & Agency (After):** AI hiển thị bản nháp. Phân tách rõ ràng giữa **Dữ kiện từ bài (Fact - 🟦)** và **AI tự diễn giải (Inference - 🟨)** kèm lớp bằng chứng (đối chiếu nguồn).
4. **Active Recall (Study):** Người dùng lật thẻ ôn tập và tự đánh giá độ khó để hệ thống sắp xếp lịch ôn (Implicit feedback).

### ⚙️ Mức độ tự chủ của AI (Agency Design)
* **🟢 Act (Tự làm):** AI tự động gộp các thẻ trùng lặp nội dung và gắn tag chủ đề (rủi ro thấp, người dùng thấy ngay và có nút hoàn tác 1 chạm).
* **🟡 Ask (Hỏi trước):** AI xin xác nhận trước khi lưu các thẻ đã chọn vào bộ thẻ chính hoặc trước khi tự động thiết lập nhắc nhở học tập (ảnh hưởng nhiều đến thói quen và tài nguyên).
* **🔴 Don't Act (Không tự ý làm):** AI tuyệt đối không tự ý xóa thẻ người dùng đã sửa, không tự đánh dấu "đã thuộc" thay cho người học, không tự ý chia sẻ bộ thẻ.

### 🛠️ Vòng khôi phục lỗi (Failure & Recovery)
Khi AI sinh thẻ bị sai lệch kiến thức hoặc tự bịa thông tin:
1. Người dùng bấm **"Đối chiếu nguồn"** để phát hiện mâu thuẫn.
2. Bấm **"Báo sai"** và chọn cụ thể loại lỗi (Không có trong bài, Sai thực tế, Lạc đề).
3. Hệ thống xác nhận đã hiểu loại lỗi và đề xuất cách khôi phục (Tạo lại thẻ bám sát văn bản gốc, Tự sửa tay, hoặc Xóa thẻ).
4. Hệ thống ghi nhớ phản hồi đó cho phiên làm việc hiện tại để tránh lặp lại lỗi tương tự.
