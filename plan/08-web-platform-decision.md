# 08 — Quyết định nền tảng Web và kiến trúc prototype

Ngày quyết định: 2026-12-30  
Repository: `ttg1109s/sniper3d`  
Trạng thái: quyết định nền tảng mục tiêu; chưa triển khai source code.

## 1. Quyết định sản phẩm

Nền tảng phát hành đầu tiên là **game chạy trong trình duyệt web**. Người chơi mở URL để chơi, không yêu cầu cài ứng dụng từ cửa hàng ứng dụng.

Ưu tiên trải nghiệm mobile browser, đặc biệt Android Chrome; vẫn phải kiểm tra iOS Safari trước khi tuyên bố hỗ trợ rộng. Bản đầu là web game responsive, có thể cân nhắc PWA để thêm khả năng cài lên màn hình chính sau khi gameplay ổn định.

## 2. Stack đề xuất cho technical spike

- TypeScript: ngôn ngữ chính.
- Vite: dev server và build pipeline.
- React: UI menu, HUD, shop, campaign và các màn hình.
- Three.js: rendering 3D, camera, scene và loader.
- React Three Fiber: tích hợp scene Three.js với React.
- GLTFLoader và các decoder tương ứng: nạp GLB/ glTF.
- IndexedDB: lưu tiến trình cục bộ có cấu trúc.
- Service Worker/PWA: chỉ thêm sau khi có chiến lược cache và versioning rõ ràng.

Đây là stack được chọn để làm prototype, không phải cam kết khóa cứng toàn bộ dependency. Không thêm state-management, physics hoặc UI framework phụ nếu prototype chưa chứng minh cần thiết.

## 3. Lý do chọn hướng này

- GLB/glTF là định dạng asset phù hợp với hệ sinh thái Three.js.
- Web stack cho phép phát hành bằng URL và cập nhật game mà không qua store.
- React phù hợp với các màn hình nhiều dữ liệu như campaign, inventory, shop, quest và profile.
- TypeScript giúp quản lý schema mission, item, reward và event contracts.
- Có thể bắt đầu bằng WebGL2 để có độ phủ trình duyệt rộng hơn; WebGPU là hướng tối ưu tùy chọn, không phải yêu cầu bắt buộc.

## 4. Rủi ro và giới hạn trình duyệt

- Hiệu năng phụ thuộc GPU, trình duyệt, nhiệt độ và giới hạn bộ nhớ của thiết bị.
- iOS Safari có giới hạn riêng về bộ nhớ, vòng đời tab và hành vi nền.
- Không thể dựa vào Pointer Lock như desktop; mobile cần touch controls.
- Audio thường cần user gesture trước khi phát.
- Tab bị ẩn hoặc app chuyển nền có thể làm gián đoạn animation/timer.
- Dung lượng tải ban đầu ảnh hưởng trực tiếp tỷ lệ người chơi bắt đầu game.
- WebGL context có thể bị mất; cần xử lý phục hồi hoặc thông báo tải lại.
- Offline cache không đồng nghĩa với cloud save hoặc chống gian lận.

## 5. Kiến trúc runtime mục tiêu

- `src/app`: bootstrap, routing và app lifecycle.
- `src/ui`: React screens, HUD, overlays và view models.
- `src/game`: gameplay orchestration và state machine.
- `src/gameplay`: weapon, aiming, hit detection, AI, mission và quest.
- `src/domain`: profile, progression, economy, inventory, campaign.
- `src/engine`: Three.js scene, camera, renderer, GLB loader, asset lifecycle.
- `src/platform`: browser input, audio unlock, visibility, storage, fullscreen.
- `src/content`: schema và data-driven mission/weapon/item/story.
- `public/assets`: asset tĩnh được version hóa; asset lớn có thể tách CDN sau này.

Đây là cấu trúc mục tiêu cho project mới. Nếu sau này phát hiện source hiện hữu, phải điều chỉnh để phù hợp thay vì ép di chuyển toàn bộ code.

## 6. Nguyên tắc render và asset

