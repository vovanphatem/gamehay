# Đua Xe Khắp Vòng Việt Nam

Đua một vòng qua 34 tỉnh, thành (8.160 mét).

Prototype game đua drift ban đêm trên phố Sài Gòn, dùng Three.js + Vite + JavaScript ES modules.

## Chạy game
```bash
npm install
npm run dev
```
Mở URL Vite in ra (thường là `http://localhost:5173`). Build bản tĩnh:
```bash
npm run build
npm run preview
```
Chụp 10 ảnh kiểm tra tại 150, 700, 860, 1150 và 1800 m (ngang + dọc): mở `npm run dev` ở một terminal khác rồi chạy `node tools/shot.mjs`. Ảnh được lưu trong `shots/`.
`base: './'` để deploy trong thư mục con hoặc host tĩnh.

## Điều khiển
- Máy tính: A/D hoặc ←/→ để lái, Space để drift, Shift để nitro, Esc chưa gán chức năng.
- Điện thoại: nút trái/phải, DRIFT, NITRO.
- Nhấn BẮT ĐẦU ĐUA để mở âm thanh/điều khiển trong phiên chơi.

## Ghi chú lựa chọn kỹ thuật và giới hạn
- Đường đua dài 2.040 m, rộng 10,4 m; bảng cong đặt trong `src/road.js`. Các đoạn cua chính theo cự ly yêu cầu; các đoạn còn lại dùng cung cong bán kính 260–285 m.
- Tám xe chia sẻ mô phỏng arcade có vận tốc theo m/s, drift/nitro và vị trí theo cung đường. Đây chưa phải mô hình Pacejka 2.000 bước/giây, lò xo bốn góc, tải lốp hay xử lý va chạm vật lý đầy đủ.
- Phố được dựng procedural với nhà khối, cửa sổ và đèn điểm; landmark và biển hiệu chi tiết, người xem, cổng chào, hầm chui và dây điện chưa hoàn thiện.
- Các nút sáu lớp là giao diện prototype; hiện chưa có đủ shader/giải pháp GI, planar reflection, volumetric smoke hay temporal upscaling. Mục GI là placeholder UI.
- Mưa hạt đơn giản; chưa có audio engine, minimap, bảng kết quả chi tiết, lưu vệt lốp, lửa pô hoặc nước hất.
- `tools/shot.mjs` là helper chụp ảnh bằng puppeteer-core, cần cài dependencies và chạy Vite trước. Trong môi trường build này không có kết nối mạng để tải package hoặc truy cập GitHub, vì vậy không thể cài dependency, mở repo mẫu hoặc xác minh ảnh Chrome/build tại đây.
- Three.js được tải từ jsDelivr trong `src/*.js` ở prototype này để dễ thay phiên bản; cần mạng khi chạy. `npm install` sẽ cài Vite/Three.js/Puppeteer cho workflow chuẩn.
- Repo mẫu `https://github.com/an6122003/saigon-race` không truy cập được từ môi trường hiện tại (DNS/network). Không giả định nội dung repo; dự án được dựng độc lập.
- Game dùng đồ họa 3D thời gian thực stylized/cinematic, chưa thể gọi là chất lượng AAA hay mô phỏng đời thực. Cần asset xe/phố có bản quyền phù hợp, shader nâng cao, âm thanh và profiling trên thiết bị thật để tiến tới mục tiêu đó.

## Các file
- `src/main.js`: khởi tạo renderer, vòng lặp, input, HUD.
- `src/road.js`: spline đường và lan can.
- `src/sim.js`: mô phỏng đội xe.
- `src/world.js`: mẫu xe procedural.
- `src/fx.js`: mưa hạt.
- `src/cam.js`: camera đuổi theo.
- `src/ui.js`: HUD.
- `tools/shot.mjs`: chụp màn hình Chrome.
