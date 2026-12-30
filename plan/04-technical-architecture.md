# 04 — Kiến trúc kỹ thuật và Asset Pipeline

## 1. Trạng thái kỹ thuật

Chưa có audit xác nhận framework, engine, package manager, cấu trúc source hoặc asset trong repository. Vì vậy tài liệu này mô tả ranh giới kiến trúc mục tiêu, không yêu cầu viết lại repo.

### Quyết định engine

Chọn engine sau khi:
1. Đọc manifest/package files và build scripts.
2. Xác định nền tảng hiện tại (web, Unity, Godot hoặc khác).
3. Kiểm tra GLB, animation, materials, texture và license.
4. Tạo benchmark trên thiết bị Android tham chiếu.
5. So sánh chi phí chuyển đổi với khả năng tiếp tục dùng code hiện tại.

Nếu repo là web React/TypeScript, Three.js + React Three Fiber là phương án phù hợp để đánh giá. Nếu mục tiêu là native 3D nặng, benchmark Unity/Godot trước khi quyết định. Không chọn engine chỉ dựa vào định dạng GLB.

## 2. Ranh giới module

- **Presentation:** menu, HUD, campaign, shop, profile, quest UI.
- **Application/gameplay orchestration:** mission flow, command handling, game state.
- **Domain systems:** player, weapon, enemy, mission, quest, story, progression, economy, inventory.
- **Runtime/engine adapter:** renderer, scene, camera, physics, animation, asset loading, input.
- **Infrastructure:** save storage, audio, telemetry local, config, platform adapter.

Domain systems không nên import component UI. UI gửi command và subscribe state/event.

## 3. Module mục tiêu

- Core: Game lifecycle, Event Bus, state machine, clock, config.
- Engine: renderer, scene, camera, physics adapter, animation, asset manager.
- Input: touch zones, pointer capture, sensitivity, remapping, pause/focus handling.
- Player: camera controller, sniper controller, movement nếu game yêu cầu.
- Weapon: weapon config, firing, reload, recoil, scope, hit detection.
- AI: perception, patrol, state machine, navigation, update throttling.
- Mission: loader, objective evaluator, lifecycle, result.
- Story: campaign, chapter, dialogue, narrative, Intel.
- Quest: availability, tracker, objective, completion, reward claim.
- Progression: profile, XP, level, unlock, achievement.
- Economy: wallet, ledger, reward grants, purchase validation.
- Inventory: ownership, stack, equipment, loadout, upgrades.
- UI: screens, HUD, view models.
- Persistence: versioned save, migration, backup/recovery.

## 4. Event contract

Event Bus dùng event có tên, payload có schema và event ID. Ví dụ:
- mission.started
- objective.progressed
- mission.completed
- mission.failed
- quest.completed
- reward.granted
- wallet.transaction.created
- player.xp.changed
- player.level.up
- unlock.granted
- inventory.item.acquired
- shop.purchase.completed

Event nên mô tả sự kiện đã xảy ra; command mô tả yêu cầu. Không dùng event để thay thế validation. Reward/Economy service phải xử lý idempotency.

## 5. Data-driven content

Mission, quest, story, weapon, shop item và level curve nên nằm trong data files có schema/version. Validate khi build hoặc load:
- ID không trùng.
- tham chiếu asset/config tồn tại.
- prerequisite không tạo vòng lặp.
- reward hợp lệ.
- objective type được hỗ trợ.
- item price không âm.
- level requirement hợp lệ.

Không để nội dung cấu hình thực thi code tùy ý.

## 6. GLB asset pipeline

### Inventory và audit
Lập asset manifest: path, category, file size, mesh count, vertex/triangle count, material count, texture dimensions/format, skeleton, animation clips, bounding box, scale, license/source.

### Chuẩn hóa
- Quy ước đơn vị, trục up, scale và pivot.
- Đặt tên node/material/animation nhất quán.
- Kiểm tra normals, UV, tangents và transparency.
- Kiểm tra skeleton/retargeting.
- Kiểm tra texture color space và material compatibility.

### Tối ưu
- Meshopt hoặc Draco tùy pipeline/decoder và kết quả benchmark.
- KTX2/Basis cho texture khi renderer hỗ trợ.
- LOD cho mesh quan trọng và đối tượng xa.
- Atlas/material consolidation khi có lợi.
- Giảm texture resolution theo khoảng cách và tầm quan trọng.
- Giới hạn shadow caster và draw calls.
- Không tạo LOD tự động nếu silhouette/animation bị hỏng.

### Runtime
Asset Manager cần:
- manifest và dependency graph.
- loading progress và error state.
- cache theo asset ID.
- deduplicate request.
- load theo scene/mission.
- reference counting hoặc ownership rõ ràng.
- dispose geometry/material/texture khi không còn dùng.
- fallback asset cho lỗi tải.

Không tải toàn bộ campaign vào bộ nhớ lúc khởi động.

## 7. Mobile input và rendering

- Hỗ trợ landscape nếu thiết kế HUD xác nhận.
- Tách vùng vuốt camera khỏi nút bắn/ngắm/UI.
- Xử lý touch cancel, multi-touch, app background và mất focus.
- Có sensitivity và invert option.
- Dynamic resolution hoặc quality tiers nếu engine hỗ trợ.
- Frustum/occlusion culling phù hợp.
- Instancing cho vật thể lặp.
- Giới hạn realtime shadows, post-processing và particles.
- Profile CPU/GPU/frame time trên thiết bị thật.

## 8. Persistence và offline-first

Save data có schema version. Ghi save theo snapshot/journal phù hợp storage; không ghi giữa trạng thái giao dịch dở dang. Cần xử lý quota/storage unavailable, corrupted save, app bị đóng đột ngột và migration.

Các service dùng interface để có thể thay local storage bằng backend sau này. Không triển khai cloud sync trong MVP.

## 9. Bảo mật và tính toàn vẹn

Trong offline-only, client vẫn có thể bị sửa; chấp nhận giới hạn này cho bản đầu nhưng không coi save cục bộ là chống gian lận. Nếu có online economy, paid items hoặc leaderboard:
- server là nguồn dữ liệu chuẩn.
- server xác thực reward/purchase.
- transaction có idempotency.
- client không được tự quyết định giá hoặc cấp vật phẩm.
- có audit log và xử lý retry.

## 10. Kiểm soát thay đổi kiến trúc

Trước khi thêm dependency hoặc thay engine, ghi lại:
- vấn đề cần giải quyết.
- phương án được cân nhắc.
- tác động bundle/build/runtime.
- tác động asset pipeline.
- chi phí migration.
- cách rollback.

Ưu tiên thay đổi nhỏ, có thể kiểm chứng và không phá build hiện tại.
