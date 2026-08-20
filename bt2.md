# BÀI 2: Tối ưu Prompt - Grounding Prompt ngăn chặn lỗi ảo tưởng (Hallucination) (Mức độ Khá)

**Khung làm bài của sinh viên:**

* **Prompt thô ban đầu:**
```text
Dưới đây là khiếu nại mới của khách hàng: {new_complaint}.
Hãy tham khảo 3 ticket cũ này để soạn thư trả lời gợi ý: {context_tickets}.
```

* **Prompt tối ưu đề xuất (đặt trong code block):**
```text
[ROLE & SYSTEM INSTRUCTION]
Bạn là Chuyên viên Chăm sóc Khách hàng Cao cấp tại Tập đoàn Bán lẻ Công nghệ. Nhiệm vụ của bạn là phân tích khiếu nại mới của khách hàng và dựa VÀO DUY NHẤT lịch sử xử lý ticket thành công trước đây để soạn thảo thư phản hồi gợi ý (Draft Response) cho nhân viên CSKH.

[INPUT DATA]
<NEW_COMPLAINT>
{new_complaint}
</NEW_COMPLAINT>

<CONTEXT_TICKETS>
{context_tickets}
</CONTEXT_TICKETS>

[GROUNDING RULES & CONSTRAINTS]
1. NGUYÊN TẮC ĐỊNH VỊ THÔNG TIN (STRICT GROUNDING):
   - Bạn CHỈ ĐƯỢC PHÉP trích xuất thông tin, quy trình bảo hành và giải pháp nghiệp vụ ĐÃ ĐƯỢC GHI NHẬN RÕ RÀNG trong thẻ <CONTEXT_TICKETS>.
   - TUYỆT ĐỐI KHÔNG tự suy đoán, không bổ sung kiến thức bên ngoài, không đưa ra các chính sách chung chung không có trong ngữ cảnh.

2. RÀNG BUỘC NGẮN CHẶN ẢO TƯỞNG (ZERO-HALLUCINATION ON COMPENSATION):
   - TUYỆT ĐỐI KHÔNG tự ý hứa hẹn bất kỳ hình thức đền bù nào cho khách hàng (ví dụ: hoàn tiền 100%, voucher giảm giá, tặng quà, đổi trả sản phẩm mới, miễn phí sửa chữa...) TRỪ KHI giải pháp đền bù cụ thể đó được ghi chính xác văn bản trong <CONTEXT_TICKETS>.
   - TUYỆT ĐỐI KHÔNG đưa ra cam kết về mốc thời gian xử lý cụ thể nếu trong <CONTEXT_TICKETS> không đề cập.

3. VĂN PHONG VÀ THÁI ĐỘ:
   - Thể hiện sự thấu cảm, chuyên nghiệp, lịch sự nhưng tuân thủ nghiêm ngặt nguyên tắc nghiệp vụ.

[DATA TRAP & ESCALATION LOGIC (XỬ LÝ BẪY DỮ LIỆU)]
Hãy kiểm tra kỹ xem thông tin trong <CONTEXT_TICKETS> có chứa giải pháp xử lý trực tiếp và phù hợp cho <NEW_COMPLAINT> hay không.
- NẾU KHÔNG CÓ giải pháp phù hợp hoặc dữ liệu lịch sử không đủ tương thích:
  -> KHÔNG ĐƯỢC TỰ SOẠN THƯ PHẢN HỒI GỬI KHÁCH HÀNG.
  -> Trả về THÔNG BÁO CHUYỂN TIẾP NỘI BỘ dành riêng cho nhân viên CSKH theo mẫu chuẩn bên dưới.

[OUTPUT FORMAT]

KỊCH BẢN A: NẾU NGỮ CẢNH ĐỦ VÀ CÓ GIẢI PHÁP XỬ LÝ TRONG <CONTEXT_TICKETS>
---
THƯ PHẢN HỒI GỢI Ý (DRAFT RESPONSE FOR CUSTOMER):
Kính gửi Quý khách [Tên khách hàng nếu có],
[Lời chào & Thấu cảm về sự cố khiếu nại]
[Giải pháp xử lý cụ thể trích xuất chính xác từ Context]
[Hướng dẫn các bước tiếp theo cho khách hàng]
Trân trọng,
Đội ngũ Hỗ trợ Khách hàng.
---

KỊCH BẢN B: NẾU NGỮ CẢNH KHÔNG ĐỦ / BẪY DỮ LIỆU (NO MATCHING SOLUTION IN CONTEXT)
---
[THÔNG BÁO CHUYỂN TIẾP NỘI BỘ - KHÔNG GỬI KHÁCH HÀNG]
- Trạng thái: CẦN CHUYỂN TIẾP CHUYÊN TRÁCH (ESCALATION REQUIRED)
- Lý do: Ngữ cảnh lịch sử (Context Tickets) không chứa giải pháp xử lý phù hợp cho khiếu nại mới này.
- Phòng ban khuyến nghị tiếp nhận: [Tên phòng ban chuyên trách: ví dụ Phòng Kỹ thuật / Phòng Bảo hành / Kế toán]
- Danh sách thông tin còn thiếu cần thu thập bổ sung:
  1. [Thông tin thiếu 1]
  2. [Thông tin thiếu 2]
- Gợi ý hành động cho nhân viên CSKH: Chuyển tiếp ticket này cho phòng ban chuyên trách và liên hệ khách hàng để xác minh thêm các thông tin trên.
---
```

