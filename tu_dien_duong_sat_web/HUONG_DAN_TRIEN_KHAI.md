# Hướng dẫn triển khai Từ điển Hán - Việt Đường Sắt (Từ điển Hán - Việt Đường Sắt (Phần A–J: a – jie))

Bộ mã nguồn này được đóng gói từ bản cập nhật mới nhất gồm **13.634 mục từ** (trang 1–280, từ phần **A** đến phần **J**), theo kiến trúc **tách khung giao diện (`index.html`) + các tệp dữ liệu JSON theo chữ cái (`data_A.json` … `data_J.json`)** để tải nhanh và ổn định khi nhúng URL vào Google Sites, đồng thời kèm sẵn bản **1 file duy nhất nén gọn (`tu_dien_duong_sat_offline.html`)** để dùng trực tiếp ngoại tuyến trên máy tính.

## 1. Cấu trúc bộ mã nguồn

- `index.html` — Khung ứng dụng web 5 trang (Trang chủ, Bảng tra từ điển, Sổ tay ghi chú kèm ngày giờ lưu, Đề xuất từ mới, Quản trị). Dung lượng chỉ khoảng **191.6 KB**.
- `assets/banner_truong_cddsat.jpg` — Ảnh nền banner Trang chủ (tách riêng để trình duyệt lưu đệm nhanh).
- `data/manifest.json` — Tệp mục lục tự động khai báo danh sách các file dữ liệu JSON.
- `tu_dien_duong_sat_offline.html` — Bản 1 file duy nhất nén gọn (**6.22 MB**), mở trực tiếp trên máy tính không cần mạng.

### Danh sách các tệp dữ liệu đã tách (`data/`)

| Tệp dữ liệu | Phạm vi | Số mục từ | Từ đầu → Từ cuối | Dung lượng |
| :--- | :--- | ---: | :--- | ---: |
| `data/data_A.json` | Phần A | 190 | 阿拉伯花饰 → 奥陶系 | 98.3 KB |
| `data/data_B.json` | Phần B | 1.277 | 八频带 → 部件图库 | 685.8 KB |
| `data/data_C.json` | Phần C | 2.057 | 擦窗机 → 错牙接头 | 1193.5 KB |
| `data/data_D.json` | Phần D | 3.012 | 搭乘公共交通运输工具法 → 惰性阻力 | 1766.9 KB |
| `data/data_E.json` | Phần E | 125 | 额匾（匾额） → 二频制位 | 72.8 KB |
| `data/data_F.json` | Phần F | 1.435 | 发包人 → 覆土深度 | 807.8 KB |
| `data/data_G.json` | Phần G | 2.238 | 改性聚氯乙烯 → 过站车票 | 1298.5 KB |
| `data/data_H.json` | Phần H | 1.338 | 哈奋预埋构件 → 获得 | 753.0 KB |
| `data/data_J.json` | Phần J | 1.962 | 几率 → 截断边跨端 | 1109.1 KB |

## 2. Cách đưa lên web miễn phí & nhúng URL vào Google Sites

### Cách A: Dùng GitHub Pages (Miễn phí, bền vững lâu dài)
1. Đăng nhập [GitHub](https://github.com) → bấm **New repository** (đặt tên ví dụ `tu-dien-duong-sat`, chọn **Public**).
2. Tải lên **`index.html`**, thư mục **`assets/`** và thư mục **`data/`** (không cần tải file `tu_dien_duong_sat_offline.html` lên web).
3. Vào **Settings → Pages → Build and deployment**: chọn Branch `main`, thư mục `/ (root)` → bấm **Save**.
4. Sau khoảng 1–2 phút, bạn sẽ có đường dẫn HTTPS tĩnh dạng:
   `https://<ten-tai-khoan>.github.io/tu-dien-duong-sat/`

### Cách B: Dùng Cloudflare Pages hoặc Netlify Drop (Kéo thả nhanh)
1. Mở [Cloudflare Pages](https://pages.cloudflare.com) hoặc [Netlify Drop](https://app.netlify.com/drop).
2. Kéo thả thư mục chứa `index.html`, `assets/`, `data/` vào trình duyệt để xuất bản ngay đường dẫn HTTPS.

### Nhúng vào Google Sites
1. Mở trang **Google Sites** của bạn.
2. Chọn **Chèn (Insert) → Nhúng (Embed) → Theo URL (By URL)**.
3. Dán đường dẫn HTTPS ở trên → chọn chế độ **Toàn trang (Whole page)** → bấm **Chèn (Insert)**.
4. Kéo rộng khung hiển thị cho vừa trang và bấm **Xuất bản (Publish)**.

## 3. Cách dùng ngoại tuyến trên máy tính (Offline)
- Nháy đúp mở trực tiếp file **`tu_dien_duong_sat_offline.html`** bằng Chrome, Edge hoặc Cốc Cốc.
- Lưu ý: File `index.html` dùng cơ chế `fetch()` tải các tệp JSON nên cần chạy trên máy chủ web (GitHub Pages / Cloudflare Pages / `python3 -m http.server`) thay vì mở trực tiếp qua giao thức `file://`.

## 4. Cách bổ sung thêm phần tiếp theo về sau
Khi tiếp tục trích xuất thêm các nhóm âm mới của Phần J (`jin` → `jun`) hoặc các Phần K → Z:
1. Ghi đè `data/data_J.json` hoặc chép thêm `data/data_K.json` … vào thư mục `data/`.
2. Cập nhật lại `data/manifest.json`.
3. Không cần sửa lại mã nguồn giao diện trong `index.html`.
