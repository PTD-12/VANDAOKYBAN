# VẠN ĐẠO KỲ BÀN — CONTENT PIPELINE

> Đường dẫn trong repo: `docs/ContentPipeline.md`
> Phiên bản tài liệu: 0.1.0 · Trạng thái: [ĐỀ XUẤT] toàn bộ, chờ kiểm chứng bằng validator thật ở v0.6.
> Tham chiếu: `CosmologyBible.md`, `WorldDesignGuide.md`, `CardDesignGuide.md`, `CharacterDesignGuide.md`.

---

## 1. NGUYÊN TẮC

1. **Dữ liệu tách khỏi engine.** Thêm thế giới, nhân vật, boss, thẻ không yêu cầu sửa C# hoặc C++ nền tảng.
2. **ID ổn định.** ID không phụ thuộc tên hiển thị và không bao giờ tái sử dụng.
3. **Hiệu ứng nằm trong Lua.** Dữ liệu chỉ tham chiếu `lua_script_id`.
4. **Mọi tham chiếu đều được validate.** Không có tham chiếu "mềm".
5. **Có `schema_version`.** Dữ liệu cũ phải có migration, không bị phá âm thầm.
6. **Nhãn trạng thái.** Mỗi entity có `status` ∈ `canon | proposal | experimental | open`.
7. **Không nhúng văn bản hiển thị.** Dùng `*_key` trỏ sang localization.

---

## 2. CẤU TRÚC THƯ MỤC

```text
content/
├── _schema/                  # JSON Schema cho từng loại entity
├── worlds/        <world_slug>/world.json, law_profile.json
├── factions/
├── characters/
├── creatures/
├── bosses/
├── cards/         <world_slug>/<card_slug>.json
├── relics/
├── events/
├── quests/
├── keywords/
├── systems/       (hệ thống sức mạnh)
├── compat/        (bản ghi tương thích)
├── relations/     (quan hệ thế giới)
├── travel/        (phương thức liên giới)
├── mysteries/
├── assets_manifest/          # đăng ký Asset ID, không chứa file nhị phân
└── localization/  vi.json, en.json, ...
scripts/lua/Cards/            # một file Lua cho mỗi lua_script_id
```

---

## 3. QUY ƯỚC ID

Định dạng: `<loại>.<phạm_vi>.<slug>[.<số>]`, chữ thường, `a-z 0-9 _`, dấu `.` phân cách.

| Loại | Ví dụ | Quy tắc |
|---|---|---|
| world | `world.tan_lo` | `world.<slug>` |
| faction | `faction.tan_lo.hoa_tam_mon` | gắn thế giới xuất phát |
| character | `char.tan_lo.example_hero` | |
| creature | `creature.ky_uc_hai.example_beast` | |
| boss | `boss.tan_lo.example_boss` | |
| card | `card.tan_lo.example_strike.001` | số thứ tự 3 chữ số để chống trùng slug |
| keyword | `keyword.phan_kich` | toàn cục, không gắn thế giới |
| relic | `relic.tan_lo.example_relic` | |
| system | `system.noi_luc` | |
| compat | `compat.noi_luc__linh_luc` | `__` giữa hai hệ |
| asset | `art.card.tan_lo.example_strike.001` | tiền tố loại asset |
| lua script | `lua.card.tan_lo.example_strike.001` | cùng đuôi với card ID |

Quy tắc bất biến:

- **Đổi tên hiển thị không đổi ID.** Đổi slug = tạo entity mới + đánh dấu cũ `deprecated`.
- **ID đã phát hành không bị xóa.** Chỉ `deprecated` kèm `replaced_by`.
- Tối đa 96 ký tự. Phân biệt chữ thường (chỉ dùng chữ thường nên không có va chạm hoa/thường).

---

## 4. SCHEMA DÙNG CHUNG (mọi entity)

```json
{
  "schema_version": "1.0.0",
  "id": "card.tan_lo.example_strike.001",
  "status": "experimental",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "card.tan_lo.example_strike.001.name",
  "tags": [],
  "meta": { "created_in": "0.1.0", "notes": "" }
}
```

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `schema_version` | ✔ | semver, khớp schema tồn tại |
| `id` | ✔ | đúng định dạng mục 3, duy nhất toàn registry |
| `status` | ✔ | thuộc bốn nhãn |
| `deprecated` | ✔ | nếu `true` thì `replaced_by` được phép khác null |
| `name_key` | ✔ | khóa phải tồn tại trong localization nguồn |
| `tags` | ✘ | chuỗi, tối đa 16 |

Các schema chi tiết cho từng loại nằm trong `WorldDesignGuide.md`, `CardDesignGuide.md`, `CharacterDesignGuide.md`.

---

## 5. ASSET ID VÀ LIÊN KẾT TÀI NGUYÊN

Dữ liệu nội dung **không chứa đường dẫn file**. Nó chứa Asset ID. Manifest ánh xạ ID sang file.

