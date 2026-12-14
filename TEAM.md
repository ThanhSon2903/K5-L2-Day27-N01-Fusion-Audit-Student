# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): N01
- Lớp / Level: L23
- Nhánh thực hiện: A
- Repo nhóm: `K5-L23-DAY27-N01-FusionAudit`

## Thành viên

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Thanh Sơn | 2A202603318 | thanhnguyensonjqk@gmail.com | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Vũ Đức Toàn | 2A202604068 | vuductoan@gmail.com | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Hoàng Quang Trường | 2A202603072 | hqtruong132@gmail.com | P3 | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt; kiêm Điều phối nếu nhóm 4) |
|   4 | Đặng Hoàng Gia | 2A202603065 | giadhrcx@gmail.com | P4 | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: track_01 — Chưa xác nhận đầy đủ 3 nhân chứng (ảnh LiDAR frame 0 khớp cuboid, thiếu ảnh chiếu cam01/03/05)
- Xe chạy track: track_02 — Chưa xác nhận đầy đủ 3 nhân chứng (cần đối chiếu trên CVAT frame 0)
- Nhân chứng đang bất đồng (nếu có): Chưa đủ bằng chứng kết luận (thiếu khung chiếu camera cam01/cam03/cam05; cập nhật sau khi mở ảnh trên CVAT)