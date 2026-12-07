# Day 21 — DMS Annotation & Quality Lab · Nhóm P3riod (g03)

- **Repo nhóm:** [K5-L2-Track2-DAY21-P3riod-DMS](https://github.com/trahoangdev/K5-L2-Track2-DAY21-P3riod-DMS).
- **Gói dữ liệu:** `day21-g03`, tài xế `drv-g03`; 3 video × 480 frame và 12 ảnh landmark × 50 điểm.
- **Nhánh chốt bài:** [main](https://github.com/trahoangdev/K5-L2-Track2-DAY21-P3riod-DMS/tree/main), đã tích hợp nhánh TV-B và đầy đủ lịch sử TV-A, TV-C, TV-D.
- **Tag nộp bài:** [day21-submission](https://github.com/trahoangdev/K5-L2-Track2-DAY21-P3riod-DMS/tree/day21-submission), trỏ commit chốt trên main. Nhóm trưởng nộp link fork có tag lên LMS theo `SUBMISSION.md`.

## 1. Phiên bản công cụ và guideline

| Thành phần | Phiên bản | Phạm vi |
|---|---|---|
| CVAT | 2.74.1 | Máy TV-B dùng để tích hợp, sửa và xuất lại c3; đã xác minh trên server local. |
| CVAT | 2.83.0 | Phiên bản TV-A ghi trong README nhánh `feat/tv-a-c1-report`; thuộc máy annotator khác. |
| Toolkit | dms_lab 1.1.0 | Normalize, check, compare và quyết định QC. |
| Guideline | dms-lab-v1.1 | Schema state/event, 50 ID landmark và 7 cụm skeleton. |
| Môi trường tích hợp | Python 3.14.4; FFmpeg/ffprobe 9.1 | Môi trường đã chạy kiểm tra trên máy TV-B. |

## 2. Bảng đóng góp thành viên

| Thành viên | Mã TV | Vai trò | Đóng góp |
|---|---|---|---|
| Quốc Anh | TV-A | Annotator A · Báo cáo | Gán video `g03-c1` và 4 ảnh landmark (3 ảnh tổng hợp + LaPa `g03-c1r`); cung cấp ZIP before/after; soạn README và báo cáo trên nhánh TV-A làm nguồn cho bản tích hợp. |
| Hoàng Trọng Trà | TV-B | Annotator B · Data Engineer | Chuẩn bị môi trường/gói g03; gán video `g03-c2` và 4 ảnh landmark; gom 14 ZIP; chạy normalize/check/compare/qc; tích hợp, kiểm tái lập, merge nhánh và push TV-B; thực hiện sửa c3 bổ sung theo kết quả rà soát. |
| Long | TV-C | Annotator C · QC | Gán video `g03-c3` và 4 ảnh landmark; sửa group, bổ sung moitrong và sửa biên sự kiện; cung cấp ZIP after, YAML và phiếu QC c3 ban đầu. |
| Chung | TV-D | Annotator độc lập · Reviewer | Gán độc lập `g03-c1-r2` (video và 3 ảnh tổng hợp); review/phân xử 8 flag lịch sử, xác minh trực quan biên mắt c3 và cung cấp review log chốt. |

QC bổ sung và đối chiếu dữ liệu được Codex thực hiện theo yêu cầu TV-B; các dòng bổ sung ghi đúng nguồn reviewer, tách biệt với 8 dòng của Chung. README/báo cáo tích hợp dùng kết quả QC mới nhất sau merge.

## 3. Lệnh chạy lại kết quả

Chạy từ gốc repo, trong môi trường Python đã cài `requirements.txt` và có FFmpeg/ffprobe trong PATH. Các lệnh sử dụng manifest và ZIP nằm trong bộ nộp; mỗi lần tạo thư mục đầu ra mới.

```powershell
# Kích hoạt môi trường đã cài dependencies
.\.venv\Scripts\Activate.ps1
$r = "work/replay-g03-$([guid]::NewGuid().ToString('N'))"

# Lượt before
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out "$r/before"
python -m dms_lab check --input "$r/before" --out "$r/reports-before"

# Lượt after
python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out "$r/after"
python -m dms_lab check --input "$r/after" --out "$r/reports-after"

# Đồng thuận trên phần chung c1 và 3 ảnh tổng hợp
python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out "$r/overlap"
python -m dms_lab compare --ref "$r/after" --pred "$r/overlap" --intersect --out "$r/agreement.json"

# Quyết định QC với mẫu số từng tầng đã review
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out "$r/qc_summary.json"
```

Hai manifest lấy nguyên byte từ gói g03. ZIP c3 after hiện là bản task-level có tên task đầy đủ; đã kiểm tra tái lập thành công bằng `submission/manifest` mà không cần `assignments.csv` hoặc ID task riêng của máy annotator. Phiếu QC đã điền nằm tại `submission/qc/qc_form.csv`.

## 4. Kết quả chốt

| Chỉ số | Before | After |
|---|---:|---:|
| State frames / visible | 1440 / 1429 | 1440 / 1429 |
| Landmark points / required | 592 / 600 | 600 / 600 |
| Exported event intervals, gồm pending | 6 | 5 |
| Automatic blocker / error / review | 0 / 5 / 2 | 0 / 0 / 2 |
| Confirmed state-frame errors | 19 / 1429 | 0 / 1429 |
| Confirmed landmark-point errors | 135 / 600 | 0 / 600 |
| Confirmed event-opportunity errors | 2 / 18 | 0 / 18 |
| Quyết định QC | Rework (batch) | Release trên mẫu đã kiểm |

- **Review log:** 14 dòng = 12 fixed + 2 false_positive; không còn confirmed/unresolved. Phiếu QC đủ **54/54 mục**.
- **Hai cờ review còn lại:** partial-end c1 466–479 và c3 472–479, đã được Chung phân xử false_positive; giữ pending đúng guideline.
- **Đồng thuận c1:** 0/480 frame khác trạng thái; event F1=1.0 trên 1 event đủ điều kiện (mỗi bên loại 1 pending); landmark 143/150 điểm trong tolerance, NME=0.008393670745102551. Đây là agreement giữa người gán.
- **Kiểm tra:** preflight 24 checks, 0 FAIL/0 WARN; pytest 84 passed, 1 skipped; demo offline PASS. C3 có kiểm tra lưu/xuất lại thực tế qua CVAT, được ghi riêng trong `qc/cvat_roundtrip.json`.

Mẫu số QC tách riêng: 1429 visible frame (11 outside kiểm riêng), 600 expected point IDs gồm cả ID thiếu và 18 cơ hội kiểm event cố định gồm positive/negative/unknown/pending. Danh sách từng đơn vị và căn cứ nằm trong ba tệp `qc/*_review_units.csv`; không lấy số flags hoặc bất đồng overlap thay số lỗi.

## 5. Cấu trúc bộ nộp

| Tệp/thư mục trong `submission/` | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` của gói g03. |
| `exports/before/`, `exports/after/` | Mỗi lượt 6 ZIP annotations-only: 3 state và 3 landmark. |
| `exports/overlap/` | 2 ZIP c1 độc lập, đuôi `-r2`. |
| `normalized/` | Toàn bộ đầu ra normalize từ after. |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` từng lượt. |
| `qc/review_log.csv`, `qc/qc_form.csv` | Quyết định review có bằng chứng và phiếu QC đầy đủ. |
| `qc/agreement.json`, `qc/qc_summary.json` | Chỉ số đồng thuận và quyết định QC trước/sau. |
| `qc/qc_input_*.yaml`, `qc/*_review_units.csv` | Đầu vào QC và căn cứ mẫu số/số lỗi theo tầng. |
| `report.md` | Ca khó, cách phân xử, số liệu và hạn chế. |
| `artifact_manifest.json` | SHA256 của ZIP và tệp trong bộ đóng gói. |

## 6. Phạm vi và hạn chế

Đã rà metadata toàn bộ 1440 frame, xem trực quan 399 frame đại diện/sát biên và toàn bộ 12 ảnh. Release chỉ áp dụng cho mẫu đã kiểm; không tuyên bố độ chính xác so với gold hoặc chất lượng sản phẩm. Không tra nhãn gốc LaPa; điểm outside dưới vật che có thể vẫn bị tính sai vị trí theo cách chấm LaPa. Phân tích chi tiết nằm trong `report.md`.

Bộ nộp chỉ có nhãn và báo cáo; ảnh/video, gói đề và credentials ở lại máy. Bằng chứng lịch sử trong `qc/evidence/` được giữ nguyên; trạng thái hiện hành ở `qc/review_log.csv` và `qc/input_validation.json`. Bản before/raw gốc được bảo toàn. Phần tạo task, gán nhãn và xuất ZIP khi thực hiện lab được hướng dẫn trong `STUDENT_LAB.md`.
