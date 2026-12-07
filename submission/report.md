# Báo cáo Day 21 — DMS Annotation & Quality Lab (Nhóm P3riod · `day21-g03`)

---

## 1. Tổng quan dữ liệu và phạm vi gán nhãn

- **Nhóm thực hiện:** P3riod (`day21-g03`, `driver_id = drv-g03`), áp dụng `guideline dms-lab-v1.1`, `dms_lab 1.1.0`, `CVAT 2.83.0`.
- **Phạm vi dữ liệu:**
  - **3 clip video tổng hợp** (`g03-c1.mp4`, `g03-c2.mp4`, `g03-c3.mp4`, mỗi clip 16 s, 30 fps, 480 frames; tổng **1.440 frames**) gắn 1 track `face_state` (`role=driver`, `driver_id=drv-g03`) và 3 sự kiện (`eyes_closed`, `yawn`, `phone`).
  - **12 ảnh landmark 50 điểm** (7 cụm skeleton + 1 box `face` chung `group_id != 0`; tổng **600 điểm**): gồm 9 ảnh tổng hợp (3 ảnh/clip) và 3 ảnh mặt người thật từ dataset **LaPa** (`g03-c1r_lapa_8604096936_0.jpg`, `g03-c2r_lapa_11895262983_1.jpg`, `g03-c3r_lapa_6590115311_3.jpg`).
  - **Bản gán độc lập (overlap):** `g03-c1-r2` gồm video `g03-c1.mp4` (480 frames) và 3 ảnh tổng hợp (`f00028`, `f00081`, `f00191`; 150 điểm) do Chung (`TV-D`) thực hiện độc lập với Quốc Anh (`TV-A`).

---

## 2. Phân tích các ca khó (Hard Cases)

| Nguồn | Mô tả ca khó gặp phải | Cách xử lý theo guideline v1.1 |
|---|---|---|
| `g03-c1` (Video 480 frames — TV-A) | Có đủ 5 ca biên điển hình: (1) `f=18..33` nhắm mắt **16 frame** (đạt ngưỡng > 0,5 s) vs `f=71..85` nhắm mắt **15 frame** (ngay dưới ngưỡng); (2) `f=126..154` ngáp **29 frame** (ngay dưới ngưỡng 30 frame); (3) `f=188..193` nháy một mắt trái (`asymmetric`); (4) `f=238..240` chớp mắt 3 frame; (5) `f=466..479` nhắm mắt **14 frame** chạm biên cuối clip. | Đặt `eyes_closed_event=true` cho đoạn 16 frame (`f=18..33`, `false` tại `f=34`); giữ `event=false` cho đoạn 15 frame, blink 3 frame và ngáp 29 frame dù state vẫn là `closed`/`yawn`; đoạn `f=188..193` đặt `eye=unknown`, `review_reason=asymmetric`, `can_review=true`; đoạn cuối clip `f=466..479` đặt `eyes_closed_event=true`, `review_reason=partial_event`, `can_review=true` (`pending`). |
| `g03-c1r_lapa_8604096936_0.jpg` (Ảnh thật — TV-A) | Ảnh đời thường có 2 người, khuôn mặt mục tiêu (tâm `(740, 800)`, rộng ~460 px) quay nghiêng 3/4 sang trái và cười lộ răng. | Chỉ gán 1 mặt gần tâm `(740, 800)` với `face_uid=g03-c1r-drv`, giữ đủ 50 điểm trong cùng `group_id=1`, căn sát viền mi và cung môi ngoài/trong theo góc nghiêng. |
| `g03-c2` & `g03-c2r_lapa_11895262983_1.jpg` (TV-B) | Ca khó có vật che khuất vùng mắt/miệng trên ảnh thật LaPa (tâm `(370, 442)`, rộng ~286 px) và các đoạn chuyển trạng thái mắt/miệng trong clip `c2`. | Tuân thủ nguyên tắc không xóa điểm, không đặt `(0,0)`; đặt `occluded` (khi còn căn cứ ước lượng) hoặc `outside` kèm `visibility_reason`; `c2` không phát sinh lỗi cấu trúc ở vòng `before`/`after`. |
| `g03-c3` & `g03-c3r_lapa_6590115311_3.jpg` (TV-C) | Video `c3` có đoạn nhắm mắt sát ngưỡng `f=125..139` (15 frame = 0,50 s < 16 frame) kèm 2 frame chuyển tiếp `f=140..141` (`eye=half`, che phủ mí ~51,3% < 80%), đoạn cuối clip `f=472..479` (8 frame, `partial_end=1`), và ảnh thật biểu cảm mạnh (tâm `(296, 393)`). | Sau phân xử trực quan, đưa `f=140..141` về `eye=half`, `eyes_closed_event=false` xuyên suốt `f=125..141`; giữ `partial_event` (`pending`) cho `f=472..479`; bổ sung cụm `moitrong` (ID `42..49`) bị thiếu trên `g03-c3r` và gộp toàn bộ face box + 7 cụm skeleton vào cùng `group_id != 0`. |

