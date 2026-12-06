# VẠN ĐẠO KỲ BÀN — CARD DESIGN GUIDE

> Đường dẫn trong repo: `docs/CardDesignGuide.md`
> Phiên bản tài liệu: 0.1.0 · Trạng thái: [ĐỀ XUẤT]. Mọi con số cân bằng là [THỬ NGHIỆM] cho tới khi có Duel Engine để đo.
> Đọc trước: Master Prompt Phần V, VI, VII. Quy ước ID và validation: `ContentPipeline.md`.

---

## 1. TRIẾT LÝ

Thẻ bài là phương tiện biến nội dung thế giới thành gameplay. Mỗi thẻ phải có **bản sắc, vai trò chiến thuật, điều kiện, chi phí, tác động, giới hạn, tương tác** và hiệu ứng hình/âm.

Không tạo thẻ bằng cách đổi tên và tăng chỉ số (Master Prompt V.1).

---

## 2. SCHEMA THẺ

Dữ liệu thẻ tách khỏi logic engine. Hiệu ứng nằm trong Lua; JSON chỉ tham chiếu.

```json
{
  "schema_version": "1.0.0",
  "id": "card.example.iron_palm.001",
  "status": "experimental",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "card.example.iron_palm.001.name",
  "tags": [],
  "meta": { "created_in": "0.1.0", "notes": "" },

  "display_name_key": "card.example.iron_palm.001.display",
  "card_type": "card_type.than_thong",
  "world_origin": "world.example",
  "faction": "faction.example.palm_hall",
  "archetype": "archetype_deck.quyen_tu",
  "rarity": "rarity.common",

  "cost": { "resources": [ { "resource": "resource.linh_khi", "amount": 2 } ] },
  "base_stats": null,
  "keywords": ["keyword.xuyen_giap"],

  "effect_description_key": "card.example.iron_palm.001.effect",
  "lua_script_id": "lua.card.example.iron_palm.001",

  "artwork_id": "art.card.example.iron_palm.001",
  "animation_id": "anim.cast.generic_palm",
  "audio_id": "audio.sfx.generic_palm_hit",

  "flavor_text_key": "card.example.iron_palm.001.flavor",
  "lore_ref": null,
  "balance": {
    "design_role": "removal",
    "reference_curve_id": "curve.v0.removal",
    "power_budget": null,
    "known_synergies": [],
    "known_counters": [],
    "notes": ""
  }
}
```

### 2.1. Bảng trường

| Trường | Bắt buộc | Ghi chú |
|---|---|---|
| `card_type` | ✔ | Một trong 10 loại ở mục 3 |
| `world_origin` | ✔ | Phải trỏ thế giới đã đăng ký |
| `faction`, `archetype` | ✘ | Nếu có, phải tồn tại |
| `rarity` | ✔ | Mục 5 |
| `cost` | ✔ | Có thể là chi phí bằng 0 nếu hợp lệ. Có thể nhiều tài nguyên |
| `base_stats` | tùy loại | Bắt buộc cho Sinh Linh; thường `null` cho loại khác |
| `keywords` | ✘ | Phải đăng ký (`E-KEY-001`) |
| `effect_description_key` | ✔ nếu có hiệu ứng | `E-EFF-001` |
| `lua_script_id` | ✔ nếu có hiệu ứng | `E-LUA-001` |
| `artwork_id`/`animation_id`/`audio_id` | ✔ | Có thể là asset `placeholder` khi dev |
| `balance` | ✔ | Metadata cân bằng (Master Prompt V.3) |

`base_stats` cho Sinh Linh (đề xuất khởi đầu, [THỬ NGHIỆM]):

```json
{ "attack": 3, "defense": 2, "speed": 1, "vitality": 5 }
```

Tập chỉ số cuối cùng được khóa khi thiết kế Duel Engine (v0.2). **Không hard-code số lượng chỉ số trong validator**: đọc từ `limits.json`.

---

## 3. MƯỜI LOẠI THẺ

