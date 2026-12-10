# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** sản phẩm Trợ lý AI sàng lọc CV trên 10 doanh nghiệp SME trong 90 ngày (3 tháng), bán gói kết hợp giá **1.800.000 đồng/tháng** (gồm 400 CV) cộng phí vượt hạn mức **5.000 đồng/CV**, vì kịch bản cơ sở đạt NPV 24 tháng **+2.895,3 triệu đồng** (LTV trên lợi nhuận gộp ÷ CAC = **11,1 lần**), nhưng kịch bản xấu hết tiền vào **tháng 9** với NPV **-3.519,6 triệu đồng**.

- **Mục tiêu 90 ngày:** kiểm chứng doanh thu bình quân thực tế ≥ 2,65 triệu đồng/khách và hạ tỷ lệ HR duyệt xuống ≤ 15% (Mức 2) trên ≥ 500 CV trước khi mở rộng bán thương mại.
- **Kế hoạch cắt giảm nếu trượt về kịch bản xấu ở tháng 4:** cắt giảm 50% chi phí bán hàng và hoãn tuyển 2 vị trí để hạ định phí từ 160 triệu xuống 110 triệu đồng/tháng.
- **Neo giá sống được:** khách thường trả 12,0% lương HR (15 triệu/tháng), khách dùng nhiều (1.600 CV) trả 7,8 triệu = 52,0% lương (trong vùng 50–70%, rẻ hơn 6.000 đồng/CV làm thủ công); gói không giới hạn sẽ lỗ -45,1% trên khách dùng nhiều.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.633 đồng/CV (gọi AI 283 đ, người duyệt 900 đ, hạ tầng & khác 450 đ; phần chìm 477,6%) | Sheet 1, B24 |
| Biên lợi nhuận gộp | 67,2% (kịch bản xấu: 50,8%; sau chia đối tác 0%: 67,2%) | Sheet 4, C7 |
| LTV ÷ CAC | 11,1 lần (LTV trên lợi nhuận gộp 55,46 triệu ÷ CAC 5,00 triệu) | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,8 lần (LTV trên lợi nhuận gộp 20,97 triệu ÷ CAC 7,50 triệu) | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 2,3 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 5,6 tháng | Sheet 4, D12 |
| NPV 24 tháng | 2.895,3 triệu đồng (hoàn vốn dự án tháng 17, không hết tiền) | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.519,6 triệu đồng (tiền mặt thấp nhất -1.716,7 triệu) | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 9 (tháng 9) | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (Sheet 5, B66):** **Doanh thu bình quân giảm** — giảm 20% (từ 3,30 triệu xuống 2,64 triệu đồng/khách) làm NPV 24 tháng tụt **2.915,7 triệu đồng** xuống **-20,4 triệu đồng**.
- **Vì sao dễ thay đổi:** 59,1% doanh thu phụ thuộc vào 25% SME tuyển nhiều; nếu nhóm này bỏ đi và thay bằng khách thường (Sheet 5, dòng 68), NPV tụt **4.372,6 triệu** xuống **-1.477,3 triệu đồng** và hết tiền ở **tháng 11**.
- **Luật xử lý (Sheet 7, câu 4):** **NẾU** doanh thu bình quân dưới 2.650.000 đồng/khách hoặc biên lợi nhuận gộp dưới 47,4%, **TRONG** 2 tháng liên tiếp trên ít nhất 10 SME, **THÌ** dừng mở rộng bán mới, kiểm toán tỷ lệ HR duyệt và thiết kế lại bậc gói cho nhóm tuyển nhiều. **KHÔNG THÌ** không giảm phí cố định 1.800.000 đồng hay hạ phí vượt dưới giá sàn 4.898 đồng/CV.
- **Mức cảnh báo theo dõi hằng tuần (Trưởng nhóm sản phẩm, nối vào `4-ra-soat.md` Ngày 23):** doanh thu bình quân tối thiểu **2.644.610 đ**, biên gộp tối thiểu **47,4%**, CAC tối đa **9.899.153 đ**, khách mới tháng đầu tối thiểu **8,1** (làm tròn 9 SME), định phí tối đa **300.383.235 đ/tháng**, trần chia đối tác **19,9%**.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
