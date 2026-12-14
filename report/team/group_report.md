# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: N01 (`K5-L23-Day27-N01-Fusion-Audit-Student`)
- Nhánh thực hiện: Branch A (giữ `calib_deg: 0.5` theo ràng buộc lô của `labkit`; ghi lý do từng ngưỡng trong `ket-qua/thresholds.yaml`)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27`: xem `ket-qua/thresholds.yaml`
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`
  - `sequence_01`: 2 cờ (`calib_step` 1.10 deg trên `cam03`, `size_drift` 25% ở `track_id=3`).
  - `sequence_02`: 0 cờ (cần kiểm tra lại xem ngưỡng có quá lỏng hay không).
  - `sequence_03`: 4 cờ (`moving_only` 9.7 px trên `cam05`, `yaw_flip` ở `track_id=2`, `implied_speed` 84 m/s ở `track_id=4, 6`).
  - `sequence_04`: 2 cờ (`size_plausible` ở `track_id=5`, `no_support` ở `track_id=90`).
- Quỹ lượt mở ảnh đã dùng: `8 / 30` lượt (chi tiết trong `ket-qua/audit_log.csv`)

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

- Chưa có dữ liệu `ket-qua/flags_holdout.csv` trong phiên làm việc (trạng thái `sync_signature=chua_kiem`). Cần giải nén `day27_holdout_seq05.zip` vào `data/`, chạy **một lần** `python scripts/fusion_checks_l2.py --seq data/sequence_05 --thresholds ket-qua/thresholds.yaml --out ket-qua/flags_holdout.csv` (không đổi ngưỡng), rà soát CVAT nếu còn quỹ lượt rồi chạy `python -m labkit --checkpoint holdout`.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

- **Rework:**
  - `sequence_01` · `cam03` từ frame 8 (`SNS`): re-calibrate từ frame 8 (1.10 deg, tham chiếu `0,5° ≈ 9 px` tại `fx = 1000 px`) và kiểm lại chiếu xe đỗ/xe chạy.
  - `sequence_01` · `track_id=3` frame 10–19 (`LBL`/`MDL`): rà soát `size_drift` (25% vs first frames) và chốt `correct=yes|no`.
  - `sequence_03` · `cam05` frame 0–9 (`SNS`/`PRC`): đối chiếu lệch xe đỗ vs. xe chạy (`moving-static 9.7 px`) và chỉnh đồng bộ.
  - `sequence_03` · `track_id=2` frame 6–9 (`LBL`): sửa `yaw_flip` (180 deg).
  - `sequence_03` · `track_id=4, 6` frame 11–12 (`LBL`/`MDL`): kiểm tra nhầm ID/box sai (`implied_speed` 84 m/s).
  - `sequence_04` · `track_id=5` frame 0–19 (`LBL`/`MDL`): tách/sửa box `l=9.50 m`.
  - `sequence_04` · `track_id=90` frame 4–11 (`LBL`/`MDL`): kiểm bổ sung `< 10 pts` / thiếu residual.
- **Hold:**
  - `sequence_02` (toàn sequence): kiểm phân bố `track_health_02.csv` và mẫu CVAT để xác nhận ngưỡng không quá lỏng.
  - `sequence_05` (toàn sequence): chạy `flags_holdout.csv` đúng T4 và đối chiếu CVAT trước khi xếp loại.
- **Release:** các camera/đoạn còn lại ở `sequence_01`, `sequence_03`, `sequence_04` không có cờ sau khi xác nhận không lệch chéo.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nếu có làm phần cộng điểm Xưởng tính năng CVAT: xem `ket-qua/cvat_features.md` và mã trong `ket-qua/tinh-nang/`.