|---|---|---|
| Bề rộng `main` | 960 px | 351 px (90% của 390 px) |
| Bề rộng khung đặt lịch tính đến viền | 1012 px (`960 + 24×2 + 2×2`) | 351 px (đã tính cả đệm và viền nhờ `border-box`) |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | `0 + 1012 = 1012 px`, vượt mép màn hình 622 px | `19.5 + 351 = 370.5 px`, nằm gọn trong màn hình (cách mép phải 19.5 px) |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px (cố định, không đổi) | 30 px / 37.5 px (tương ứng `1.875rem` với cỡ gốc `16 px` / `20 px` trên Chrome/Edge) |
## Giải thích

### 1. Vì sao khung đặt lịch rộng 100% mà vẫn tràn?

Mặc định trình duyệt dùng `box-sizing: content-box`. Ở chế độ này, `width: 100%` chỉ đặt bề rộng cho **phần nội dung** bên trong bằng 100% bề rộng phần tử cha (`main`). Phần đệm (`padding: 24px` mỗi bên, tổng `48 px`) và viền (`border: 2px` mỗi bên, tổng `4 px`) bị cộng **thêm ra ngoài**, làm tổng bề rộng thực tế của `.booking-box` lớn hơn phần tử cha `52 px` (`960 + 48 + 4 = 1012 px`). Vì vậy dù viết `width: 100%`, khung đặt lịch vẫn tràn ra ngoài.

Khi thêm quy tắc `* { box-sizing: border-box; }` ở đầu tệp CSS, `width: 100%` sẽ bao gồm cả nội dung, đệm và viền nên khung đặt lịch luôn khít đúng bề rộng của `main` (`351 px` ở màn hình `390 px`).

### 2. Vì sao đệm, viền giữ `px` vẫn ổn khi chữ lớn theo cài đặt?

Đệm (`padding`) và viền (`border`) là các khoảng cách/nét trang trí giúp tách bạch khối nội dung chứ không cần phóng to như chữ để dễ đọc. Nếu đặt chúng bằng `rem`, khi người đọc tăng cỡ chữ lên Lớn thì khoảng đệm và viền cũng phình theo, chiếm mất nhiều chiều ngang trên màn hình nhỏ (như điện thoại `390 px`), làm vùng chứa chữ bị thu hẹp và chữ xuống dòng vụn. Giữ đệm và viền bằng `px` giúp bố cục gọn gàng, viền rõ nét và nhường tối đa diện tích hiển thị cho phần chữ đã phóng to.

​​​
