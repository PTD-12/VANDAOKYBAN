# VẠN ĐẠO KỲ BÀN — CHARACTER DESIGN GUIDE

> Đường dẫn trong repo: `docs/CharacterDesignGuide.md`
> Phiên bản tài liệu: 0.1.0 · Trạng thái: [ĐỀ XUẤT]
> Đọc trước: `CosmologyBible.md` (mục 8, 9), Master Prompt Phần III, IV.5–IV.7. Quy ước ID và validation: `ContentPipeline.md`.

---

## 1. NGUYÊN TẮC

1. **Nhân vật quan trọng phải có bản sắc chiến đấu và hành vi riêng** (Master Prompt IV.5), không chỉ có tiểu sử.
2. **Nhân vật chính không mặc định là kẻ mạnh nhất** và không có thế lực nào tự phục tùng (Cosmology C-16).
3. **Sức mạnh không đo bằng tên cảnh giới.** Dùng Power Profile (Cosmology mục 8).
4. **Điểm yếu là bắt buộc.** Nhân vật không có điểm yếu khai thác được ⇒ không được duyệt.
5. **Lựa chọn đạo đức có hệ quả.** Tinh thần võ hiệp (Master Prompt I.2) cần xung đột nội tâm, ân oán và trách nhiệm, không chỉ chỉ số.
6. **Không dùng nhân vật/tên/chiêu thức của tác phẩm có sẵn** (C-15).

---

## 2. BA LOẠI THỰC THỂ CÓ NHÂN CÁCH

| Loại | Dùng khi | Độ sâu yêu cầu |
|---|---|---|
| **Nhân vật** (`char.*`) | Có tên, câu chuyện, vai trò cốt truyện | Đầy đủ mục 4 |
| **Sinh vật** (`creature.*`) | Quái, thú, sinh vật thông thường theo sinh thái | Mục 6 |
| **Boss** (`boss.*`) | Trận chiến trọng điểm, có nhiều giai đoạn | Mục 7 |

Một sinh vật/nhân vật có thể xuất hiện trong gameplay ở dạng thẻ Sinh Linh, kẻ địch AI, hoặc cả hai. Hồ sơ nhân vật **không phải** là thẻ. Thẻ là dạng thể hiện của nó trong trận.

---

## 3. NHÂN VẬT CHÍNH (NGƯỜI CHƠI)

Master Prompt III.1 yêu cầu: xuất thân, động cơ, tính cách, điểm mạnh, điểm yếu, mục tiêu ngắn hạn và dài hạn, quan hệ với các thế giới, các lựa chọn ảnh hưởng hành trình.

Bổ sung cho thiết kế gameplay **[ĐỀ XUẤT]**:

- **Khởi đầu khiêm tốn có chủ ý:** nhân vật chính bắt đầu là một thực thể có thể bị đánh bại, và mạnh lên qua tri thức, chuẩn bị, kết nối (khớp C-07, C-16).
- **Điểm yếu có hệ quả gameplay:** ví dụ một hạn chế cố định trong bộ bài khởi đầu hoặc một quy tắc mà người chơi phải xoay xở quanh.
- **Số lượng nhân vật chơi được:** **[CHƯA GIẢI QUYẾT]**. Master Prompt không quy định số lượng lựa chọn nhân vật chính. Vertical slice dùng 1 nhân vật.
- **Lựa chọn ảnh hưởng hành trình:** ghi lại trong dữ liệu tiến trình (progression) chứ không nhúng vào hồ sơ nhân vật. Hồ sơ nhân vật là **bất biến** trong một lượt chơi. Trạng thái thay đổi nằm ở save/progression (v0.7).

---

## 4. SCHEMA NHÂN VẬT

Trường lấy từ Master Prompt IV.5.