| Mã | Loại | Vai trò gợi ý | Ghi chú thiết kế |
|---|---|---|---|
| `card_type.sinh_linh` | Sinh Linh | Thực thể trên Field | Có `base_stats`, có thể bị tấn công/phá |
| `card_type.cong_phap` | Công Pháp | Cải biến lâu dài lên người dùng/bộ bài | Thường là hiệu ứng liên tục |
| `card_type.than_thong` | Thần Thông | Kỹ năng chủ động | Hiệu ứng tức thì, có thể vào chain |
| `card_type.phap_bao` | Pháp Bảo | Trang bị | Gắn vào Sinh Linh hoặc người chơi |
| `card_type.tran_phap` | Trận Pháp | Hiệu ứng khu vực/bố cục | Chiếm Support Zone |
| `card_type.dan_duoc` | Đan Dược | Hồi phục, tăng cường, biến đổi | Thường dùng một lần |
| `card_type.thien_kiep` | Thiên Kiếp | Biến cố, thử thách | Có rủi ro cho cả hai bên |
| `card_type.dao_tac` | Đạo Tắc | Quy luật có ảnh hưởng sâu | Bị giới hạn mạnh (số lượng, thời lượng) |
| `card_type.co_quan` | Cơ Quan | Bẫy/máy móc | Có điều kiện kích hoạt |
| `card_type.khe_uoc` | Khế Ước | Giao ước, triệu hồi, ràng buộc | Phải có cái giá rõ ràng |

Thêm loại mới chỉ khi có lý do thiết kế rõ (Master Prompt V.2). Đề xuất mới phải kèm: nó giải quyết gì mà 10 loại hiện có không giải quyết được.

---

## 4. TÀI NGUYÊN VÀ CHI PHÍ

Master Prompt VI.2 nêu bốn tài nguyên cốt lõi: **Linh Khí, Thần Thức, Đạo Nguyên, Khí Vận**. Quy tắc: mỗi tài nguyên phải có **vai trò khác nhau**, không thêm tài nguyên chỉ để tăng độ phức tạp.

**[CHƯA GIẢI QUYẾT]** Vai trò chính xác, cách nạp và trần của từng tài nguyên chưa được quyết. Cần định nghĩa ở v0.2 (Duel Engine Foundation). Cho tới lúc đó, các ví dụ trong guide dùng `resource.linh_khi` như một tài nguyên minh họa.

Quy tắc chi phí:

- Chi phí là **trả khi kích hoạt** (bước Cost Payment trong Effect Chain). Nếu không đủ, kích hoạt không hợp lệ.
- Thẻ có thể yêu cầu nhiều loại tài nguyên cùng lúc, chỉ khi lý do thiết kế rõ (ví dụ thẻ Thần Thức cần phối hợp).
- Tài nguyên riêng của thế giới/archetype chỉ thêm khi **thực sự cần** (Master Prompt VI.2). Phải được đăng ký như một resource entity.

---

## 5. ĐỘ HIẾM

Mức tham khảo (Master Prompt V.4): Common, Uncommon, Rare, Epic, Legendary, Mythic, Transcendent.

**Nguyên tắc:** độ hiếm **không** đồng nghĩa với sức mạnh. Hai chức năng của độ hiếm:

1. **Độ phức tạp / đặc thù:** thẻ hiếm hơn thường có cơ chế riêng biệt, ít xuất hiện hơn.
2. **Phân bổ sản xuất:** thẻ cao có ngân sách animation lớn hơn.

Một thẻ Common có thể là thành phần thiết yếu của chiến thuật mạnh. Khi cân bằng, đừng "bù" độ hiếm bằng chỉ số thô.

---

## 6. KEYWORD

### 6.1. Bộ keyword khởi đầu

Danh sách trong Master Prompt V.5: Phản Kích, Hộ Thể, Hấp Thu, Xuyên Giáp, Truy Kích, Liên Kích, Tụ Lực, Phong Ấn, Đánh Cắp, Phản Đòn, Hồi Sinh, Tái Sinh, Độc, Thiêu Đốt, Đóng Băng, Sét Đánh, Hút Sinh Lực, Tăng Cường, Suy Yếu, Cộng Hưởng, Nhân Quả, Chuyển Hóa, Tiến Hóa, Triệu Hồi, Hiến Tế, Hợp Thể.

**Lưu ý:** một số keyword có phạm vi gần nhau (Phản Kích vs Phản Đòn; Hồi Sinh vs Tái Sinh). **Phải định nghĩa phân biệt chính xác** trước khi dùng, nếu không sẽ trùng chức năng.

