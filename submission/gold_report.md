# So với team-gold và quyết định

Team-gold: `N04_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| N04_clip_086_hungvu | 1,00 | 15,0 | 0 | 0,00 |
| N04_clip_086_tuanbach | 0,84 | 14,5 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| N04_clip_086_hungvu | lane | 100 | 0 | 0 | 1,00 |
| N04_clip_086_hungvu | road_curb | 50 | 0 | 0 | 1,00 |
| N04_clip_086_hungvu | traffic_sign | 39 | 0 | 0 | 1,00 |
| N04_clip_086_tuanbach | lane | 100 | 0 | 0 | 1,00 |
| N04_clip_086_tuanbach | road_curb | 38 | 12 | 12 | 0,76 |
| N04_clip_086_tuanbach | traffic_sign | 24 | 23 | 15 | 0,56 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| N04_clip_086_hungvu | lane.style | 100 | 0,00 |
| N04_clip_086_hungvu | lane.color | 100 | — |
| N04_clip_086_hungvu | traffic_sign.group | 39 | — |
| N04_clip_086_tuanbach | lane.style | 100 | — |
| N04_clip_086_tuanbach | lane.color | 100 | — |
| N04_clip_086_tuanbach | traffic_sign.group | 24 | — |

## Phiếu QC 2

Mẫu kiểm: 63 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 0 (0,0%) · lỗi nhẹ: 0 · ca mơ hồ chờ duyệt: 0

**Quyết định: ✓ Release** — lý do: 0 lỗi nặng, lỗi chính 0,0% ≤ 5%, không còn ca mơ hồ chờ.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 9 | 189 | Đã lấy mẫu |
| clip_004 | 9 | 150 | Đã lấy mẫu |
| clip_011 | 9 | 253 | Đã lấy mẫu |
| clip_023 | 9 | 123 | Đã lấy mẫu |
| clip_152 | 9 | 85 | Đã lấy mẫu |
| clip_164 | 9 | 186 | Đã lấy mẫu |
| clip_421 | 9 | 150 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `N04_clip_004_tuanbach.xml` · `0b4e8a55c3556432e66b37bbb7580a15b60b038d4b637fe6d8cf5671e6845601`
- `N04_clip_011_tuanbach.xml` · `4e9dfc3c48002407f640e72f43ac6c626119316bbb2da3cb2bc744b3facdeb70`
- `N04_clip_023_tuanbach.xml` · `a33ba243918c913f9070055a52c96f1a40b092885325b1c1de7957f4bc3b546c`
- `N04_clip_086_hungvu.xml` · `fbb36adf4dc84c6641ad508b63cf3f053a26e432009b0e596b594609d3ba69e1`
- `N04_clip_086_team-gold.xml` · `4f69d6e7024d8a1471270f27c40d20b1f2764a8692c7a6dd1580226a09dedc08`
- `N04_clip_086_tuanbach.xml` · `9f3d0375d3451cef3cb59de042521d511a529e561a7b256e32c34158fb248481`
- `N04_clip_152_hungvu.xml` · `25489e489cc8697fe9f4655c322da665963131d86f03738b17d217ed592fea09`
- `N04_clip_164_hungvu.xml` · `f8d5aeead05317216c0aa0f0d72117e696cb82f42e438b2c774854b9c2ce72d0`
- `N04_clip_421_hungvu.xml` · `13009b1b02ba857b98270c44e9794e0a816ed177b3d535e7561bb5bc4a8687a4`
- `qc2_sheet.csv` · `41ad862203bb7d257890b2ae069fef00bcf5eb8a8a8cde93af6faa7ad7ae32d8`
