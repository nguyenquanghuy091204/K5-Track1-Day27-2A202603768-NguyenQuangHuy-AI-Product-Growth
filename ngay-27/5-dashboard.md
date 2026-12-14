# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply (app AI ghi biên bản họp cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Độ phẳng đường giữ chân sau D30 (W4-W6) · hiện 35,0% ở Đợt 3 ((20-13)÷20) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Độ phẳng đường giữ chân sau D30 (W4-W6) | Đợt 3: 35,0% ((20−13)÷20); Đợt 1: 5,4%, Đợt 2: 5,9% | ≤ 3% / 3%–8% / > 8% | TỰ TÍNH | G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ kích hoạt ngày đầu (D1 Activation) | Chưa có số theo định nghĩa mới (số thô Khối 2: 34%) | chưa có mốc | TỰ ĐO | O1 | XÁM |
| BÁO SỚM | L3 | Tỷ lệ chi phí AI nhóm dùng nặng trên doanh thu mỗi người (run-rate tuần) | 0,86 (85.000 ÷ 99.000, số nền Khối 1; top 10% = 61 người) | < 0,30 / 0,30–0,60 / > 0,60 | TỰ TÍNH · NGÀNH | G2 | ĐỎ |
| VẬN HÀNH | O1 | Tỷ lệ dùng thử chuyển sang trả tiền (Trial-to-Paid) | 5,1% (Khối 2) | > 8,5% / 5%–8,5% / < 5% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | O2 | Tỷ lệ chi phí AI người dùng miễn phí trên doanh thu | 37,3% ((9.000×2.500) ÷ (610×99.000) = 22,5tr ÷ 60,39tr) | ≤ 11% / 11%–21% / > 21% | TỰ TÍNH | G2 | ĐỎ |
| VẬN HÀNH | O3 | Tỷ lệ rời bỏ người trả tiền hằng tháng (Monthly Paid Churn) | Chưa có số (chưa hết chu kỳ gia hạn tháng đầu) | ≤ 5,6% / 5,6%–8,5% / > 8,5% | TỰ TÍNH | G1 | XÁM |
| KẾT QUẢ | G1 | Tỷ số LTV trên CAC | Chưa tính được (thiếu O3 thực tế) | ≥ 3,0 / 2,0–2,9 / < 2,0 lần | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC (CAC Payback) | 12,3 tháng (420.000 ÷ (99.000−28.000−36.885)) | ≤ 6 / 6–9 / > 9 tháng | TỰ TÍNH | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 8% TRONG 2 đợt đăng ký liên tiếp (trừ tuần lễ dài) VÀ mỗi đợt ≥ 200 người THÌ cắt giảm 80% ngân sách quảng cáo kéo người mới trong 3 tuần, phỏng vấn 5 người rời bỏ và đọc log 20 người bỏ dùng KHÔNG THÌ không tăng ngân sách quảng cáo hay bắn thông báo tặng quà kéo W6 giả tạo.
2. NẾU L3 > 0,60 TRONG 2 tuần liên tiếp VÀ nhóm top 10% ≥ 10 người trả tiền THÌ bật tự động chuyển luồng sang mô hình AI nhẹ hơn cho tài khoản vượt 25 giờ/tháng và báo trước 7 ngày lộ trình áp trần/gói Pro KHÔNG THÌ không tăng giá gói 99.000đ đại trà cho 90% người dùng nhẹ.
3. ⏹ NẾU O2 > 21% TRONG 2 tuần liên tiếp (trừ đợt viral tăng > 2 lần) VÀ tổng chi phí AI miễn phí ≥ 5 triệu/kỳ THÌ cắt hạn mức gói miễn phí xuống 2 cuộc họp tối đa 30 phút và chuyển gói miễn phí sang mô hình AI nhẹ hơn KHÔNG THÌ không giữ nguyên gói miễn phí không giới hạn thời lượng hay làm chậm hàng chờ để đuổi khách.
4. ⏹ NẾU O1 < 5% TRONG 2 tuần liên tiếp VÀ có ≥ 500 đăng ký/tuần kèm Paid CAC kênh > 420.000đ THÌ tạm dừng mở rộng chiến dịch quảng cáo CAC > 420.000đ trong 2 tuần, gắn 1 câu trắc nghiệm khi đóng paywall và gọi 5 người miễn phí chạm trần gói miễn phí KHÔNG THÌ không giảm giá 50% hay tung mã 0đ để kéo chuyển đổi giả tạo.
5. NẾU O3 > 8,5%/tháng TRONG 1 tháng đầy đủ VÀ có ≥ 200 người trả tiền đầu tháng THÌ gửi tự động email khảo sát 1 câu qua webhook hủy gói, phỏng vấn 5 khách vừa hủy và sửa dứt điểm 1 lỗi biên bản bị phàn nàn nhiều nhất KHÔNG THÌ không đẩy bán gói năm giảm giá sâu để che giấu churn tháng hay đổ thêm tiền quảng cáo.

