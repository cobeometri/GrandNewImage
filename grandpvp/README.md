# grandpvp — tài nguyên GrandPvP

Mỗi thư mục con mang tên một resource FiveM. Bên trong giữ **đúng đường dẫn như trong resource**, nên nhìn đường dẫn trong code là biết file nằm đâu:

```
grandpvp/codev_core/web/modes/ghost/sound/ambient.ogg
         └ resource ┘└──── đường dẫn trong resource ────┘
```

Link trong game:

```
https://raw.githubusercontent.com/cobeometri/GrandNewImage/HEAD/grandpvp/codev_core/web/modes/ghost/sound/ambient.ogg
```

## Quy ước

- Ảnh PNG/JPG nén sang **WebP** (chất lượng 90; icon nhỏ thử thêm WebP lossless, lấy bản nhẹ hơn). Âm MP3/WAV nén sang **OGG Vorbis** (q3 ≈ 112 kbps). Chỉ đổi định dạng khi file mới nhẹ hơn ít nhất 10%, còn lại giữ nguyên bản.
- `codev_core/web/inventory/images/` giữ nguyên đuôi vì tên ảnh nằm trong dữ liệu vật phẩm (`items.json`, công cụ GM).
- Cũng giữ nguyên đuôi khi tên file đi qua cấu hình/máy khách: `drugs/images`, `fireworks/sounds`, `codem/sounds`, `hustle/sounds`, `gangwar/assets`. Ngược lại `dealer/assets/logo` đổi **hết** sang WebP (tên trong DB vẫn `.png`, giao diện đổi lúc hiển thị).
- Font, SVG, JS, CSS, HTML vẫn nằm trong resource — kho này chỉ chứa ảnh, âm thanh, video, model 3D.
- File mà native game đọc thẳng từ resource (`CreateRuntimeTextureFromImage`, `LoadResourceFile`) không chuyển lên đây.

- `codev_core/web-src/` là mã nguồn giao diện build bằng esbuild (điện thoại, bảng PvP): file gốc vẫn nằm trong resource, `build/cdn-assets.mjs` đổi mọi `import` ảnh/âm thành link kho lúc build nên `dist/` không còn chứa media.

## Thêm hoặc thay file — không sửa tay trong kho này

Làm trong resource `codev_core`:

1. Đặt file vào `web/<ứng dụng>/...` như bình thường.
2. `python tools/cdn/offload.py build web/<ứng dụng>` — nén và chép sang kho này, cập nhật sổ cái `cdn.json`.
3. `python tools/cdn/offload.py rewrite web/<ứng dụng>` — đổi đường dẫn trong code sang link kho; `refs` liệt kê chỗ ghép tên động cần sửa tay.
4. `python tools/cdn/offload.py check` — phải ra `lỗi: 0`.
5. Commit và push kho này.
6. `python tools/cdn/offload.py prune web/<ứng dụng>` — xoá bản cục bộ để client không phải tải nữa.

## Đã chuyển

| Ứng dụng (`codev_core/web/…`) | Nội dung |
|---|---|
| `inventory/` | Ảnh vật phẩm, icon súng / skin / phụ kiện, ảnh trang phục |
| `mainmenu/` | Ảnh VIP, hiệu ứng hạ gục, cửa hàng |
| `casino/` | Slot, lá bài, vòng quay, đua ngựa, âm thanh |
| `fishing/` | Model 3D cá, cần, máy câu, vỏ ốc; texture thớt |
| `modes/` | Ảnh và âm của các chế độ chơi (Nhà Ma, Lô tô, Tank War, Skyfall, Khu Vui Chơi, CS, PUBG, Gun Game…) |
| `dealer/` | Cửa hàng xe PDM: icon, ảnh nền, logo hãng (82) |
| `mechanic/` | Xưởng độ: giao diện theo màu, âm thanh |
| `fair/`, `butcher/`, `slaughterhouse/`, `hustle/`, `tuning/`, `weaponskin/`, `pvp/` | Khu hội chợ, lò mổ, phi vụ, độ xe, xưởng skin súng, bảng PvP |
| `codem/`, `images/`, `chat/`, `bank/`, `banking/`, `multichar/`, … | Khung HUD codem, VIP, chat, ngân hàng, chọn nhân vật và các app nhỏ còn lại |
| `web-src/phone/`, `web-src/pvp/` | Ảnh/âm điện thoại (hình nền, icon, casino, TikTok…) và bảng PvP — dùng qua bản build `dist/web/phone`, `dist/web/pvp` |