```json
{
  "schema_version": "1.0.0",
  "id": "char.example.wandering_swordsman",
  "status": "experimental",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "char.example.wandering_swordsman.name",
  "tags": [],
  "meta": { "created_in": "0.1.0", "notes": "" },

  "title_key": "char.example.wandering_swordsman.title",
  "species": "species.human",
  "gender": null,
  "origin_world": "world.example",
  "faction": "faction.example.none",

  "personality_key": "char.example.wandering_swordsman.personality",
  "ideals_key": "char.example.wandering_swordsman.ideals",
  "motivation_key": "char.example.wandering_swordsman.motivation",
  "history_key": "char.example.wandering_swordsman.history",
  "appearance_key": "char.example.wandering_swordsman.appearance",
  "inner_conflict_key": "char.example.wandering_swordsman.inner_conflict",

  "weapons": [],
  "power_system_refs": ["system.example"],
  "tier": { "system": "system.example", "tier_id": null, "notes_key": "" },
  "power_profile": {
    "attack": 6, "defense": 4, "speed": 7, "reflex": 7, "movement": 6,
    "endurance": 4, "energy_reserve": 3, "energy_control": 5,
    "combat_technique": 8, "experience": 6, "knowledge": 4,
    "counter_ability": 7, "environment_adaptation": 5,
    "unique_power": 3, "law_interaction": 1
  },
  "skills_refs": [],
  "weaknesses": [
    { "id": "weak.001", "description_key": "char.example.wandering_swordsman.weak.001", "exploitable_by": ["keyword.doc"], "gameplay_expression": "Hiệu ứng ..." }
  ],

  "relationships": [],
  "story_role_key": "char.example.wandering_swordsman.story_role",
  "gameplay_role": "role.duelist",
  "signature_card_refs": [],
  "signature_effect_refs": [],

  "voice_profile_ref": "voice.example.wandering_swordsman",
  "animation_profile_ref": "animprofile.example.swordsman",

  "combat_identity": {
    "playstyle_key": "char.example.wandering_swordsman.playstyle",
    "ai_profile_ref": "ai.profile.duelist_patient",
    "tells": []
  }
}
```

### 4.1. Quy tắc trường

| Trường | Quy tắc |
|---|---|
| `power_profile` | 15 chỉ số của Cosmology mục 8.1. Thang số và ý nghĩa là **[THỬ NGHIỆM]** (ví dụ 0–10 là giá trị minh họa). Khi nhân vật có `exists:false` cho một chỉ số (không có năng lượng), dùng `null`, không dùng 0 |
| `weaknesses` | **Tối thiểu 1.** Mỗi điểm yếu phải có `exploitable_by` hoặc `gameplay_expression`. Điểm yếu thuần "tiểu sử" không đủ |
| `tier` | Chỉ ghi nếu hệ thống dùng cảnh giới. Không bắt buộc cho hệ phi tuyến |
| `power_profile` ↔ gameplay | Mỗi chỉ số quan trọng phải có đường thể hiện (Cosmology 8.3). Chỉ số không thể hiện được ⇒ dùng `null` hoặc bỏ |
| `signature_card_refs` | Với nhân vật quan trọng, bắt buộc có ít nhất một thẻ/hiệu ứng đặc trưng |
| `combat_identity` | Khai báo phong cách chiến đấu và AI. Nhân vật quan trọng không dùng chung AI profile hoàn toàn với nhân vật khác |
| `inner_conflict_key` | Bắt buộc với nhân vật quan trọng của cốt truyện (không bắt buộc cho phụ) |

### 4.2. Nhân vật khác nhau thế nào?

Trước khi duyệt, trả lời:

1. Nếu bỏ tên và hình ảnh, nhân vật này có **lối chơi hoặc quyết định** khác với nhân vật hiện có không?
2. Điểm yếu của nhân vật cho đối thủ cơ hội gì?
3. Nhân vật có tương tác với **quy luật thế giới** của mình thế nào (nhân vật là sản phẩm của quy luật đó, hay người ngoài)?
4. Hai nhân vật cùng môn phái có khác biệt đủ không?

---

## 5. MỐI QUAN HỆ (Relationships)

```json
{ "target": "char.example.rival", "kind": "relation_kind.rival", "state": "active", "description_key": "char.example.wandering_swordsman.rel.rival", "story_hooks": ["quest.example.duel_oath"] }
```