- GUARDRAIL: Khi đẩy tỷ lệ chuyển đổi dùng thử sang trả tiền (O1) hoặc tăng số đăng ký mới qua quảng cáo, tỷ lệ rời bỏ người trả tiền hằng tháng (O3) không được vượt 8,5%/tháng và mức giảm đường giữ chân sau D30 (L1) không được vượt 8%; nếu vượt một trong hai mức này thì chiến dịch tăng trưởng đó không được tính là thắng và phải dừng mở rộng ngay.
- LUẬT CHẠY ĐẦU TIÊN: Luật 3 ⏹, vì trong Khối 2 có 9.000 người dùng miễn phí đốt 22,5 triệu tiền AI trên 60,39 triệu doanh thu (O2 = 37,3% > 21%, vượt mẫu 5 triệu/kỳ suốt cả tháng và không phải viral tự nhiên); L1 Đợt 3 đã ĐỎ (35,0%) nhưng Luật 1 ⏹ chưa chạy vì mới có 1 đợt vượt 8% (Đợt 1: 5,4%, Đợt 2: 5,9%); L3 (0,86) lấy từ số nền Khối 1 (Khối 2 chưa có log run-rate 2 tuần) và nhóm này vẫn còn lãi gộp +14.000đ/người, trong khi nhóm miễn phí gây lỗ ròng trực tiếp 22,5 triệu/tháng.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 · % kích hoạt ngày đầu (D1 Activation) | Chốt số nền 2 chu kỳ ngày 28/12/2026 và tăng ≥ 5 điểm % so với số nền (và đạt tối thiểu ≥ 30%) vào ngày 13/01/2027 (chạy song song Luật 3 ⏹ cắt gói miễn phí từ tuần 1) | File báo cáo cohort sự kiện xuất từ hệ thống analytics ngày 13/01/2027 (đã lọc >= 5 phút và hành động đọc/sửa/chia sẻ) | FIX: ở lại 30 ngày sửa duy nhất luồng ghi âm và tạo biên bản đầu tiên (chỉ dùng FIX 1 lần) |
| Ngày 60 | L1 · Độ phẳng đường giữ chân sau D30 (W4-W6) | Mức giảm tương đối W4→W6 ≤ 8% trên 2 đợt hợp lệ gần nhất (mỗi đợt ≥ 200 người, loại trừ tuần nghỉ Tết 06/02–12/02/2027) | Bảng giữ chân theo đợt W0–W7 xuất từ cơ sở dữ liệu sự kiện ngày 12/02/2027 (có cột đánh dấu tuần lễ loại trừ) | PIVOT: khóa cứng không FIX lần 2; đổi người trả tiền sang gói nhóm doanh nghiệp nhỏ (B2B) hoặc thu hẹp về 1 nghề họp hằng ngày |
| Ngày 90 | O1 · Tỷ lệ dùng thử chuyển sang trả tiền (Trial-to-Paid) | ≥ 5,6% trong 30 ngày (mặt bằng trung vị app không AI theo RevenueCat 03/2026) trên tập đăng ký sau khi đã siết gói miễn phí (áp dụng trước 21/12/2026) | Báo cáo đối soát giao dịch Stripe / App Store / Google Play xuất ngày 14/03/2027 kèm file log tổng tài khoản đăng ký mới cùng kỳ | KILL: dừng hẳn phiên bản Keeply B2C và chuyển đội ngũ sang dự án khác |

- KILL CRITERIA: Dừng hẳn phiên bản Keeply B2C nếu tới ngày 14/03/2027 (ngày 90) tỷ lệ dùng thử chuyển sang trả tiền (O1) vẫn < 5,6% sau khi đã siết gói miễn phí và sửa luồng kích hoạt 1 lần.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ kích hoạt ngày đầu (D1 Activation) | Gắn bộ lọc sự kiện ghi âm >= 5 phút kèm hành động đọc/sửa/chia sẻ trong 24 giờ và đo đủ 2 chu kỳ tuần để chốt mốc nền | 28/12/2026 |
| O3 · Tỷ lệ rời bỏ người trả tiền hằng tháng (Monthly Paid Churn) | Chờ kết thúc chu kỳ gia hạn tháng đầu tiên của 610 tài khoản trả tiền và xuất báo cáo hủy/không gia hạn từ cổng thanh toán | 14/01/2027 |
| G1 · Tỷ số LTV trên CAC | Cần có số O3 thực tế từ kỳ gia hạn đầu tiên ghép với Paid CAC theo từng kênh quảng cáo để tính LTV/CAC thật | 14/01/2027 |