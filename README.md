# Anime UI Lab · Theme Studio

Bản mở rộng của thư viện **Anime UI Lab**: 46 component React, nhưng toàn bộ màu sắc và
tốc độ animation giờ đây do **5 token CSS** quyết định. Chỉnh token ở bảng bên phải, cả
46 component đổi ngay lập tức; xong thì xuất CSS hoặc JSON để mang sang dự án khác.

Vẫn giữ nguyên nguyên tắc ban đầu: **không thư viện ngoài**, không ảnh tĩnh, không runtime
chen giữa — chỉ React, CSS và biến CSS.

## Chạy dự án

```bash
npm install
npm run dev
```

Mở địa chỉ Vite in ra (mặc định `http://localhost:5173`).

```bash
npm run build      # bản tĩnh trong dist/
npm run preview    # chạy thử bản đã build
```

## Năm token

| Token | Nhãn | Khoảng | Gốc | Việc nó làm |
| --- | --- | --- | --- | --- |
| `--tk-hue` | Sắc màu | −180 … 180 | 0 | Xoay cả bảng màu quanh vòng HSL |
| `--tk-sat` | Độ bão hoà | 0 … 2 | 1 | 0 là gần đơn sắc, 2 là cực gắt |
| `--tk-light` | Độ sáng | 0.5 … 1.5 | 1 | Kéo cả bảng sáng lên hoặc tối lại |
| `--tk-contrast` | Tương phản | 0.7 … 1.6 | 1 | Lọc `contrast()` đặt trên khung xem trước |
| `--tk-speed` | Tốc độ | 0.25 … 3 | 1 | Nhân vào mọi duration và delay animation |

Giá trị gốc luôn là giá trị "không làm gì", nên khi chưa đặt token nào thì component hiển
thị đúng như bản gốc. Đây là điểm quan trọng: theme là lớp phủ tuỳ chọn, không phải điều
kiện bắt buộc.

## Cách token đi vào component

Mỗi màu có sắc trong mã nguồn được viết dưới dạng HSL tính từ token:

```css
/* trước */
background: radial-gradient(circle at 50% 55%, #2a0b16 0%, #0b070d 60%, #050508 100%);

/* sau */
background: radial-gradient(circle at 50% 55%,
  hsl(calc(339deg + (var(--tk-hue, 0) * 1deg)) calc(58% * var(--tk-sat, 1)) min(calc(10% * var(--tk-light, 1)), 97%)) 0%,
  hsl(calc(280deg + (var(--tk-hue, 0) * 1deg)) calc(52% * var(--tk-sat, 1)) min(calc(12% * var(--tk-light, 1)), 97%)) 60%,
  #050508 100%);
```

Ba chi tiết đáng chú ý:

1. **Màu trung tính được giữ nguyên.** Hex nào có độ bão hoà dưới 18% (xám, đen, trắng)
   không bị chuyển sang HSL, nhờ vậy nền và đường viền không bị ám màu khi xoay hue.
2. **Trần 97%.** Công thức độ sáng dùng `min(…, 97%)` để kéo sáng không làm cháy trắng.
3. **`var()` có giá trị dự phòng.** `var(--tk-hue, 0)` nghĩa là component vẫn chạy đúng
   nếu bạn copy nó sang một dự án không hề có token.

Thời lượng animation cũng vậy:

```css
animation: vfx-slash-sweep calc(var(--tk-speed, 1) * 1.9s) cubic-bezier(.16, .7, .3, 1) infinite;
animation-delay: calc(var(--tk-speed, 1) * var(--delay, 0s));
```

## Cấu trúc

```text
index.html
vite.config.js
src/
  main.jsx                  # điểm khởi chạy
  App.jsx                   # gallery + thanh công cụ + modal chi tiết
  registry.js               # danh sách 46 component, trích mã nguồn để hiển thị
  theme/
    theme.js                # định nghĩa token, 8 gói sẵn, đọc/ghi localStorage, xuất CSS/JSON
    ThemePanel.jsx          # bảng điều khiển bên phải
  lib/
    useInView.js            # chỉ mount preview khi gần viewport
    highlight.js            # tô màu cú pháp nhẹ
    download.js             # tải file .css / .json
  styles/app.css            # CSS của trang gallery và Theme Studio
  components/
    effects-power.jsx       # 10 hiệu ứng năng lượng
    cards.jsx               #  9 thẻ và bảng
    typography.jsx          # 12 lớp chữ và lớp phủ
    controls.jsx            # 15 điều khiển
```

Thư mục `components/` chỉ chứa component của thư viện, nhờ vậy cơ chế trích mã nguồn
trong `registry.js` (dùng `import.meta.glob`) không bắt nhầm file của trang.

## Gói sẵn

Tám gói, mỗi gói là một bộ token hoàn chỉnh:

`Bản gốc` · `Huyết Nguyệt` · `Aoi Thủy` · `Yoru Tím` · `Tro Tàn` · `Chớp Nhoáng` ·
`Neon 2099` · `Tĩnh Lặng`

`Tĩnh Lặng` đặt `--tk-speed: 2` — chậm gấp đôi, dành cho người nhạy cảm với chuyển động.
Bản xuất CSS cũng kèm sẵn khối `prefers-reduced-motion` để làm việc này tự động.

## Phím tắt

- <kbd>T</kbd> — mở/đóng bảng theme
- <kbd>Esc</kbd> — đóng bảng hoặc modal
- Bấm vào con số cạnh mỗi thanh trượt để trả token đó về giá trị gốc

## Xuất theme

Bốn nút trong mục **Xuất**:

- **Chép CSS** / **Tải .css** — khối `:root { … }` dán thẳng vào file CSS của bạn
- **Chép JSON** / **Tải .json** — dạng `{ "tokens": { "tk-hue": … } }` cho pipeline riêng

Nếu chỉ muốn áp theme cho một vùng giao diện, đổi `:root` thành selector của vùng đó:
biến CSS kế thừa xuống con, nên hai khu vực trên cùng trang có thể mang hai theme khác nhau.

## Dùng một component trong dự án khác

1. Mở component trong gallery → tab **Mã nguồn** → **Chép mã**.
2. Dán vào `src/components/` của bạn.
3. Nếu muốn theme hoạt động, thêm token vào CSS:

```css
:root {
  --tk-hue: 0;
  --tk-sat: 1;
  --tk-light: 1;
  --tk-contrast: 1;
  --tk-speed: 1;
}
```

Không thêm cũng được: mọi `var()` đều có giá trị dự phòng nên component vẫn hiển thị đúng
như bản gốc.

Khung cha cần lớp nền cơ bản sau (đã có trong `src/styles/app.css`):

```css
.vfx-stage {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  overflow: hidden;
  isolation: isolate;
}
```

## Ghi chú

- Toàn bộ tên nhân vật, tựa phim và nội dung chữ trong bản demo là hư cấu, không liên kết
  với bất kỳ studio hay tựa anime có thật nào.
- Font lấy từ Google Fonts qua thẻ `<link>` trong `index.html`, cần mạng khi chạy.
- Theme được lưu trong `localStorage`, nên tải lại trang vẫn giữ cấu hình đang chỉnh.
- `color-mix()`, `mask-image`, `aspect-ratio` là các tính năng CSS hiện đã có trên Chrome,
  Edge, Safari và Firefox bản hiện hành.
