# 05 — Roadmap, Milestone và Backlog

## 1. Ước lượng tổng thể

Ước lượng định hướng: 24–30 tuần cho nhóm 2–4 người, có sẵn phần lớn asset GLB cơ bản. Với một người làm toàn bộ, lịch có thể dài hơn đáng kể. Các giai đoạn có thể chồng lấn; thời gian chỉ chốt sau audit repo và benchmark.

## 2. Milestone

| Mốc | Thời lượng | Kết quả |
|---|---:|---|
| M0 — Discovery | 1–2 tuần | Audit repo, asset, engine, thiết bị tham chiếu |
| M1 — 3D foundation | 2–3 tuần | Scene, camera, GLB loading, input prototype |
| M2 — Sniper core | 3–4 tuần | Scope, zoom, fire, reload, hit feedback |
| M3 — Encounter | 2–3 tuần | Map slice, enemy AI, mission objective |
| M4 — Vertical slice | 2–3 tuần | 1 mission end-to-end, result và save |
| M5 — Narrative & quests | 2 tuần | Campaign/chapter, briefing, Intel, side quest |
| M6 — Progression & economy | 3–4 tuần | XP, level, coin, shop, inventory, upgrade |
| M7 — Content & UX | 3 tuần | Nội dung campaign, UI và polish |
| M8 — QA & release | 4–5 tuần | Optimization, regression, release candidate |

## 3. Thứ tự phụ thuộc

1. Repo audit và engine decision.
2. Asset audit và runtime loader.
3. Input/camera trước scope và shooting.
4. Shooting event trước hit feedback và AI response.
5. Mission event/objective trước reward.
6. Reward service trước XP/coin grant.
7. Wallet + inventory trước shop purchase.
8. Campaign/quest prerequisites trước unlock.
9. Save schema trước progression release.
10. Vertical slice trước mở rộng content.

Không phát triển shop UI trước khi có item catalog, wallet, inventory và purchase validation.

## 4. Backlog theo Epic

### EPIC A — Repository & production foundation
- A1: kiểm kê repo, build/test/lint.
- A2: lập asset manifest GLB và license.
- A3: chọn engine/platform sau benchmark.
- A4: thiết lập branch, CI và quy tắc commit.
- A5: xác định Android minimum/reference device.

**Acceptance:** build sạch trên môi trường dự án; có báo cáo asset và quyết định engine được ghi lại.

### EPIC B — 3D runtime & asset pipeline
- B1: scene lifecycle.
- B2: camera controller.
- B3: GLB loader và progress/error.
- B4: cache, dedupe và dispose.
- B5: lighting/material baseline.
- B6: performance telemetry nội bộ.

**Acceptance:** tải một map slice, chuyển scene và giải phóng asset không rò rỉ rõ rệt; có benchmark trên thiết bị tham chiếu.

### EPIC C — Sniper gameplay
- C1: touch look và sensitivity.
- C2: aim/scope state.
- C3: zoom/FOV.
- C4: weapon config và fire/reload.
- C5: hit detection và obstruction.
- C6: recoil, audio và hit feedback.
- C7: input settings.

**Acceptance:** người chơi có thể ngắm, bắn, reload và nhận phản hồi nhất quán; UI touch không xung đột camera gesture.

### EPIC D — Environment & AI
- D1: map boundaries và spawn points.
- D2: patrol routes.
- D3: AI state machine.
- D4: perception/line-of-sight.
- D5: alert/search behavior.
- D6: AI update throttling.

**Acceptance:** encounter có thể reset/replay; AI state không bị kẹt; hiệu năng đạt budget đã chọn.

### EPIC E — Mission & quest
- E1: mission schema/validator.
- E2: mission lifecycle.
- E3: objective evaluator.
- E4: fail conditions/timer.
- E5: quest schema/prerequisite.
- E6: quest tracker và event idempotency.
- E7: mission result và reward claim.

**Acceptance:** 3 mission và ít nhất 3 side quest chạy bằng data; replay không cấp trùng reward.

### EPIC F — Story & campaign
- F1: campaign/chapter data.
- F2: briefing/debriefing.
- F3: dialogue presentation.
- F4: Intel collection/database.
- F5: narrative unlock rules.

**Acceptance:** tiến trình chapter được lưu; Intel mở đúng hồ sơ/nội dung; người chơi hiểu mục tiêu mà không cần cutscene bắt buộc.

### EPIC G — Progression & economy
- G1: player profile.
- G2: XP/level curve.
- G3: wallet/transaction ledger.
- G4: reward service/idempotency.
- G5: item catalog.
- G6: inventory ownership/stack.
- G7: shop purchase validation.
- G8: loadout/equip.
- G9: upgrade system.
- G10: unlock service.

**Acceptance:** mua, nhận thưởng, lên level, mở khóa và load save không tạo số dư âm hoặc item/reward trùng.

### EPIC H — UI/UX
- H1: main menu/campaign hub.
- H2: profile/level/XP/coin.
- H3: briefing/quest list.
- H4: HUD/touch controls.
- H5: shop/inventory/loadout.
- H6: result screen.
- H7: settings/accessibility.

**Acceptance:** các thao tác chính dùng được trên màn hình mục tiêu, có loading/empty/error/locked states.

### EPIC I — QA, optimization & release
- I1: device matrix.
- I2: performance profiling.
- I3: memory/load testing.
- I4: save migration/recovery tests.
- I5: gameplay regression.
- I6: release build and smoke test.

**Acceptance:** không còn blocker/crash nghiêm trọng; đạt performance budget đã thống nhất; có quy trình rollback/release.

## 5. Sprint đầu tiên sau audit

Sprint 1 không bắt đầu bằng việc viết hệ thống story/shop. Nó tập trung vào:
- xác nhận repo có thể build.
- kiểm tra engine và dependency.
- kiểm kê GLB.
- xác định thiết bị tham chiếu.
- tạo một scene thử nghiệm với một GLB đại diện.
- đo thời gian tải, bộ nhớ và frame time.
- ghi quyết định kiến trúc.

Sprint 1 kết thúc bằng một quyết định có bằng chứng về việc tiếp tục engine hiện tại hay cần thay đổi.

## 6. Definition of Ready

Task chỉ sẵn sàng khi có:
- mục tiêu người chơi/kỹ thuật rõ ràng.
- phụ thuộc đã xác định.
- dữ liệu/asset cần thiết.
- tiêu chí nghiệm thu kiểm thử được.
- phạm vi không bao gồm.
- thiết kế lỗi/loading/empty state nếu có UI.

## 7. Definition of Done

Task hoàn thành khi:
- code/config được review.
- test liên quan chạy đạt.
- không phá build/lint hiện tại.
- hoạt động trên thiết bị mục tiêu khi có liên quan.
- xử lý loading/error/cleanup.
- tài liệu và schema được cập nhật.
- có commit nhỏ, mô tả đúng thay đổi.

## 8. Quản lý rủi ro và thay đổi

Rủi ro cao: GLB quá nặng, engine không phù hợp nền tảng, touch UX khó, AI tốn CPU, save migration lỗi, economy bị farm. Mỗi rủi ro phải có owner, tín hiệu phát hiện và phương án giảm thiểu trong backlog thực tế.

Mọi thay đổi phạm vi lớn cần đánh giá tác động đến timeline, asset, performance và save compatibility.
