# Báo cáo Day 14 — Lương Quốc Việt — 2A202603127

- Mã học viên dùng với `--student`: `127` (ba số cuối MSSV).
- `seed_tag`: `393590736f`.
- Tập A: `s01f58`, `s02f30`, `s03f33`.
- Tập B: 12 frame được script sinh trong `d14_127/frames_B.txt`.
- Môi trường: Windows, Python 3.13.17, PyTorch 2.15.0 CPU; selftest đã báo `TẤT CẢ OK`.
- Trạng thái: hoàn thành số liệu và so sánh tập A; đã tạo pre-label tập B, đang chờ sửa nhãn B trên CVAT.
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
| Tốt nhất (`score_thr=0.5`, `min_points=0`) | 15 | 11 | 17 | 24.0 |

| Frame | Hộp dự đoán gốc | Hộp tham chiếu | Xóa | Thêm | Sửa | Chi phí gốc |
|---|---:|---:|---:|---:|---:|---:|
| s01f58 | 40 | 21 | 24 | 5 | 11 | 17.7 |
| s02f30 | 20 | 10 | 10 | 0 | 8 | 7.0 |
| s03f33 | 34 | 5 | 31 | 2 | 1 | 11.8 |
| **Tổng** | **94** | **36** | **65** | **7** | **20** | **36.5** |

Số liệu gốc được kiểm tra bằng `scripts/pp_prelabel.py --gt d14_127/ref_A.json`; log tại [baseline_A.txt](../../d14_127/baseline_A.txt).

Mục 1 đã được lưu và push trong [commit dự đoán 1d14d67](https://github.com/23010769-sketch/K5-L23-Day14-LuongQuocViet-2A202603127-PointPillars-Prelabel/commit/1d14d6705467fa84f20bc6bd12a8f5258091c3b8) trước khi chạy sweep. Nội dung mục 1 được giữ nguyên sau khi có kết quả.

Đã thử 15 tổ hợp: `score_thr=0.1,0.2,0.3,0.4,0.5` và `min_points=0,5,10`. Tham số thay đổi trong `best_config.json` so với cấu hình gốc chỉ là `score_thr: 0.1 → 0.5`; các tham số còn lại giữ nguyên.

Kết quả leave-one-out, trích từ [sweep_log.txt](../../d14_127/sweep_log.txt):

```text
s01f58: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 14.2 (tốt nhất có thể 14.2)
s02f30: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.9 (tốt nhất có thể 4.9)
s03f33: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.9 (tốt nhất có thể 4.9)
```

**Diễn giải có hỗ trợ AI:** cả ba lượt chọn trên hai frame đều chọn cùng cấu hình, và chi phí ở frame giữ lại bằng oracle trong lưới đã thử. Điều này cho thấy lựa chọn khá ổn định trong ba frame A, nhưng chưa chứng minh khả năng tổng quát hóa sang B. Ba mức `min_points=0,5,10` cùng đạt chi phí `24.0` khi `score_thr=0.5`; file cấu hình giữ `min_points=0` do đây là tổ hợp đứng đầu khi đồng hạng, không phải bằng chứng mức 0 tốt hơn hai mức còn lại. Dùng cấu hình do script chọn để pre-label B và tiếp tục kiểm sửa bằng tay.

| Frame | Chi phí gốc | Chi phí cấu hình chọn | Mức giảm |
|---|---:|---:|---:|
| s01f58 | 17.7 | 14.2 | 3.5 |
| s02f30 | 7.0 | 4.9 | 2.1 |
| s03f33 | 11.8 | 4.9 | 6.9 |
| **Tổng** | **36.5** | **24.0** | **12.5** |

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã chọn trên s03f33](../../d14_127/compare/s03f33.jpg)

Ảnh BEV đặt cấu hình gốc bên trái và cấu hình đã chọn bên phải. Màu xanh lá là hộp giữ nguyên, vàng là hộp cần sửa, đỏ là hộp cần xóa, xanh dương là vật bị sót. Vòng đỏ đánh dấu phạm vi đánh giá 50 m.

