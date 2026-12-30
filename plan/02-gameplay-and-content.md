# 02 — Gameplay, Story, Campaign và Quest

## 1. Core gameplay loop

1. **Campaign hub:** xem chương, nhiệm vụ đã mở, Intel và tiến trình.
2. **Briefing:** nhận bối cảnh, mục tiêu chính, điều kiện phụ và phần thưởng.
3. **Loadout:** chọn vũ khí/phụ kiện đang sở hữu.
4. **Deployment:** tải đúng bản đồ và asset cần thiết.
5. **Observe:** quan sát môi trường, xác định mục tiêu và mối đe dọa.
6. **Engage:** thực hiện mục tiêu bằng hệ thống bắn tỉa.
7. **Resolve:** kiểm tra điều kiện thắng/thua, mục tiêu phụ và thời gian.
8. **Results:** hiển thị xếp hạng, XP, coin, Intel và vật phẩm.
9. **Progression:** cập nhật level, shop, inventory và nội dung mở khóa.

## 2. Story bible — Shadow Protocol (tên làm việc)

Người chơi là thành viên của một đơn vị tác chiến đặc biệt được giao điều tra một mạng lưới vũ trang bí mật. Một chiến dịch thất bại để lại manh mối về các tuyến liên lạc, tài chính và chỉ huy. Qua từng khu vực, người chơi thu thập Intel, gặp các nhân vật liên quan và khám phá sự thật đứng sau tổ chức.

Đây là tiền đề hư cấu để phát triển; cần biên tập narrative trước khi sản xuất cutscene/voice.

### Cấu trúc chương đề xuất

| Chương | Chủ đề | Vai trò trong truyện |
|---|---|---|
| 1. First Contact | Tiền đồn rừng | Giới thiệu nhân vật, điều khiển và mối đe dọa |
| 2. Broken Signal | Trạm liên lạc | Thu thập Intel, mở rộng mạng lưới |
| 3. Desert Shadow | Khu vực sa mạc | Truy dấu đầu mối hậu cần |
| 4. Cold Frontier | Căn cứ vùng núi | Tiếp cận tầng chỉ huy |
| 5. Black Protocol | Trung tâm điều phối | Hé lộ âm mưu |
| 6. Final Reckoning | Chiến dịch cuối | Kết thúc tuyến truyện chính |

Mỗi chương có 4–6 nhiệm vụ ở mục tiêu 1.0. MVP chỉ cần một chương ngắn và 3 nhiệm vụ.

### Thành phần narrative

- Campaign: thứ tự chương và điều kiện mở.
- Chapter: tên, mô tả, artwork, nhiệm vụ.
- Mission briefing/debriefing: văn bản trước và sau nhiệm vụ.
- Character: hồ sơ, phe phái, vai trò và trạng thái.
- Dialogue: node hội thoại, lựa chọn nếu có, điều kiện hiển thị.
- Intel: tài liệu/ghi âm hư cấu, nguồn thu thập và liên kết cốt truyện.
- Cutscene: tùy chọn; không phụ thuộc vào cutscene để hiểu mục tiêu chính.

## 3. Mission system

Mỗi mission có ID ổn định, chapter ID, map ID, briefing, difficulty, prerequisites, objectives, optional objectives, fail conditions, reward table và narrative outcome.

### Vòng đời mission

LOCKED → AVAILABLE → ACTIVE → COMPLETED

Nhánh thất bại: ACTIVE → FAILED. Mission có thể cho phép replay; replay phải có quy tắc rõ ràng về reward để tránh farm vô hạn.

### Loại objective

- eliminate_target: hoàn thành mục tiêu gameplay được chỉ định.
- recon: quan sát/đánh dấu đối tượng hoặc địa điểm trong game.
- collect_intel: thu thập một vật phẩm Intel.
- protect_asset: bảo vệ NPC/tài sản trong encounter.
- survive: sống sót đến điều kiện kết thúc.
- reach_extraction: đến điểm kết thúc.
- timed: hoàn thành một nhóm điều kiện trong thời gian quy định.
- challenge: hoàn thành điều kiện xếp hạng/độ chính xác.

