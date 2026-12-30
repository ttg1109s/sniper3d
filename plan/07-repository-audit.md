# 07 — Báo cáo audit repository (M0)

Ngày kiểm tra: 2026-12-30  
Repository: `ttg1109s/sniper3d`  
Nhánh mặc định: `main`

## 1. Kết luận

Repository hiện mới chứa tài liệu lập kế hoạch. Chưa có ứng dụng/game có thể build hoặc chạy. Chưa có căn cứ để xác nhận engine, framework, package manager, pipeline CI, thiết bị mục tiêu thực tế hay khả năng tương thích của asset GLB.

**Trạng thái M0: chưa đạt điều kiện bắt đầu phát triển gameplay.** Có thể bắt đầu công việc discovery/technical spike sau khi chốt nền tảng và nhận được mã nguồn/asset cần thiết.

## 2. Phạm vi đã kiểm tra

- Metadata repository qua GitHub API.
- Nội dung thư mục gốc.
- Git tree đệ quy của nhánh `main`.
- Đọc lại tài liệu kiến trúc, tầm nhìn sản phẩm và roadmap để đối chiếu.

## 3. Hiện trạng được xác minh

| Hạng mục | Kết quả |
|---|---|
| Repository | Public, `ttg1109s/sniper3d` |
| Default branch | `main` |
| Root | Chỉ có thư mục `plan/` |
| Tài liệu kế hoạch | 7 tệp Markdown |
| Source code | Chưa thấy |
| Engine/framework manifest | Chưa thấy |
| Build/test/lint scripts | Chưa thấy |
| CI workflow | Chưa thấy |
| Thư mục/tệp GLB | Chưa thấy |
| Asset license/attribution | Chưa thấy |
| Test/device benchmark | Chưa thấy |
| GitHub Issues đang mở | 0 tại thời điểm metadata được đọc |

Bảy tài liệu hiện có: README, product vision, gameplay/content, progression/economy, technical architecture, roadmap/backlog và quality/performance/release.

## 4. Những gì chưa thể kết luận

Do không có source và asset trong repository, audit này **không** thể kết luận:
- Dự án đang dùng Unity, Godot, Three.js hay engine khác.
- Các GLB có hợp lệ, đúng scale, có rig/animation hay vượt ngân sách bộ nhớ.
- Dự án build được trên Android/iOS.
- Mức FPS, thời gian tải scene, mức sử dụng RAM/GPU.
- Quyền sử dụng thương mại của asset.
- Quy mô thực tế của công việc chuyển đổi engine.

Không được coi các giả định trong tài liệu kế hoạch là kết quả kiểm thử.

## 5. Khuyến nghị kỹ thuật sơ bộ

Với game bắn tỉa 3D, mobile-first và asset GLB, nên đánh giá theo thứ tự:

1. **Nếu đã có project engine:** ưu tiên giữ engine hiện tại nếu build được, có pipeline GLB phù hợp và đạt benchmark. Không viết lại chỉ vì sở thích công nghệ.
2. **Nếu bắt đầu từ số 0 và ưu tiên Android/iOS native 3D:** đưa Unity và Godot 4 vào technical spike. Unity có lợi thế hệ sinh thái sản xuất 3D/mobile và công cụ; Godot giảm chi phí license và có workflow GLB, nhưng cần benchmark rendering, profiling, plugin và pipeline xuất bản trên thiết bị mục tiêu.
3. **Nếu mục tiêu chính là game chạy trong trình duyệt:** đánh giá Three.js/React Three Fiber; không mặc định chọn hướng này cho game mobile native nặng.

Không chốt engine chỉ dựa trên định dạng GLB. Quyết định cần dựa trên build thực tế, input cảm ứng, animation/material compatibility, hiệu năng và năng lực duy trì dự án.

## 6. Điều kiện để đóng M0

- [ ] Xác nhận nền tảng phát hành đầu tiên: Android native, iOS native hay web.
- [ ] Có project/source hiện tại hoặc xác nhận đây là dự án bắt đầu từ số 0.
- [ ] Có asset GLB mẫu và thông tin nguồn/license.
- [ ] Chốt thiết bị Android tối thiểu và thiết bị tham chiếu (nếu chọn Android).
- [ ] Tạo prototype scene nhỏ, load GLB, camera và touch input.
- [ ] Ghi lại FPS/frame time, RAM, thời gian tải và lỗi asset trên thiết bị thật.
- [ ] Ghi quyết định engine cùng lý do và rủi ro.

## 7. Bước kế tiếp

Sau khi có nền tảng và asset đầu vào, thực hiện technical spike ngắn: tạo scene tối thiểu, nạp một GLB đại diện, kiểm tra camera/touch input và đo hiệu năng. Chỉ sau spike mới tạo cấu trúc source chính thức và mở rộng gameplay.

## 8. Tham chiếu

- Product vision: `plan/01-product-vision.md`
- Technical architecture: `plan/04-technical-architecture.md`
- Roadmap/backlog: `plan/05-roadmap-and-backlog.md`
- Git tree: https://github.com/ttg1109s/sniper3d/tree/main