Tổng chi phí trên A giảm từ `36.5` xuống `24.0`, tương đương `(36.5 - 24.0) / 36.5 × 100 = 34.25%` (làm tròn một chữ số thập phân: **34.2%**). Đây là mức giảm của chỉ số chi phí, không phải tỷ lệ giảm thời gian lao động đo thực tế.

**Đối chiếu có hỗ trợ AI:** dự đoán tăng ngưỡng tin cậy là đúng về hướng thay đổi, nhưng ngưỡng ước lượng `0.3` chưa phải cấu hình tốt nhất trong lưới. Với `score_thr=0.3`, `min_points=0`, sweep cho chi phí `30.6`; ngưỡng `0.5` cho chi phí thấp hơn là `24.0`.

Khi dùng cấu hình chọn, số xóa giảm `65 → 15`, số thêm tăng `7 → 11`, số sửa giảm `20 → 17`. Thành phần xóa giảm `50 × 0.3 = 15.0`; thành phần thêm tăng `4 × 1.0 = 4.0`; thành phần sửa giảm `3 × 0.5 = 1.5`. Tổng cộng chi phí giảm `15.0 - 4.0 + 1.5 = 12.5`. Như vậy, lợi ích giảm hộp thừa lớn hơn chi phí phát sinh do bỏ sót thêm bốn vật; cấu hình vẫn cần người gán nhãn rà vật bị sót.

## 4. Tập B

Đã chạy `scripts/pp_prelabel.py` trên 12 frame B bằng `best_config.json` (`score_thr=0.5`, `min_points=0`), tạo [pred_B.json](../../d14_127/pred_B.json) với **175 hộp dự đoán**. Các hộp này chưa phải nhãn tham chiếu đã được học viên kiểm sửa.

| Frame | Số hộp pre-label |
|---|---:|
| s01f02 | 19 |
| s01f30 | 11 |
| s01f47 | 17 |
| s02f03 | 12 |
| s02f21 | 14 |
| s02f45 | 10 |
| s04f00 | 15 |
| s04f25 | 21 |
| s04f53 | 9 |
| s05f04 | 17 |
| s05f26 | 20 |
| s05f46 | 10 |
| **Tổng** | **175** |

Chưa có `ref_B.json`, nên chưa có số đo công sửa tập B. Cần đưa pre-label lên CVAT, sửa và Save đủ 12 frame, xuất nhãn rồi mới tính số liệu bằng `scripts/pp_prelabel.py --frames d14_127/frames_B.txt --config d14_127/best_config.json --gt d14_127/ref_B.json`.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| Chưa đo | Chưa đo | Chưa đo | Chưa đo |

Loại hộp tốn công sửa nhất: học viên bổ sung sau khi hoàn thành tập B.

## 5. Giới hạn

- Tập tune chỉ có ba frame; cấu hình có chi phí thấp trên A có thể không phù hợp với các cảnh khác. Leave-one-out và kết quả tập B cần được xem cùng nhau.
- Kết quả tốt nhất chỉ được xác định trong 15 cấu hình đã thử. Ngưỡng chọn `0.5` nằm ở biên trên của lưới, nên chưa thể kết luận đây là ngưỡng tối ưu ngoài phạm vi lưới.
- Weights được huấn luyện trên KITTI với ba lớp Car, Cyclist, Pedestrian. Truck và Bus được suy ra bằng quy tắc kích thước; cần kiểm tra lại lớp và hộp trên dữ liệu VF.
- Chi phí `0.3/1.0/0.5` là chỉ số quy ước của lab, không phải thời gian sửa thực tế và không cho phép suy ra số giờ lao động tiết kiệm được.
- Nhãn tham chiếu do học viên sửa, không phải đáp án độc lập của coach; sai sót trong nhãn tham chiếu có thể ảnh hưởng cấu hình được chọn và số đo chi phí.
