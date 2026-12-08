# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Làm một mình (không tham gia Bài tập 2 theo bàn)
- Thành viên và ngành: Đinh Hoàng Phong — HR / tuyển dụng

> **Ghi chú:** bảng này do tôi **tự làm một mình**, theo quy tắc của [RUBRIC](../RUBRIC.md) cho người vắng Bài tập 2: phần A chỉ có dòng ngành của tôi, phần B rút ra từ các case của chính tôi. Vì chỉ có một ngành, các câu hỏi "ngành nào" được trả lời bằng so sánh giữa các case trong ngành HR, không phải giữa các ngành.

## A · Tổng hợp theo ngành

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| HR / tuyển dụng (Đinh Hoàng Phong) | Cao: AI quyết định ai được đi tiếp, ảnh hưởng cơ hội việc làm; ứng viên không biết hồ sơ do AI chấm nên khó phản đối | Opportunity loss · Dignity loss | Model (case 1 Workday: **giả thuyết**; case 3 UW: có căn cứ trong thí nghiệm). Riêng case 2 iTutorGroup: lỗi nằm ở **quy tắc do con người lập trình** (có căn cứ), lớp thiếu kiểm soát là Safety system (**giả thuyết**) | Cao: recruiter xem lại hồ sơ AI đề xuất loại **trước khi** gửi thư từ chối; HR và pháp chế kiểm tỷ lệ qua vòng theo tuổi, giới **hằng quý**; kiểm thử thiên lệch **trước khi** bật công cụ mới; có kênh để ứng viên yêu cầu người thật xem lại |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | HR / tuyển dụng ở mức **Cao**. Trong ngành, kiểu sàng lọc tự động hàng loạt bằng một nền tảng dùng chung là high stakes nhất, vì cùng một người có thể bị loại lặp lại ở nhiều công ty | Workday, ứng viên bị từ chối hơn 100 lần qua cùng nền tảng (Phong — HR) |
| Harm nào hay lặp lại? | **Opportunity loss**, gặp ở cả 3 case; Dignity loss đi kèm. Nhóm bị hại lặp lại: **ứng viên lớn tuổi** (2 case) | iTutorGroup tự động loại hơn 200 ứng viên lớn tuổi (Phong — HR); Workday (Phong — HR); Nghiên cứu UW về LLM xếp hạng CV (Phong — HR) |
| Layer nào hay bắt đầu lỗi? | Không chỉ Model. **Model** có căn cứ ở case UW (đổi tên là đổi kết quả) và là giả thuyết ở case Workday; nhưng ở case iTutorGroup lỗi do **con người cài quy tắc** và **thiếu Safety system** chặn tiêu chí bị cấm. Kết luận: lỗi trong HR hay bắt đầu ở chỗ **tiêu chí lọc** (học từ dữ liệu hoặc cài tay), cộng với việc **không có người xem lại hồ sơ bị loại** (có căn cứ ở iTutorGroup, nơi phần mềm "automatically reject"; giả thuyết ở Workday) | Nghiên cứu UW (Phong — HR); Workday (Phong — HR); iTutorGroup (Phong — HR) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | HR cần **guardrail trước quyết định loại**: con người xem lại trước khi từ chối, ẩn tên và tuổi khi AI chấm, kiểm thử thiên lệch định kỳ; vì khi ứng viên đã bị loại thì họ thường không biết để khiếu nại | iTutorGroup: dàn xếp buộc cấm hỏi ngày sinh và đào tạo người tuyển dụng (Phong — HR); Workday, kiện tập thể ứng viên từ 40 tuổi (Phong — HR); Nghiên cứu UW: tên nam da đen không lần nào được ưu tiên hơn tên nam da trắng (Phong — HR) |
