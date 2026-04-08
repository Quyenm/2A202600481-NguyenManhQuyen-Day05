# BÁO CÁO NGẮN: PHÂN TÍCH TRỢ LÝ AI MONI (MOMO)

## 1. Đánh giá 4 Lộ trình phát triển (4 Paths)
Moni đang dịch chuyển trải nghiệm từ "Tap-to-interact" sang "Conversational-UI", với mức độ hoàn thiện ở 4 giai đoạn như sau:

* **Path 1 - Điều hướng & FAQ (Hoàn thiện tốt):** Đang làm tốt vai trò thay thế thanh Search. Khả năng nhận diện ý định (Intent) cơ bản để mở mini-app chuẩn xác.
* **Path 2 - Giao dịch (Đang hoàn thiện):** Khả năng trích xuất thông tin để điền sẵn form (pre-fill) từ câu lệnh ổn (VD: "Chuyển 50k cho mẹ"). Tuy nhiên, luồng dễ "gãy" nếu câu lệnh chứa nhiều yêu cầu phức tạp (multi-intent).
* **Path 3 - Cố vấn Tài chính - PFM (Sơ sài):** Trải nghiệm chưa cá nhân hóa. AI chưa kết nối sâu với dữ liệu giao dịch lịch sử để đưa ra insights động, chủ yếu vẫn dựa trên template có sẵn.
* **Path 4 - Tác nhân Tự trị (Chưa có):** Chưa thể tự ra quyết định hay tự động hóa chuỗi hành động (VD: Tự động trích tiền nhàn rỗi sang quỹ sinh lời).

## 2. Phân tích Khoảng trống: Marketing vs. Thực tế

| Tiêu chí | Thông điệp Marketing | Năng lực Thực tế (Sản phẩm) | Độ hụt (Gap) |
| :--- | :--- | :--- | :--- |
| **Độ hiểu NLU** | Hiểu ngôn ngữ tự nhiên như người thật. | Phụ thuộc nhiều vào keyword. Khi không hiểu sẽ rớt xuống luồng fallback (hiển thị menu nút bấm) như bot truyền thống. | **Lớn** |
| **Cá nhân hóa** | Chuyên gia tài chính thấu hiểu bạn nhất. | Trải nghiệm chung chung. Việc nhúng dữ liệu cá nhân (RAG) vào AI realtime bị rào cản bởi chi phí API và độ trễ. | **Trung bình** |
| **Tính Chủ động** | Chủ động nhắc nhở, tối ưu tài chính. | Vẫn là AI bị động (Reactive - hỏi mới đáp). Thiếu tính dự đoán nhu cầu trong luồng hội thoại. | **Lớn** |

## 3. Nguyên nhân (Root Causes) & Đề xuất chiến lược

**Nguyên nhân của Gap:**
1.  **Đặc thù FinTech:** Sai lệch (Hallucination) liên quan đến tiền bạc là thảm họa. MoMo buộc phải "trói" LLM bằng các kịch bản tĩnh, làm giảm sự thông minh của AI.
2.  **Thiếu Data Flywheel thực chất:** Dữ liệu chat nhiều nhưng chưa có cơ chế thu thập feedback tự nhiên (VD: user tự sửa lỗi khi AI làm sai) để tự động đưa vào huấn luyện (fine-tune) lại mô hình.

**Khuyến nghị (Actionables):**
* **Tái định vị:** Đừng truyền thông là "AI siêu việt". Hãy định vị Moni là "Trợ lý giúp hoàn thành tác vụ trên MoMo nhanh gấp 3 lần bằng giọng nói".
* **Tập trung vào Path 2:** Thay vì cố làm Cố vấn tài chính (Path 3), hãy biến thao tác giao dịch phức tạp (VD: *"Chia hóa đơn ăn trưa 300k cho A và B, kèm lời nhắn"* ) thành Killer Feature hoàn hảo nhất.