# Hướng dẫn hiểu code – Library Management

> File này để bạn tự học, **không cần đưa lên GitHub** (hoặc để cũng không sao).
> Đọc theo thứ tự dưới đây, mỗi file 10–15 phút. Mục tiêu: tự giải thích được từng class khi bị hỏi.

## 1. Đọc theo thứ tự

| # | File | Nội dung chính | Câu hỏi tự kiểm tra |
|---|---|---|---|
| 1 | `js/models/LibraryItem.js` | Lớp **trừu tượng** cho mọi tài liệu | Vì sao `new LibraryItem()` bị lỗi? `#available` là gì? |
| 2 | `js/models/items.js` | `Book`, `Magazine`, `DVD` **kế thừa** `LibraryItem` | `super(base)` làm gì? Vì sao mỗi lớp có `getLoanDays()` khác nhau? |
| 3 | `js/models/members.js` | `StudentMember`, `StaffMember` | Sinh viên được giảm phí ở đâu trong code? |
| 4 | `js/models/Loan.js` | Phiếu mượn: hạn trả, phí trễ | `calculateLateFee()` tính ra sao? |
| 5 | `js/services/Library.js` | **Luật nghiệp vụ**: mượn, trả, giới hạn | Liệt kê 3 trường hợp `borrow()` báo lỗi |
| 6 | `js/services/Storage.js` | Lưu vào `localStorage` | Vì sao tách riêng khỏi `Library`? |
| 7 | `js/app.js` | Giao diện: vẽ bảng, bắt sự kiện | `esc()` dùng để làm gì? "Event delegation" là gì? |
| 8 | `tests/library.test.mjs` | Unit test | Chạy `npm test`, thử sửa phí DVD xem test nào fail |

## 2. 4 tính chất OOP trong project (học thuộc phần này)

- **Trừu tượng (Abstraction):** `LibraryItem` và `Member` là lớp trừu tượng – không tạo trực tiếp được (`new.target === LibraryItem` thì báo lỗi). Lớp con bắt buộc phải viết `getLoanDays()`, `getLateFeePerDay()`...
- **Đóng gói (Encapsulation):** `#available` là thuộc tính **private** – bên ngoài không sửa được, chỉ đổi qua `markBorrowed()` / `markReturned()`. Nhờ vậy không ai "lỡ tay" cho mượn 1 cuốn 2 lần.
- **Kế thừa (Inheritance):** `Book extends LibraryItem` – dùng lại `title`, `year`, `describe()`... của lớp cha.
- **Đa hình (Polymorphism):** `Loan.calculateLateFee()` chỉ gọi `item.getLateFeePerDay()` và `member.getFeeDiscount()` – không cần biết đó là Book hay DVD, Student hay Staff. Thêm loại mới (VD: `AudioBook`) thì **không phải sửa** `Loan`.

Thêm 2 ý "ăn điểm":
- **Factory pattern:** `createItem(data)` đọc `data.type` để tạo đúng lớp con khi load dữ liệu từ localStorage.
- **Tách lớp (separation of concerns):** `Library` không đụng tới HTML → test được bằng Node, dễ đổi giao diện sau này.

## 3. Câu trả lời mẫu khi phỏng vấn

> "Em làm hệ thống quản lý thư viện bằng JavaScript thuần theo hướng OOP. Em có lớp trừu tượng `LibraryItem`, các lớp con Book, Magazine, DVD có thời hạn mượn và phí trễ khác nhau – đây là đa hình, vì lớp `Loan` tính phí mà không cần biết loại tài liệu. Trạng thái còn/hết em để private để tránh cho mượn trùng. Phần nghiệp vụ em tách riêng khỏi giao diện nên viết được 9 unit test chạy bằng Node. App deploy trên Vercel."

## 4. Bài tập tự làm (nên làm ít nhất 1 – để code thật sự là của bạn)

1. **Dễ:** Thêm loại tài liệu `AudioBook` (mượn 10 ngày, phí 4.000₫/ngày). Gợi ý: thêm class trong `items.js`, thêm 1 dòng vào `ITEM_CLASSES`, thêm `<option>` trong `index.html`.
2. **Vừa:** Cho phép **gia hạn** (renew) 1 lần thêm 7 ngày nếu chưa trễ hạn. Gợi ý: thêm `renewed` và method `renew()` trong `Loan`, nút "Renew" trong `app.js`.
3. **Khó:** Thêm loại thành viên `GuestMember` (mượn 1 cuốn, không giảm phí) + viết test cho nó.

## 5. Deploy lên Vercel (khoảng 5 phút)

1. Tạo repo mới trên GitHub, VD `library-management`, upload toàn bộ thư mục (trừ `HUONG_DAN.md` nếu muốn).
2. Vào **vercel.com** → đăng nhập bằng GitHub → **Add New… → Project** → chọn repo.
3. **Framework Preset:** `Other`. Không cần Build Command. Bấm **Deploy**.
4. Có link dạng `library-management-xxx.vercel.app` → dán vào README (dòng *Live demo*) và CV.
5. Chụp màn hình app, lưu thành `docs/screenshot.png` cho README.

## 6. Chạy thử trên máy

```bash
cd library-management
npx serve .            # hoặc: python -m http.server 8000
npm test               # chạy unit test (cần Node 18+)
```
Mở thẳng file `index.html` bằng trình duyệt **sẽ không chạy** vì dùng ES modules – phải qua server như trên.
