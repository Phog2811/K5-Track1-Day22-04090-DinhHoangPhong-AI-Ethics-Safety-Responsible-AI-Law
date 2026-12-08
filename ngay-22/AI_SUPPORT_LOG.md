# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: Claude Code (Claude Opus 5.5), có công cụ tìm kiếm web và tải trang.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề | Đọc trang lab trên LMS và repo template, tóm tắt yêu cầu, rubric, hạn nộp | Đăng nhập LMS, xác nhận ngành HR / tuyển dụng | Đối chiếu bản tóm tắt với RUBRIC.md và SUBMISSION.md |
| Tìm case | Gợi ý 4 hướng: iTutorGroup (EEOC 2023), Mobley v. Workday, nghiên cứu UW 2024 về LLM xếp hạng CV, HireVue | Chọn Workday (case 1), iTutorGroup (case 2), UW (case 3); bỏ HireVue vì chưa có nguồn mở được | Bỏ case Amazon để tránh trùng ví dụ mẫu |
| Kiểm nguồn case Workday | Tải 5 đường dẫn; 4 bị chặn (403/404/451), đọc được bài của Holland & Knight (27/05/2025) | Chỉ dùng số liệu có trong bài đọc được | Con số "1.1 billion đơn bị từ chối" có trong kết quả tìm kiếm nhưng **không** đọc được trong nguồn nào mở được, nên **không đưa vào bài**. Ngày phán quyết tháng 7/2024 cũng không có trong nguồn, nên bỏ. |
| Kiểm nguồn case UW | Tải bài UW News 31/10/2024, trích nguyên văn các câu có số | Đưa 9 số liệu vào mục 5, đều từ [1] | Khớp từng con số với câu trích (85%, 9%, 52%, 11%, 67%, 15%, 550, 120, 500, 9 nghề, 3 triệu). Bài báo gốc AIES chưa đọc, ghi rõ ở mục 6. |
| Kiểm nguồn case iTutorGroup | Trang EEOC chặn tải tự động; AI không đưa số liệu nào vào bài khi chưa có nguồn | Tự mở thông cáo của EEOC (13/09/2023) trên trình duyệt, copy toàn văn đưa cho AI | Mọi số liệu ở mục 5 (365.000 USD, 55 và 60 tuổi, hơn 200 ứng viên, 5 năm giám sát, 3 công ty, số vụ kiện) đối chiếu với toàn văn thông cáo. Ghi rõ đây là "alleged conduct" và nguồn không nói phần mềm có dùng machine learning. |
| Mục 6 (không tham gia thảo luận bàn) | Tìm và tải nguồn cho 1 case mỗi ngành Y tế, Mobility, Giáo dục; soạn phần A và B | Quyết định không bịa thành viên hay buổi thảo luận; ghi rõ trong file là tự tổng hợp | Chỉ dùng câu có trong nguồn đã tải được (VICE, California DMV, Ofqual). Bỏ các con số không đọc được trong nguồn: Cruise kéo lê người đi bộ khoảng 20 feet, 39,1% điểm A-level bị hạ (trang BBC và Guardian bị chặn) |
| Viết phân tích | Soạn nháp Snapshot, Brief Case, Harm Map, bảng tổng hợp | Đọc lại, sửa câu chữ | Severity, Scale, Probability, Frequency chỉ chấm khi có câu hoặc số trong nguồn, còn lại ghi "Chưa đủ dữ liệu để đánh giá"; layer của case Workday ghi rõ là giả thuyết |
