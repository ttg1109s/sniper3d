# 03 — Progression, XP, Coin, Shop và Inventory

## 1. Nguyên tắc

Progression tạo mục tiêu dài hạn nhưng không được làm người chơi bị khóa khỏi trải nghiệm cốt lõi. Economy phải có nguồn thu, nơi tiêu, lịch sử giao dịch và quy tắc chống trao thưởng/mua lặp.

Các hệ thống phụ thuộc nhau theo luồng:

Mission/Quest result → Reward service → XP/Level và Wallet → Unlock service → Shop/Inventory → Loadout/Upgrade.

UI không được tự sửa số dư, level hoặc quyền sở hữu.

## 2. Player profile và level

Player profile gồm:
- player ID cục bộ (hoặc ID tài khoản khi có backend).
- display name/avatar nếu có.
- level, current XP, lifetime XP.
- coin balance (nguồn dữ liệu chuẩn nằm ở Wallet).
- campaign progress, achievement và thống kê.
- inventory/equipment references.

### XP sources

| Nguồn | XP thử nghiệm |
|---|---:|
| Hoàn thành mission chính | 300–500 |
| Quest phụ | 100–200 |
| Objective phụ | 50–150 |
| Intel collectible | 25–75 |
| Chapter completion | 300–600 |
| Achievement | 50–250 |

Các giá trị là điểm khởi tạo để playtest. Phải kiểm tra tốc độ lên level, thời lượng chơi và mức độ lặp nhiệm vụ trước khi chốt.

### Công thức XP

Công thức thử nghiệm: XP_required(L) = 300 + 120L + 30L², với L là level hiện tại. Không coi đây là cân bằng cuối cùng. Cần xác định rõ XP cần để đạt level kế tiếp, xử lý level cap, XP dư và migration khi thay công thức.

### Level unlock

Level có thể mở khóa:
- vũ khí hoặc phụ kiện trong catalog.
- mission/chapter nếu điều kiện narrative đã thỏa.
- loại quest hoặc thử thách.
- cosmetic và achievement.

Không nên để level một mình mở khóa mọi nội dung; một số vật phẩm cần mission prerequisite để gắn với story.

MVP: level 1–10/15. Mục tiêu 1.0: 30–50 level, sau khi cân bằng.

## 3. Coin wallet

Coin là tiền tệ mềm trong game, kiếm qua mission, quest, chapter, achievement và phần thưởng đã định nghĩa.

### Nguồn thu
- Mission completion reward.
- Side quest reward.
- Chapter completion.
- Achievement.
- One-time discovery reward.

### Nơi tiêu
- Mua vũ khí.
- Mua attachment.
- Mua supply tiêu hao (nếu gameplay cần).
- Mua cosmetic.
- Nâng cấp vũ khí.

### Transaction ledger

Mỗi giao dịch cần có:
- transaction ID duy nhất.
- loại: EARN, SPEND, REFUND, ADJUSTMENT.
- amount số nguyên dương; loại giao dịch quyết định cộng/trừ.
- source/reason ID (mission, quest, shop item).
- timestamp.
- idempotency key.
- balance sau giao dịch (hoặc có thể tái dựng từ ledger).

Không dùng số thực cho coin. Không cho phép balance âm. Giao dịch reward/purchase phải idempotent để retry không tạo coin hoặc vật phẩm trùng.

Offline-first: lưu transaction và state trong storage có version. Nếu bổ sung online/giá trị mua bằng tiền thật, server phải là nguồn xác thực; client không đáng tin cậy.

## 4. Shop catalog

Danh mục:
1. **Weapons:** vũ khí chính/phụ.
2. **Attachments:** scope, magazine, stock và phụ kiện hợp lệ trong game.
3. **Supplies:** vật phẩm hỗ trợ/tiêu hao nếu gameplay cần.
4. **Cosmetics:** skin, màu sắc, ngoại hình.

