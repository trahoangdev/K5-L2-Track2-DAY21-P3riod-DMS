# Day 21 DMS — g03 — tích hợp TV-B

Trạng thái: **đã tích hợp, QC after = Release trên mẫu đã kiểm**. Ngày chốt kỹ thuật 07/12/2026 (UTC+7). Cả state và landmark c3 đã được lưu và xuất task-level mới từ CVAT, đối chiếu khớp bản sửa đã kiểm.

## Phiên bản và phạm vi

CVAT của TV-B 2.74.1; dms_lab 1.1.0; guideline dms-lab-v1.1; môi trường kiểm Python 3.14.4, FFmpeg 9.1. Bộ nộp có 14 ZIP annotations-only: before 6, after 6, overlap c1-r2 2. Không kèm media hoặc credentials. clips.csv/frame_map.csv nguyên byte từ gói g03 gốc; c3 hiện là ZIP task-level có tên task đúng nên không cần assignments.csv. Đã chạy lại cả ba stage chỉ với hai manifest gốc, không dùng ID task c2 trên máy TV-B.

TV-B đã đối chiếu 1440 dòng state metadata, kiểm trực quan **399 frame** bao phủ mọi run nhãn và các frame sát biên, cùng **12 ảnh/600 point-ID units**. Đây là QC trên phạm vi đã kiểm, không phải độ chính xác sản phẩm hoặc kiểm trực quan toàn bộ 1440 frame. Không dùng renderer, group gold, hidden tests hoặc nhãn gốc LaPa.

## Số liệu và mẫu số

| Kiểm tra trên nhãn thực tế | Before | After đã lưu/xuất mới |
|---|---:|---:|
| State frames / visible | 1440 / 1429 | 1440 / 1429 |
| Landmark points / required | 592 / 600 | 600 / 600 |
| Exported event intervals, gồm pending | 6 | 5 |
| Automatic blocker / error / review | 0 / 5 / 2 | 0 / 0 / 2 |
| Lỗi frame đã xác nhận / visible frame units | 19 / 1429 | 0 / 1429 |
| Lỗi point đã xác nhận / expected point units | 135 / 600 | 0 / 600 |
| Lỗi đoạn event đã xác nhận / cơ hội kiểm cố định | 2 / 18 | 0 / 18 |
| Quyết định QC từ YAML đã đối chiếu | Rework (batch) | Release — checked sample |

A_state_frames dùng 1429 frame nhìn thấy; 11 outside của c2 được kiểm riêng và loại khỏi mẫu số này. A_landmark_points gồm cả ID thiếu, một điểm chỉ tính lỗi một lần dù có nhiều lỗi. B_events dùng **18 đoạn kiểm cố định** gồm positive, negative, unknown và pending; không lấy số exported events làm mẫu số. Danh sách đầy đủ trong state_review_units.csv, landmark_review_units.csv và event_review_units.csv dưới qc/.

135 point lỗi before gồm 104 point bị đảo trái/phải, 23 point bổ sung sai visibility (đã trừ phần chồng với lỗi side), 8 ID moitrong thiếu; group_id=0 trên bốn ảnh là lỗi hệ thống riêng. Bản Long gửi đã bổ sung 8 ID; lần sửa bổ sung của TV-B đã xử lý tiếp 127 point lỗi side/visibility trên CVAT và kiểm lại từ ZIP mới. Không lấy 7 bất đồng overlap làm lỗi QC.

Đã thay YAML before lệch nguồn của TV-C bằng số liệu từ baseline được giữ nguyên: thực tế thiếu **8**, không phải 52 điểm; event c3 before là 125–141, không phải 125–139. Đã bỏ tổng 115 lỗi frame không khớp baseline, thay bằng audit từng frame (19). Bản đầu vào TV-C được lưu trong snapshot cục bộ để đối chiếu.

Phiếu QC đã đủ **54/54** cặp clip/item, có pass/fail và bằng chứng. Review log giữ nguyên 8 dòng của Chung (6 fixed, 2 false_positive); bổ sung 6 phát hiện thủ công với reviewer ghi đúng TV-B/Codex: tổng 14 dòng, **12 fixed, 2 false_positive, 0 confirmed, 0 unresolved**. Không ký thay Chung cho phát hiện mới.

## Bản sửa c3 đã lưu trên CVAT