- `kind` ∈ bộ có tên (đồng minh, kẻ thù, sư môn, huyết thống, ân nhân, nợ máu, ...).
- Quan hệ là dữ liệu **có hướng**. Quan hệ hai chiều ghi hai bản.
- `state` có thể thay đổi theo sự kiện, nhưng thay đổi được lưu ở progression/event, không sửa hồ sơ gốc.
- Quan hệ với người chơi: dùng hệ thống **danh tiếng/quan hệ** (Master Prompt IV.1, mục 15), chi tiết do v0.7.

---

## 6. SINH VẬT

Phân loại (Master Prompt IV.6): dã thú, linh thú, yêu thú, ma thú, dị thú, cổ thú, thần thú, sinh vật nhân tạo, ký sinh, ngoài thực tại, biến dị, có trí tuệ.

Mỗi sinh vật **bắt buộc** có: sinh thái, môi trường sống, hành vi, cách săn mồi, cách phòng vệ, điểm yếu, cơ chế chiến đấu, tài nguyên thu được, vai trò trong thế giới.

```json
{
  "schema_version": "1.0.0",
  "id": "creature.example.mist_stalker",
  "status": "experimental",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "creature.example.mist_stalker.name",
  "tags": [],
  "meta": { "created_in": "0.1.0", "notes": "" },

  "category": "creature_class.di_thu",
  "origin_world": "world.example",
  "ecology": {
    "habitat_key": "creature.example.mist_stalker.habitat",
    "behavior_key": "creature.example.mist_stalker.behavior",
    "hunting_key": "creature.example.mist_stalker.hunting",
    "defense_key": "creature.example.mist_stalker.defense",
    "world_role_key": "creature.example.mist_stalker.world_role"
  },
  "weaknesses": [
    { "id": "weak.001", "description_key": "creature.example.mist_stalker.weak.001", "gameplay_expression": "Nhận thêm sát thương khi bị ... " }
  ],
  "combat_mechanic_key": "creature.example.mist_stalker.mechanic",
  "combat_mechanic_effect_refs": [],
  "resources_dropped": [],
  "tier_in_encounters": "common",
  "card_form_ref": null
}
```

Quy tắc: `tier_in_encounters` ∈ {`common`, `elite`}. Sinh vật quan trọng trong cốt truyện nâng lên Boss.

---

## 7. BOSS

Master Prompt IV.7: boss có nhiều lớp thiết kế (cá nhân, môn phái, sinh vật, di tích, thần thoại, liên giới, biến cố, cuối chương). Boss không chỉ là nhiều máu hơn quái thường.

Mỗi boss bắt buộc có: lore, hình dạng, giai đoạn chiến đấu, bộ kỹ năng, cơ chế đặc biệt, điều kiện kích hoạt, tương tác với luật chơi, điểm yếu khai thác được, phần thưởng, ý nghĩa cốt truyện.

```json
{
  "schema_version": "1.0.0",
  "id": "boss.example.gate_warden",
  "status": "experimental",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "boss.example.gate_warden.name",
  "tags": [],
  "meta": { "created_in": "0.1.0", "notes": "" },

  "boss_class": "boss_class.ruins",
  "origin_world": "world.example",
  "subject_ref": "creature.example.mist_stalker",
  "lore_key": "boss.example.gate_warden.lore",
  "form_key": "boss.example.gate_warden.form",
  "activation_conditions": [ { "kind": "event", "ref": "event.example.gate_opened" } ],

  "phases": [
    {
      "id": "phase.1",
      "entry_condition": { "kind": "start" },
      "mechanic_refs": ["world_effect.example_witness_required"],
      "skill_refs": [],
      "player_visible_telegraph_key": "boss.example.gate_warden.phase1.telegraph",
      "exploitable_weakness_key": "boss.example.gate_warden.phase1.weakness"
    },
    {
      "id": "phase.2",
      "entry_condition": { "kind": "vitality_below_ratio", "value": 0.5 },
      "mechanic_refs": [],
      "skill_refs": [],
      "player_visible_telegraph_key": "boss.example.gate_warden.phase2.telegraph",
      "exploitable_weakness_key": "boss.example.gate_warden.phase2.weakness"
    }
  ],

  "rule_interaction_refs": [],
  "rewards": { "relic_refs": [], "card_refs": [], "progress_refs": [] },
  "story_significance_key": "boss.example.gate_warden.story",
  "ai_profile_ref": "ai.profile.boss_gate_warden"
}
```