Mỗi catalog item có:
- item ID bất biến.
- category, display name, description.
- icon/preview asset reference.
- price và currency.
- required player level.
- prerequisite mission/chapter.
- ownership/equip rules.
- stats/config reference nếu ảnh hưởng gameplay.
- availability window (chỉ khi cần).

Shop chỉ hiển thị và gửi purchase command. Purchase service kiểm tra item tồn tại, còn bán, prerequisite, level, ownership, số dư; sau đó ghi giao dịch và cấp quyền sở hữu theo một thao tác logic nguyên tử.

### Luồng mua

SELECT → VALIDATE → CONFIRM → TRANSACTION → GRANT OWNERSHIP → REFRESH UI.

Nếu bước cấp item thất bại, không được trừ coin một cách không thể khôi phục. Cần transaction boundary hoặc cơ chế journal/recovery phù hợp với storage/engine.

## 5. Giá khởi tạo để playtest

| Item | Giá coin thử nghiệm |
|---|---:|
| Vũ khí starter | 0 |
| Vũ khí tier 2 | 3.000 |
| Vũ khí tier 3 | 7.500 |
| Scope attachment | 1.500 |
| Magazine upgrade | 1.200 |
| Stability upgrade | 2.000 |
| Cosmetic | 1.000–5.000 |

Đây không phải giá phát hành. Trước khi chốt cần mô phỏng thu nhập theo mission, chi phí unlock, số giờ chơi đến món tiếp theo và lựa chọn người chơi.

## 6. Inventory, Loadout và Upgrade

### Inventory
Lưu quyền sở hữu item, số lượng stack đối với consumable, trạng thái equipped và metadata cần thiết. Không lưu bản sao catalog trong inventory; inventory tham chiếu item ID.

### Loadout
Quản lý cấu hình trang bị đang dùng, slot hợp lệ, tương thích attachment và giới hạn loadout. Khi mission bắt đầu, tạo snapshot loadout để tránh thay đổi giữa phiên chơi.

### Upgrade
Upgrade có level, chi phí, prerequisite và hiệu ứng gameplay. Cần giới hạn cấp tối đa, hiển thị trước/sau và xác thực coin trước khi nâng cấp. Không để UI trực tiếp thay stats.

## 7. Reward service

Reward definition nên cấu hình theo mission/quest/achievement. Khi hoàn thành, tạo reward grant có ID duy nhất. Lưu trạng thái claim để tránh cấp lại khi người chơi replay hoặc tải lại.

Phân biệt:
- First-time completion reward.
- Replay reward (nếu cho phép).
- Optional objective reward.
- Chapter completion reward.

MVP nên giới hạn farm: nhiệm vụ đã hoàn thành lần đầu không nhận lại toàn bộ thưởng lần sau, hoặc dùng replay reward thấp hơn đã được cấu hình.

## 8. Unlock service

Unlock service đánh giá prerequisite từ:
- level.
- mission/chapter completion.
- Intel collected.
- quest completion.
- item ownership.

Unlock là kết quả có thể tái dựng từ tiến trình, nhưng nên có snapshot/cache nếu cần. Tránh lưu trạng thái mở khóa mâu thuẫn với dữ liệu nguồn.

## 9. Save schema và migration

Save data có schemaVersion, timestamp, player progression, wallet/ledger, inventory, campaign, quests, achievements và settings. Khi schema thay đổi:
- có migration tuần tự từ version cũ.
- validate dữ liệu trước khi load.
- có backup/rollback phù hợp.
- không reset coin/inventory do lỗi parse.
- test save cũ qua nhiều phiên bản.

## 10. Chỉ số cân bằng

Theo dõi trong playtest:
- XP per minute và số mission để lên level.
- coin earned/spent per chapter.
- thời gian để mua món mục tiêu.
- tỷ lệ người chơi có thể mua ít nhất một lựa chọn hợp lý.
- quest completion rate.
- tỷ lệ mission replay và farm.
- số lần người chơi thiếu coin sau khi hiểu rõ giá trị vật phẩm.

Mục tiêu là tạo lựa chọn có ý nghĩa, không tạo grind bắt buộc.
