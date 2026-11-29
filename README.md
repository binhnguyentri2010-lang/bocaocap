# Chill City 🌆🌧️

Phố phường Việt Nam 3D để thư giãn buổi tối: **hoàng hôn** / **đêm**, bật **mưa**. Nhà ống sơn màu với ban công, biển hiệu (Phở, Cà phê, Bánh mì…), mái bạt, bồn nước inox, dây điện chằng chịt, dây đèn giăng ngang phố, quán vỉa hè ghế nhựa, xe máy đỗ trước cửa hàng — và hàng trăm **xe máy** chạy dàn hàng ngang, len lỏi, dồn ở đèn đỏ (mưa thì mặc áo mưa), xen lẫn taxi, ô tô và xe buýt. Chạy trên trình duyệt, tối ưu cho **laptop 16"** và **iPad 11"**.

Không cần cài đặt hay build — chỉ là HTML + JavaScript dùng [three.js](https://threejs.org) (tải từ CDN).

## Chạy thử trên máy

Trình duyệt chặn ES module khi mở bằng `file://`, nên cần một web server nhỏ:

```bash
python3 -m http.server 8000
# rồi mở http://localhost:8000
```

## Mở trên iPad (GitHub Pages)

1. Vào **Settings → Pages** của repo.
2. *Source*: **Deploy from a branch**, chọn branch rồi thư mục `/ (root)`, bấm **Save**.
3. Sau khoảng 1 phút, mở link `https://<tên-github>.github.io/bocaocap/` trên iPad bằng Safari.
4. Bấm **Chia sẻ → Thêm vào Màn hình chính** để mở toàn màn hình như một app.

## Điều khiển

| Nút | Phím | Chức năng |
| --- | --- | --- |
| 🌇 / 🌙 | `1` / `2` | Hoàng hôn / Đêm (chuyển mượt) |
| 🌧️ + thanh trượt | `R` | Bật/tắt mưa, chỉnh cường độ (mưa to có sấm chớp) |
| 🔇 / 🔊 | `M` | Âm thanh mưa, tiếng xe máy, còi bíp bíp, sấm (tự tạo, không cần file) |
| 🎥 | `A` | Camera tự lượn chậm quanh thành phố |
| 🏙️ | `V` | Đổi góc nhìn: Toàn cảnh → Tầng thấp → Dạo phố → Theo xe |
| ⛶ | `F` | Toàn màn hình |
| 👁️ | `H` | Ẩn giao diện (chạm / di chuột để hiện lại) |

- Chuột: kéo để xoay, cuộn để zoom, chuột phải để di chuyển.
- Cảm ứng: kéo một ngón để xoay, chụm để zoom, hai ngón để di chuyển.
- Giao diện tự ẩn sau vài giây không thao tác. Lựa chọn được lưu cho lần mở sau.

## Hiệu năng

- Thành phố, xe, đèn đều dùng `InstancedMesh` nên rất nhẹ (vài chục draw call).
- Tự giới hạn độ phân giải theo thiết bị và **tự hạ chất lượng** nếu FPS < 42 (giảm pixel ratio, rồi tắt bloom).

## Cấu trúc

```
index.html      giao diện + importmap three.js
style.css       UI kính mờ, responsive cho laptop & iPad
src/vehicles.js hình học xe máy, người lái, ô tô, xe buýt + bảng màu
src/main.js     renderer, camera, các góc nhìn, thời gian/thời tiết, UI
src/city.js     sinh phố: nhà ống, cao ốc, biển hiệu, ban công, dây điện, dây đèn, quán vỉa hè, cây
src/traffic.js  xe máy/ô tô/buýt: len lỏi, rẽ ở ngã tư, đèn tín hiệu, đèn pha/đèn hậu
src/sky.js      bầu trời, mặt trời, mặt trăng, mây, sao
src/rain.js     mưa rơi + gợn nước trên đường
src/audio.js    âm thanh mưa/sấm bằng Web Audio
src/utils.js    hàm tiện ích
```

## FaceLab (`face/`)

App phân tích tỉ lệ khuôn mặt từ ảnh, chạy hoàn toàn trên trình duyệt bằng [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) — ảnh không rời khỏi máy. Mở `https://<tên-github>.github.io/bocaocap/face/` sau khi bật GitHub Pages. Ngưỡng "lý tưởng" chỉ là giá trị tham khảo, không phải chuẩn y khoa.
