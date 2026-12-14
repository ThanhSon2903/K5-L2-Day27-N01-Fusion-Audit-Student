# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | `cam03` từ frame 8 | Rework | `calib_step` 1.10 deg (vượt mốc 0.5 deg ~ 9 px), `SNS` | Re-calibrate `cam03` từ frame 8 và kiểm lại khớp chiếu xe đỗ/xe chạy trên CVAT |
| sequence_01 | `track_id=3` (frame 10–19) | Rework | `size_drift` 25% vs first frames (`size_cv = 0.1111`), `LBL`/`MDL` | Rà soát nội suy/box `track_id=3` từ frame 10–19 và xác nhận `correct=yes|no` |
| sequence_01 | `cam01`, `cam05` (trừ đoạn lỗi) | Release | 0 cờ ở `flags_01.csv` trên 2 cam này | Không cần chặn toàn sequence nếu `cam03` và `track_id=3` đạt sau rework |
| sequence_02 | Toàn sequence (`flags_02.csv`) | Hold | 0 cờ (`sync_signature=chua_kiem`) | Kiểm phân bố `track_health_02.csv`, mở mẫu CVAT xác nhận ngưỡng không quá lỏng |
| sequence_03 | `cam05` (frame 0–9) | Rework | `moving_only`, `moving-static 9.7 px`, `SNS`/`PRC` | Đối chiếu lệch xe đỗ vs. xe chạy trên `cam05` (frame 0–9) và chỉnh đồng bộ |
| sequence_03 | `track_id=2` (frame 6–9) | Rework | `yaw_flip` (180 deg), `LBL` | Sửa hướng yaw `track_id=2` đoạn frame 6–9 rồi kiểm lại quỹ đạo |
| sequence_03 | `track_id=4`, `track_id=6` (frame 11–12) | Rework | `implied_speed` 84 m/s, `LBL`/`MDL` | Kiểm tra nhầm ID/box sai giữa frame 11–12 và chạy lại kiểm tra tốc độ |
| sequence_03 | `cam01` (phần còn lại) | Release | 0 cờ | Giữ nguyên nếu sau rework không phát sinh lệch chéo camera |
| sequence_04 | `track_id=5` (frame 0–19) | Rework | `size_plausible` `l=9.50 w=1.77 h=1.50`, `LBL`/`MDL` | Tách/sửa box gộp hoặc kích thước sai của `track_id=5` trên CVAT |
| sequence_04 | `track_id=90` (frame 4–11) | Rework | `no_support` (< 10 pts, 8 frames, thiếu residual), `LBL`/`MDL` | Bổ sung kiểm tra điểm LiDAR/residual cho `track_id=90` trước khi chốt |
| sequence_05 | Toàn sequence (`flags_holdout.csv`) | Hold | Chưa hoàn tất đối chiếu (`sync_signature=chua_kiem`) | Chạy `flags_holdout.csv` một lần đúng T4, rà soát cờ trên CVAT rồi mới xếp loại |