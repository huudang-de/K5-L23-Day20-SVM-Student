# Exit ticket và retro · Day 20

> Nhóm `N04` · Level `L2` · Phiên `D20-AI20k` · Ngày `04/12/2026`

## Tự chấm (7 điểm)

### `Tuan-Bach` (Annotator 1)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1**: `lane.style` (100 cặp trên `clip_086`): từ `% thô = 100,0%` (`α = —`) ở v0 sang `% thô = 0,0%`, `kappa = 0,00`, `α = -0,990` (CI `[-0,990; -0,990]`) ở v1 do hai annotator đảo cách chọn vạch liền/đứt. F1 gộp giữ mức `0,80`, ID switch = `0`, Flicker = `0`.
2. **Quy tắc hoặc ca biên khó xử lý nhất**: `[R-N04-4]` / `CR-N04-02` — biển `traffic_sign` ban đêm ở xa trên `clip_086` (`f45–f48`, track `#4` nhảy `36–50 px` theo `check_tracks`) và ngưỡng kích thước `15×15 px` làm F1 `traffic_sign` chỉ đạt `0,56`.
3. **Quyết định của nhóm**: **✓ Release** — mẫu kiểm `63` nhãn (≥ 60) trên đủ 7/7 clip bắt buộc (9 nhãn/clip), `0` lỗi nặng, `0` lỗi chính (`0,0% ≤ 5%`), `0` ca mơ hồ chờ duyệt; điểm F1 vs `team-gold` đạt `14,5 / 15` (`F1 = 0,84`).

### `hungvu208` (Annotator 2)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1**: `lane.style` trên `clip_086` đổi từ `% thô = 100,0%` (v0) sang `0,0%` (`kappa = 0,00`, `α = -0,990`, CI `[-0,990; -0,990]`) ở v1; F1 gộp giữ nguyên `0,80` (`lane` `1,00`, `road_curb` `0,62`, `traffic_sign` `0,56`).
2. **Quy tắc hoặc ca biên khó xử lý nhất**: `[R-N04-3]` / `CR-N04-01` — vạch `road_curb` ban đêm trên `clip_086` (`f25`) bị mờ không đều nên lệch trung bình `11,1 px` (chỉ `16% ≤ 5 px`), F1 = `0,62`.
3. **Quyết định của nhóm**: **✓ Release** — `63` nhãn QC hợp lệ (`9` nhãn/clip × `7` clip), `0` lỗi nặng, `0` lỗi chính (`0,0% ≤ 5%`), `0` ca mơ hồ chờ; điểm F1 vs `team-gold` đạt `15,0 / 15` (`F1 = 1,00`).

### `hungnv0903` (Guideline Owner + Data Lead)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1**: `lane.style` trên 100 cặp ở `clip_086` chuyển từ đồng thuận `100,0%` (v0) sang `0,0%` (`kappa = 0,00`, `α = -0,990`) ở v1 do chưa chốt kịp CR về vạch liền/đứt khi 3 CR còn `chờ duyệt`; F1 gộp `0,80 → 0,80`, ID switch `0 → 0`.
2. **Quy tắc hoặc ca biên khó xử lý nhất**: `[R-N04-3]` / `CR-N04-01` (`clip_086`, `f25`, `road_curb` ban đêm F1 = `0,62`, lệch TB `11,1 px`) và `[R-N04-3]` / `CR-N04-03` (`clip_023`, `f46`, `traffic_sign` `#0` vắng 1 frame chưa bật `occluded`).
3. **Quyết định của nhóm**: **✓ Release** — `63` nhãn kiểm (≥ 60), `0` lỗi nặng, `0` lỗi chính (`0,0%`), `0` ca mơ hồ chờ, điểm F1 trung bình `14,75 / 15` (`hungvu` `15,0`, `tuanbach` `14,5`).

### `huudang-de` (Reviewer / QA)
1. **Chỉ số đồng thuận thay đổi rõ nhất từ v0 sang v1**: `lane.style` trên `clip_086` (100 cặp): từ `% thô = 100,0%` (`α = —`) ở v0 sang `% thô = 0,0%`, `kappa = 0,00`, `α = -0,990` (CI `[-0,990; -0,990]`) ở v1; các chỉ số hình học giữ nguyên (`F1 = 0,80`, lệch polyline `lane 5,3 px`, `road_curb 11,1 px`, ID switch `0,00`, Flicker `0`).
2. **Quy tắc hoặc ca biên khó xử lý nhất**: `[R-N04-1]` / `EC-04` (`clip_164`, `f20`): tốc độ xe ở 5 fps khiến box `traffic_sign` `#7/#8/#10` dịch `17–201 px` (`IoU < 0,1`, `check_tracks` báo 53 ứng viên `QCV-21` dù cùng một biển) — cần mở CVAT kiểm mắt thay vì tin máy móc.
3. **Quyết định của nhóm**: **✓ Release** — áp dụng đúng 6 bước thứ tự quyết định trong `gold_report.md`: `0` lỗi nặng, `0` dòng phiếu lỗi, `63` nhãn (≥ 60) trên đủ `7/7` clip, `0,0%` lỗi chính (≤ 5%), `0` ca mơ hồ chờ.

## Retro nhóm (3 điểm)

1. **Bước muốn giữ lại**: Chạy `svmlab.check_tracks` cuốn chiếu ngay khi từng clip riêng được đẩy lên GitHub và lập sẵn khung `qc2_sheet.csv`, giúp phát hiện sớm các ứng viên `QCV-21/23/24` (như 3 track 1–2 frame ở `clip_011`, `f46` ở `clip_023`) mà không bị dồn việc cuối giờ.
2. **Bước mất thời gian / bất đồng nhiều nhất**: Thống nhất biên `road_curb` và ngưỡng kích thước `traffic_sign` trên clip ban đêm (`clip_086`, khiến F1 `road_curb = 0,62`, `traffic_sign = 0,56`) và phân biệt `lane.style` (`solid` vs `dashed`) ở vòng v1 làm `α = -0,990`.
3. **Lần sau đổi việc gì & ai phụ trách**: Ngay sau `iaa_v0`, `hungnv0903` (Guideline Owner) và `huudang-de` (QA) sẽ tổ chức họp chốt 5 phút với `Tuan-Bach` & `hungvu208` để đối chiếu trực tiếp 3 frame mẫu trên CVAT trước khi xuất `v1`, tránh lệch thuộc tính `lane.style`.
