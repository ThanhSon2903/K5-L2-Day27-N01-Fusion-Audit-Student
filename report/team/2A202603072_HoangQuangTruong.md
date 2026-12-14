# Báo cáo cá nhân — HoangQuangTruong-2A202603072

## 1. Thông tin thành viên

- Họ tên: Hoang Quang Truong
- MSSV: 2A202603072
- Email: hqtruong132@gmail.com
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt; kiêm Điều phối nếu nhóm 4)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Phối hợp thống nhất bộ ngưỡng Branch A (`calib_deg: 0.5` theo ràng buộc lô của `labkit`, `moving_px: 5.0`, `moving_speed_ms: 5.0`, `size_cv: 0.05` tách đuôi `sequence_01` track 3 = `0.1111`, `yaw_jump_deg: 90` tách `sequence_03` track 2 = `180.0 deg`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_01` / frame 8 / `cam03` / `cam03` — `calib_step` 1.10 deg (vượt mốc `0.5 deg ≈ 9 px`); ghi nhận vào `audit_log.csv` và chốt `yes`/`no` theo ảnh xác nhận trên CVAT.
- Một lần đổi ý khi thấy số liệu mới: Bổ sung đầy đủ cột `track_id` (dùng mã camera `cam03`, `cam05`) cho các cờ cấp camera trong `ket-qua/audit_log.csv` sau khi kiểm tra thấy `labkit --checkpoint flags` yêu cầu mọi dòng nhật ký đều phải có đủ `track_id`, `reason` và `finding`.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Calibration tạo bước nhảy giữ nguyên từ một frame trên cả xe đỗ lẫn xe chạy (tham chiếu `0,5° ≈ 9 px` tại `fx = 1000 px`); đồng bộ làm xe đỗ khớp ảnh nhưng xe chạy lệch tăng theo tốc độ (như tín hiệu `moving-static 9.7 px` trên `cam05` ở `sequence_03`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `audit_log.csv`: ghi và kiểm soát quỹ lượt mở ảnh (`8 / 30` lượt cho `sequence_01`, `sequence_03`, `sequence_04`, đủ `track_id`, `reason`, `finding` dưới bí danh `P3`)
  - `check_report.md`: tổng hợp Precision dạng `đúng/đã xem` và ghi chú `sequence_02` (0 cờ)
  - `qc6.csv` & `decision.md`: điều phối quyết định theo đơn vị nhỏ nhất (`cam03` từ frame 8, giữ `Hold` cho `sequence_02` và `sequence_05` khi chưa kiểm xong)

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa camera và LiDAR/quỹ đạo; mã `SNS` (chấp nhận `PRC`).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để tránh chỉnh ngưỡng ngược (cherry-picking) theo tập holdout; gắn tag `lock-d27` giúp đánh giá khách quan khả năng tổng quát của bộ luật.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) Nhầm/đổi `track_id` giữa hai xe ở hai frame kế tiếp (`LBL`); (2) Box dự đoán/gộp lệch vị trí mạnh hoặc nhảy frame (`MDL`/`PRC`). Mở 1 frame giao thời (vd. frame 11–12) trên CVAT kiểm tra ID và vị trí cuboid so với điểm LiDAR.