```json
{
  "schema_version": "1.0.0",
  "assets": [
    { "id": "art.card.tan_lo.example_strike.001", "kind": "artwork", "path": "assets/ui/cards/tan_lo/example_strike_001.png", "license": "owned" },
    { "id": "anim.summon.generic_blade", "kind": "animation", "path": "assets/animations/summon_generic_blade.json", "license": "owned" }
  ]
}
```

- `license` bắt buộc. Giá trị cho phép: `owned`, `commissioned`, `cc0`, `cc_by`, `placeholder`.
- `placeholder` hợp lệ khi phát triển, **chặn ở release** (xem mục 7, mã `E-REL-001`).
- Validator kiểm tra file trong manifest có tồn tại trên đĩa.

---

## 6. LOCALIZATION

- File: `content/localization/<lang>.json`, dạng khóa-phẳng `"key": "text"`.
- Ngôn ngữ nguồn do chủ dự án chọn (xem CosmologyBible D-05). Các ngôn ngữ khác phải đủ khóa hoặc rơi về ngôn ngữ nguồn.
- Khóa bắt buộc cho mỗi entity: `*.name`; thẻ có thêm `*.effect`, `*.flavor`.
- Chuỗi có tham số dùng placeholder có tên: `"Gây {damage} sát thương."`. Placeholder trong mọi ngôn ngữ phải trùng tập với ngôn ngữ nguồn (mã `E-LOC-002`).
- Hán tự chỉ xuất hiện trong localization hoặc trường `display_alt`, **không** làm khóa hay ID.

---

## 7. CONTENT VALIDATION

### 7.1. Danh mục kiểm tra

Mỗi lỗi có mã. Mức: **E** = chặn build, **W** = cảnh báo, ghi báo cáo.

| Mã | Mức | Kiểm tra |
|---|---|---|
| `E-ID-001` | E | ID trùng lặp trong registry |
| `E-ID-002` | E | ID sai định dạng |
| `E-ID-003` | E | ID đã phát hành bị xóa mà không `deprecated` |
| `E-SCH-001` | E | Thiếu trường bắt buộc |
| `E-SCH-002` | E | Sai kiểu dữ liệu / giá trị ngoài enum |
| `E-SCH-003` | E | `schema_version` không tồn tại hoặc chưa có migration |
| `E-REF-001` | E | Tham chiếu tới entity không tồn tại (world, faction, keyword, system...) |
| `E-REF-002` | E | `world_origin` của thẻ không khớp thư mục/thế giới đã đăng ký |
| `E-REF-003` | E | `compat_refs`/`relation` trỏ tới hệ thống không có |
| `E-LUA-001` | E | `lua_script_id` không có file Lua tương ứng |
| `E-LUA-002` | E | File Lua không parse được |
| `E-LUA-003` | E | Lua gọi hàm ngoài API được cấp (quét tĩnh) |
| `E-LUA-004` | E | Lua `id` trong `CardEffect` khác `lua_script_id` |
| `E-AST-001` | E | `artwork_id`/`animation_id`/`audio_id` không có trong manifest |
| `E-AST-002` | E | File asset trong manifest không tồn tại |
| `E-KEY-001` | E | Keyword không đăng ký |
| `E-KEY-002` | E | Keyword thiếu định nghĩa (điều kiện, thời điểm, quy tắc xử lý) |
| `E-CST-001` | E | `cost` âm hoặc ngoài khoảng cho phép |
| `E-EFF-001` | E | Thẻ có hiệu ứng nhưng thiếu mô tả hiệu ứng |
| `E-EFF-002` | E | Hiệu ứng không có điều kiện kích hoạt khai báo |
| `E-WLD-001` | E | World Law Profile thiếu lĩnh vực trong 12 lĩnh vực |
| `E-WLD-002` | E | Lĩnh vực `exists:true` nhưng `limits` rỗng |
| `E-DEP-001` | E | Phụ thuộc vòng giữa các entity |
| `E-LOC-001` | E | Thiếu khóa localization ngôn ngữ nguồn |
| `E-LOC-002` | E | Placeholder lệch giữa các ngôn ngữ |
| `E-LIM-001` | E | Giá trị vượt giới hạn cân bằng cứng (xem 7.3) |
| `E-REL-001` | E (chỉ ở chế độ release) | Dùng asset `placeholder`, hoặc entity không phải `canon` |
| `W-BAL-001` | W | Thẻ lệch khỏi đường chi phí tham chiếu (xem CardDesignGuide) |
| `W-LOC-003` | W | Thiếu bản dịch (đã rơi về ngôn ngữ nguồn) |
| `W-ID-004` | W | Slug gần trùng entity khác (khoảng cách chỉnh sửa nhỏ) |
| `W-DUP-001` | W | Hai thẻ có hiệu ứng + chỉ số giống nhau hoàn toàn (nghi ngờ thay tên) |

### 7.2. Kiểm tra bản sắc tự động (hỗ trợ, không thay con người)

`W-DUP-001` hỗ trợ Quy tắc 2 Phần XVI ("không tạo nội dung chỉ bằng cách thay tên"). Validator so sánh dấu vân tay (fingerprint) = (card_type, cost, base_stats, keywords, hash của Lua đã chuẩn hóa). Cùng fingerprint ⇒ cảnh báo. Đây chỉ là tầng sàng lọc: quyết định cuối cùng do con người.

