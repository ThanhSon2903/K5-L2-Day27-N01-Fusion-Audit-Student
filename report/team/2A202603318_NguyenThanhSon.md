# Báo cáo cá nhân — NguyenThanhSon-2A202603318

## 1. Thông tin thành viên

- Họ tên: Nguyen Thanh Son
- MSSV: 2A202603318
- Email: [điền email]
- Bí danh & vai trò trong nhóm: P3 — Chạy kiểm tra / tổng hợp kết quả & đối chiếu CVAT

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Giữ `calib_deg: 0.5` theo ràng buộc lô của `labkit`; đề xuất `moving_px: 5.0` (tách 6.6–8.5 px khỏi cụm 1.4–4.8 px), `moving_speed_ms: 5.0` (25/41 track <= 0.75 m/s vs cụm 6.77–13.36 m/s), `size_cv: 0.05` (đuôi `sequence_01` track 3 = 0.1111), `yaw_jump_deg: 90` (đuôi `sequence_03` track 2 = 180.0 deg).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03` / frame 6 / track 2 / (đối chiếu cuboid) — `yaw_flip` 180 deg; điền `yes` hoặc `no` theo ảnh xác nhận cuối cùng trên CVAT.
- Một lần đổi ý khi thấy số liệu mới: Đổi ý không hạ `calib_deg` xuống `0.35` sau khi `labkit` báo tiêu chí lô bắt buộc `0.5`, đồng thời điều chỉnh nhận định `sequence_01` từ "sạch" sang có 2 cờ (`calib_step`, `size_drift`) sau khi đối chiếu `flags_01.csv`.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Xe đỗ khớp ảnh nhưng xe chạy lệch tăng theo tốc độ (hoặc chỉ xuất hiện khi có xe chạy trong khung) nghiêng về đồng bộ; bước nhảy giữ nguyên từ một frame trên cả xe đỗ/chạy nghiêng về calibration (tham chiếu `0,5° ≈ 9 px` tại `fx = 1000 px`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `thresholds.yaml`: giữ `calib_deg: 0.5` kèm `# lý do:`
  - `flags_01..04.csv`: cập nhật cột `checked`/`correct` (8 cờ ở `seq01/03/04`, `seq02` 0 cờ)
  - `audit_log.csv`: 8/30 lượt (`P3`, đủ `track_id`, `reason`, `finding`)
  - `qc6.csv` & `decision.md`: quyết định theo đơn vị nhỏ nhất (`cam03` từ frame 8, `sequence_02`/`sequence_05` Hold)
  - `present.pdf`: dàn ý 5 slide theo T6

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa camera và LiDAR/quỹ đạo; mã `SNS` (chấp nhận `PRC`).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để tránh tuning ngược (cherry-picking) theo tập holdout; gắn tag `lock-d27` giúp đánh giá khách quan khả năng tổng quát của bộ luật.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) Nhầm `track_id` / đổi ID giữa hai xe ở hai frame kế tiếp (`LBL`); (2) Box dự đoán/gộp lệch vị trí mạnh hoặc nhảy frame (`MDL`/`PRC`). Mở 1 frame giao thời (vd. frame 11–12) trên CVAT kiểm tra ID và vị trí cuboid so với điểm LiDAR.