Objective phải được cập nhật qua event có ID duy nhất để tránh cộng tiến độ hai lần. Điều kiện chính quyết định hoàn thành mission; objective phụ chỉ ảnh hưởng phần thưởng/xếp hạng, trừ khi thiết kế nói rõ khác.

## 4. Side quest

Side quest tạo lý do khám phá lại bản đồ, bổ sung narrative và cung cấp XP/coin/Intel. Không nên biến tất cả quest thành yêu cầu tiêu diệt.

### Nhóm quest

| Loại | Ví dụ | Phần thưởng phù hợp |
|---|---|---|
| Recon | Xác định các điểm quan sát | XP, Intel |
| Collection | Thu thập hồ sơ thất lạc | Coin, hồ sơ |
| Challenge | Hoàn thành thử thách độ chính xác | XP, coin, cosmetic |
| Support | Hoàn thành mục tiêu bảo vệ | Coin, vật phẩm |
| Story branch | Tìm bằng chứng ẩn | Intel, mở hồ sơ/nhiệm vụ |
| Chapter completion | Hoàn tất toàn bộ quest trong chương | Thưởng chương |

### Trạng thái quest

LOCKED, AVAILABLE, ACTIVE, COMPLETED, FAILED.

Quest cần hỗ trợ prerequisite, thời hạn (nếu có), số lần lặp, objective counter, reward claim state và lịch sử. Mặc định quest campaign không lặp vô hạn. Daily/repeatable quest để ngoài MVP.

### Quy tắc quest

- Một gameplay event có thể tiến triển nhiều quest hợp lệ.
- Event phải có unique event ID hoặc cơ chế idempotency.
- Quest không được tự trao thưởng lặp lại khi tải save hoặc mở lại màn hình.
- Quest phụ không được chặn campaign chính trừ khi đó là yêu cầu narrative có chủ ý.
- Quest có thể mở Intel hoặc nhánh story; phần thưởng phải thể hiện rõ trước khi nhận.

## 5. AI và encounter

Enemy AI dùng state machine tối thiểu:

IDLE, PATROL, SUSPICIOUS, ALERT, SEARCH, COMBAT, RETURN.

Các hệ thống hỗ trợ: patrol route, perception, line-of-sight, alert propagation, navigation, animation state và AI update throttling. Phạm vi hành vi phải phù hợp với thiết kế màn chơi; không cần mô phỏng AI phức tạp cho NPC ngoài khu vực tương tác.

## 6. Kết quả nhiệm vụ

Mission result cần thể hiện:
- Main objective status.
- Side objective completion.
- Thời gian hoàn thành (nếu dùng).
- Xếp hạng/medal và tiêu chí tính điểm.
- XP và coin nhận được, tách theo nguồn.
- Intel/đồ sưu tầm mới.
- Mở khóa mới.
- Nút replay, tiếp tục hoặc về campaign hub.

Công thức xếp hạng cần minh bạch, tránh khuyến khích hành vi trái với mục tiêu nhiệm vụ. Không để điểm số thay thế điều kiện thắng chính.

## 7. Nội dung mẫu cho MVP

### Mission 01 — First Contact
Giới thiệu briefing, scope, zoom, bắn, reload và kết thúc nhiệm vụ. Có một quest phụ thu thập Intel.

### Mission 02 — Lost Transmission
Tập trung vào recon/collection. Quest phụ tìm các mảnh dữ liệu để mở hồ sơ nhân vật.

### Mission 03 — Extraction Window
Encounter có nhiều trạng thái AI và điều kiện extraction. Quest phụ là thử thách hoàn thành bổ sung.

Các tên và cốt truyện là nội dung làm việc, có thể thay đổi khi viết narrative hoàn chỉnh.
