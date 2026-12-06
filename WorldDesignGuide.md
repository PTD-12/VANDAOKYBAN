# VẠN ĐẠO KỲ BÀN — WORLD DESIGN GUIDE

> Đường dẫn trong repo: `docs/WorldDesignGuide.md`
> Phiên bản tài liệu: 0.1.0 · Trạng thái: [ĐỀ XUẤT]
> Đọc trước: `CosmologyBible.md` (mục 2, 3, 4, 7). Quy ước ID và validation: `ContentPipeline.md`.

---

## 1. MỤC TIÊU

Một thế giới trong Vạn Đạo Kỳ Bàn phải tạo ra **trải nghiệm gameplay khác biệt**, không chỉ khác tên và hình ảnh (Master Prompt IV.2). Tài liệu này hướng dẫn thiết kế một thế giới đủ sâu để vào bản phát hành.

---

## 2. HAI MỨC TRƯỞNG THÀNH CỦA MỘT THẾ GIỚI

Tránh tạo thế giới nửa vời. Mỗi thế giới được theo dõi theo mức:

| Mức | Tên | Yêu cầu | Được vào |
|---|---|---|---|
| 0 | **Seed** | Tên, quy mô, bản chất, một đoạn ý tưởng, quy luật đặc trưng chính | Chỉ tài liệu |
| 1 | **Framework** | World Law Profile đủ 12 lĩnh vực; thế lực chính; ít nhất 1 cơ chế độc nhất | Build dev |
| 2 | **Playable** | Mức 1 + tối thiểu nội dung chơi được (mục 4) + validator sạch | Build thử nghiệm |
| 3 | **Release-ready** | Mức 2 + đã playtest + `status: canon` + asset không placeholder | Release |

Không gọi một thế giới là "đã hoàn thành" khi mới đạt Mức 0 hoặc 1.

---

## 3. TRÌNH TỰ THIẾT KẾ

1. **Chọn câu hỏi cốt lõi.** Một câu duy nhất mà thế giới này "đặt ra". Ví dụ: *"Điều gì xảy ra khi pháp thuật chỉ hoạt động khi có người chứng kiến?"*
2. **Chọn trục A, B, C** (Cosmology Bible mục 2). Chọn archetype.
3. **Viết World Law Profile.** Đủ 12 lĩnh vực. Chỗ chưa quyết để `status: open`, không điền bừa.
4. **Rút ra cơ chế độc nhất.** Mỗi quy luật đặc trưng phải dịch được thành một World Effect có thể kiểm chứng. Nếu không dịch được, nó chỉ là văn phong, không phải bản sắc gameplay.
5. **Thiết kế tương thích.** Với các thế giới đã có, tạo bản ghi compat cho mọi cặp hệ thống có thể gặp (thiếu bản ghi ⇒ mặc định `incompatible`).
6. **Thiết kế thế lực, nhân vật, sinh vật, boss** phục vụ cơ chế độc nhất.
7. **Thiết kế điểm vào/ra** (Entry/Exit Conditions) và phương thức liên giới nếu có.
8. **Thiết kế bí mật và manh mối** gắn với bí ẩn mở nếu liên quan, tuân thủ CosmologyBible mục 11.2.
9. **Chạy bài kiểm tra bản sắc** (CosmologyBible 10.1).
10. **Chạy validator.**

---

## 4. TỐI THIỂU ĐỂ ĐẠT MỨC 2 (PLAYABLE)

> Con số tham khảo, [THỬ NGHIỆM]. Điều chỉnh theo vertical slice và playtest.

- 1 World Law Profile hoàn chỉnh (12 lĩnh vực).
- ≥ 1 World Effect đã hiện thực qua Duel Engine và có test.
- ≥ 2 thế lực với lối chơi **khác nhau** (không chỉ khác tên).
- ≥ 1 hệ thống sức mạnh có bản ghi, kèm compat với hệ thống của ít nhất một thế giới khác (hoặc ghi rõ `incompatible`/`unknown`).
- ≥ 1 nhóm kẻ địch thường, ≥ 1 elite, ≥ 1 boss có cơ chế riêng.
- Tập thẻ đặc trưng thể hiện cơ chế độc nhất (số lượng theo roadmap: v0.5 mục tiêu 50 thẻ cho **cả** thế giới đầu tiên).
- Phong cách hình ảnh có bảng tham chiếu (mục 7).
- Entry/Exit Conditions.
- Localization đủ ngôn ngữ nguồn.