- Video 174–192: tay che mắt phía trái ảnh, sửa eye_left=occluded, eye_right=open, review_reason=occlusion, can_review=true, eyes_closed_event=unknown. 228–254 dùng reason=occlusion cho kính râm.
- Bốn ảnh c3: đưa tọa độ về đúng ID theo bên ảnh cho hai lông mày và hai mắt, giữ nguyên schema 0–49/7 cụm. Mắt mất căn cứ dưới tay/kính râm, phần mũi dưới và môi dưới khẩu trang dùng outside kèm lý do; sống mũi bị gọng kính che dùng occluded.
- Giữ nguyên sửa đã được Chung xác nhận tại 140–141=half, event=false 125–141. Giữ pending ở cuối c1/c3 và hai flag duration đã phân xử false_positive.

Người dùng đã xác nhận --apply cho hai task c3 mới. Đã import/lưu, đọc lại, xuất annotations-only task-level, làm sạch account metadata và normalize lại. Nhãn xuất từ CVAT khớp semantic với bản được rà trực quan; kiểm lại đạt 0 blocker, 0 error, 2 review. Bằng chứng tại qc/cvat_roundtrip.json và qc/c3_final_boundary_and_occlusion.csv. Hai review là partial-end đã được Chung phân xử false_positive; không xóa cảnh báo hoặc đổi pending thành positive.

## Đồng thuận và tái lập

C1 overlap: frame disagreement 0/480; event F1=1 trên 1 event đủ điều kiện, mỗi bên loại 1 pending; landmark 143/150 trong tolerance, NME 0.008393670745102551. Đây là agreement, không phải gold accuracy. Điểm outside dưới vật che được đánh giá theo tính đúng của nhãn; cách chấm vị trí LaPa có thể vẫn tính outside là sai, nên không tuyên bố accuracy LaPa.

Chạy từ gốc repo trong môi trường có dependencies và FFmpeg/ffprobe:

```powershell
$r = "work/replay-g03-$([guid]::NewGuid().ToString('N'))"
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out "$r/before"
python -m dms_lab check --input "$r/before" --out "$r/reports-before"
python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out "$r/after"
python -m dms_lab check --input "$r/after" --out "$r/reports-after"
python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out "$r/overlap"
python -m dms_lab compare --ref "$r/after" --pred "$r/overlap" --intersect --out "$r/agreement.json"
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out "$r/qc_summary.json"
```

Đầu ra QC tái lập before=Rework (batch), after=Release trên mẫu đã kiểm. Không chạy form-template đè lên phiếu đã điền. Artifact manifest ghi SHA của các tệp. Bộ bài nộp đã được commit trên nhánh `feat/tv-b-c2-pipeline`; các nhánh TV-A, TV-D và TV-C đã merge tại `3583292`. Repo chính thức: [fork public của nhóm](https://github.com/trahoangdev/K5-L2-Track2-DAY21-P3riod-DMS). [Nhánh TV-B](https://github.com/trahoangdev/K5-L2-Track2-DAY21-P3riod-DMS/tree/feat/tv-b-c2-pipeline) đã được push lên GitHub và xác minh SHA trên remote; bằng chứng trạng thái nằm trong `qc/input_validation.json`. Tag `day21-submission` và nộp link LMS là các bước nộp chính thức còn lại.

## Đóng góp

| Thành viên | Đóng góp |
|---|---|
| TV-A — Quốc Anh | Gán c1, cung cấp before/after; phụ trách báo cáo theo phân công. |
| TV-B — Hoàng Trọng Trà | Chuẩn bị môi trường/g03, gán c2 và 4 ảnh, gom/kiểm ZIP, normalize/check/compare, tích hợp và tái lập; sửa và xuất c3 bổ sung theo --apply; QC bổ sung được Codex thực hiện theo yêu cầu của Trà và ghi rõ nguồn. |
| TV-C — Long | Gán/sửa c3 và 4 ảnh, cung cấp ZIP, YAML/phiếu QC c3; bổ sung moitrong và group. |
| TV-D — Chung | Gán độc lập c1-r2, phân xử 8 flag lịch sử, kiểm trực quan biên mắt c3 và chốt log gốc. |

## Kiểm tra cuối

Preflight offline: 24 checks, 0 FAIL, 0 WARN. Pytest: 84 passed, 1 skipped (live CVAT). Demo offline PASS, chỉ chứng minh pipeline fixture. Before không đổi SHA; c1/c2 và overlap không đổi nhãn; agreement không đổi. C3 đã có round-trip thật qua CVAT, không gọi demo offline là kiểm thử live.

qc/evidence/final-c3 giữ bằng chứng lịch sử của lần sửa event trước khi nhận review log chốt; các trạng thái cũ trong verification lịch sử không phải trạng thái hiện hành. Log hiện hành ở qc/review_log.csv và kết quả chốt ở qc/input_validation.json. Ảnh preview kiểm trực quan chỉ ở thư mục làm việc local, không có trong submission.