### 7.1. Quy tắc thiết kế boss

1. **Công bằng:** cơ chế riêng của Boss AI phải được **công bố hoặc thể hiện qua gameplay** (Master Prompt XIII). Vì vậy mỗi phase có `player_visible_telegraph_key` bắt buộc.
2. **Không gian lận:** boss không đọc thông tin ẩn của người chơi, không tự đổi luật ngoài cơ chế đã khai báo.
3. **Mỗi phase có điểm yếu khai thác được** (`exploitable_weakness_key`), nếu không phase đó chỉ là "đánh lâu hơn".
4. **Tương tác với luật chơi** qua `rule_interaction_refs` (World Effect, hiệu ứng riêng) thay vì sửa engine.
5. **Chuyển phase là điều kiện dữ liệu**, do Duel Engine xác định, không do hoạt ảnh.
6. **Phần thưởng gắn ý nghĩa cốt truyện/tiến trình**, không chỉ "rơi đồ".

---

## 8. AI PROFILE

Cấp độ AI (Master Prompt XIII): Beginner, Intermediate, Advanced, Master, Boss AI.

```json
{
  "schema_version": "1.0.0",
  "id": "ai.profile.duelist_patient",
  "status": "proposal",
  "deprecated": false,
  "replaced_by": null,
  "name_key": "ai.profile.duelist_patient.name",
  "level": "ai_level.advanced",
  "style_weights": { "aggression": 0.3, "resource_conservation": 0.7, "combo_seeking": 0.4, "risk_tolerance": 0.2 },
  "behavior_notes_key": "ai.profile.duelist_patient.notes",
  "information_model": "player_visible_only",
  "boss_specific_rules": []
}
```

Quy tắc:

- `information_model` **bắt buộc** `player_visible_only`: AI không được biết thông tin ẩn của người chơi (bài trên tay, bộ bài, thứ tự rút).
- `style_weights` là tham số tham khảo. Bản triển khai AI là **[CHƯA GIẢI QUYẾT]** (v0.8).
- Phong cách AI phản ánh nhân vật/thế lực (Master Prompt XIII), không chỉ khác độ khó.

---

## 9. VOICE VÀ ANIMATION PROFILE

Chỉ là liên kết tới asset trình diễn, nằm ngoài luật chơi.

- `voice_profile_ref` → mô tả giọng/âm sắc/phong cách thoại.
- `animation_profile_ref` → bộ chuyển động đặc trưng (tư thế, xuất hiện, thua trận).

C# Presentation Engine dùng các tham chiếu này. **C# không quyết định kết quả chiến đấu** (Master Prompt VIII.1, quy tắc 8 Phần XVI).

---

## 10. DANH SÁCH KIỂM TRA

**Nhân vật**
- [ ] Có xuất thân, động cơ, tính cách, lý tưởng, lịch sử.
- [ ] Có ít nhất 1 điểm yếu có hệ quả gameplay.
- [ ] Power Profile hợp lý, mỗi chỉ số có đường thể hiện hoặc `null`.
- [ ] Có bản sắc chiến đấu (`combat_identity`).
- [ ] Nhân vật quan trọng có thẻ/hiệu ứng đặc trưng.
- [ ] Không sao chép nhân vật/tên/chiêu thức từ tác phẩm có sẵn.
- [ ] Qua bài kiểm tra "bỏ tên và hình ảnh còn khác không".

**Sinh vật**
- [ ] Đủ 9 mục sinh thái và hành vi.
- [ ] Có điểm yếu khai thác được.
- [ ] Có vai trò trong thế giới.

**Boss**
- [ ] Mỗi phase có telegraph công khai và điểm yếu.
- [ ] Có tương tác luật chơi qua dữ liệu/Lua, không sửa engine.
- [ ] Phần thưởng và ý nghĩa cốt truyện rõ.
- [ ] Boss AI tuân thủ `player_visible_only`.
