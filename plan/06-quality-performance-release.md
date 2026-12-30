# 06 — Chất lượng, hiệu năng Mobile, QA và phát hành

## 1. Thiết bị tham chiếu

Trước khi chốt performance target, chọn:
- Android minimum device (cấu hình thấp nhất được hỗ trợ).
- Android reference device (thiết bị tầm trung đại diện).
- Android high device.
- iOS device nếu nằm trong phạm vi phát hành.

Ghi rõ model, OS, RAM, GPU và độ phân giải. Không dùng kết quả desktop để đại diện cho mobile.

## 2. Performance budget ban đầu

Các mục tiêu sau là giả thuyết để benchmark, không phải bảo đảm cho mọi thiết bị:

| Chỉ số | Mục tiêu ban đầu |
|---|---|
| Reference device | 45–60 FPS trong gameplay thông thường |
| Minimum device | 30 FPS ổn định là mục tiêu tối thiểu |
| 60 FPS frame budget | 16,7 ms |
| 30 FPS frame budget | 33,3 ms |
| Loading | Có progress, timeout/error và retry phù hợp |
| Memory | Không tăng liên tục qua nhiều lần vào/ra mission |
| Thermal | Không tụt hiệu năng nghiêm trọng trong phiên chơi dài |

Đo median, p95 và spike; không chỉ ghi FPS trung bình.

## 3. Rendering optimization

- Frustum culling và visibility management.
- LOD cho environment, props và character phù hợp.
- Instancing cho foliage/props lặp.
- Giảm draw calls/material variants.
- Texture compression KTX2/Basis khi tương thích.
- Geometry compression Meshopt/Draco theo benchmark.
- Shadow distance/resolution có quality tier.
- Giới hạn post-processing, particles và transparency overdraw.
- Dynamic resolution nếu engine hỗ trợ.
- Tách asset high/medium/low khi cần.

Không tối ưu chỉ theo dung lượng file. Phải đo GPU time, texture memory, shader compile và hitch khi tải.

## 4. Asset/loading tests

- GLB thiếu file hoặc sai path.
- Decoder không tải được.
- Texture/material lỗi.
- Animation clip thiếu hoặc sai tên.
- Asset tải đồng thời bị duplicate.
- Chuyển mission và dispose tài nguyên.
- App background trong lúc tải.
- Mạng không có (nếu asset remote; ưu tiên bundle/local trong MVP).

## 5. Gameplay QA

Kiểm thử:
- touch look, multi-touch và pointer cancel.
- scope enter/exit và zoom sensitivity.
- fire/reload state.
- bắn vào mục tiêu, vật cản và miss.
- hitbox/animation sync.
- AI patrol, alert, search và reset.
- mission complete/fail/replay.
- side quest progress và claim.
- pause/resume, app background/foreground.

## 6. Economy và progression QA

- XP đạt ngưỡng level và XP dư.
- Level cap.
- Reward cấp một lần.
- Replay reward.
- Coin không âm.
- Purchase không trừ tiền hai lần.
- Item không được cấp hai lần ngoài quy tắc stack.
- Prerequisite level/mission.
- Equip/unequip và slot compatibility.
- Upgrade giới hạn cấp.
- Save/load giữa giao dịch.
- Migration từ save schema cũ.

## 7. Save integrity

Tạo test cho:
- save hợp lệ.
- save bị cắt giữa lúc ghi.
- JSON/schema sai.
- thiếu field mới.
- version cũ.
- storage quota hết.
- người chơi thoát app trong lúc nhận reward.
- restore backup.

Không tự động reset save khi parse lỗi. Cần báo lỗi, giữ bản backup và có quy trình phục hồi phù hợp.

## 8. UI/UX và khả năng tiếp cận

- Nút cảm ứng có vùng chạm đủ lớn.
- HUD không che mục tiêu hoặc vùng tương tác.
- Có tùy chỉnh sensitivity.
- Có tùy chỉnh âm lượng và đồ họa.
- Text dễ đọc trên màn hình nhỏ.
- Có trạng thái loading, locked, empty, error và confirmation.
- Không phụ thuộc chỉ vào màu để truyền trạng thái.
- Kiểm tra safe area/notch và các tỷ lệ màn hình.

## 9. Release gates

### Internal build
- Build cài được trên thiết bị.
- Smoke test menu → mission → result → save.
- Không có blocker crash.

### Closed test
- Có telemetry lỗi/performance tối thiểu, tôn trọng quyền riêng tư.
- Thu thập phản hồi về điều khiển, độ khó, economy và narrative.
- Có quy trình reset test save khi cần.

### Release candidate
- Regression pass.
- Save migration pass.
- Performance pass trên device matrix.
- Asset license và store metadata được kiểm tra.
- Có version/build number và rollback plan.

## 10. Chỉ số sau phát hành

Theo dõi ở mức tổng hợp, tránh thu thập dữ liệu cá nhân không cần thiết:
- crash-free sessions.
- loading failure rate.
- p50/p95 frame time theo thiết bị.
- mission completion/drop-off.
- quest completion.
- level progression.
- coin earned/spent.
- purchase failure (in-game coin).
- save/load failure.

Nếu bổ sung analytics hoặc backend, cần thông báo minh bạch và chỉ thu thập dữ liệu cần thiết.
