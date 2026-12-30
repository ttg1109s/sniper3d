# SPIPER3D — Kế hoạch phát triển

> Tài liệu kế hoạch sản phẩm và kỹ thuật. Đây là baseline đề xuất, không phải mô tả trạng thái code đã triển khai.

## Mục tiêu

Phát triển game bắn tỉa 3D theo chiến dịch, ưu tiên trải nghiệm mobile, sử dụng asset GLB, có cốt truyện, nhiệm vụ chính/phụ, AI, level, XP, coin, shop, inventory và nâng cấp vũ khí.

## Tài liệu

| Tệp | Nội dung |
|---|---|
| [01-product-vision.md](./01-product-vision.md) | Tầm nhìn, đối tượng, phạm vi và nguyên tắc sản phẩm |
| [02-gameplay-and-content.md](./02-gameplay-and-content.md) | Vòng lặp gameplay, story, campaign, mission, quest, nhân vật và nội dung |
| [03-progression-and-economy.md](./03-progression-and-economy.md) | Level, XP, coin, shop, inventory, loadout, nâng cấp và cân bằng |
| [04-technical-architecture.md](./04-technical-architecture.md) | Kiến trúc, module, dữ liệu, GLB pipeline, lưu trữ và bảo mật |
| [05-roadmap-and-backlog.md](./05-roadmap-and-backlog.md) | Milestone, sprint, thứ tự phụ thuộc và tiêu chí nghiệm thu |
| [06-quality-performance-release.md](./06-quality-performance-release.md) | Hiệu năng mobile, QA, thiết bị mục tiêu và phát hành |
| [07-repository-audit.md](./07-repository-audit.md) | Kết quả audit repository và các điều kiện còn thiếu để bắt đầu phát triển |
| [08-web-platform-decision.md](./08-web-platform-decision.md) | Quyết định game chạy trên trình duyệt, stack prototype và kiến trúc web |

## Trạng thái và giả định

- Repository mục tiêu: `ttg1109s/sniper3d`.
- Chưa có kết quả audit mã nguồn, framework, cấu trúc thư mục hoặc asset GLB trong thời điểm viết kế hoạch.
- Engine phải được chọn sau khi kiểm tra repository và yêu cầu phát hành. Không mặc định chuyển đổi framework.
- Ưu tiên bản đầu offline-first; thiết kế ranh giới dịch vụ để có thể bổ sung cloud save/backend sau này.
- Các con số về thời gian, XP, coin, giá vật phẩm và hiệu năng trong tài liệu là giả định ban đầu cần kiểm thử, không phải cam kết.

## Cách sử dụng

1. Audit repo và lập danh mục asset trước khi sửa kiến trúc.
2. Chốt nền tảng, engine, thiết bị tham chiếu và phạm vi MVP.
3. Chuyển backlog thành GitHub Issues theo milestone.
4. Mỗi tính năng phải có tiêu chí nghiệm thu và kiểm thử trên thiết bị thật.
5. Cập nhật tài liệu khi quyết định sản phẩm hoặc kỹ thuật thay đổi.

## Nguyên tắc không thỏa hiệp

- Không xây hệ thống shop trước khi có inventory, wallet và giao dịch đáng tin cậy.
- Không để UI tự cộng/trừ coin hoặc tự mở khóa nội dung.
- Không hard-code logic từng nhiệm vụ vào gameplay; dùng cấu hình dữ liệu có schema.
- Không tải toàn bộ GLB cùng lúc; tải theo màn chơi và giải phóng tài nguyên đúng vòng đời.
- Không coi FPS desktop là bằng chứng hiệu năng mobile.