- Baseline là WebGL2; không yêu cầu WebGPU để chơi.
- Renderer quality tiers: Low, Medium, High, có cấu hình mặc định theo thiết bị và cho phép người chơi điều chỉnh.
- Ưu tiên giới hạn draw calls, shadow casters, texture memory và overdraw.
- Nạp asset theo scene/mission, không tải toàn bộ campaign lúc mở trang.
- Dùng KTX2/Basis cho texture khi pipeline và thiết bị hỗ trợ; Meshopt/Draco theo benchmark.
- Tạo LOD cho mesh phù hợp; kiểm tra silhouette, normals, skinning và animation sau tối ưu.
- Có loading progress, timeout/error state, retry có giới hạn và fallback.
- Dispose geometry, material, texture và decoder resources khi scene không còn sử dụng.
- Phải xử lý WebGL context lost/restored.

## 7. Điều khiển mobile browser

- Thiết kế landscape-first cho combat; menu vẫn responsive portrait/landscape.
- Một vùng cảm ứng riêng để xoay camera/ngắm; các nút fire, scope, reload nằm ngoài vùng look.
- Hỗ trợ multi-touch, pointer cancellation, touch-action CSS phù hợp và chống scroll/zoom ngoài ý muốn trong vùng gameplay.
- Có sensitivity, invert Y và tùy chọn đảo vị trí nút.
- Không yêu cầu con trỏ chuột khóa; desktop dùng pointer/mouse fallback.
- Pause hoặc giảm hoạt động khi document visibility chuyển hidden; khi quay lại phải đồng bộ lại input và game clock.
- Khởi tạo AudioContext sau tương tác hợp lệ của người chơi.

## 8. Lưu trữ và phân phối

- IndexedDB cho profile, campaign progress, inventory và save versioned.
- LocalStorage chỉ dùng cho tùy chọn nhỏ, không dùng làm kho save chính.
- Có schema version và migration; xử lý storage quota, dữ liệu hỏng và save write thất bại.
- Không tuyên bố save đồng bộ giữa thiết bị nếu chưa có backend.
- Service Worker cache app shell và asset có version; tránh cache nhầm file manifest mới với asset cũ.
- Có thể phát hành qua static hosting/CDN; HTTPS là bắt buộc cho các API trình duyệt cần secure context.
- Telemetry trong MVP chỉ ở mức tối thiểu và phải tôn trọng quyền riêng tư.

## 9. Technical spike — tiêu chí nghiệm thu

Prototype cần có:
1. Một trang web khởi chạy game.
2. Một scene 3D và một GLB đại diện.
3. Camera điều khiển bằng chuột và cảm ứng.
4. HUD thử nghiệm với nút scope/fire/reload (chưa cần gameplay hoàn chỉnh).
5. Loading, error và cleanup cơ bản.
6. FPS/frame time, thời gian tải và bộ nhớ quan sát được trong quá trình kiểm thử.
7. Kiểm tra tối thiểu trên Android Chrome và desktop Chromium; kiểm tra iOS Safari trước khi xác nhận hỗ trợ iPhone.

Không đặt ngưỡng FPS tuyệt đối trước khi chọn thiết bị tham chiếu. Mục tiêu sơ bộ là gameplay ổn định, tránh giật kéo dài và có quality tier cho thiết bị yếu.

## 10. Ngoài phạm vi spike

- Không xây shop/economy đầy đủ.
- Không triển khai toàn bộ campaign hoặc AI.
- Không tích hợp thanh toán.
- Không làm multiplayer/backend/cloud sync.
- Không tối ưu asset hàng loạt khi chưa có asset manifest.

## 11. Điều kiện trước khi bắt đầu code

- Xác nhận dự án bắt đầu từ số 0 hay có source ở nơi khác.
- Cung cấp ít nhất một GLB đại diện, kèm nguồn và license.
- Chọn thiết bị Android tham chiếu và thiết bị cấu hình thấp để benchmark.
- Chấp thuận hướng stack prototype: TypeScript + Vite + React + Three.js/R3F.
