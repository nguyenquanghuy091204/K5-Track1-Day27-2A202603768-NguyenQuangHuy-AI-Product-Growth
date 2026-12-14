# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 > 8% (mức giảm tương đối đường giữ chân từ W4 sang W6 vượt 8%)
- TRONG: 2 đợt đăng ký liên tiếp (không rơi vào tuần nghỉ lễ dài như Tết, 30/4–1/5)
- VÀ: mỗi đợt có ≥ 200 người đăng ký
- THÌ: Cắt giảm 80% ngân sách quảng cáo kéo người dùng mới trong 3 tuần (chỉ giữ 20% duy trì dữ liệu kiểm thử); tặng voucher 50.000đ phỏng vấn nhanh 5 người rời bỏ ở tuần 3–4 kết hợp đọc log hành vi 20 người bỏ dùng để sửa luồng giữ chân.
- KHÔNG THÌ: Không tăng thêm ngân sách quảng cáo hoặc bắn thông báo tặng quà để kéo tỷ lệ mở app W6 tăng giả tạo.

## Luật 2 · L3
- NẾU: L3 > 0,60 (tốc độ đốt chi phí AI quy đổi tháng của top 10% người trả tiền vượt 60% giá gói 99.000đ, tức > 59.400đ/tháng)
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm top 10% có ≥ 10 người trả tiền
- THÌ: Bật tự động chuyển luồng (model routing) sang mô hình AI nhẹ hơn cho mọi tài khoản vượt 25 giờ ghi âm/tháng và gửi email thông báo trước 7 ngày về lộ trình áp trần 40 giờ hoặc nâng cấp gói Pro.
- KHÔNG THÌ: Không tăng giá gói 99.000đ đại trà cho toàn bộ 90% người dùng nhẹ để bù phần lãi bị 10% người dùng nặng ăn mòn.

## Luật 3 · O2 ⏹
- NẾU: O2 > 21% (tổng chi phí AI của toàn bộ tài khoản miễn phí vượt 21% tổng doanh thu gói trả phí trong tháng)
- TRONG: 2 tuần liên tiếp (loại trừ trường hợp lượng đăng ký mới tăng đột biến > 2 lần do bài đăng viral tự nhiên)
- VÀ: tổng chi phí AI phát sinh từ nhóm miễn phí ≥ 5 triệu đồng/kỳ
- THÌ: Cắt giảm hạn mức gói miễn phí từ 3 cuộc họp/tháng xuống 2 cuộc họp tối đa 30 phút/cuộc và chuyển toàn bộ gói miễn phí sang mô hình AI nhẹ hơn.
- KHÔNG THÌ: Không giữ nguyên gói miễn phí không giới hạn thời lượng cuộc họp hay cố tình làm chậm hàng chờ xử lý để đẩy người dùng miễn phí bỏ app.

## Luật 4 · O1 ⏹
- NẾU: O1 < 5% (tỷ lệ dùng thử chuyển sang trả tiền trong 30 ngày xuống dưới 5%)
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 500 tài khoản mới đăng ký mỗi tuần kèm Paid CAC của kênh vượt 420.000đ
- THÌ: Tạm dừng mở rộng các chiến dịch quảng cáo có Paid CAC > 420.000đ trong 2 tuần; gắn 1 câu trắc nghiệm nhanh khi người dùng đóng màn hình nâng cấp (paywall) và gọi phỏng vấn 5 người dùng miễn phí đã chạm trần hạn mức gói miễn phí nhưng chưa mua.
- KHÔNG THÌ: Không giảm giá 50% hoặc tung mã khuyến mãi 0đ để ép tỷ lệ chuyển đổi tăng giả tạo trên báo cáo.

## Luật 5 · O3
- NẾU: O3 > 8,5%/tháng (tỷ lệ hủy hoặc không gia hạn của người trả tiền vượt 8,5%/tháng, làm LTV/CAC < 2)
- TRONG: 1 tháng đầy đủ
- VÀ: tập người trả tiền đầu tháng ≥ 200 tài khoản
- THÌ: Gửi tự động email khảo sát 1 câu ngay khi hệ thống nhận webhook hủy gói từ cổng thanh toán, tặng voucher 50.000đ phỏng vấn 5 khách vừa hủy và sửa dứt điểm 1 lỗi chất lượng biên bản bị phàn nàn nhiều nhất.
- KHÔNG THÌ: Không đẩy bán gói năm giảm giá sâu để che giấu churn tháng và không đổ thêm tiền quảng cáo để lấp số khách trả tiền đang sụt giảm.

## Guardrail

- Khi đẩy tỷ lệ chuyển đổi dùng thử sang trả tiền (O1) hoặc tăng số đăng ký mới qua quảng cáo, tỷ lệ rời bỏ người trả tiền hằng tháng (O3) không được vượt 8,5%/tháng và mức giảm đường giữ chân sau D30 (L1) không được vượt 8%; nếu vượt một trong hai mức này thì thay đổi hoặc chiến dịch tăng trưởng đó không được tính là thắng và phải dừng mở rộng ngay.