---

## 5. SCHEMA DỮ LIỆU THẾ GIỚI

### 5.1. `world.json`

Các trường lấy từ World Content Template (Master Prompt IV.2). Các trường dạng danh sách tham chiếu đều phải trỏ tới entity tồn tại (`E-REF-001`).

```json
{
  "schema_version": "1.0.0",
  "id": "world.example",
  "status": "experimental",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "world.example.name",
  "tags": [],
  "meta": { "created_in": "0.1.0", "notes": "" },

  "maturity": 0,
  "core_question_key": "world.example.core_question",
  "scale": "scale.tieu_gioi",
  "nature": ["nature.huyen_bi"],
  "archetypes": ["archetype.cam_dia_sinh_ton"],

  "law_profile_ref": "world.example.law_profile",
  "time": { "time_ratio": 1.0, "notes_key": "world.example.time_notes" },
  "spatial_structure": "bounded",
  "energy_system_refs": [],
  "power_system_refs": [],
  "civilization_level": "pre_industrial",
  "dominant_species_refs": [],

  "geography_key": "world.example.geography",
  "climate_key": "world.example.climate",
  "resource_refs": [],

  "political_structure_key": "world.example.politics",
  "faction_refs": [],
  "belief_refs": [],
  "history_event_refs": [],
  "current_conflict_refs": [],

  "character_refs": [],
  "creature_refs": [],
  "elite_enemy_refs": [],
  "boss_refs": [],
  "dungeon_refs": [],
  "secret_area_refs": [],

  "unique_mechanic_refs": [],
  "unique_card_refs": [],
  "unique_relic_refs": [],
  "world_event_refs": [],

  "main_story_ref": null,
  "side_story_refs": [],

  "entry_conditions": [],
  "exit_conditions": [],
  "compatibility_refs": [],
  "visual_identity_ref": "visual.example"
}
```

Ghi chú:

- Mọi văn bản dài là `*_key` (localization), không nhúng chuỗi.
- `maturity` ∈ {0,1,2,3} khớp bảng mục 2.
- `unique_mechanic_refs` phải trỏ tới World Effect đã đăng ký. Mảng rỗng ở mức ≥ 1 ⇒ cảnh báo `W-WLD-010` [ĐỀ XUẤT mã mới].
- `entry_conditions` / `exit_conditions` mỗi phần tử có dạng `{ "kind": "...", "ref": "...", "description_key": "..." }`.

### 5.2. `law_profile.json`

Cấu trúc đã định nghĩa tại CosmologyBible mục 3. Bắt buộc có đúng 12 lĩnh vực: `matter`, `energy`, `soul`, `life_death`, `time`, `space`, `causality`, `cultivation`, `magic_martial`, `summoning_supernatural`, `recovery_rebirth`, `destruction`.

Quy tắc kiểm tra (`E-WLD-001`, `E-WLD-002`):

- Thiếu bất kỳ lĩnh vực nào trong 12 ⇒ lỗi.
- `exists: true` mà `limits` rỗng ⇒ lỗi.
- `exists: false` được phép, nhưng bắt buộc `summary` giải thích.

### 5.3. `world_effect` (hiệu ứng áp dụng quy luật vào trận)

```json
{
  "schema_version": "1.0.0",
  "id": "world_effect.example_witness_required",
  "status": "experimental",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "world_effect.example_witness_required.name",
  "world": "world.example",
  "scope": "duel",
  "trigger_description_key": "world_effect.example_witness_required.trigger",
  "effect_description_key": "world_effect.example_witness_required.effect",
  "lua_script_id": "lua.world_effect.example_witness_required",
  "engine_priority_class": "continuous"
}
```

- `scope` ∈ {`duel`, `expedition`, `both`}.
- `engine_priority_class` ∈ {`continuous`, `replacement`, `trigger`}. Xác định cách Duel Engine xử lý (Master Prompt VI.6).
- World Effect cũng đi qua Lua sandbox và mọi quy tắc API.

---

## 6. VÍ DỤ ĐẶT CÂU HỎI THIẾT KẾ CHO MỘT QUY LUẬT

