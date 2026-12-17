# ClueBoard — Bảng ghim kiến thức phá án

Ứng dụng web tương tác biến các mẩu kiến thức rời rạc thành mạng lưới manh mối trực quan: thẻ giấy, đinh ghim màu và sợi chỉ nối có độ chùng vật lý, lấy cảm hứng từ bảng ghim trong phim phá án. Giao diện tiếng Việt, chạy hoàn toàn trong trình duyệt, không cần backend.

## Chạy thử

Mở trực tiếp `index.html` trong trình duyệt, hoặc phục vụ thư mục này bằng bất kỳ static server nào, ví dụ:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```

Khi mở lần đầu, app nạp sẵn bảng mẫu “Vì sao Trái Đất nóng lên?” gồm 8 thẻ và 6 sợi chỉ để thấy ngay cách hoạt động.

## Tính năng

- **Bảng vô hạn:** kéo nền để pan, cuộn chuột/chụm để zoom 30%–200%, nút đưa về giữa. Kéo thẻ, dây chỉ đi theo thời gian thực.
- **5 loại thẻ:** giấy nhớ, giấy kẻ dòng, thẻ ảnh Polaroid (tải ảnh hoặc dán URL), thẻ mốc thời gian, thẻ đỏ “LƯU Ý”.
- **Đinh ghim 4 màu:** đỏ = chưa hiểu/nghi vấn, vàng = giả thuyết/đang ôn, xanh lá = đã nắm vững, xanh dương = bằng chứng/nguồn.
- **Sợi chỉ cong 3 màu** (quadratic Bezier chùng theo khoảng cách): đỏ = nhân quả/cốt lõi, vàng = tương đồng/mở rộng, xanh dương = dẫn chứng. Kéo từ đinh sang đinh để nối dây mới, bấm nhãn dây để sửa/xóa.
- **3 nền bảng:** nỉ xám, bảng bần (cork), phòng điều tra tối.
- **Đèn pin (Spotlight):** làm mờ phần còn lại, chỉ sáng thẻ chọn + liên kết 1–2 bước.
- **Lọc & Cold Cases:** lọc theo màu đinh, khoanh các thẻ chưa nối dây.
- **Ôn tập “Nối dây phá án”:** ẩn dây thật, tự nối lại, chấm điểm đúng/sai/bỏ sót.
- **AI phá án (bản làm thử cục bộ):** dán đoạn bài học → tách thẻ và đề xuất dây nối theo quy tắc từ nối tiếng Việt để duyệt trước khi thêm vào bảng; soi lỗ hổng; hỏi ngược để ôn. Chạy ngay trong trình duyệt, không gọi mô hình AI thật hay API ngoài.
- **Lưu trữ:** tự lưu vào `localStorage`, xuất/nhập file `.json` để sao lưu hoặc chia sẻ bảng.
- **Phím tắt:** `Delete`/`Backspace` xóa thẻ/dây đang chọn, `Space` + kéo để pan, `Esc` thoát đèn pin/hủy kéo dây.

## Cấu trúc dữ liệu

```ts
type Card = {
  id: string;
  type: "sticky" | "lined" | "photo" | "timeline" | "alert";
  x: number; y: number; width: number; rotation: number;
  pinColor: "red" | "yellow" | "green" | "blue";
  title: string; content: string;
  imageUrl?: string; dateLabel?: string; themeColor?: string;
};

type StringLink = {
  id: string;
  fromCardId: string; toCardId: string;
  color: "red" | "yellow" | "blue";
  label: string;
};

type BoardState = {
  background: string;
  cards: Card[];
  links: StringLink[];
  viewport: { x: number; y: number; zoom: number };
};
```

Thẻ là phần tử HTML DOM trong container `transform: translate(...) scale(...)`; sợi chỉ là lớp SVG cùng hệ tọa độ để đồng bộ pan/zoom.

## Ghi chú

- Đây là bản đóng gói một file `index.html` chạy ngay, không phải source tách component.
- Dữ liệu bảng nằm trong `localStorage` của từng trình duyệt; dùng xuất/nhập JSON để chuyển bảng giữa các máy.
