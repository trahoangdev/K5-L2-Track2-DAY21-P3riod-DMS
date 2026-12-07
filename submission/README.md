# Day 21 — DMS Annotation & Quality Lab · Bài nộp Nhóm P3riod (g03)

- **Repo nhóm:** https://github.com/trahoangdev/K5-L2-Track2-P3riod-DMS
- **Mã gói đề:** `day21-g03` (`driver_id = drv-g03`)
- **Phiên bản công cụ & guideline:** `CVAT 2.83.0`, `dms_lab 1.1.0`, `guideline dms-lab-v1.1`
- **Tag nộp bài:** `day21-submission`

---

## 1. Bảng đóng góp thành viên (4 thành viên)

| Thành viên | Mã TV | Vai trò | Đóng góp |
|---|---|---|---|
| Quốc Anh | TV-A | Annotator A & Report Lead | Gán nhãn video `g03-c1` và 4 ảnh landmark `c1` (3 ảnh tổng hợp + 1 ảnh thật LaPa `g03-c1r`), sửa các flag sau review, tổng hợp `submission/report.md` và `submission/README.md`. |
| Trà | TV-B | Annotator B & Data Engineer | Gán nhãn video `g03-c2` và 4 ảnh landmark `c2`, gom 6 ZIP `before`, 6 ZIP `after`, 2 ZIP `overlap`, chạy `normalize`, `check`, `compare --intersect`, `qc`, gom `submission/` và gắn tag `day21-submission`. |
| Long | TV-C | Annotator C & QC Lead | Gán nhãn video `g03-c3` và 4 ảnh landmark `c3`, kiểm tra làm sạch PII trong toàn bộ ZIP, lập `qc_input_before.yaml` / `qc_input_after.yaml`, điền phiếu `qc/qc_form.csv` (A1–A8, B1–B7) và kiểm checklist trước khi nộp. |
| Chung | TV-D | Independent Annotator & Reviewer | Gán độc lập bản overlap `g03-c1-r2` (`--replica 2`), review `reports/before/report.html`, lập `qc/review_log.csv` kèm bằng chứng và phân xử bất đồng trên clip `c1` giữa TV-A và TV-D. |

---

## 2. Lệnh chạy lại kết quả (Reproducibility)

Giải nén gói `day21-g03-package.zip` tại gốc repo và kích hoạt môi trường ảo `.venv`, sau đó chạy lần lượt:

```bash
# 1. Chuẩn bị & kiểm tra môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 2. Tạo task trên CVAT cục bộ (mỗi thành viên chạy phần của mình, dry-run trước rồi --apply)
python -m dms_lab create-tasks --clips c1 --apply              # TV-A (Quốc Anh)
python -m dms_lab create-tasks --clips c2 --apply              # TV-B (Trà)
python -m dms_lab create-tasks --clips c3 --apply              # TV-C (Long)
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # TV-D (Chung - độc lập)

# 3. Export bản before & chạy chuẩn hóa + kiểm tra lần 1 (sau khi đã xóa PII trong XML)
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 4. Sau khi review (qc/review_log.csv) và sửa lỗi trên CVAT, export bản after & kiểm tra lần 2
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 5. Đo đồng thuận trên phần overlap c1-r2
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 6. Ra quyết định QC trước/sau & sinh mẫu phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

---

## 3. Cấu trúc tệp nộp trong `submission/`

- `manifest/`: `clips.csv`, `frame_map.csv`
- `exports/before/`, `exports/after/` (mỗi thư mục 6 ZIP annotations-only), `exports/overlap/` (2 ZIP `-r2`)
- `normalized/`: toàn bộ CSV và `normalization_report.json` sinh từ `exports/after/`
- `qc/before/`, `qc/after/`: `issues.csv`, `summary.json`, `report.html`
- `qc/review_log.csv`, `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json`
- `report.md`: báo cáo ca khó, số liệu trước/sau, phân xử và hạn chế
