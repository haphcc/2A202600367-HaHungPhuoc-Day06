# Báo Cáo Cá Nhân — Hà Hưng Phước - 2A202600367
**Dự án:** V-Triage AI — Trợ lý phân tuyến chuyên khoa Vinmec  
**Nhóm:** 11 | **Ngày:** 09/04/2026

---

## 1. Role cụ thể trong nhóm

**Prototype Research Lead + Prompt Engineering & Testing**

Tôi phụ trách nghiên cứu hướng triển khai prototype, thiết kế và tinh chỉnh hệ thống prompt cho AI phân tuyến, đồng thời xây dựng bộ test để kiểm tra độ ổn định trước demo. Vai trò của tôi tập trung vào chất lượng suy luận của AI và độ tin cậy của kết quả JSON đầu ra.

---

## 2. Phần phụ trách cụ thể (output rõ ràng)

**a) Prototype research (chiến lược giải pháp):**  
Nghiên cứu và đề xuất hướng dùng LLM-based triage thay vì rule-based thuần. Tôi so sánh nhanh 2 approach theo tiêu chí: tốc độ làm prototype, khả năng hiểu ngôn ngữ tự nhiên tiếng Việt, và chi phí vận hành; từ đó đề xuất kiến trúc prompt + JSON schema để nhóm triển khai trong thời gian hackathon.

**b) Prompt engineering (`src/system_prompt.txt`):**  
Trực tiếp soạn phiên bản nền của system prompt với cấu trúc rõ ràng theo khối quy tắc, ràng buộc đầu ra và tiêu chí confidence. Tôi bổ sung các điều kiện guardrail để AI chỉ trả về đúng phạm vi y tế phân tuyến và không đưa lời khuyên điều trị ngoài scope.

**c) Prompt testing + hiệu chỉnh với test case (`Data/test_cases.json`):**  
Thiết kế quy trình test lặp: chạy test case, ghi nhận lỗi phân loại, chỉnh prompt, rồi test lại. Tôi tập trung vào các tình huống dễ sai như triệu chứng mơ hồ, câu mô tả quá ngắn, hoặc người dùng hỏi ngoài chuyên khoa để đảm bảo nhánh Uncertain Path hoạt động đúng.

---

## 3. SPEC phần nào mạnh nhất, yếu nhất?

**Mạnh nhất — Core Logic & Constraints (Mục 2 + Mục 3):**  
Phần mạnh nhất là thiết kế logic ra quyết định và ràng buộc đầu ra JSON. Nhờ định nghĩa rõ field bắt buộc, định dạng output và ngưỡng confidence, nhóm giảm được lỗi parse JSON và hạn chế việc AI trả lời lan man.

**Yếu nhất — Evaluation Metric định lượng:**  
Dù có test case, phần đánh giá vẫn thiên về quan sát thủ công, chưa có dashboard metric chặt như precision/recall theo từng chuyên khoa. Nếu làm lại, tôi sẽ chuẩn hóa bộ benchmark nhỏ theo từng nhóm triệu chứng để đo tiến bộ sau mỗi lần chỉnh prompt.

---

## 4. Đóng góp cụ thể khác (test, debug, support)

- Viết và tinh chỉnh nhiều phiên bản prompt để xử lý lỗi AI trả confidence quá cao khi dữ liệu triệu chứng còn thiếu.
- Phối hợp debug lỗi AI trả JSON thiếu trường hoặc sai kiểu dữ liệu, giúp luồng xử lý trong app ổn định hơn.
- Hỗ trợ các thành viên kiểm thử end-to-end trước demo: nhập câu hỏi thực tế, kiểm tra route chuyên khoa, kiểm tra fallback khi AI không chắc chắn.
- Đóng góp vào việc chuẩn hóa cách viết câu hỏi follow-up để thu thập thêm triệu chứng thay vì đoán sớm.

---

## 5. Một điều học được trong hackathon mà trước đó chưa biết

**Prompt phải được xem như “spec thực thi” của AI, không chỉ là mô tả yêu cầu.**

Trước đây tôi thường viết prompt theo kiểu tự nhiên. Sau dự án này, tôi học được rằng muốn AI chạy ổn định thì prompt phải có cấu trúc chặt: role, objective, constraints, output schema, negative instructions và tiêu chí quyết định. Chỉ cần thiếu một ràng buộc nhỏ, model có thể đi lệch hành vi ngay khi gặp input lạ.

---

## 6. Nếu làm lại, đổi gì?

**Thiết kế pipeline test tự động cho prompt sớm hơn ngay từ ngày đầu.**

Nếu làm lại, tôi sẽ dựng bộ script đánh giá tự động theo `Data/test_cases.json` để mỗi lần sửa prompt đều có báo cáo pass/fail ngay. Cách này giúp nhóm ra quyết định dựa trên dữ liệu, tránh chỉnh prompt theo cảm giác và giảm rủi ro “fix ca này, hỏng ca khác”.

---

## 7. AI giúp gì và AI sai/mislead ở đâu?

**AI giúp:**
- Tăng tốc quá trình tạo prototype: nhanh chóng chuyển từ ý tưởng triage sang phiên bản chạy được với đầu ra có cấu trúc.
- Hỗ trợ khám phá nhiều phương án wording cho prompt và câu hỏi follow-up để cải thiện khả năng thu thập triệu chứng.
- Giúp mô phỏng các tình huống người dùng đa dạng để test sớm các trường hợp edge case.

**AI sai/mislead:**
- Có xu hướng “overconfident” khi input ít thông tin, khiến kết quả phân khoa trông hợp lý nhưng chưa đủ cơ sở.
- Đôi lúc vẫn trả lời ngoài phạm vi khi prompt thiếu rào chắn rõ ràng (đặc biệt ở phần tư vấn điều trị).
- Khi tinh chỉnh prompt nhiều vòng, model có thể xuất hiện regression ở các case cũ nếu không có bộ test hồi quy đi kèm.
