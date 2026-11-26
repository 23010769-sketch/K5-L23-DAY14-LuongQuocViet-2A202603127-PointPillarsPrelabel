# Báo cáo Day 14 — Lương Quốc Việt — 2A202603127

- Mã học viên dùng với `--student`: `127` (ba số cuối MSSV).
- `seed_tag`: `393590736f`.
- Tập A: `s01f58`, `s02f30`, `s03f33`.
- Tập B: 12 frame được script sinh trong `d14_127/frames_B.txt`.
- Môi trường: Windows, Python 3.13.17, PyTorch 2.15.0 CPU; selftest đã báo `TẤT CẢ OK`.
- Trạng thái: đã sửa và xuất nhãn A; đang hoàn thiện phần tune và tập B.
- Hỗ trợ AI: AI hỗ trợ chạy lệnh, tổng hợp số liệu và soạn báo cáo. Học viên thực hiện sửa nhãn trên CVAT. Phần ước lượng dự đoán và phần diễn giải có hỗ trợ AI được nêu rõ bên dưới.

## 1. Dự đoán trước sweep (bước 5b)

**Nguồn dự đoán:** AI hỗ trợ ước lượng từ số đo baseline theo yêu cầu của học viên. Đây không phải ghi chép quan sát trực tiếp trong lúc gán nhãn. Dự đoán được lập trước khi chạy sweep.

- Tham số dự đoán sẽ giảm công sửa: tăng `score_thr` từ `0.1` lên khoảng `0.3`; giữ `min_points=0` trong giả thuyết ban đầu để xem riêng tác động của ngưỡng tin cậy.
- Cơ sở: đối chiếu 94 hộp dự đoán với nhãn A đã sửa cho kết quả 65 hộp cần xóa, 7 hộp cần thêm và 20 hộp cần sửa. Thành phần xóa chiếm `65 × 0.3 = 19.5` trên tổng chi phí `36.5`. Vì số hộp thừa lớn, tăng ngưỡng tin cậy có thể giảm bớt các dự đoán sai có điểm thấp.
- Rủi ro: tăng ngưỡng cũng có thể loại nhầm vật thật. Mỗi vật bị bỏ sót có chi phí thêm `1.0`, lớn hơn chi phí xóa một hộp thừa `0.3`. Vì vậy, dự đoán này cần được kiểm tra bằng sweep và không bảo đảm chi phí sẽ giảm.

## 2. Tập A: sửa tay và tune

Học viên đã xác nhận nhãn xuất từ CVAT khớp Items sau khi sửa và Save đủ ba frame. Số hộp tham chiếu lần lượt là 21, 10 và 5.

Chi phí được tính trong bán kính ngang 50 m: `0.3 × xóa + 1.0 × thêm + 0.5 × sửa`.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 65 | 7 | 20 | 36.5 |
| Cấu hình tốt nhất | Chờ sweep | Chờ sweep | Chờ sweep | Chờ sweep |

| Frame | Hộp dự đoán gốc | Hộp tham chiếu | Xóa | Thêm | Sửa | Chi phí gốc |
|---|---:|---:|---:|---:|---:|---:|
| s01f58 | 40 | 21 | 24 | 5 | 11 | 17.7 |
| s02f30 | 20 | 10 | 10 | 0 | 8 | 7.0 |
| s03f33 | 34 | 5 | 31 | 2 | 1 | 11.8 |
| **Tổng** | **94** | **36** | **65** | **7** | **20** | **36.5** |

Số liệu gốc được kiểm tra bằng `scripts/pp_prelabel.py --gt d14_127/ref_A.json`; log tại [baseline_A.txt](../../d14_127/baseline_A.txt).

Kết quả sweep, tham số được chọn và leave-one-out: chờ chạy sau khi mục 1 đã được commit và push.

## 3. Trước/sau (bước 8)

Chờ kết quả sweep và ảnh từ `scripts/pp_compare.py`. Phần này sẽ đối chiếu dự đoán ở mục 1 với số xóa, thêm, sửa thực tế; chưa có kết luận về mức giảm chi phí.

## 4. Tập B

Chưa có `ref_B.json`, nên chưa có số đo công sửa tập B. Cần dùng cấu hình được chọn để tạo pre-label, sửa và Save đủ 12 frame trên CVAT, xuất nhãn rồi mới tính số liệu.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| Chưa đo | Chưa đo | Chưa đo | Chưa đo |

Loại hộp tốn công sửa nhất: học viên bổ sung sau khi hoàn thành tập B.

## 5. Giới hạn

- Tập tune chỉ có ba frame; cấu hình có chi phí thấp trên A có thể không phù hợp với các cảnh khác. Leave-one-out và kết quả tập B cần được xem cùng nhau.
- Weights được huấn luyện trên KITTI với ba lớp Car, Cyclist, Pedestrian. Truck và Bus được suy ra bằng quy tắc kích thước; cần kiểm tra lại lớp và hộp trên dữ liệu VF.
- Chi phí `0.3/1.0/0.5` là chỉ số quy ước của lab, không phải thời gian sửa thực tế và không cho phép suy ra số giờ lao động tiết kiệm được.
- Nhãn tham chiếu do học viên sửa, không phải đáp án độc lập của coach; sai sót trong nhãn tham chiếu có thể ảnh hưởng cấu hình được chọn và số đo chi phí.