Dùng khuôn "quy luật → cơ chế → giới hạn → phản biện" để biến ý tưởng thành gameplay.

| Mục | Ví dụ: "Pháp thuật chỉ hoạt động khi có người chứng kiến" |
|---|---|
| Quy luật | Thần Thông không kích hoạt được khi không có sinh linh ở Field |
| Cơ chế | World Effect gắn điều kiện lên kích hoạt Thần Thông |
| Giới hạn | Định nghĩa "chứng kiến" bằng **truy vấn engine cụ thể** (không dùng từ mơ hồ) |
| Phản biện 1 | Người chơi chỉ không triệu hồi gì → không bao giờ dùng được pháp thuật. Giải quyết: luôn có ít nhất một "người chứng kiến mặc định" hoặc nới điều kiện theo phase |
| Phản biện 2 | Đối thủ chỉ cần diệt hết sinh linh để khóa đối phương. Giải quyết: kiểm tra tại thời điểm nào, chi phí thế nào |
| Kết quả kiểm | Chỉ thông qua khi hai phản biện đều có lời giải rõ trong dữ liệu |

Thực hành này ngăn "quy luật hay nhưng phá gameplay".

---

## 7. BẢNG PHONG CÁCH HÌNH ẢNH (Visual Identity)

Mỗi thế giới có một hồ sơ tham chiếu để C# Presentation Engine dùng. Hồ sơ chỉ mô tả, **không điều khiển luật**.

```json
{
  "schema_version": "1.0.0",
  "id": "visual.example",
  "status": "experimental",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "visual.example.name",
  "palette": ["#1a1410", "#8a5a2b", "#d9a441"],
  "lighting_mood_key": "visual.example.lighting",
  "architecture_motifs_key": "visual.example.architecture",
  "particle_style_key": "visual.example.particles",
  "camera_style_key": "visual.example.camera",
  "audio_theme_ref": "audio.example.theme",
  "environment_asset_refs": []
}
```

Ràng buộc từ Master Prompt VIII.3: phong cách tổng thể 3D Xianxia Fantasy, điện ảnh, nhưng **mỗi thế giới có phong cách riêng**. Ngân sách sản xuất phân bổ theo mức độ quan trọng (không yêu cầu cinematic cho mọi thẻ Common).

---

## 8. DANH SÁCH KIỂM TRA TRƯỚC KHI NÂNG MỨC

**Seed → Framework**
- [ ] Có câu hỏi cốt lõi một câu.
- [ ] World Law Profile đủ 12 lĩnh vực, chỗ chưa rõ để `open`.
- [ ] Mỗi quy luật đặc trưng có World Effect dự kiến.
- [ ] Qua bài kiểm tra bản sắc (CosmologyBible 10.1).
- [ ] Không giả định đáp án cho bí ẩn mở.

**Framework → Playable**
- [ ] World Effect đã hiện thực và có test.
- [ ] Hai thế lực khác lối chơi.
- [ ] Có bản ghi compat cho các cặp hệ thống liên quan.
- [ ] Có Entry/Exit Conditions.
- [ ] Validator `dev` sạch lỗi E.

**Playable → Release-ready**
- [ ] Đã playtest, ghi nhận phản biện và cách giải quyết.
- [ ] Tất cả entity `canon`.
- [ ] Không còn asset `placeholder`.
- [ ] Validator `release` sạch.
- [ ] Localization đủ.

---

## 9. LỖI THIẾT KẾ THƯỜNG GẶP

1. **Thế giới = tên + tranh.** Không có quy luật ảnh hưởng gameplay.
2. **Quy luật khác nhưng lối chơi giống.** Thay chỉ số, không thay quyết định.
3. **Thế giới "một cảnh giới cho tất cả".** Sao chép bảng 15 cảnh giới mẫu mà không lý do (vi phạm C-17).
4. **Dùng "Hư Không" giải thích mọi thứ.** Vi phạm C-12.
5. **Tương thích mặc định mở.** Quên bản ghi compat nên mọi hệ chạy được ở mọi nơi.
6. **Giải bí ẩn quá sớm.** Vi phạm C-14.
7. **Thế lực đồng phục.** Hai thế lực chỉ khác tên.
8. **Quy luật không có giới hạn.** Dẫn tới thẻ/hiệu ứng "thắng ngay".
