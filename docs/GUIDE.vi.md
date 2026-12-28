# Mouse Synchronization: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/mouse-sync](https://duckspace.net/mouse-sync/)

---

## Miễn phí, không cần tài khoản

Mouse Synchronization **miễn phí**: không tài khoản, không mã kích hoạt, không quảng cáo. Không cần quyền Admin với các cửa sổ thông thường (xem [Khắc phục sự cố](../README.vi.md#khắc-phục-sự-cố) cho cửa sổ chạy bằng quyền Admin).

---

## Lần chạy đầu tiên

1. **Mở các cửa sổ cần điều khiển** - ví dụ nhiều bản của cùng một chương trình.
2. **Chạy Mouse Synchronization.** Bảng bên trái, **Cửa sổ đang mở**, liệt kê mọi cửa sổ đang mở.
3. **Đưa chúng vào danh sách đồng bộ.** Bấm nút **➕** xanh cạnh một cửa sổ (hoặc chọn nhiều cửa sổ rồi bấm **Thêm →**). Chúng chuyển sang bảng bên phải, **Danh sách đồng bộ**. Cần **ít nhất 2 cửa sổ**.
4. **Chọn cửa sổ chính.** Trong Danh sách đồng bộ, bấm **ngôi sao ☆** cạnh cửa sổ bạn muốn điều khiển. Sao chuyển **vàng ★** - đây là cửa sổ chính.
5. **Bấm Bắt đầu** (hoặc **Ctrl + 1**).
6. **Thao tác trên cửa sổ chính.** Nhấp, cuộn hoặc nhấp-và-kéo bên trong nó - mọi cửa sổ khác trong danh sách làm y hệt cùng lúc.

Muốn dừng, bấm **Dừng đồng bộ** (hoặc **Ctrl + 2**). Nghỉ nhanh mà không dừng hẳn: bấm **Tạm dừng** (**Alt + 1**).

---

## Tính năng

<p align="center"><img src="screenshots/vi/cover.webp" alt="Mouse Synchronization" width="900"></p>

<p align="center">
  <img src="screenshots/vi/main.webp" alt="Gắn sao cửa sổ chính" width="48%">
  <img src="screenshots/vi/running.webp" alt="Một chuột, nhiều cửa sổ" width="48%">
  <img src="screenshots/vi/search.webp" alt="Tìm và thêm cửa sổ" width="48%">
  <img src="screenshots/vi/arrange.webp" alt="Sắp xếp thành lưới" width="48%">
  <img src="screenshots/vi/hotkeys.webp" alt="Phím tắt" width="48%">
  <img src="screenshots/vi/languages.webp" alt="Chín ngôn ngữ" width="48%">
</p>

- **Một chuột, nhiều cửa sổ** - nhấp trái, phải, giữa, cuộn và nhấp-và-kéo trong cửa sổ chính được gửi đồng thời sang mọi cửa sổ trong Danh sách đồng bộ. Chỉ đồng bộ chuột, không đồng bộ bàn phím.
- **Đồng bộ theo tỷ lệ cửa sổ** - khi các cửa sổ khác kích thước hoặc vị trí, thao tác được khớp theo vị trí *tương đối* thay vì toạ độ chính xác.
- **Tìm và thêm cửa sổ nhanh** - danh sách cửa sổ trực tiếp có ô tìm kiếm, nút **Thêm tất cả khớp** để thêm cả loạt một lần, và bộ lọc theo Desktop ảo hiện tại.
- **Sắp xếp thành lưới** - dàn các cửa sổ đồng bộ thành lưới đều nhau trên những màn hình bạn chọn.
- **Mở thêm cửa sổ** - mở thêm 1-20 bản sao của chương trình đứng sau một cửa sổ.
- **Phím tắt tuỳ chỉnh** - Bắt đầu, Dừng và Tạm dừng / Tiếp tục, được ghi nhớ cho lần mở sau.
- **Huy hiệu trạng thái nổi** - xanh lá khi đang đồng bộ, hổ phách khi tạm dừng; bấm vào để tạm dừng / tiếp tục.
- **Chạy nhiều phiên của app** - mỗi phiên có số riêng và phím Tạm dừng riêng.
- **9 ngôn ngữ** - đổi tức thì bằng nút 🌐, không cần khởi động lại.

---

## Cửa sổ chính của ứng dụng

### 🪟 Bảng trái - Cửa sổ đang mở

Danh sách trực tiếp mọi cửa sổ đang mở trên máy.
- **➕** - thêm cửa sổ này vào danh sách đồng bộ.
- **👁** - đưa cửa sổ này ra trước để xem.
- **Ô tìm kiếm** - gõ một phần tên cửa sổ để lọc danh sách.
- **Thêm tất cả khớp** - thêm mọi cửa sổ khớp với từ khoá chỉ bằng một cú bấm (chỉ dùng được sau khi đã gõ vào ô tìm kiếm). Rất tiện khi cần thêm 10+ cửa sổ.
- **Chỉ lọc Desktop hiện tại** - ẩn các cửa sổ nằm ở Desktop ảo khác.

### ➕ Mở thêm cửa sổ

Cần thêm bản của một chương trình? Bấm chọn một cửa sổ trong **Cửa sổ đang mở**, đặt **Số lượng cửa sổ** (1-20) rồi bấm **Mở thêm**. Ứng dụng tìm chương trình đứng sau cửa sổ đó và mở thêm bản sao. Một số chương trình chỉ cho chạy một bản - chúng sẽ tự đóng các bản thừa; đó là quy định của chương trình, không phải lỗi.

### ↔️ Cột giữa - thao tác

- **Thêm → / ← Xóa / Xóa tất cả** - đưa cửa sổ vào hoặc ra khỏi danh sách đồng bộ.
- **Làm mới** - quét lại các cửa sổ đang mở (dùng khi thiếu cửa sổ).
- **Sắp xếp** - dàn các cửa sổ đồng bộ thành lưới đều trên những màn hình đã tích trong **Chọn màn hình**.
- **Chọn màn hình** - tích các màn hình muốn xếp cửa sổ lên. **Ngôi sao** đánh dấu màn hình "chính"; nó chỉ là nhãn trong ứng dụng, **không** đổi cài đặt Windows.

### ⭐ Bảng phải - Danh sách đồng bộ

Các cửa sổ sẽ làm theo cửa sổ chính.
- **Ngôi sao ★** - chọn cửa sổ chính. Chỉ một cửa sổ được làm cửa sổ chính.
- **👁** - đưa cửa sổ đó ra trước.
- **➖** - bỏ cửa sổ này khỏi danh sách.

Khi một cửa sổ nằm trong danh sách đồng bộ, ứng dụng gắn thêm số nhỏ như `[1]`, `[2]` vào tiêu đề để dễ phân biệt. Tên gốc trở lại khi bạn bỏ cửa sổ ra hoặc đóng ứng dụng.

### ▶️ Thanh dưới - điều khiển

- **Bắt đầu / Tạm dừng / Dừng đồng bộ** - chạy, tạm dừng hoặc dừng đồng bộ. Các ô nhỏ dưới mỗi nút là phím tắt của nút đó.
- **Đồng bộ theo tỷ lệ cửa sổ** - **bật** nếu các cửa sổ khác kích thước hoặc khác vị trí; để **tắt** nếu chúng cùng cỡ và thẳng hàng.
- **🏠** - mở trang Duck Martians ([duckmartians.info](https://duckmartians.info)).
- **🌐** - đổi ngôn ngữ ứng dụng (English, Tiếng Việt, বাংলা, हिन्दी, Português (Brasil), Русский, Türkçe, اردو, 简体中文).

---

## Huy hiệu trạng thái nổi

Khi bắt đầu đồng bộ, một huy hiệu nhỏ hiện ở góc màn hình: **xanh lá** = đang đồng bộ, **hổ phách** = tạm dừng. **Bấm vào huy hiệu** để tạm dừng / tiếp tục - tiện khi cửa sổ ứng dụng bị che. Huy hiệu biến mất khi bấm Dừng.

---

## Chạy nhiều phiên của ứng dụng

Bạn có thể mở Mouse Synchronization nhiều lần. Mỗi phiên có số riêng ("phiên bản 1", "phiên bản 2"…) hiện trên tiêu đề và nút Tạm dừng, cùng phím Tạm dừng mặc định riêng (**Alt + số phiên**), nên có thể tạm dừng từng phiên độc lập.
