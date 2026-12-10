# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** SổSạch với 15 văn phòng kế toán trong 3 tháng, giá gói kết hợp **1.990.000 đồng/tháng** (gồm 1.000 hoá đơn, vượt 2.200 đồng/hoá đơn), vì kịch bản cơ sở đạt NPV +935,5 triệu đồng và LTV ÷ CAC = 10,1 lần nhưng kịch bản xấu hết tiền ngay tháng 7 (NPV -5.001,5 triệu đồng).

- **Điều kiện mở rộng sau 3 tháng:** doanh thu bình quân đạt từ 3,72 triệu đồng/khách/tháng trở lên và CAC không vượt 11 triệu đồng/khách.
- **Lý do giữ mức giá:** phí vượt 2.200 đ/hoá đơn đạt giá sàn 2.113 đ; khách thường trả 24,9% lương nhân viên nhập liệu (8 triệu), biên sau chia đối tác 0% đạt 68,8%.
- **Kế hoạch cắt giảm nếu rơi vào kịch bản xấu từ tháng 4:** hoãn tuyển, thu hẹp đội ngũ từ 6 xuống 4 người và tạm dừng chi bán hàng mới để giữ dòng tiền.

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

- **Biến nguy hiểm nhất (Sheet 5, B66):** **Doanh thu bình quân giảm** — chỉ cần giảm 20% thì NPV giảm 2.900,6 triệu đồng (tụt xuống -1.965,1 triệu, hết tiền tháng 8).
- **Vì sao dễ xảy ra:** 64,9% doanh thu đến từ nhóm văn phòng lớn (30% tệp khách), nhưng nhóm này phải trả 8,59 triệu/tháng (bằng 107,4% lương 1 nhân viên nhập liệu) nên có lý do bỏ đi; nếu mất nhóm này, NPV tụt còn -3.827,4 triệu và hết tiền ngay tháng 7.
- **Luật xử lý (Sheet 7, câu 4):** NẾU doanh thu bình quân giảm dưới 3,72 triệu/tháng TRONG 2 tháng liên tiếp trên ít nhất 15 văn phòng THÌ dừng mở rộng bán hàng và thiết kế lại bậc giá cho văn phòng lớn. KHÔNG THÌ không giảm giá gói cơ bản 1,99 triệu hay hạ phí vượt dưới giá sàn 2.113 đ.
- **Mức cảnh báo theo dõi hằng tuần (Sheet 5, dòng 72–77):** ngưỡng nguy khi doanh thu bình quân < 3.713.926 đ/tháng, biên gộp < 62,3%, CAC > 11.097.587 đ, khách mới tháng đầu < 11 khách, chi phí cố định > 245.357.465 đ/tháng, chia đối tác > 6,5% (Product Manager và Kế toán theo dõi hằng tuần).

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->