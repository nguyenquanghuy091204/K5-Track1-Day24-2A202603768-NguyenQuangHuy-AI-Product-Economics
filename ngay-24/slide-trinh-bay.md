# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Kiến nghị **Thử nghiệm nhỏ** SổSạch trên 15 văn phòng kế toán trong 3 tháng với gói kết hợp **1.990.000 đồng/tháng** (bao gồm 1.000 hoá đơn, vượt hạn mức 2.200 đồng/hoá đơn), bởi kịch bản cơ sở đạt NPV +935,5 triệu đồng (LTV ÷ CAC = 10,1 lần) nhưng kịch bản xấu hết tiền ở tháng 7 (NPV -5.001,5 triệu đồng).

- **Điều kiện mở rộng sau 3 tháng:** doanh thu bình quân đạt từ 3.713.926 đồng/khách/tháng trở lên (ngưỡng hoà vốn) và CAC không vượt trần 11.097.587 đồng/khách.
- **Cơ sở định giá:** phí vượt 2.200 đ/hoá đơn đạt giá sàn 2.113 đ; văn phòng nhỏ chỉ trả 24,9% lương nhân viên nhập liệu (8 triệu), biên gộp sau chia đối tác 0% đạt 68,8%.
- **Phương án cắt giảm nếu rơi vào kịch bản xấu từ tháng 4:** hoãn tuyển dụng, thu hẹp nhân sự từ 6 xuống 4 người và tạm dừng chi bán mới để bảo toàn tiền mặt.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đồng (gọi AI 254 đ, người kiểm tra 250 đ, phần còn lại 200 đ) | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 lần (LTV trên lợi nhuận gộp 91,0 triệu đ / CAC 9,0 triệu đ) | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần (LTV 35,2 triệu đ / CAC 13,5 triệu đ) | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 tháng | Sheet 4, D12 |
| NPV 24 tháng | 935,5 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -5.001,5 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (Sheet 5, B66):** **Doanh thu bình quân giảm** — mức giảm 20% kéo NPV hụt 2.900,6 triệu đồng (xuống -1.965,1 triệu, hết tiền tháng 8).
- **Nguyên nhân rủi ro cao:** 64,9% doanh thu phụ thuộc vào nhóm văn phòng lớn (chiếm 30% tệp khách), nhưng nhóm này phải chi 8,59 triệu/tháng (bằng 107,4% lương 1 nhân viên nhập liệu) nên có động cơ rời đi; nếu mất nhóm khách lớn, NPV giảm còn -3.827,4 triệu và hết tiền ở tháng 7.
- **Luật xử lý (Sheet 7, câu 4):** NẾU doanh thu bình quân xuống dưới 3.713.926 đ/tháng TRONG 2 tháng liên tiếp trên tối thiểu 15 văn phòng THÌ dừng mở rộng bán hàng và cơ cấu lại bậc giá cho văn phòng lớn. KHÔNG THÌ không hạ giá gói cơ bản 1,99 triệu hoặc giảm phí vượt dưới giá sàn 2.113 đ.
- **Mức cảnh báo theo dõi hằng tuần (Sheet 5, dòng 72–77 & Sheet 2):** ngưỡng nguy khi doanh thu bình quân < 3.713.926 đ/tháng, biên gộp < 62,3%, CAC > 11.097.587 đ, khách mới tháng đầu < 11 khách, chi phí cố định > 245.357.465 đ/tháng, chia đối tác > 6,5%; mức đáng lo theo Sheet 2 là tiền AI/doanh thu 30–60% (khách lớn đang ở 32,8%). Product Manager và Kế toán theo dõi hằng tuần.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->