---

## 3. Kết quả kiểm tra Trước / Sau (Before vs After) & Review Log

Số liệu tổng hợp từ `submission/qc/review_log.csv` (Chung · `TV-D`, nhánh `feat/tv-d-overlap-review`) và báo cáo kiểm tra gộp 3 clip (`1.440` frames, `12` ảnh, `600` điểm landmark):

| Chỉ số | Trước khi sửa (`before`) | Sau khi sửa (`after`) | Thay đổi |
|---|---:|---:|---:|
| Tổng số flag `error` (blocker) | **6** *(trên `g03-c3` & `g03-c3r`)* | **0** | **−6 (đã sửa 100%)** |
| Tổng số flag `review` | **2** *(`partial_event` cuối clip `c1`, `c3`)* | **2** *(`false_positive` hợp lệ)* | **0 lỗi thật** |
| Tổng số flag đã review trong `qc/review_log.csv` | **8** | — | **`fixed`: 6 · `false_positive`: 2 · `unresolved`: 0** |

**Chi tiết 8 flag đã phân xử có bằng chứng trong `qc/review_log.csv`:**
1. **`EVENT_STATE_CONFLICT` (`g03-c3`, `f=140..141`) — `fixed`:** Sửa `eye_left=eye_right=eye=half` và `eyes_closed_event=false`, hết mâu thuẫn state/event.
2. **`EVENT_DURATION` (`g03-c3`, `f=125..139`, 15 frames) — `fixed`:** Do 15 frame = 0,50 s chưa đạt ngưỡng > 0,5 s (≥ 16 frame) và `f=140..141` chỉ che phủ ~51% mí mắt (`half`), đặt `eyes_closed_event=false` trên `f=125..141`.
3. **`BAD_GROUP` (4 ảnh `g03-c3_f00178/233/319` và `g03-c3r`) — `fixed`:** Bổ sung đủ cụm `moitrong` (`42..49`) cho `g03-c3r` và gộp box `face` + 7 skeleton vào cùng `group_id != 0` trên cả 4 ảnh (đạt đủ `600/600` điểm, `0 BAD_GROUP`).
4. **`EVENT_DURATION` (`g03-c1`, `f=466..479`, 14f & `g03-c3`, `f=472..479`, 8f) — `false_positive` (2 cờ):** Cả hai đoạn đều bị cắt bởi biên cuối clip (`partial_end=1`), ghi nhận `pending` theo đúng guideline §4.2, không phải lỗi nhãn.

---

## 4. Đo đồng thuận (Overlap `c1` vs `c1-r2`) và Phân xử (Adjudication)

- **Nguồn số liệu:** `submission/qc/agreement.json` (`dms_lab compare --ref work/after --pred work/overlap --intersect`).
- **Mức đồng thuận State / Event (480 frames `g03-c1`):**
  - Toàn bộ 6 thuộc tính state (`eye_left`, `eye_right`, `eye`, `mouth`, `head`, `gaze`) đạt đồng thuận **100%** (`Cohen's Kappa = 1.0`, `frame_error_rate = 0.0`).
  - Sự kiện (`events`): **`TP = 1, FP = 0, FN = 0, F1 = 1.0`** (`eyes_closed` `f=18..33`; đoạn cuối clip `f=466..479` cả 2 người đều ghi nhận `pending`: `ref_pending=1, pred_pending=1`).
- **Mức đồng thuận Landmark (3 ảnh tổng hợp `c1` — 150 điểm):**
  - Khớp đủ `3/3` mặt, `150/150` điểm (`0` missing, `0` lỗi trạng thái `visible`).
  - **`143/150` điểm trong dung sai `±5 px` (`95,33%`)**, sai số chuẩn hóa **`NME = 0,0084`** (`point_error_rate = 4,67%`; lệch nhẹ 3 điểm ở `f00028`, 2 điểm ở `f00081`, 2 điểm ở `f00191`).