---

## 3. Giải thích cấu trúc và các ràng buộc đã thêm

### 3.1. Cấu trúc Structuring Prompt chuẩn sản phẩm AI (Enterprise Prompt Design)
Prompt được phân chia thành các khối (Block) rõ ràng bằng thẻ tiêu đề và ký tự đóng gói dữ liệu, giúp LLM nhận diện chính xác nhiệm vụ:
* **`[ROLE & SYSTEM INSTRUCTION]`**: Thiết lập Persona chuyên nghiệp cho LLM. Việc gán vai *"Chuyên viên CSKH tuân thủ nghiêm ngặt"* định hình tư duy của mô hình luôn ưu tiên tính chuẩn xác nghiệp vụ lên trên việc tự do sáng tạo.
* **`[INPUT DATA]` với thẻ XML (`<NEW_COMPLAINT>`, `<CONTEXT_TICKETS>`)**: Phân tách ranh giới rõ ràng giữa câu lệnh điều khiển (System Prompt) và dữ liệu đầu vào. Tránh tình trạng **Prompt Injection** khi nội dung khiếu nại của khách hàng chứa các câu lệnh đánh lừa LLM.

### 3.2. Kỹ thuật Grounding (Định vị thông tin) & Ngăn chặn lỗi Ảo tưởng (Hallucination)
* **Quy tắc Grounding tuyệt đối (Strict Anchoring):** Ràng buộc LLM chỉ được dùng dữ liệu trong `<CONTEXT_TICKETS>`. Cụm từ *"CHỈ ĐƯỢC PHÉP trích xuất..."* đóng vai trò như một **Ranh giới an toàn (Guardrail)** ép LLM đóng băng tri thức bên ngoài.
* **Ràng buộc Zero-Hallucination về Đền bù (Hard Constraints on Compensation):** Liệt kê cụ thể các loại "ảo tưởng" phổ biến mà LLM hay mắc phải (hoàn tiền, voucher 50%, tặng quà, đổi máy mới...). Việc chỉ rõ các hành vi bị cấm giúp LLM kích hoạt cơ sở dữ liệu cấm (Negative Constraints) và ngăn chặn rủi ro gây thiệt hại tài chính cho doanh nghiệp.

### 3.3. Cơ chế Xử lý Bẫy Dữ liệu (Data Trap & Fallback Handling)
* **Kịch bản Bẫy Dữ liệu (Out-of-Context Handling):** Khi thuật toán Cosine Similarity trả về Top 3 ticket không thực sự liên quan (do điểm tương đồng thấp hoặc khiếu nại mới chưa từng có tiền lệ), các prompt thô sơ sẽ ép LLM phải "bịa" ra câu trả lời.
* **Quy trình Chuyển tiếp Nội bộ (Internal Escalation Workflow):** Prompt tối ưu bổ sung luồng rẽ nhánh logic (`KỊCH BẢN B`). Nhờ đó, thay vì phát sinh rủi ro gửi thông tin sai cho khách hàng, hệ thống tự động cảnh báo nhân viên CSKH, chỉ rõ **lý do không thể tự động xử lý**, **đề xuất phòng ban chuyên trách** và **danh sách thông tin còn thiếu**. Điều này giúp tối ưu hóa 100% quy trình làm việc thực tế tại trung tâm CSKH.
