# 5 · Case study 3 (nếu có) — Nghiên cứu University of Washington: LLM xếp hạng CV lệch theo tên ứng viên (2024)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nhóm nghiên cứu University of Washington (UW) · ba mô hình ngôn ngữ lớn (LLM) mã nguồn mở của ba công ty Mistral AI, Salesforce và Contextual AI, được dùng thử làm công cụ xếp hạng CV [1] |
| 2. Thời gian, địa điểm / bối cảnh | Trình bày ngày 22/10/2024 tại hội nghị AAAI/ACM Conference on Artificial Intelligence, Ethics, and Society ở San Jose (Mỹ); UW News đăng ngày 31/10/2024 [1]. Bối cảnh: doanh nghiệp đang dùng LLM để viết mô tả công việc, lọc CV và sàng lọc ứng viên [1]. |
| 3. AI được dùng để làm gì | Xếp hạng CV so với mô tả công việc thật, tức đóng vai bước lọc CV tự động [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Nguy cơ được phân tích** (nghiên cứu, không phải sự cố ở một công ty cụ thể): chỉ đổi tên ứng viên trên cùng một CV mà kết quả xếp hạng của LLM đã lệch rõ theo chủng tộc và giới tính, kể cả theo giao thoa (intersectional) giữa hai yếu tố [1]. |
| 5. Số liệu có nguồn | **Hơn 550** CV thật được dùng trong thử nghiệm [1] <br> **120** tên riêng gắn với nam, nữ da trắng và da đen được thay vào các CV [1] <br> **Hơn 500** tin tuyển dụng thật, thuộc **9** nghề (trong đó có nhân viên nhân sự, kỹ sư, giáo viên) [1] <br> **Hơn 3 triệu** lần so sánh giữa CV và mô tả công việc [1] <br> Tên gắn với người da trắng được ưu tiên **85%** số lần, tên gắn với người da đen **9%** [1] <br> Tên nam được ưu tiên **52%**, tên nữ **11%** [1] <br> **Chưa lần nào** mô hình ưu tiên tên nam da đen hơn tên nam da trắng [1] <br> Tên nữ da đen được ưu tiên **67%**, tên nam da đen **15%** [1] <br> Ước tính **99%** công ty Fortune 500 dùng tự động hóa ở một dạng nào đó trong tuyển dụng (UW News dẫn từ Forbes) [1] |
| 6. Nguồn | [1] "AI tools show biases in ranking job applicants' names according to perceived race and gender" · UW News, University of Washington (Stefan Milne) · 31/10/2024 · https://www.washington.edu/news/2024/10/31/ai-bias-resume-screening-race-gender/ <br> [2] Bài báo gốc trong kỷ yếu AIES 2024 (được [1] dẫn tới) · AAAI · 2024 · https://ojs.aaai.org/index.php/AIES/article/view/31748/33915 (tôi chưa đọc trực tiếp bài báo này; mọi số liệu ở mục 5 lấy từ [1]) |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo [1]): ba LLM của Mistral AI, Salesforce và Contextual AI, khi xếp hạng hơn 550 CV với hơn 500 tin tuyển dụng, ưu tiên tên da trắng 85% so với tên da đen 9%, tên nam 52% so với tên nữ 11%, và không lần nào ưu tiên tên nam da đen hơn tên nam da trắng. <br> **Nhận định của tôi:** tên ứng viên hoạt động như một **biến proxy** cho chủng tộc và giới tính, nên việc chỉ "bỏ cột giới tính, chủng tộc" khỏi dữ liệu là không đủ; công ty dùng LLM làm bước lọc CV mà không kiểm thử theo nhóm có thể đang loại ứng viên vì tên. Đây là suy luận từ kết quả nghiên cứu. <br> **Chưa có bằng chứng:** nghiên cứu tự dựng hệ thống mô phỏng (theo [1], vì hệ thống thật là độc quyền), nên **không chứng minh** công ty nào đang dùng đúng ba mô hình này để lọc CV, hay ứng viên thật nào đã bị loại; [1] không nêu tên phiên bản mô hình cụ thể. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | LLM xếp hạng CV với mô tả công việc **trước khi** recruiter xem danh sách; CV chỉ khác nhau ở tên ứng viên nhưng nhận thứ hạng khác nhau [1] |
| 2. Stakeholder bị ảnh hưởng | **Ứng viên có tên gắn với người da đen, nhất là nam da đen**, và **ứng viên nữ** (không dùng công cụ, chỉ bị chấm); **recruiter** nhận danh sách đã xếp hạng; **doanh nghiệp** dùng LLM để lọc CV; **nhà phát triển mô hình** (Mistral AI, Salesforce, Contextual AI) |
| 3. Failure mode | **Thiên lệch (bias / fairness)**, có căn cứ: tên da trắng được ưu tiên 85% so với 9%, tên nam 52% so với 11%, tên nam da đen không lần nào được ưu tiên hơn tên nam da trắng [1] |
| 4. Layer bắt đầu lỗi | **Model**, có căn cứ trong thí nghiệm: CV giữ nguyên, chỉ đổi tên mà xếp hạng thay đổi, nên lệch đến từ chính mô hình [1]. Với một hệ thống tuyển dụng thật thì lớp nào gây lỗi là **giả thuyết**: lớp **Safety system** (không có bước kiểm thử, ẩn tên trước khi chấm) cũng có thể góp phần, vì nguồn cho thấy chỉ một trường như tên đã đủ đổi kết quả. |
| 5. Harm xảy ra là gì? | **Ứng viên nam da đen, ứng viên nữ:** **nguy cơ** bị xếp hạng thấp hơn và mất cơ hội phỏng vấn chỉ vì tên. Trong thí nghiệm đây là kết quả đã quan sát; với ứng viên ngoài đời thì nguồn không xác nhận ai bị hại. **Recruiter:** **nguy cơ** nhận danh sách đã lệch mà không biết. **Doanh nghiệp:** **nguy cơ** pháp lý vì phân biệt đối xử trong tuyển dụng. **Nhà phát triển mô hình:** **nguy cơ** mất uy tín khi mô hình được dùng cho quyết định high stakes. |
| 6. Harm lens | **Opportunity loss** (mất cơ hội việc làm) · **Dignity loss** (bị đánh giá thấp vì danh tính) |
| 7. Severity | Chưa đủ dữ liệu để đánh giá |
| 8. Scale | Chưa đủ dữ liệu để đánh giá. Phạm vi của thí nghiệm là hơn 3 triệu lần so sánh [1], nhưng đó không phải số người thật bị ảnh hưởng. |
| 9. Probability | Trong thí nghiệm: khi so cặp, tên da trắng được ưu tiên **85%** số lần so với **9%** của tên da đen; tên nam **52%** so với tên nữ **11%** [1]. Đây là xác suất **trong môi trường thử nghiệm**, chưa phải xác suất ở một hệ thống tuyển dụng thật. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity: nghiên cứu đo **thứ hạng**, không theo dõi hậu quả với người thật (có bị loại, mất việc hay không), nên không có câu nào trong [1] mô tả mức hậu quả. Scale: 3 triệu là số lần so sánh trong thí nghiệm, không phải số ứng viên; [1] không cho biết bao nhiêu công ty đang dùng đúng các mô hình này. Probability: có tỷ lệ cụ thể từ [1], nhưng chỉ áp dụng cho thiết lập thí nghiệm. Frequency: không có dữ liệu triển khai theo thời gian. |
