# Báo cáo cá nhân — DangHoangGia-2A202603065

## 1. Thông tin thành viên

- Họ tên: Dang Hoang Gia
- MSSV: 2A202603065
- Email: giadhrcx@gmail.com
- Bí danh & vai trò trong nhóm: P4 — Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Phối hợp khóa ngưỡng Branch A (`calib_deg: 0.5` theo ràng buộc lô của `labkit`, `moving_px: 5.0`, `moving_speed_ms: 5.0`, `size_cv: 0.05` tách đuôi `sequence_01` track 3 = `0.1111`, `yaw_jump_deg: 90` tách `sequence_03` track 2 = `180.0 deg`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_04` / frame 0 / track 5 / `cam03` — `size_plausible` (`l=9.50 w=1.77 h=1.50` vượt chiều dài xe con thông thường); đối chiếu trên CVAT để xác nhận lỗi kích thước (`LBL`/`MDL`) và ghi con số bằng chứng vào phiếu QC.
- Một lần đổi ý khi thấy số liệu mới: Thay vì giữ nhận định chung cả `sequence_01` hay `sequence_03`, tách quyết định ở đơn vị nhỏ nhất trong `qc6.csv` và `decision.md` (`cam03` từ frame 8 cho `calib_step` 1.10 deg; `cam05` frame 0–9 cho `moving-static 9.7 px`), đồng thời xếp `Hold` (`sync_signature=chua_kiem`) cho `sequence_02` (0 cờ) và `sequence_05` khi chưa kiểm xong.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Calibration gây bước nhảy cố định từ một frame trên cả xe đỗ lẫn xe chạy (tham chiếu `0,5° ≈ 9 px` tại `fx = 1000 px`); đồng bộ giữ xe đỗ khớp ảnh nhưng xe chạy lệch tăng theo tốc độ (như tín hiệu `moving-static 9.7 px` trên `cam05` ở `sequence_03`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `qc6.csv`: rà soát đủ 15 dòng `camera × sequence` (`sequence_01..05 × cam01/cam03/cam05`), điền `calib_step_frame=8` (`sequence_01, cam03`), `sync_signature=moving_static_9.7px` (`sequence_03, cam05`), `sync_signature=chua_kiem` và `Hold` cho `sequence_02`, `sequence_05`
  - `decision.md`: gắn mỗi quyết định `Release` / `Hold` / `Rework` với con số bằng chứng cụ thể và điều kiện mở lại rõ ràng
  - `group_report.md` & `present.pdf`: kiểm tra chéo để mỗi kết luận ở 5 slide đều trỏ về đúng dòng và con số trong tệp nhóm

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa camera và LiDAR/quỹ đạo; mã `SNS` (chấp nhận `PRC`).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để tránh chỉnh ngưỡng ngược (cherry-picking) theo tập holdout; gắn tag `lock-d27` giúp đánh giá khách quan khả năng tổng quát của bộ luật.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) Nhầm/đổi `track_id` giữa hai xe ở hai frame kế tiếp (`LBL`); (2) Box dự đoán/gộp lệch vị trí mạnh hoặc nhảy frame (`MDL`/`PRC`). Mở 1 frame giao thời (vd. frame 11–12) trên CVAT kiểm tra ID và vị trí cuboid so với điểm LiDAR.