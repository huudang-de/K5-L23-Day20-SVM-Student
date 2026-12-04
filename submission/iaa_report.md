# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: N04_clip_086_hungvu.xml, N04_clip_086_tuanbach.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### hungvu ↔ tuanbach

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 5,3 | 0,44 |
| road_curb | polyline | 31 | 19 | 19 | 0,62 | 0,62 | 0,62 | 11,1 | 0,16 |
| traffic_sign | rectangle | 24 | 23 | 15 | 0,51 | 0,62 | 0,56 | — | — |

F1 gộp (micro): **0,80**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 100 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.color | 100 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 24 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 155 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.color | 100 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 24 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hungvu | 0 | 189 | — |
| tuanbach | 0 | 197 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N04_clip_086_hungvu.xml` · `87b926a5ef1c5c5e8d44ba389f0bd593ff976dd0b47a1f83ca436644d4efeb1a`
- `N04_clip_086_tuanbach.xml` · `9f3d0375d3451cef3cb59de042521d511a529e561a7b256e32c34158fb248481`

## IAA v1

- File: N04_clip_086_hungvu.xml, N04_clip_086_tuanbach.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### hungvu ↔ tuanbach

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 100 | 0 | 0 | 1,00 | 1,00 | 1,00 | 5,3 | 0,44 |
| road_curb | polyline | 31 | 19 | 19 | 0,62 | 0,62 | 0,62 | 11,1 | 0,16 |
| traffic_sign | rectangle | 24 | 23 | 15 | 0,51 | 0,62 | 0,56 | — | — |

F1 gộp (micro): **0,80**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 100 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 100 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| traffic_sign.group | 24 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 155 track-frame đã khớp → **0,00 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 100 | 2 | 0,0% | -0,990 | [-0,990; -0,990] | không dùng (< 0,667) |
| lane.color | 100 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| traffic_sign.group | 24 | 2 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| hungvu | 0 | 189 | — |
| tuanbach | 0 | 197 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `N04_clip_086_hungvu.xml` · `fbb36adf4dc84c6641ad508b63cf3f053a26e432009b0e596b594609d3ba69e1`
- `N04_clip_086_tuanbach.xml` · `9f3d0375d3451cef3cb59de042521d511a529e561a7b256e32c34158fb248481`

## Phân tích bất đồng

1. **`road_curb` trên `clip_086` (ban đêm, F1 = 0,62 ở cả v0 và v1)**: `TP = 31`, `FP = 19`, `FN = 19`, độ lệch trung bình `11,1 px` (chỉ `16%` đạt `≤ 5 px`). Nguyên nhân do ánh sáng ban đêm làm mờ mép bó vỉa ở các frame xa/gần, một annotator gán liên tục 50 frame còn một annotator dừng sớm hơn; đã lập `EC-01` và đề xuất `CR-N04-01` (`R-N04-3`) làm rõ ngưỡng độ dài rõ nét tối thiểu `≥ 30 px`.
2. **`traffic_sign` trên `clip_086` (F1 = 0,56 ở cả v0 và v1)**: `TP = 24`, `FP = 23`, `FN = 15`; ngoài ra `tuanbach` track `#4` tại `f45–f48` có `check_tracks` báo `QCV-21` (nhảy `36–50 px`). Hai annotator lệch nhau về ngưỡng kích thước tối thiểu `15×15 px` đối với biển ở xa bị lóa đèn đêm; đã lập `EC-02` và đề xuất `CR-N04-02` (`R-N04-4`).
3. **`lane.style` trên `clip_086` ở v1 (`α = -0,990`, `% thô = 0,0%` trên 100 cặp)**: Ở vòng `v0`, cả hai annotator đồng thuận `100,0%`, nhưng sang `v1` một người đổi `lane.style` (`solid`/`dashed`) trên 100 cặp nên `kappa = 0,00` và `α = -0,990` (CI `[-0,990; -0,990]`). Cần rà soát lại quy ước vạch liền/đứt trong `guideline_v1` khi CR được duyệt.


