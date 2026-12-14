# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01..04 | 0 | 0 | 0 | 0 | 0/0 | Chưa có cờ; tham chiếu 0,5° ≈ 9 px tại fx = 1000 px |
| moving_only | sequence_03 | 1 | 1 | 0 | 0 | 0/1 | cam05, moving-static 9.7 px; chờ xác nhận CVAT |
| size_plausible | sequence_04 | 1 | 1 | 0 | 0 | 0/1 | track_id=5, frame 0–19, l=9.50 w=1.77 h=1.50; chờ CVAT |
| size_drift | sequence_01..04 | 0 | 0 | 0 | 0 | 0/0 | Chưa có cờ; theo dõi size_cv_max = 0.05 (seq01 track 3 = 0.1111) |
| implied_speed | sequence_03 | 2 | 2 | 0 | 0 | 0/2 | track_id=4, 6 (frame 11–12, 84 m/s); chờ CVAT |
| no_support | sequence_04 | 1 | 1 | 0 | 0 | 0/1 | track_id=90, frame 4–11 (< 10 pts, thiếu residual) |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó:
- `sequence_01` và `sequence_02` hiện không có cờ (0 cờ). Chưa kết luận ngưỡng đang quá lỏng chỉ từ số lượng cờ; cần kiểm tra lại `moving_speed_ms` (hiện 5.0), `moving_px` (hiện 5.0) và `size_cv` (hiện 0.05) khi rà soát đuôi phân bố trước khi khóa `lock-d27`.

Phân biệt đồng bộ và calibration: xe đỗ track … lệch … px, xe chạy track … lệch … px trên cam … frame …–….
- Hiện có tín hiệu `moving-static 9.7 px` trên `cam05` (`sequence_03`, frame 0–9), nghiêng về đồng bộ thời gian; điền chính xác `track_id`, số `px` trung vị của xe đỗ vs. xe chạy và khoảng frame sau khi đối chiếu trực tiếp trên CVAT.

Nhánh C: recall = … / … (mẫu số = số lỗi nhóm đã xác nhận; đây là ước lượng).
- Chưa chốt mẫu số vì chưa hoàn tất rà soát thủ công trên CVAT (`audit_log.csv` mới ở mức nháp chờ `checked=yes`, `correct=yes|no`).