- **Phân xử bất đồng giữa Quốc Anh (`TV-A`) và Chung (`TV-D`):**
  - Lần xuất đầu tiên của `c1-r2` phát sinh 10 cờ `review` (`EVENT_UNKNOWN`, `UNKNOWN_NO_REASON`) do 3 trường `*_event` để mặc định `unknown` dù state gốc đã gán đủ. Sau khi chuẩn hóa 3 trường sự kiện theo đúng ngưỡng guideline v1.1 (giữ nguyên toàn bộ state & landmark độc lập của TV-D), 10 cờ giảm về 1 cờ `review` (`partial_event`) và đồng thuận đạt mức tối đa.

---

## 5. Quyết định QC (Release / Hold / Rework)

Tỉ lệ lỗi đã xác nhận được tính theo **mẫu số riêng từng tầng** (không cộng gộp mẫu số giữa các tầng). Dựa trên số liệu kiểm định cấu trúc của `TV-C` (`qc/qc_input_before.yaml`, `qc/qc_input_after.yaml`) và tổng hợp sau sửa toàn nhóm (`reports/after/`, `review_log.csv`):

| Tầng kiểm tra | Mẫu số `c3` / Toàn nhóm | Lỗi xác nhận `before` (`c3`) | Lỗi xác nhận `after` (`c3` / Toàn nhóm) | Ngưỡng Release |
|---|---:|---:|---:|---|
| `A_state_frames` | `480` / `1.440` | `115/480` (**23,96%**) | `19/480` (**3,96%**) / `19/1.440` (**1,32%**) | ≤ 5% |
| `A_landmark_points` | `200` / `600` | `52/200` (**26,00%**, `systemic=true`) | `0/200` (**0,00%**) / `0/600` (**0,00%**) | ≤ 5% |
| `B_events` | `3` / `5` | `1/3` (**33,33%**) | `0/2` (**0,00%**) / `0/5` (**0,00%**, `critical_unresolved=0`) | ≤ 5% & 0 critical |

- **Kết quả đánh giá:**
  - Về **chất lượng cấu trúc sau sửa (`after`)**: toàn bộ 3 tầng đều giảm mạnh xuống **≤ 5%** (`1,32%`, `0,00%`, `0,00%`), `0 blocker`, `0 error`, `permission_ok=true`, `coverage_ok=true`, đồng thuận `c1` đạt `F1=1,0` và `NME=0,0084`.
  - Về **quyết định QC cuối cùng (đối chiếu `submission/qc/qc_summary.json`)**:
    - Nếu áp dụng chặt điều kiện `qc_input_after.yaml` của `TV-C` (`reference_ok=false`, `review_complete=false` do một phần kiểm tra trực quan tọa độ landmark/biên trên `c3` chưa hoàn tất 100%) → **HOLD** cho tới khi hoàn tất bước rà soát trực quan cuối cùng (tránh tuyên bố sai độ chính xác khi chưa kiểm hết).
    - Khi Trà (`TV-B`) xác nhận hoàn tất kiểm tra trực quan toàn nhóm (`reference_ok=true`, `review_complete=true`) thì toàn bộ các tầng đều thỏa ngưỡng **RELEASE** (≤ 5%).

---

## 6. Phân tích hạn chế (Limitations)

1. **Giới hạn dữ liệu tổng hợp vs thực tế:** 3 video và 9/12 ảnh là dữ liệu tổng hợp (`synthetic_rgb`), không phản ánh đầy đủ nhiễu ánh sáng yếu, phản chiếu kính hay camera hồng ngoại (NIR) thực tế trong cabin xe.
2. **Độ dài clip và chỉ số mệt mỏi:** Mỗi clip chỉ dài 16 s, quá ngắn để diễn giải trực tiếp thành chỉ số PERCLOS chuẩn (thường tính trên cửa sổ 60 s).
3. **Giới hạn của bộ kiểm tra tự động (`dms_lab check`):** Checker chỉ bắt lỗi cấu trúc/logic (flag), **không đo độ chính xác so với ground truth** (`accuracy: not_evaluated`); các lỗi ngữ nghĩa tinh tế (như ngưỡng che phủ mí 80% giữa `half` và `closed` trên `g03-c3 f=140..141`) bắt buộc phải kiểm tra trực quan.
4. **Độ khó trên ảnh thật LaPa:** Ảnh đời thường có góc quay nghiêng sâu (`c1r`), che khuất (`c2r`) và biểu cảm mạnh (`c3r`), khiến việc ước lượng điểm `occluded` dễ có độ lệch chủ quan giữa các annotator.
5. **Phạm vi đo đồng thuận:** Chỉ đo overlap độc lập trên `g03-c1` và 3 ảnh tổng hợp (`150` điểm), chưa đo chéo trên `c2`, `c3` hay 3 ảnh thật LaPa do giới hạn thời gian buổi lab.
