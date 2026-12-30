# 01 — Tầm nhìn sản phẩm và phạm vi

## 1. Định vị

**SPIPER3D** là game Tactical Sniper Shooter 3D theo chiến dịch, có cốt truyện xuyên suốt, nhiệm vụ chính/phụ và vòng lặp phát triển người chơi kiểu RPG. Trải nghiệm ngắm bắn là trọng tâm; story, economy và progression tạo động lực dài hạn.

### Trụ cột sản phẩm
1. **Precision shooting:** điều khiển ngắm trên cảm ứng chính xác, phản hồi bắn rõ ràng.
2. **Tactical observation:** đọc tình huống trong bản đồ, nhận diện mục tiêu và điều kiện nhiệm vụ.
3. **Reactive AI:** NPC có tuần tra, nghi ngờ, báo động, tìm kiếm và phản ứng theo ngữ cảnh.
4. **Narrative campaign:** chiến dịch có chương, nhân vật, hội thoại, Intel và các nhiệm vụ liên kết.
5. **Meaningful progression:** XP, level, coin, shop, inventory, loadout, nâng cấp và quest phụ.
6. **Mobile performance:** tải nhanh, điều khiển phù hợp màn hình cảm ứng, hiệu năng ổn định trên thiết bị tham chiếu.

## 2. Đối tượng và nền tảng

- Thiết bị ưu tiên: điện thoại Android tầm trung làm baseline ban đầu; xác nhận lại sau khi chọn engine.
- Hướng mở rộng: iOS hoặc web tùy kiến trúc repo và mục tiêu phân phối.
- Chế độ ban đầu: offline-first, không yêu cầu tài khoản để chơi campaign.
- Online, cloud save, leaderboard và giao dịch tiền thật nằm ngoài MVP.

## 3. Trải nghiệm cốt lõi

Người chơi đọc briefing → chọn loadout → triển khai nhiệm vụ → quan sát và thực hiện mục tiêu → hoàn thành nhiệm vụ/quest → nhận XP và coin → lên level hoặc mua/nâng cấp trang bị → mở khóa nội dung tiếp theo.

Mỗi nhiệm vụ cần có mục tiêu chính rõ ràng, quest phụ có giá trị, điều kiện thất bại và kết quả được lưu.

## 4. Phạm vi MVP

MVP phải chứng minh được vòng lặp từ menu đến gameplay và quay lại progression:

- 1 bản đồ 3D có thể tái sử dụng cho 3 biến thể nhiệm vụ.
- 1 nhân vật người chơi, 2 vũ khí có khác biệt gameplay.
- 3–5 NPC địch trong encounter thử nghiệm.
- Camera first-person, touch look, scope/zoom, fire, reload và hit feedback.
- AI tuần tra và phản ứng cơ bản.
- Mission objectives, ít nhất 3 nhiệm vụ chính và 3 quest phụ.
- Story briefing ngắn, một chuỗi Intel và kết quả nhiệm vụ.
- Player profile, XP, level, coin wallet, shop, inventory, loadout.
- Lưu và tải tiến trình offline.
- Settings cơ bản và đo hiệu năng trên thiết bị thật.

Không đưa multiplayer, live operations, quảng cáo, gacha, PvP hoặc thanh toán thật vào MVP.

## 5. Mục tiêu bản nội dung 1.0

Mục tiêu định hướng sau khi MVP được xác nhận:

- 3 môi trường chủ đề, có thể chia sẻ asset và biến thể.
- 12–15 nhiệm vụ chính.
- 20–30 quest phụ.
- 30–50 level, với tốc độ XP được cân bằng qua playtest.
- 6–10 vũ khí; số lượng thực tế phụ thuộc asset và chất lượng khác biệt.
- Shop gồm vũ khí, phụ kiện, vật phẩm hỗ trợ và cosmetic.
- Intel database, achievement và phần thưởng chương.

Đây là mục tiêu nội dung, không phải cam kết tiến độ.

## 6. Nguyên tắc thiết kế

- Gameplay trước số lượng nội dung: hoàn thiện một vertical slice trước khi nhân rộng.
- Data-driven: story, mission, quest, weapon, level và shop được cấu hình bằng dữ liệu có schema.
- Single source of truth: Economy/Inventory/Progression service sở hữu dữ liệu; UI chỉ hiển thị và gửi yêu cầu.
- Offline-first nhưng có ranh giới để thay backend.
- Không phá repo hiện hữu trước khi audit framework, build, assets và cấu trúc.
- Ưu tiên trải nghiệm công bằng: không ép grind, không bán sức mạnh không cân bằng.

## 7. Giả định cần xác nhận

- Engine và nền tảng phát hành.
- Thiết bị Android tối thiểu và thiết bị tham chiếu.
- Góc nhìn chính thức (đề xuất first-person).
- Quy mô bản đồ (đề xuất bán mở theo nhiệm vụ).
- Số lượng và giấy phép sử dụng asset GLB.
- Quy mô đội phát triển và thời gian thực tế.
