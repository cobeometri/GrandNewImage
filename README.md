# GrandNewImage — kho ảnh, âm thanh, model cho máy chủ

Kho này là CDN tĩnh. Game tải file thẳng từ:

```
https://raw.githubusercontent.com/cobeometri/GrandNewImage/HEAD/<đường dẫn trong kho>
```

**Đổi tên, dời hay xoá file là làm hỏng link đang chạy trong game.** Chỉ thêm file mới; muốn thay ảnh thì ghi đè đúng tên cũ.

## Bản đồ kho

| Thư mục | Nội dung |
|---|---|
| [`grandpvp/`](grandpvp/) | Tài nguyên của GrandPvP — mỗi resource FiveM một thư mục con, giữ nguyên đường dẫn như trong resource. Xem [grandpvp/README.md](grandpvp/README.md). |
| `images/` | Bộ ảnh GrandRP gốc: xe (`allveh/`), vật phẩm (`inventory/`), sự kiện, nhà, nội thất… |
| `mainmenu/` | Tài nguyên giao diện menu M gốc (trang `web/mainmenu` trỏ `<base href>` vào đây). |
| `gui/sounds/` | Âm thanh giao diện gốc (tân thủ, thông báo, vòng quay…). |
| `jobsystem/` | Ảnh, phông, âm của hệ thống việc làm gốc. |
| `spatialSounds/` | Âm thanh 3D gốc. |

Các thư mục ngoài `grandpvp/` là bản GrandRP gốc, đang được link trực tiếp — giữ nguyên cấu trúc.