### 6.2. Mẫu định nghĩa keyword

Mỗi keyword là một entity. Định nghĩa phải chính xác, không dùng từ mơ hồ (Master Prompt V.5).

```json
{
  "schema_version": "1.0.0",
  "id": "keyword.xuyen_giap",
  "status": "proposal",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "keyword.xuyen_giap.name",
  "reminder_text_key": "keyword.xuyen_giap.reminder",
  "category": "combat_modifier",
  "definition": {
    "summary_key": "keyword.xuyen_giap.summary",
    "applies_to_card_types": ["card_type.sinh_linh", "card_type.than_thong"],
    "activation_condition": "Khi gây sát thương chiến đấu hoặc sát thương trực tiếp từ nguồn có keyword này.",
    "timing": "damage_calculation",
    "processing_rule": "Giá trị phòng ngự của mục tiêu bị giảm theo công thức khai báo trước khi tính sát thương.",
    "stacking": "no_stack | additive | max",
    "interactions": ["Không bị vô hiệu hóa bởi Hộ Thể thông thường."],
    "limits": ["Không áp dụng lên mục tiêu miễn nhiễm."]
  },
  "engine_hook": "keyword_handler.xuyen_giap"
}
```

Mỗi keyword phải có: định nghĩa chính xác, điều kiện, **thời điểm kích hoạt**, quy tắc xử lý (khớp `E-KEY-002`). `engine_hook` trỏ tới handler trong C++ hoặc tới script Lua dùng chung trong `scripts/lua/Keywords/`.

**[CHƯA GIẢI QUYẾT]** Handler keyword nằm ở C++ (nhanh, cố định) hay Lua (linh hoạt) cần quyết định ở v0.3. Khuyến nghị tạm thời: keyword phổ quát ở C++ (luật lõi), keyword theo thế giới ở Lua.

---

## 7. ARCHETYPE BỘ BÀI

Danh sách tham khảo trong Master Prompt V.6. Archetype là **nhóm chiến thuật**, không phải nhãn trang trí.

Khuôn mô tả archetype:

```json
{
  "schema_version": "1.0.0",
  "id": "archetype_deck.quyen_tu",
  "status": "proposal",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "archetype_deck.quyen_tu.name",
  "win_condition_key": "archetype_deck.quyen_tu.win_condition",
  "core_keywords": ["keyword.xuyen_giap", "keyword.lien_kich"],
  "resource_profile": ["resource.linh_khi"],
  "strengths_key": "archetype_deck.quyen_tu.strengths",
  "weaknesses_key": "archetype_deck.quyen_tu.weaknesses",
  "counters": ["archetype_deck.tran_tu"],
  "branches": []
}
```

Một archetype có thể có nhiều biến thể/nhánh (`branches`). Mỗi archetype phải khai báo **điểm yếu** và **khắc chế**. Archetype không có điểm yếu ⇒ không được duyệt.

---

## 8. QUY TRÌNH THIẾT KẾ MỘT THẺ

1. **Vai trò:** thẻ làm việc gì trong bộ bài? (đánh, thủ, hỗ trợ, bốc bài, kiểm soát, combo, win condition)
2. **Quyết định mới:** thẻ tạo ra quyết định gì cho người chơi? Nếu "luôn đánh nó ngay", cần xem xét.
3. **Chi phí và giới hạn:** trả bao nhiêu, bị giới hạn thế nào?
4. **Tương tác:** nó tương tác với keyword/loại thẻ nào? Có tương tác "ngoài ý muốn" nào không?
5. **Phản biện:** nó bị khắc chế bởi gì? (Bắt buộc ghi `known_counters`.)
6. **Bản sắc thế giới:** nó thể hiện quy luật/cơ chế nào của thế giới `world_origin`? Thẻ không thể hiện gì ⇒ có thể là thẻ trung tính, hoặc thừa.
7. **Viết Lua.** Chỉ dùng API được cấp.
8. **Viết test.**
9. **Validator.**

---

## 9. ĐƯỜNG CHI PHÍ THAM CHIẾU (reference curve)

> **[THỬ NGHIỆM]**. Không có số cụ thể trong tài liệu này vì chưa có engine để đo. Đây là *khung*.

