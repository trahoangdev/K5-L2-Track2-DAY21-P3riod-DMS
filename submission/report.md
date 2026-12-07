# Báo cáo g03 — kiểm tra và tích hợp cuối

07/12/2026 (UTC+7), guideline dms-lab-v1.1, toolkit 1.1.0, CVAT local 2.74.1. **QC: before Rework (batch), after Release trên mẫu đã kiểm.**

## Phạm vi và kết quả

Bộ tích hợp có 6 ZIP before, 6 ZIP after, 2 ZIP overlap annotations-only; account metadata được làm sạch, không kèm media/credentials. Manifest chính nguyên byte từ gói g03. State và landmark c3 đã được lưu/xuất task-level mới, nhãn sau round-trip khớp bản sửa được rà trực quan. Tái lập cả ba stage với manifest gốc không cần assignments hoặc ID task của máy annotator.

Đã kiểm metadata của 1440 frame, xem trực quan **399 frame** bao phủ mọi run nhãn và biên chuyển, toàn bộ 12 ảnh và 18 cơ hội kiểm event cố định. Mẫu số riêng: 1429 visible frame (loại 11 outside), 600 expected point IDs (gồm thiếu), 18 đoạn event gồm positive/negative/unknown/pending. Không cộng mẫu số và không lấy số flags hoặc disagreement thay số lỗi.

| Chỉ số | Before | After mới từ CVAT |
|---|---:|---:|
| State / landmark points / exported events | 1440 / 592 / 6 | 1440 / 600 / 5 |
| Automatic blocker / error / review | 0 / 5 / 2 | 0 / 0 / 2 |
| Confirmed frame errors | 19/1429 | 0/1429 |
| Confirmed point errors | 135/600 | 0/600 |
| Confirmed event-opportunity errors | 2/18 | 0/18 |
| Quyết định QC | Rework (batch) | Release — checked sample |

Mỗi unit có căn cứ trong CSV dưới qc/. Đã đối chiếu lại YAML cũ của TV-C: SHA before khác baseline, số 52 điểm thiếu và 115 lỗi frame không áp dụng cho bộ này. Baseline thật thiếu 8 ID; event trước sửa là 125–141. Phiếu mới đủ 54/54 mục. Review log giữ nguyên 8 dòng Chung, thêm 6 mục thủ công có reviewer TV-B/Codex; tổng 14 dòng: **12 fixed, 2 false_positive, 0 confirmed/unresolved**. Không ký thay Chung cho phát hiện mới.

## Ca khó và cách xử lý

**Biên mắt c3.** Chung xem video gốc, xác minh f140–141 là half (~51% che mí, dưới ngưỡng closed 80%). Closed thật chỉ 125–139, 15 frame, không đạt >0,5 giây/ít nhất 16 frame. Giữ sửa của Long: mắt 140–141=half, event=false toàn 125–141. C1 closed18–33 đủ16f, closed71–85 chỉ15f và yawn126–154 chỉ29f nên không phải event; phone c2 99–128 đủ30f, cúi đầu206–230 không thấy điện thoại nên gaze=other.

**C3 occlusion và bên ảnh.** Tay che mắt trái theo ảnh ở174–192 nhưng nhãn cũ đảo trái/phải, thiếu lý do/review flag, đặt event=false khi mất quan sát. Đã sửa trên CVAT: eye_left=occluded, eye_right=open, review_reason=occlusion, can_review=true, eyes_closed_event=unknown. Kính râm228–254 dùng lý do occlusion; các đoạn khẩu trang giữ yawn_event=unknown.

**Landmark.** Long đã sửa group_id và bổ sung moitrong LaPa. Rà ảnh gốc phát hiện 104 ID lông mày/mắt của bốn ảnh c3 gán sang phía đối diện; nhiều điểm dưới vật che vẫn visible. Đã đưa tọa độ về đúng ID theo ảnh, giữ schema50 ID/7 cụm. Mắt mất căn cứ dưới tay/kính râm và mũi dưới/môi dưới khẩu trang dùng outside+lý do; phần sống mũi bị gọng che dùng occluded. Before có135 point lỗi duy nhất:104 side +23 visibility khác (đã trừ phần chồng) +8 thiếu; lỗi group bốn ảnh là systemic riêng. Đã sửa tiếp127 point lỗi còn trong bản Long gửi và kiểm từ export mới.

**Biên clip.** C1 466–479 và c3 472–479 giữ partial_end/pending. Hai flag duration Chung đã phân xử false_positive được giữ nguyên trong báo cáo/log; không xóa cảnh báo để tạo 0 flag.

## Đồng thuận, tái lập và giới hạn

C1 overlap: 0/480 frame khác trạng thái; event F1=1 trên1 event đủ điều kiện, mỗi bên loại1 pending; landmark143/150 trong tolerance, NME=0,00839367. Đây là agreement, không phải accuracy so với gold; 7 bất đồng không tự động là7 lỗi QC.

Không xem trực quan toàn1440 frame, không tra nhãn gốc LaPa hoặc gold ẩn. Vị trí/visibility được rà trên ảnh gốc theo guideline; nhãn outside hợp lý dưới vật che có thể vẫn bị tính sai vị trí khi chấm LaPa. Kết luận chỉ cho phạm vi đã kiểm, không cho sản phẩm/Euro NCAP. Các phát hiện bổ sung do Codex thực hiện cho TV-B theo yêu cầu Trà, được ghi rõ nguồn.

Đã chạy lại normalize/check/compare/qc từ đúng ZIP mới; đủ3 clip/12 ảnh/600 điểm, không normalization issue hoặc missing export. Bằng chứng CVAT round-trip ở qc/cvat_roundtrip.json; các lệnh tái lập, phiên bản và bảng đóng góp ở README. Preflight offline24 checks không lỗi/cảnh báo; pytest84 passed,1 skipped; demo offline PASS chỉ kiểm pipeline fixture. Baseline/raw được giữ nguyên trong lịch sử. Bộ bài nộp đã commit trên nhánh feat/tv-b-c2-pipeline, merge đủ các nhánh thành viên tại 3583292 và đã push lên fork public K5-L2-Track2-DAY21-P3riod-DMS; SHA trên remote đã được xác minh. Bộ nộp được chốt trên main với tag day21-submission; nhóm trưởng còn bước nộp link lên LMS.
