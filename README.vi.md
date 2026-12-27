<h1 align="center">Mouse Synchronization</h1>

<p align="center"><b>Điều khiển nhiều cửa sổ cùng lúc chỉ với một con chuột - nhấp, cuộn, kéo thả ở một cửa sổ chính, mọi cửa sổ khác trong danh sách làm y hệt ngay cùng lúc.</b></p>

<p align="center">
  <a href="README.md">English</a> ·
  <b>Tiếng Việt</b> ·
  <a href="README.bn.md">বাংলা</a> ·
  <a href="README.hi.md">हिन्दी</a> ·
  <a href="README.pt_BR.md">Português (BR)</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.ur.md">اردو</a> ·
  <a href="README.zh_CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/Mouse-Synchronization/releases/latest"><img alt="Tải về cho Windows" src="https://img.shields.io/badge/T%E1%BA%A3i%20v%E1%BB%81-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
</p>

---

## Cài đặt

### Bước 1 - Tải về

Tải bản mới nhất từ **[Releases](https://github.com/duckmartians/Mouse-Synchronization/releases/latest)**:

| Máy của bạn | Tải tệp | Ghi chú |
|---|---|---|
| 🪟 **Windows** | [Mouse-Synchronization-setup.exe](https://github.com/duckmartians/Mouse-Synchronization/releases/latest/download/Mouse-Synchronization-setup.exe) | Bộ cài cho Windows 10/11 (64-bit), không cần quyền admin. Không có bản macOS. |

### Bước 2 - Cài đặt

<details open>
<summary><b>🪟 Trên Windows</b></summary>

1. Mở tệp **`Mouse-Synchronization-setup.exe`** vừa tải.
2. Nếu hiện bảng **"Windows protected your PC"** (SmartScreen): bấm **More info** → **Run anyway**. *(App đã được ký số bởi nhà phát hành DUCKMARTIANS. Bản mới phát hành vẫn có thể bị cảnh báo cho tới khi đủ uy tín với SmartScreen - không phải virus.)*
3. Làm theo trình cài đặt tới khi xong (cài riêng cho tài khoản của bạn, không hỏi quyền admin). Có thể tick **Create a desktop shortcut** để có lối tắt ngoài Desktop.
4. Mở app từ **Start Menu** hoặc lối tắt trên **Desktop**. Muốn gỡ: **Settings → Apps → Installed apps → Mouse Synchronization → Uninstall**.

</details>

### Bước 3 - Miễn phí, không cần tài khoản

Mouse Synchronization **miễn phí**: không tài khoản, không mã kích hoạt, không quảng cáo. Không cần quyền Admin với các cửa sổ thông thường (xem [Khắc phục sự cố](#khắc-phục-sự-cố) cho cửa sổ chạy bằng quyền Admin).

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

<p align="center"><img src="docs/screenshots/vi/cover.webp" alt="Mouse Synchronization" width="900"></p>

<p align="center">
  <img src="docs/screenshots/vi/main.webp" alt="Gắn sao cửa sổ chính" width="48%">
  <img src="docs/screenshots/vi/running.webp" alt="Một chuột, nhiều cửa sổ" width="48%">
  <img src="docs/screenshots/vi/search.webp" alt="Tìm và thêm cửa sổ" width="48%">
  <img src="docs/screenshots/vi/arrange.webp" alt="Sắp xếp thành lưới" width="48%">
  <img src="docs/screenshots/vi/hotkeys.webp" alt="Phím tắt" width="48%">
  <img src="docs/screenshots/vi/languages.webp" alt="Chín ngôn ngữ" width="48%">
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

## Cửa sổ chính của app

### 🪟 Bảng trái - Cửa sổ đang mở

Danh sách trực tiếp mọi cửa sổ đang mở trên máy.
- **➕** - thêm cửa sổ này vào danh sách đồng bộ.
- **👁** - đưa cửa sổ này ra trước để xem.
- **Ô tìm kiếm** - gõ một phần tên cửa sổ để lọc danh sách.
- **Thêm tất cả khớp** - thêm mọi cửa sổ khớp với từ khoá chỉ bằng một cú bấm (chỉ dùng được sau khi đã gõ vào ô tìm kiếm). Rất tiện khi cần thêm 10+ cửa sổ.
- **Chỉ lọc Desktop hiện tại** - ẩn các cửa sổ nằm ở Desktop ảo khác.

### ➕ Mở thêm cửa sổ

Cần thêm bản của một chương trình? Bấm chọn một cửa sổ trong **Cửa sổ đang mở**, đặt **Số lượng cửa sổ** (1-20) rồi bấm **Mở thêm**. App tìm chương trình đứng sau cửa sổ đó và mở thêm bản sao. Một số chương trình chỉ cho chạy một bản - chúng sẽ tự đóng các bản thừa; đó là quy định của chương trình, không phải lỗi.

### ↔️ Cột giữa - thao tác

- **Thêm → / ← Xóa / Xóa tất cả** - đưa cửa sổ vào hoặc ra khỏi danh sách đồng bộ.
- **Làm mới** - quét lại các cửa sổ đang mở (dùng khi thiếu cửa sổ).
- **Sắp xếp** - dàn các cửa sổ đồng bộ thành lưới đều trên những màn hình đã tích trong **Chọn màn hình**.
- **Chọn màn hình** - tích các màn hình muốn xếp cửa sổ lên. **Ngôi sao** đánh dấu màn hình "chính"; nó chỉ là nhãn trong app, **không** đổi cài đặt Windows.

### ⭐ Bảng phải - Danh sách đồng bộ

Các cửa sổ sẽ làm theo cửa sổ chính.
- **Ngôi sao ★** - chọn cửa sổ chính. Chỉ một cửa sổ được làm cửa sổ chính.
- **👁** - đưa cửa sổ đó ra trước.
- **➖** - bỏ cửa sổ này khỏi danh sách.

Khi một cửa sổ nằm trong danh sách đồng bộ, app gắn thêm số nhỏ như `[1]`, `[2]` vào tiêu đề để dễ phân biệt. Tên gốc trở lại khi bạn bỏ cửa sổ ra hoặc đóng app.

### ▶️ Thanh dưới - điều khiển

- **Bắt đầu / Tạm dừng / Dừng đồng bộ** - chạy, tạm dừng hoặc dừng đồng bộ. Các ô nhỏ dưới mỗi nút là phím tắt của nút đó.
- **Đồng bộ theo tỷ lệ cửa sổ** - **bật** nếu các cửa sổ khác kích thước hoặc khác vị trí; để **tắt** nếu chúng cùng cỡ và thẳng hàng.
- **🏠** - mở trang Duck Martians ([duckmartians.info](https://duckmartians.info)).
- **🌐** - đổi ngôn ngữ app (English, Tiếng Việt, বাংলা, हिन्दी, Português (Brasil), Русский, Türkçe, اردو, 简体中文).

---

## Phím tắt

| Thao tác | Phím mặc định |
|---|---|
| Bắt đầu | **Ctrl + 1** |
| Dừng | **Ctrl + 2** |
| Tạm dừng / Tiếp tục | **Alt + 1** |

**Đổi phím tắt:** bấm vào ô phím tắt, gõ phím bạn muốn (ví dụ `Ctrl` ở ô đầu và `F5` ở ô thứ hai), rồi bấm ra ngoài. Các ô phím tắt **bị khoá khi đang đồng bộ** - dừng trước rồi mới đổi. Phím tắt được ghi nhớ cho lần mở app sau.

## Huy hiệu trạng thái nổi

Khi bắt đầu đồng bộ, một huy hiệu nhỏ hiện ở góc màn hình: **xanh lá** = đang đồng bộ, **hổ phách** = tạm dừng. **Bấm vào huy hiệu** để tạm dừng / tiếp tục - tiện khi cửa sổ app bị che. Huy hiệu biến mất khi bấm Dừng.

## Chạy nhiều phiên của app

Bạn có thể mở Mouse Synchronization nhiều lần. Mỗi phiên có số riêng ("phiên bản 1", "phiên bản 2"…) hiện trên tiêu đề và nút Tạm dừng, cùng phím Tạm dừng mặc định riêng (**Alt + số phiên**), nên có thể tạm dừng từng phiên độc lập.

---

## Nơi lưu dữ liệu

| Dữ liệu | Vị trí |
|---|---|
| Ngôn ngữ và phím tắt | `%APPDATA%\Mouse Synchronization\settings.ini` |

Ngoài ra không lưu gì khác, và app không gửi dữ liệu đi đâu - thao tác chuột được chuyển thẳng sang các cửa sổ trên máy bạn.

---

## Khắc phục sự cố

**Bấm Bắt đầu không có gì / hiện cảnh báo** - chọn cửa sổ chính (sao vàng ★) và thêm ít nhất 2 cửa sổ vào danh sách đồng bộ.

**Không thấy cửa sổ cần tìm trong danh sách** - bấm **Làm mới**. Nếu nó ở Desktop ảo khác, bỏ tích **Chỉ lọc Desktop hiện tại**.

**Các cửa sổ khác không phản ứng khi nhấp** - phải thao tác bên trong cửa sổ chính (sao vàng) trong lúc đang đồng bộ (huy hiệu xanh). Nếu cửa sổ đích chạy bằng quyền Admin, Windows chặn app thường điều khiển nó - chuột phải Mouse Synchronization → **Run as administrator**.

**Cửa sổ xếp không như mong muốn** - nếu khác kích thước, bật **Đồng bộ theo tỷ lệ cửa sổ**. Muốn dàn thành lưới, tích màn hình trong **Chọn màn hình** rồi bấm **Sắp xếp**.

**"Mở thêm" mở ra bản sao rồi tự đóng ngay** - chương trình đó chỉ cho chạy một bản.

**Windows chặn ở bảng "Windows protected your PC"** - bấm **More info → Run anyway**. App đã được ký số bởi DUCKMARTIANS (chuột phải file `.exe` → **Properties** → **Digital Signatures** để kiểm tra). Bản mới vẫn có thể bị cảnh báo một thời gian - không phải virus.