`balance.reference_curve_id` trỏ tới một đường cong (ví dụ `curve.v0.removal`) lưu trong `content/_schema/curves/`. Mỗi đường cong là bảng "ngân sách sức mạnh theo chi phí" cho một vai trò thẻ. Validator `W-BAL-001` cảnh báo khi thẻ vượt hoặc thấp hơn đường cong một biên.

Các bước tạo đường cong:

1. Với mỗi vai trò, thu thập vài thẻ chuẩn do con người chọn.
2. Mô phỏng/ playtest để xác định mức "hợp lý".
3. Ghi bảng ngân sách.
4. Dùng làm tham chiếu, **không** làm quy tắc cứng (trừ `E-LIM-001`).

Không cân bằng chỉ bằng cảm giác (Master Prompt XIV.1). Theo dõi tỉ lệ thắng, tỉ lệ chọn, mức dùng thẻ, số lượt trung bình, sát thương trung bình, hiệu quả tài nguyên, tần suất combo, tỉ lệ "thẻ chết", đối đầu giữa archetype, tỉ lệ hoàn thành boss.

---

## 10. LUA SCRIPTING (TÓM TẮT CHO NHÀ THIẾT KẾ)

Chi tiết API sẽ nằm ở `docs/LuaAPI.md` (chưa viết, thuộc v0.3). Hiện tại chỉ chốt các điểm đã thuộc canon kỹ thuật:

- Lua 5.4 gốc, biên dịch cùng engine bằng Emscripten.
- Sandbox: chỉ API được cấp; không file, mạng, bộ nhớ tùy ý; giới hạn instruction, đệ quy, thời gian.
- Lua **không** tự đổi trạng thái engine ngoài API.
- Quy ước: một file Lua cho mỗi `lua_script_id`; `id` trong `CardEffect` phải bằng `lua_script_id`.

Ví dụ minh họa hình dạng (không phải API cuối cùng):

```lua
CardEffect({
    id = "lua.card.example.iron_palm.001",

    on_activate = function(ctx)
        if ctx:HasValidTarget() then
            ctx:DealDamage(ctx:GetTarget(), 3)
        end
    end
})
```

> Các tên hàm (`HasValidTarget`, `DealDamage`, ...) là **giả định** cho minh họa. API thực sẽ được thiết kế và có kiểu dữ liệu, quyền hạn, validation riêng ở v0.3.

---

## 11. QUY TẮC AN TOÀN HIỆU ỨNG

Thiết kế thẻ phải tính tới các tình huống engine phải xử lý (Master Prompt VI.6):

- Nhiều hiệu ứng kích hoạt cùng lúc.
- Hiệu ứng phản hồi (response).
- Hiệu ứng thay thế (replacement).
- Hiệu ứng liên tục (continuous).
- Hiệu ứng trì hoãn.
- Hiệu ứng không có mục tiêu hợp lệ.
- Hiệu ứng bị vô hiệu hóa.
- Vòng lặp vô hạn, đệ quy.

Quy tắc cho người viết thẻ:

1. Mọi thẻ có hiệu ứng phải nêu **điều kiện kích hoạt**.
2. Mọi hiệu ứng "lặp" phải có trần.
3. Hiệu ứng không mục tiêu hợp lệ phải có hành vi xác định: *không kích hoạt* hay *kích hoạt nhưng không có tác dụng* (chọn một, ghi rõ).
4. Tránh thẻ tự tham chiếu tạo vòng vô hạn mà không có điều kiện dừng.

---

## 12. DANH SÁCH KIỂM TRA TRƯỚC KHI DUYỆT THẺ

- [ ] Có vai trò chiến thuật rõ.
- [ ] Có điều kiện, chi phí, giới hạn.
- [ ] Ghi `known_counters`.
- [ ] Không phải bản đổi tên của thẻ hiện có (`W-DUP-001` sạch hoặc đã giải thích).
- [ ] Thể hiện bản sắc thế giới hoặc rõ ràng là thẻ trung tính.
- [ ] Keyword đã đăng ký và định nghĩa.
- [ ] Lua có test, dùng API được cấp.
- [ ] Localization đủ.
- [ ] Asset có thể là `placeholder` ở dev nhưng không ở release.
- [ ] Validator sạch lỗi E.
