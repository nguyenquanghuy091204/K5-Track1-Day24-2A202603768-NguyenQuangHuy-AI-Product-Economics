# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Hiểu đề bài & chọn đề (Chuẩn bị, NV0) | Tóm tắt yêu cầu từ README, RUBRIC, CHECKPOINTS, SUBMISSION và so sánh 3 đề giả định | Tự chốt chọn Đề 1 · SổSạch, tự điền README mục 1 và sheet `0_Đầu vào` | Chạy `py check_setup.py` ra `Sẵn sàng`; chạy `py scripts/kiem_nop_bai.py` xác nhận README mục 1 và sheet 0 báo `✓` |
| Lập 3 báo cáo tài chính (Phần A) | Giải thích nguyên tắc ghi nhận theo kỳ và gợi ý kiểm chứng các khoản mục của Trợ Lý Xanh | Tự phân loại 11 giao dịch (`G7:G17`), nhập số liệu Bài 1–3 và tự viết câu trả lời 1–3 (`C75:C77`) | Mở Excel kiểm tra toàn bộ ô tự kiểm cột G (`G23:G72`) đều báo `Đạt`, đặc biệt `G33`, `G52`, `G71` khớp hoàn toàn |
| Tính chi phí, định giá, 3 kịch bản (NV1–NV3) | Hướng dẫn cấu trúc từng sheet và kiểm chứng công thức tính toán theo số liệu Đề 1 | Tự nhập số liệu Đề 1 và viết nguồn/lý do vào sheet 1, 2, 3 trong `CS9_Workshop.xlsx` | Lưu, đóng Excel rồi chạy `py scripts/tom_tat.py` và `py scripts/kiem_nop_bai.py` xác nhận 0 lỗi đơn vị, không ô công thức nào bị gõ đè |
| Phản biện ghi chú quyết định & 3 slide (NV4–NV5) | Rà soát khuôn luật `NẾU–TRONG–THÌ–KHÔNG THÌ` và kiểm tra khớp số Slide 2 | Viết `slide-trinh-bay.md` và đối chiếu đủ 3 câu hỏi riêng của Đề 1 | Chạy `py scripts/kiem_nop_bai.py` xác nhận hết cảnh báo độ dài NV4, Slide 1 đúng quyết định + giá, Slide 2 khớp 9/9 dòng với Excel |