### 7.3. Giới hạn cứng

Do `content/_schema/limits.json` quy định, ví dụ: `cost` ∈ [0, 12], `keywords` ≤ 6 mỗi thẻ, `tags` ≤ 16, độ dài `effect` ≤ giới hạn UI. **Giá trị cụ thể là [THỬ NGHIỆM]**, sẽ chỉnh theo playtest. Validator đọc từ file, không hard-code.

### 7.4. Chế độ chạy

| Chế độ | Khi nào | Hành vi |
|---|---|---|
| `dev` | Làm việc hằng ngày | E chặn, W in ra, cho phép `experimental` và `placeholder` |
| `ci` | Mỗi PR / push | Như `dev`, xuất báo cáo JSON làm artifact |
| `release` | Đóng gói bản phát hành | Thêm `E-REL-001`: chỉ `canon`, không placeholder |

---

## 8. CONTENT REGISTRY

### 8.1. Vai trò

Registry là chỉ mục trong bộ nhớ dựng từ thư mục `content/`: map `id → entity` cho 11 loại (World, Faction, Character, Creature, Boss, Card, Keyword, Relic, Event, Quest, Asset), cộng đồ thị phụ thuộc.

### 8.2. Hợp đồng

- Dựng registry là **thuần**: cùng đầu vào cho cùng đầu ra (phục vụ deterministic).
- Registry chỉ đọc sau khi dựng xong. Mọi sửa đổi nội dung = dựng lại.
- Cung cấp: tra theo ID, liệt kê theo loại/thế giới, tra ngược "ai tham chiếu ID này" (dùng cho kiểm tra xóa/deprecate).

### 8.3. Phụ thuộc và thứ tự nạp

Đồ thị phụ thuộc có hướng: `card → world, keyword, lua_script, asset`; `faction → world, system`; `boss → world, creature|character`; `relation → world`. Thứ tự nạp = sắp xếp tô-pô. Có chu trình ⇒ `E-DEP-001`.

---

## 9. VERSIONING VÀ MIGRATION

- `schema_version` theo semver cho từng loại entity.
- **MAJOR:** đổi cấu trúc không tương thích ⇒ **bắt buộc** có migration script `tools/content-validator/migrations/<type>_<from>_to_<to>.*`.
- **MINOR:** thêm trường tùy chọn.
- **PATCH:** sửa mô tả schema.
- Migration phải **idempotent** và có test với dữ liệu mẫu cũ.
- Quy tắc 15 Phần XVI: không phá tương thích dữ liệu cũ mà không migration. Validator `E-SCH-003` chặn nếu thiếu.
- Dữ liệu lưu của người chơi (save) có `save_version` riêng và migration riêng (v0.9).

---

## 10. QUY TRÌNH THÊM NỘI DUNG

1. Tạo file dữ liệu từ template trong guide tương ứng, `status: experimental`.
2. Thêm khóa localization.
3. (Thẻ) Viết file Lua và test Lua.
4. Chạy validator `dev` cho đến sạch lỗi E.
5. Chạy bài kiểm tra bản sắc (CosmologyBible 10.1).
6. PR. CI chạy validator `ci`.
7. Playtest/balance (khi đã có engine). Lúc này mới xét nâng `status`.
8. Release: validator `release`.

---

## 11. GIAO DIỆN VALIDATOR VÀ CI **[ĐỀ XUẤT, CHƯA TRIỂN KHAI]**

- Công cụ nằm ở `tools/content-validator/`. **Ngôn ngữ cài đặt chưa quyết định.** Cần chọn khi tới v0.6 theo ràng buộc dự án (người dùng không cài toolchain trên máy; chạy trên GitHub Actions).
- Đầu vào: thư mục `content/`, `scripts/lua/`, chế độ.
- Đầu ra: mã thoát 0/1 và `validation-report.json`:

```json
{
  "mode": "ci",
  "errors": [
    { "code": "E-REF-001", "entity": "card.tan_lo.example_strike.001", "message": "world_origin 'world.khong_ton_tai' không có trong registry." }
  ],
  "warnings": [],
  "summary": { "entities": 0, "errors": 1, "warnings": 0 }
}
```

- Phiên bản action, SDK và runtime phải **xác minh khi cấu hình workflow**. Tài liệu này không khẳng định phiên bản cụ thể.

---

## 12. CÂU HỎI CẦN CHỦ DỰ ÁN QUYẾT ĐỊNH

| ID | Vấn đề | Khuyến nghị tạm thời |
|---|---|---|
| P-01 | Ngôn ngữ nguồn của dữ liệu và localization | Quyết cùng CosmologyBible D-05 |
| P-02 | Ngôn ngữ cài đặt content-validator | Chọn ở v0.6 theo khả năng chạy trên CI không cần cài đặt cục bộ |
| P-03 | Một file mỗi entity hay gộp nhiều entity mỗi file | Một file mỗi entity (diff gọn, ít xung đột merge) |
| P-04 | Có cho phép entity `experimental` trong build cho người chơi thử không | Chỉ qua cờ thử nghiệm hiển thị rõ |
