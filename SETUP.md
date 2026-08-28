# Hướng dẫn build project (Segger Embedded Studio)

## 1. Yêu cầu

- Segger Embedded Studio for ARM
- J-Link driver (đi kèm SEGGER, hoặc cài riêng nếu dùng mạch nạp rời)
- Hai bộ SDK của Nordic, **giải nén đúng tên thư mục** như dưới đây:
  - `nRF5_SDK_17.1.0_ddde560` — tải tại https://www.nordicsemi.com/Products/Development-software/nRF5-SDK/Download (chọn đúng bản 17.1.0)
  - `nrf5_SDK_for_Mesh_v5.0.0_src` — tải tại https://www.nordicsemi.com/Products/Development-software/nRF5-SDK-for-Mesh (chọn bản v5.0.0)
  - `nRF5_SDK_17.0.2_d674dde` — dùng cho file SoftDevice `.hex` khi debug/nạp (xem mục "Lưu ý" bên dưới)

## 2. Cấu trúc thư mục bắt buộc

Project dùng include path tương đối `../../../../` (4 cấp lên), nên **3 bộ SDK và repo firmware phải nằm cùng một thư mục gốc**, đúng tên như trên:

```
<thư-mục-gốc-bất-kỳ>/
├── nRF5_SDK_17.1.0_ddde560/
├── nRF5_SDK_17.0.2_d674dde/
├── nrf5_SDK_for_Mesh_v5.0.0_src/
│   └── examples/
│       └── trunglhp/
│           ├── mbf_fac_Client_v1/          ← clone repo này vào đây
│           │   └── final.emProject
│           └── mobifone_fac_Server_v1/     ← project anh em, xem "Lưu ý" bên dưới
```

Nếu không đúng cấu trúc này, SES sẽ báo lỗi "cannot open include file".

## 3. Mở và build

1. Mở `final.emProject` bằng Segger Embedded Studio.
2. Chọn cấu hình **Debug** hoặc **Release** ở góc trên.
3. Build (F7). File `.hex` xuất ra ở `build/<ProjectName>_<Configuration>/`.
4. Nạp: **Target → Connect J-Link**, rồi **Debug → Start Debugging** hoặc dùng nRF Connect Programmer nạp file `.hex` output kèm SoftDevice.

## 4. Lưu ý quan trọng (đọc trước khi build)

- **Hai phiên bản nRF5 SDK khác nhau đang được dùng trong cùng project**: phần lớn code include từ `nRF5_SDK_17.1.0_ddde560`, nhưng file SoftDevice nạp khi debug lại lấy từ `nRF5_SDK_17.0.2_d674dde/components/softdevice/s132/hex/s132_nrf52_7.2.0_softdevice.hex`. Đây không phải lỗi cú pháp, nhưng nếu SoftDevice thực tế nạp vào board không đúng bản `s132_nrf52_7.2.0` này, hành vi mesh có thể sai khác giữa các máy trong nhóm. Người giữ code gốc nên xác nhận lại đây có phải chủ ý hay không trước khi cả nhóm dùng chung.
- ~~Include trỏ sang `mobifone_fac_Server_v1`~~ — đã xóa. Project vốn đã có sẵn bản `Colors.h` riêng tại `sourcesFiles/glcd_drivers/Colors/Colors.h`, dòng include trỏ sang project Server là dư thừa (do add nhầm file lúc dùng SES). Giờ project này build độc lập, không cần `mobifone_fac_Server_v1` nằm cùng cấp thư mục nữa.
