# VẠN ĐẠO KỲ BÀN (萬道棋盤) — COSMOLOGY BIBLE

> Đường dẫn trong repo: `docs/CosmologyBible.md`
> Phiên bản tài liệu: 0.1.0
> Trạng thái: bản nền tảng đầu tiên

---

## 0. CÁCH ĐỌC TÀI LIỆU NÀY

### 0.1. Bốn nhãn trạng thái

Mọi mệnh đề quan trọng trong tài liệu mang một trong bốn nhãn. Không được tự nâng cấp nhãn khi chưa có quyết định ghi trong Changelog (mục 13).

| Nhãn | Ý nghĩa | Ai được thay đổi |
|---|---|---|
| **[CANON]** | Đã khóa. Mọi nội dung mới phải tuân thủ. | Chỉ qua Canon Change Request (mục 0.3) |
| **[ĐỀ XUẤT]** | Hướng thiết kế được khuyến nghị, chưa khóa. | Thay đổi khi có lý do thiết kế |
| **[THỬ NGHIỆM]** | Đang kiểm chứng bằng prototype hoặc playtest. Có thể bị bỏ. | Tự do, ghi lại kết quả |
| **[CHƯA GIẢI QUYẾT]** | Câu hỏi mở. Không được viết nội dung giả định câu trả lời. | Cần quyết định rõ ràng |

### 0.2. Quy tắc nguồn gốc

- Canon của tài liệu này đến từ Master Prompt (Phần I–XX). Phần nào được trích nguyên tinh thần từ Master Prompt thì ghi **[CANON]**.
- Phần do tài liệu này bổ sung để làm cho canon có thể triển khai (schema, bảng, ví dụ) mặc định là **[ĐỀ XUẤT]**.
- Các ví dụ thế giới trong Phụ lục A là **[THỬ NGHIỆM]**, chỉ để minh họa, không phải nội dung đã duyệt.

### 0.3. Canon Change Request

Muốn đổi một mệnh đề **[CANON]**, cần ghi: mệnh đề cũ, mệnh đề mới, lý do, nội dung hiện hữu bị ảnh hưởng, kế hoạch migration. Quyết định thuộc về chủ dự án.

---

## 1. NGUYÊN LÝ NỀN TẢNG

### 1.1. Các nguyên lý đã khóa **[CANON]**

1. **C-01.** Đại Vũ Trụ Vạn Đạo là tập hợp các thế giới, vũ trụ, chiều không gian và thực tại, không xác định được giới hạn.
2. **C-02.** Không có thế giới trung tâm mặc định.
3. **C-03.** Không có nền văn minh nào thống trị toàn bộ Đại Vũ Trụ.
4. **C-04.** Không có hệ thống tu luyện nào đúng với mọi thế giới.
5. **C-05.** Không có vị thần toàn năng mặc định đứng trên mọi quy luật. Mọi thần linh có giới hạn, điều kiện tồn tại và cơ chế quyền năng.
6. **C-06.** Mỗi thế giới có World Law Profile riêng. Quy luật của thế giới này không áp lên thế giới khác nếu chưa có cơ chế tương tác hợp lý.
7. **C-07.** Sức mạnh không được đánh giá chỉ bằng tên cảnh giới. Đánh giá bằng nhiều chỉ số độc lập (mục 8).
8. **C-08.** Ngoại lệ về sức mạnh không được biến thành quy tắc làm mất ý nghĩa chênh lệch.
9. **C-09.** Hai hệ thống sức mạnh gặp nhau phải qua Compatibility Model (mục 4).
10. **C-10.** Mọi cơ chế di chuyển liên giới phải có điều kiện kích hoạt, phạm vi, chi phí, rủi ro, giới hạn và hệ quả thất bại (mục 7).
11. **C-11.** Không tổ chức nào kiểm soát toàn bộ Đại Vũ Trụ. Mỗi tổ chức có mục tiêu, tài nguyên, giới hạn, thành viên và mâu thuẫn nội bộ.
12. **C-12.** "Hư Không" không được dùng làm lời giải thích tùy tiện. Mỗi hiện tượng có quy tắc và hệ quả nhất quán.
13. **C-13.** Cơ chế thời gian và nhân quả phải kiểm soát chặt để không phá cốt truyện và gameplay.
14. **C-14.** Không giải thích toàn bộ bí ẩn lớn ngay từ đầu. Hé lộ dần qua nhiều bản cập nhật.
15. **C-15.** Không dùng trực tiếp nhân vật, môn phái, võ công, bảo vật, địa danh, cốt truyện hay thiết kế nhận diện của tác phẩm có sẵn. Chỉ học tinh thần thể loại.
16. **C-16.** Nhân vật chính không mặc định là tồn tại mạnh nhất, và không có thế lực nào tự động phục tùng.
17. **C-17.** Hệ thống 15 cảnh giới tu tiên (Phàm Nhân → Tiên Đế) chỉ là hệ thống **mẫu** của một số thế giới, không phải quy luật chung.

### 1.2. Tôn chỉ **[CANON]**

> 「一念成道，萬法歸宗」 — Nhất niệm thành đạo, vạn pháp quy tông.

Lưu ý diễn giải: "quy tông" ở đây là tinh thần tổng hợp của nhiều con đường, **không** có nghĩa tất cả quy luật cuối cùng hợp nhất về một nguồn. Việc có hay không có nguồn gốc chung là câu hỏi mở (mục 11, M-02).

---

## 2. PHÂN LOẠI THẾ GIỚI (WORLD TAXONOMY)

Mỗi thế giới được mô tả bằng ba trục độc lập. Không trục nào là bảng xếp hạng sức mạnh.

### 2.1. Trục A — Quy mô tồn tại **[CANON]**

| Mã | Tên | Mô tả |
|---|---|---|
| `scale.tieu_gioi` | Tiểu Giới | Phạm vi nhỏ: một đại lục, hành tinh hoặc không gian khép kín |
| `scale.dai_gioi` | Đại Giới | Nhiều đại lục, nền văn minh, hệ sinh thái |
| `scale.tinh_gioi` | Tinh Giới | Nhiều hành tinh, tinh vực hoặc vùng không gian liên kết |
| `scale.vu_tru_gioi` | Vũ Trụ Giới | Thực tại có hệ không-thời gian tương đối hoàn chỉnh |
| `scale.da_vu_tru_vuc` | Đa Vũ Trụ Vực | Tập hợp nhiều vũ trụ có quan hệ hoặc quy luật tương tác |
| `scale.ngoai_tang` | Ngoại Tầng Thực Tại | Miền tồn tại không phân loại được bằng không gian thông thường |

### 2.2. Trục B — Bản chất thế giới **[CANON]**

Một thế giới mang một hoặc nhiều bản chất. Không giới hạn số lượng.

| Mã | Tên | Trọng tâm |
|---|---|---|
| `nature.vo_hiep` | Võ hiệp | Nội công, ngoại công, kinh mạch, chiêu thức |
| `nature.tien_hiep` | Tiên hiệp | Linh khí, linh căn, công pháp, cảnh giới, thiên kiếp |
| `nature.huyen_huyen` | Huyền huyễn | Huyết mạch, ma pháp, nguyên tố, thần lực, chủng tộc |
| `nature.than_thoai` | Thần thoại | Thần linh, tín ngưỡng, thần quyền, thực thể cổ |
| `nature.ma_dao` | Ma đạo | Tà thuật, huyết tế, cấm pháp, linh hồn |
| `nature.co_quan` | Cơ quan thuật | Máy móc, cơ quan, luyện khí, tạo vật |
| `nature.huyen_bi` | Huyền bí | Nguyền rủa, nghi thức, dị tượng, tri thức cấm |
| `nature.khong_thoi_gian` | Không-thời gian | Thời gian phi tuyến, chiều không gian, nhân quả |
| `nature.sinh_thai_di_gioi` | Sinh thái dị giới | Dạng sống và hệ sinh thái khác thường |
| `nature.hon_hop` | Hỗn hợp | Nhiều hệ cùng tồn tại và tương tác |

Một thế giới `nature.hon_hop` bắt buộc liệt kê các bản chất thành phần và quan hệ tương thích giữa chúng (mục 4).

### 2.3. Trục C — Quy luật vận hành **[CANON]**

Quy định bởi World Law Profile (mục 3).

### 2.4. Các miền tiêu biểu **[CANON]** (không đầy đủ, không có thứ tự)

Giang Hồ Nhân Gian · Linh Khí Tu Chân Giới · Vạn Tộc Huyền Huyễn Giới · Thần Thoại Cổ Giới · Dị Giới Huyền Bí · Cổ Đại Di Tích Giới · Hư Không và Ngoại Tầng.

Ràng buộc nội dung của từng miền:

- **Giang Hồ Nhân Gian** không mặc định có tiên nhân hay thần tiên.
- **Thần Thoại Cổ Giới** buộc mọi thần có giới hạn (C-05).
- **Hư Không và Ngoại Tầng** buộc mọi hiện tượng có quy tắc (C-12).

### 2.4.1. Cách một miền ánh xạ sang gameplay **[ĐỀ XUẤT]**

| Miền | Cơ chế khác biệt gợi ý | Rủi ro thiết kế cần tránh |
|---|---|---|
| Giang Hồ Nhân Gian | Danh tiếng, thế trận, khắc chế kỹ thuật, ám khí/độc | Thành "tu tiên giảm cấp" |
| Linh Khí Tu Chân | Tài nguyên tu luyện, đột phá có rủi ro | Chỉ là bảng cảnh giới |
| Vạn Tộc Huyền Huyễn | Huyết mạch, tương khắc chủng tộc | Trùng lặp với tu tiên |
| Thần Thoại Cổ Giới | Tín ngưỡng như tài nguyên, giao ước | Thần quá mạnh vô điều kiện |
| Dị Giới Huyền Bí | Quy tắc ẩn, suy luận, nghi thức | Quy tắc tùy tiện, không công bằng |
| Cổ Đại Di Tích | Cơ quan, phong ấn, giải đố trong trận | Thiếu nhất quán công nghệ |
| Hư Không/Ngoại Tầng | Luật chơi biến dạng theo từng trận | Dùng làm cớ giải thích mọi thứ |

### 2.5. Archetype thế giới **[CANON]**

Giang hồ tranh bá · Tiên môn tranh đạo · Cổ đại thần thoại · Vạn tộc chiến tranh · Bí cảnh thám hiểm · Cấm địa sinh tồn · Cổ đại di tích · Huyền bí điều tra · Ma giới xâm lấn · Thần linh giáng thế · Vũ trụ tan rã · Chiến tranh giữa các nền văn minh · Sinh vật tiến hóa · Thế giới bị nguyền rủa · Vùng đất không có thời gian.

Mã đề xuất: `archetype.<slug>`, ví dụ `archetype.cam_dia_sinh_ton`.

---

## 3. WORLD LAW PROFILE

### 3.1. Mục đích **[CANON]**

Mỗi thế giới có một World Law Profile mô tả quy luật vận hành. Profile là dữ liệu, được đọc bởi Duel Engine để áp dụng **luật chơi của thế giới** (qua các Active Effect thế giới), không phải để C# tự diễn giải.

### 3.2. Mười hai lĩnh vực quy luật **[CANON]**

1. Vật chất
2. Năng lượng
3. Linh hồn
4. Sinh tử
5. Thời gian
6. Không gian
7. Nhân quả
8. Tu luyện
9. Ma pháp / võ học
10. Triệu hồi và triệu chứng siêu nhiên
11. Hồi phục và tái sinh
12. Phá hủy

### 3.3. Cấu trúc một lĩnh vực **[ĐỀ XUẤT]**

Mỗi lĩnh vực được khai báo bằng cùng một khuôn để dễ validate và dễ so sánh giữa các thế giới:

```json
{
  "domain": "soul",
  "exists": true,
  "summary": "Mô tả một câu, người đọc phải hiểu được.",
  "rules": [
    { "id": "soul.001", "statement": "Điều luật cụ thể, kiểm chứng được.", "engine_hook": "none" }
  ],
  "limits": ["Giới hạn bắt buộc, không để trống."],
  "gameplay_effects": ["world_effect.soul_absorb_memory"],
  "interworld_behavior": "block | translate | pass_through | unknown",
  "status": "canon | proposal | experimental | open"
}
```

Quy tắc:

- `exists: false` là hợp lệ (ví dụ thế giới không có linh hồn theo nghĩa thông thường). Khi đó `rules` mô tả điều thay thế, hoặc ghi rõ "không có gì thay thế".
- `limits` không được rỗng khi `exists: true`.
- `engine_hook` chỉ trỏ tới Active Effect đã đăng ký trong Content Registry. Không viết logic trong dữ liệu thế giới.
- `interworld_behavior` quyết định điều gì xảy ra khi thực thể từ thế giới khác mang quy luật vào (mục 4 và 7).

### 3.4. Hồ sơ rút gọn

Dùng trong bảng so sánh nhanh, UI chọn thế giới, và kiểm tra tương thích:

```
spirit_qi:      none | thin | normal | dense | volatile
internal_force: none | possible | native
soul:           absent | present | consumable | tradable
revival:        forbidden | costly | normal | native
time_ratio:     số thực dương (so với thế giới tham chiếu của phiên chơi, mục 6)
space:          bounded | layered | extra_dimensions | sealed_regions
causality:      linear | delayed | interferable | tradable | branching
```

**[ĐỀ XUẤT]** Các giá trị enum ở trên là khởi đầu. Có thể mở rộng nhưng phải ghi vào schema và migration.

### 3.5. Phân biệt luật thế giới và luật trận đấu **[ĐỀ XUẤT]**

- **Luật trận đấu** (Phần VI Master Prompt): turn, phase, resource, chain. Cố định cho mọi thế giới.
- **Luật thế giới**: sửa đổi trận đấu thông qua các **World Effect** (Active Effect gắn với thế giới). Ví dụ "pháp thuật chỉ hoạt động khi có người chứng kiến" là một World Effect đặt điều kiện lên việc kích hoạt Thần Thông.

World Effect do C++ Duel Engine xử lý như mọi Continuous Effect khác. C# không tự áp dụng.

---

## 4. COMPATIBILITY MODEL

### 4.1. Bảy loại tương tác **[CANON]**

| Mã | Tên | Ý nghĩa |
|---|---|---|
| `compat.compatible` | Tương thích | Hai hệ vận hành cùng nhau |
| `compat.conditional` | Tương thích có điều kiện | Cần vật dẫn, môi trường hoặc kỹ thuật chuyển đổi |
| `compat.neutral` | Trung lập | Không ảnh hưởng đáng kể |
| `compat.conflict` | Xung đột | Năng lượng hoặc quy luật triệt tiêu lẫn nhau |
| `compat.counter` | Khắc chế | Một bên có lợi thế đặc biệt trước bên kia |
| `compat.mutation` | Biến dị | Tiếp xúc tạo ra dạng sức mạnh mới |
| `compat.incompatible` | Không thể tương tác | Không có nền tảng chung để tác động trực tiếp |

### 4.2. Quy tắc bắt buộc **[CANON]**

Mọi tương tác phải có **lý do, giới hạn và hệ quả** (C-09).

### 4.3. Bản ghi tương thích **[ĐỀ XUẤT]**

Quan hệ được lưu theo cặp có hướng, vì khắc chế thường bất đối xứng.

```json
{
  "id": "compat.noi_luc__linh_luc",
  "from_system": "system.noi_luc",
  "to_system": "system.linh_luc",
  "type": "compat.conditional",
  "direction": "bidirectional",
  "reason": "Hai dạng năng lượng vận hành qua kênh dẫn khác nhau.",
  "conditions": ["Cần vật dẫn chuyển đổi hoặc kỹ thuật riêng."],
  "limits": ["Hiệu suất chuyển đổi tối đa theo công thức của vật dẫn."],
  "consequence_on_failure": "Phản phệ: người dùng chịu sát thương nội thương.",
  "engine_modifier": "world_effect.convert_penalty",
  "status": "proposal"
}
```

### 4.4. Ví dụ minh họa **[ĐỀ XUẤT]**

Các ví dụ dưới đây là từ Master Prompt, được chuẩn hóa thành bản ghi.

| Cặp | Loại | Lý do / giới hạn |
|---|---|---|
| Nội lực ↔ Linh lực | `conditional` hoặc `incompatible` | Không tương thích trực tiếp. Cần vật dẫn mới chuyển đổi. |
| Nội công trong thế giới không linh khí | `compatible` với môi trường | Nội công tự vận hành, không phụ thuộc linh khí. |
| Thần lực ↔ Tín ngưỡng | `conditional` | Thần lực phụ thuộc lượng tín ngưỡng hiện hữu. |
| Ma pháp ↔ Môi trường | `conditional` | Cần ký hiệu, ngôn ngữ hoặc điều kiện môi trường. |
| Kiếm ý ↔ Linh hồn | `compatible` (tác động được) | Kiếm ý có thể tác động linh hồn. |
| Kiếm ý ↔ Quy luật thời gian | `incompatible` | Kiếm ý không phá hủy trực tiếp quy luật thời gian. |

### 4.5. Thứ tự áp dụng khi nhiều quan hệ cùng xảy ra **[ĐỀ XUẤT]**

Khi một chiêu thức đi qua nhiều lớp (hệ thống của người dùng, hệ thống của mục tiêu, môi trường thế giới), xử lý theo thứ tự:

1. Kiểm tra `incompatible` — nếu có, hiệu ứng trực tiếp không áp dụng, nhưng hiệu ứng gián tiếp (ví dụ phá môi trường) vẫn có thể.
2. Áp dụng `conditional` — kiểm tra điều kiện, nếu không đạt thì coi như `conflict` hoặc `incompatible` theo bản ghi.
3. Áp dụng `conflict` và `counter` — điều chỉnh sức mạnh theo công thức đã khai báo.
4. Áp dụng `mutation` — chỉ khi có bản ghi `mutation` tường minh, tạo hiệu ứng mới theo bản ghi.
5. `neutral` — không làm gì.

Thứ tự này do C++ Duel Engine xử lý như một bước trong Continuous Effect Recalculation. **[THỬ NGHIỆM]** cần đo thực tế khi có Duel Engine.

### 4.6. Giới hạn chống lạm dụng **[ĐỀ XUẤT]**

- `compat.mutation` phải khai báo rõ sản phẩm biến dị là gì, tồn tại bao lâu, ai được hưởng. Không được dùng như "thẻ thần kỳ" tự do.
- Không cho phép chuỗi `conditional` bắc cầu để tạo ra tương thích với mọi hệ. Mỗi cặp cần bản ghi riêng.
- Thiếu bản ghi cho một cặp ⇒ mặc định `compat.incompatible` (an toàn), **không** mặc định `compatible`.

---

## 5. QUAN HỆ GIỮA CÁC THẾ GIỚI

### 5.1. Các dạng quan hệ **[CANON]**

Hoàn toàn độc lập · Chung nguồn gốc · Quan hệ lịch sử · Giao thương · Chiến tranh · Thuộc địa · Giao thoa văn hóa · Dung hợp · Xung đột quy luật · Bị cô lập · Biến mất.

### 5.2. Bản ghi quan hệ **[ĐỀ XUẤT]**

Quan hệ là dữ liệu riêng, không nhúng trong hồ sơ thế giới, vì nó có thể thay đổi theo sự kiện.

```json
{
  "id": "relation.world_a__world_b",
  "worlds": ["world.a", "world.b"],
  "types": ["relation.trade"],
  "established_by": "event.example_001",
  "state": "active",
  "channels": ["travel.example_gate"],
  "tension": 2,
  "notes": "Giải thích bằng một đoạn ngắn.",
  "status": "experimental"
}
```

Quy tắc:

- Một cặp thế giới có thể có nhiều loại quan hệ cùng lúc (ví dụ giao thương và xung đột quy luật).
- `state` ∈ {`active`, `dormant`, `severed`, `unknown`}.
- Không có bản ghi quan hệ ⇒ mặc định **hoàn toàn độc lập**, **không** mặc định có đường đi.
- Quan hệ chung nguồn gốc chỉ được ghi khi nguồn gốc đó được quyết định canon (M-02 hiện là **[CHƯA GIẢI QUYẾT]**). Trong thời gian đó chỉ ghi dạng "có dấu hiệu".

### 5.3. Biến mất và dung hợp **[ĐỀ XUẤT]**

Hai trạng thái đặc biệt cần xử lý dữ liệu rõ ràng:

- **Thế giới biến mất:** hồ sơ giữ nguyên, đặt `lifecycle: vanished`. Nội dung (thẻ, nhân vật) liên quan **không bị xóa**. Chúng trở thành di vật hoặc ký ức trong thế giới khác. Điều này tránh phá dữ liệu cũ.
- **Dung hợp:** tạo hồ sơ thế giới mới tham chiếu hai thế giới gốc (`derived_from`), kèm World Law Profile mới, không tự động cộng gộp quy luật.

---

## 6. MÔ HÌNH THỜI GIAN, KHÔNG GIAN VÀ NHÂN QUẢ

### 6.1. Thời gian **[CANON]**

Có thể tồn tại: thời gian tuyến tính; nhanh/chậm; vùng bất động; vòng lặp; dòng phân nhánh; khu vực bất ổn.

### 6.2. Triển khai thời gian cho gameplay **[ĐỀ XUẤT]**

Để không phá cốt truyện và gameplay (C-13), thời gian được mô hình hóa ở hai tầng:

**Tầng cuộc thám hiểm (Expedition):** mỗi thế giới có `time_ratio` so với "đồng hồ phiên chơi". Thời gian chỉ ảnh hưởng tới:
- Thọ nguyên và tuổi thọ của nhân vật / thế lực theo dõi.
- Sự kiện thế giới (world events) chạy theo đồng hồ của chính thế giới đó.
- Tài nguyên tái sinh.

Không dùng `time_ratio` để cho phép người chơi "farm vô hạn" bằng cách ở lại thế giới thời gian chậm. Mọi lợi ích từ chênh lệch thời gian phải có trần được khai báo.

**Tầng trận đấu (Duel):** thời gian chỉ là **lượt (turn)**. Các hiệu ứng thời gian (làm chậm, tua nhanh, vòng lặp) phải được hiện thực bằng hiệu ứng lên turn, phase, hoặc zone, không tạo trạng thái lưu hồi ngược thật sự. Điều này giữ cho Duel Engine deterministic và replay được (Phần VI.5 Master Prompt).

### 6.3. Phân loại hiệu ứng thời gian trong trận **[ĐỀ XUẤT]**

| Hiệu ứng | Hiện thực bằng | Giới hạn bắt buộc |
|---|---|---|
| Bỏ qua lượt | Gắn cờ lên Turn | Có điều kiện hủy bỏ |
| Hành động thêm | Cấp thêm Action Phase | Giới hạn số lần/lượt |
| Trì hoãn hiệu ứng | Delayed Effect có đếm turn | Phải hiển thị cho người chơi |
| Vòng lặp | Lặp một Phase có trần | Trần cứng, chống vòng vô hạn |
| Hồi tưởng | Đưa thẻ từ Graveyard/Exile | Không phục hồi toàn bộ state cũ |

Vòng lặp vô hạn là lỗi cần được engine phát hiện (Phần VI.6), không phải tính năng.

### 6.4. Không gian **[CANON]**

Hữu hạn hoặc vô hạn; cong hoặc phân lớp; có chiều phụ; bị phong ấn; có vùng không thể tiếp cận.

**[ĐỀ XUẤT]** Trong trận đấu, "không gian" được hiện thực bằng zone và quan hệ vị trí giữa các zone (ví dụ Field, Support Zone, Summon Zone). Không gian phụ có thể là zone bổ sung do World Effect cấp. Số lượng zone bổ sung được đóng khung để UI trình bày được.

### 6.5. Nhân quả **[CANON]**

Có thể: tuyến tính, trì hoãn, bị can thiệp, trao đổi, chia nhánh, để lại nghịch lý.

**[ĐỀ XUẤT]** Quy tắc nghịch lý: nghịch lý không được tạo trạng thái engine không xác định. Engine phải có quy tắc giải quyết cố định (ví dụ "hiệu ứng thay thế được áp dụng trước"). Nghịch lý trong cốt truyện được xử lý bằng **cấu trúc kể chuyện** (sự kiện, lựa chọn), không bằng hành vi engine mơ hồ.

---

## 7. DI CHUYỂN LIÊN GIỚI

### 7.1. Các phương thức **[CANON]**

Cổng không gian · Trận pháp truyền tống · Cổ vật · Bí cảnh liên giới · Đường hầm không-thời gian · Thần thông · Giao ước · Phương tiện đặc thù · Sinh vật vượt giới · Sự kiện giao thoa thực tại.

### 7.2. Yêu cầu bắt buộc **[CANON]**

Mỗi phương thức phải có: điều kiện kích hoạt, phạm vi, chi phí, rủi ro, giới hạn, hệ quả khi thất bại (C-10).

### 7.3. Bản ghi phương thức **[ĐỀ XUẤT]**

```json
{
  "id": "travel.example_gate",
  "method": "travel_method.space_gate",
  "name_key": "travel.example_gate.name",
  "endpoints": [
    { "world": "world.a", "location": "loc.a.gate_site" },
    { "world": "world.b", "location": "loc.b.gate_site" }
  ],
  "directionality": "bidirectional",
  "activation_conditions": ["Có chìa khóa cổ vật relic.example_key."],
  "scope": "individual | party | army | cargo",
  "cost": { "resource": "res.example", "amount": 3 },
  "risks": ["Mất một phần ký ức ngẫu nhiên khi qua cổng."],
  "limits": ["Mở tối đa một lần mỗi chu kỳ thế giới."],
  "failure_consequences": ["Bị lạc vào miền đệm, mở sự kiện nguy hiểm."],
  "law_filtering": "Quy luật của người đi qua bị ép về mức tương thích của thế giới đích.",
  "stability": "stable | decaying | one_way | single_use",
  "status": "experimental"
}
```

### 7.4. Quy tắc áp dụng sau khi qua giới **[ĐỀ XUẤT]**

Đây là điểm dễ phá cân bằng nhất, cần được quy định trước khi viết nội dung liên giới.

1. **Lọc quy luật:** khi một thực thể đến thế giới đích, các năng lực của nó được kiểm bằng Compatibility Model với hệ thống của thế giới đích.
2. **Hệ không tương thích bị vô hiệu hóa hoặc suy yếu** trong thế giới đích, nhưng **không bị xóa** khỏi dữ liệu người chơi.
3. **Biến dị** chỉ xảy ra qua bản ghi tường minh (mục 4.6).
4. **Không mang tài nguyên đặc thù** qua giới nếu bản ghi quy định không cho.
5. Người chơi luôn nhìn thấy trước **bản xem trước hệ quả** (preview) trước khi quyết định đi qua, nhằm đảm bảo quyết định có ý nghĩa (Phần XII.2).

### 7.5. Hạn chế đi tự do **[CANON]**

Không cho nhân vật đi mọi thế giới tự do không lý do hay giới hạn. Mọi thế giới có **Entry Conditions** và **Exit Conditions** trong hồ sơ (mục 4.2 của Master Prompt).

---

## 8. PHÂN LOẠI HỆ THỐNG SỨC MẠNH

### 8.1. Mười lăm chỉ số độc lập **[CANON]**

1. Công phá
2. Phòng ngự
3. Tốc độ
4. Phản xạ
5. Thân pháp
6. Khả năng chịu đựng
7. Năng lượng dự trữ
8. Khả năng điều khiển năng lượng
9. Kỹ thuật chiến đấu
10. Kinh nghiệm
11. Tri thức
12. Khả năng khắc chế
13. Khả năng tương thích với môi trường
14. Quyền năng đặc thù
15. Khả năng tương tác với quy luật thế giới

### 8.2. Nguyên tắc đánh giá **[CANON]**

- Không xếp hạng bằng tên cảnh giới (C-07).
- Một chủ thể yếu hơn có thể thắng khi đối thủ bị giới hạn, bị khắc chế, bị thương/độc, hoặc có chuẩn bị chiến thuật (C-08).
- Ngoại lệ không được thành quy tắc.

### 8.3. Triển khai trong gameplay **[ĐỀ XUẤT]**

Không biến 15 chỉ số thành 15 con số trên mỗi lá bài. Tách ba tầng:

| Tầng | Mục đích | Nơi lưu |
|---|---|---|
| **Power Profile** (15 chỉ số) | Thiết kế, tài liệu, so sánh nhân vật và sinh vật | Dữ liệu nhân vật/sinh vật |
| **Combat Stats** (vài chỉ số) | Trận đấu: ví dụ Công, Thủ, Tốc, và các thuộc tính đặc thù | Dữ liệu thẻ |
| **Keywords và hiệu ứng** | Thể hiện khắc chế, môi trường, quyền năng | Keyword + Lua |

Quy tắc ánh xạ: mỗi chỉ số trong Power Profile **phải** có đường thể hiện trong gameplay (bằng Combat Stat, keyword hoặc hiệu ứng), nếu không thì chỉ số đó không có ý nghĩa và cần loại bỏ khỏi hồ sơ nhân vật đó. **[THỬ NGHIỆM]** Tinh chỉnh khi có playtest.

### 8.4. Bản ghi hệ thống sức mạnh **[ĐỀ XUẤT]**

```json
{
  "id": "system.example",
  "name_key": "system.example.name",
  "world_scope": ["world.example"],
  "category": "power_category.martial",
  "source": "Nguồn năng lượng/nguyên lý",
  "progression": { "kind": "tiered | continuous | none | non_linear", "tiers": [] },
  "strengths": ["..."],
  "weaknesses": ["..."],
  "requirements": ["..."],
  "compat_refs": ["compat.noi_luc__linh_luc"],
  "gameplay_expression": ["keyword.tu_luc", "resource.dao_nguyen"],
  "status": "proposal"
}
```

### 8.5. Cảnh giới mẫu **[CANON — chỉ là mẫu]**

15 cảnh giới: Phàm Nhân, Luyện Khí, Trúc Cơ, Kim Đan, Nguyên Anh, Hóa Thần, Luyện Hư, Hợp Thể, Đại Thừa, Độ Kiếp, Chân Tiên, Kim Tiên, Thái Ất, Đại La, Tiên Đế.

Quy định:

- Chỉ áp dụng cho thế giới khai báo `progression.kind = tiered` với bộ cảnh giới này.
- Mỗi cảnh giới phải có: điều kiện đạt, thay đổi năng lực, tài nguyên cần, rủi ro đột phá, giới hạn, tác động tới lối chơi (Phần III.2).
- Cảnh giới là **một** nguồn thông tin về sức mạnh, không phải thước đo duy nhất.

### 8.6. Các con đường sức mạnh **[CANON]**

Võ đạo, Tu tiên, Dị đạo và các con đường khác (Thần đạo, Tín ngưỡng, Huyết mạch, Ma pháp, Cơ quan thuật, Luyện kim, Cổ thuật, Nguyền rủa, Tiến hóa sinh học, Tri thức và trí tuệ). Danh mục chi tiết giữ nguyên theo Master Prompt Phần III.3.

**[ĐỀ XUẤT]** Mỗi con đường phải trả lời ba câu hỏi trước khi được đưa vào nội dung:

1. Nó **khác** các con đường khác ở **cơ chế** nào (không chỉ khác tên)?
2. Nó **mạnh** trong tình huống nào?
3. Nó **yếu** trong tình huống nào, và đối thủ khai thác ra sao?

---

## 9. PHÂN LOẠI THẾ LỰC

### 9.1. Loại tổ chức **[ĐỀ XUẤT]**

| Mã | Loại | Ví dụ chức năng |
|---|---|---|
| `faction.sect` | Môn phái / tông môn | Truyền thừa, đào tạo, bí truyền |
| `faction.clan` | Gia tộc / thế gia / cổ tộc | Huyết mạch, tài sản, danh vọng |
| `faction.guild` | Bang hội | Nghề nghiệp, thương mại, bảo kê |
| `faction.state` | Triều đình / quốc gia / đế chế | Pháp luật, quân sự, thuế |
| `faction.religion` | Giáo hội / thần điện | Tín ngưỡng, giáo lý, giao ước |
| `faction.underworld` | Thế lực ngầm | Sát thủ, buôn lậu, tình báo |
| `faction.academy` | Học viện / hội nghiên cứu | Tri thức, thí nghiệm |
| `faction.species` | Tộc / liên minh sinh vật | Sinh tồn, lãnh thổ |
| `faction.interworld` | Tổ chức xuyên giới | Xem 9.3 |

### 9.2. Bản ghi thế lực **[CANON — danh mục trường]**

Danh mục trường (ID, tên, loại, thế giới xuất phát, lịch sử, triết lý, mục tiêu, cấp bậc, lãnh đạo, thành viên nổi bật, hệ thống sức mạnh, tài nguyên, kẻ thù, đồng minh, quan hệ với người chơi, bộ bài đặc trưng, cơ chế gameplay, nhiệm vụ, bí mật nội bộ) đã khóa theo Master Prompt Phần IV.4.

**Quy tắc khác biệt [CANON]:** không tạo môn phái chỉ khác tên nhưng cùng chức năng và lối chơi. Mỗi thế lực phải trả lời được: *"Lối chơi của thế lực này khác thế lực khác ở đâu?"*

### 9.3. Tổ chức xuyên giới **[CANON — mẫu] + [ĐỀ XUẤT]**

Các dạng có thể có: thương hội liên giới, hội đấu giá cổ vật, tổ chức săn tiền thưởng, hội nghiên cứu di tích, liên minh bảo vệ thế giới, tổ chức buôn bán bí mật, người săn sinh vật dị giới, thế lực thao túng lịch sử, tổ chức nghiên cứu quy luật.

Yêu cầu bắt buộc cho mọi tổ chức xuyên giới (C-11):

- Phạm vi hoạt động là **danh sách thế giới cụ thể**, không phải "mọi nơi".
- Mục tiêu, tài nguyên, giới hạn, thành viên.
- **Mâu thuẫn nội bộ** (ít nhất một).
- Phải bị giới hạn bởi quy tắc di chuyển liên giới (mục 7). Không có "tổ chức đi lại tự do".

---

## 10. QUY TẮC SINH NỘI DUNG (CONTENT GENERATION RULES)

### 10.1. Bài kiểm tra bản sắc **[ĐỀ XUẤT]**

Trước khi chấp nhận một thế giới, thế lực, nhân vật hoặc thẻ mới, nội dung phải vượt qua các câu hỏi:

1. **Đổi tên:** nếu thay tên bằng một tên khác, nội dung có còn khác biệt rõ với nội dung hiện có không? Nếu không → từ chối (Quy tắc 2 Phần XVI).
2. **Quy luật:** nội dung dựa trên quy luật nào trong World Law Profile? Có tôn trọng quy luật đó không?
3. **Gameplay:** nó mang lại lối chơi hoặc quyết định **khác** điều gì?
4. **Giới hạn:** nó yếu ở đâu, bị khắc chế bởi cái gì?
5. **IP:** có phần nào lấy trực tiếp từ tác phẩm có sẵn không? Nếu có → loại bỏ (C-15).
6. **Canon:** có phần nào giả định câu trả lời cho câu hỏi **[CHƯA GIẢI QUYẾT]** không? Nếu có → viết lại.

### 10.2. Điều không được làm **[CANON]**

- Tạo hàng loạt nội dung bằng cách đổi tên và tăng chỉ số.
- Để các thế giới mất bản sắc.
- Phá quy luật đã thiết lập mà không có Canon Change Request.
- Giải thích bí ẩn lớn quá sớm.
- Biến cảnh giới thành thước đo duy nhất.

### 10.3. Quy trình thêm nội dung **[ĐỀ XUẤT]**

1. Chọn thế giới và đọc World Law Profile của nó.
2. Viết nội dung với nhãn trạng thái ban đầu là `experimental`.
3. Chạy bài kiểm tra bản sắc (10.1).
4. Chạy Content Validation (xem `ContentPipeline.md`).
5. Playtest/balance (khi đã có Duel Engine).
6. Chỉ sau đó mới nâng nhãn lên `proposal` hoặc `canon`.

### 10.4. Nhãn trạng thái cho dữ liệu nội dung **[ĐỀ XUẤT]**

Mọi entity trong `content/` mang trường `status` ∈ {`canon`, `proposal`, `experimental`, `open`}. Bản phát hành (release) chỉ đóng gói entity `canon`, trừ khi bật chế độ thử nghiệm có ghi rõ. Điều này đáp ứng Quy tắc 10 Phần XVI (không đưa nội dung chưa kiểm thử vào bản phát hành).

---

## 11. BÍ ẨN MỞ (OPEN MYSTERIES)

Tất cả câu hỏi dưới đây là **[CHƯA GIẢI QUYẾT]**. Nội dung mới **không được** giả định câu trả lời. Nội dung chỉ được tạo **manh mối** tuân thủ mục 11.2.

| ID | Câu hỏi |
|---|---|
| M-01 | Vì sao có nhiều hệ thống quy luật khác nhau? |
| M-02 | Các thế giới có thực sự độc lập? Có tồn tại nguồn gốc chung? |
| M-03 | Vì sao một số thế giới biến mất? |
| M-04 | Ai hoặc điều gì tạo ra các di tích cổ đại? |
| M-05 | Các nền văn minh đầu tiên đã biến mất như thế nào? |
| M-06 | Có tồn tại thực tại nằm ngoài nhận thức không? |
| M-07 | Các hệ thống tu luyện có thể phát triển đến giới hạn nào? |
| M-08 | Có thể vượt qua giới hạn của chính quy luật thế giới không? |

### 11.1. Quản lý mạch hé lộ **[ĐỀ XUẤT]**

Mỗi bí ẩn có bản ghi riêng với các **lớp hé lộ**, để nhiều bản cập nhật có thể mở rộng mà không mâu thuẫn:

```json
{
  "id": "mystery.m04_ancient_ruins_origin",
  "question": "Ai hoặc điều gì tạo ra những di tích cổ đại?",
  "status": "open",
  "revealed_layers": [],
  "planned_layers": ["Lớp 1: dấu hiệu", "Lớp 2: dấu hiệu mâu thuẫn", "Lớp 3: ..."],
  "hard_constraints": ["Các điều mọi manh mối đều không được mâu thuẫn."],
  "forbidden_early_answers": ["Không được xác nhận X trước bản vN."]
}
```

### 11.2. Quy tắc viết manh mối **[ĐỀ XUẤT]**

- Một manh mối phải **phù hợp với nhiều đáp án khả dĩ** (không loại trừ sớm).
- Không đưa manh mối mâu thuẫn với `hard_constraints`.
- Mỗi manh mối ghi `mystery_refs` để theo dõi, tránh "manh mối mồ côi".
- Cấm dùng "Hư Không" như câu trả lời (C-12).

---

## 12. DANH MỤC CHƯA GIẢI QUYẾT VỀ THIẾT KẾ

Các điểm này **cần chủ dự án quyết định** trước khi khóa. Tài liệu này không tự quyết.

| ID | Vấn đề | Lựa chọn khả dĩ | Khuyến nghị tạm thời |
|---|---|---|---|
| D-01 | "Thế giới tham chiếu" cho `time_ratio` | Thế giới khởi đầu / đồng hồ phiên chơi trừu tượng | Đồng hồ phiên chơi trừu tượng (tránh bất kỳ thế giới nào thành trung tâm, C-02) |
| D-02 | Hồi sinh có là cơ chế gameplay phổ quát không | Có / chỉ theo thế giới | Chỉ theo thế giới (khớp ví dụ "thế giới không cho hồi sinh") |
| D-03 | Mức chi tiết tối thiểu của World Law Profile cho một thế giới được vào bản phát hành | 12 lĩnh vực đầy đủ / chỉ lĩnh vực liên quan gameplay | Đủ 12 lĩnh vực nhưng cho phép `exists:false`, `summary` ngắn |
| D-04 | Có cho phép người chơi tạo thế giới (mod) không | Có / không / sau v1.0 | Hoãn, ngoài phạm vi hiện tại |
| D-05 | Ngôn ngữ gốc của dữ liệu nội dung | Tiếng Việt / tiếng Anh | Khóa bằng `name_key` + localization (xem ContentPipeline); ngôn ngữ nguồn do chủ dự án chọn |

---

## 13. CHANGELOG TÀI LIỆU

| Phiên bản | Nội dung |
|---|---|
| 0.1.0 | Bản đầu. Hệ thống hóa canon từ Master Prompt, bổ sung schema và quy tắc ở dạng [ĐỀ XUẤT], đánh dấu ví dụ thế giới là [THỬ NGHIỆM], liệt kê câu hỏi [CHƯA GIẢI QUYẾT]. |

---

## PHỤ LỤC A — THẾ GIỚI MẪU **[THỬ NGHIỆM]**

> Ba hạt giống dưới đây **chỉ minh họa** cách dùng World Law Profile và Compatibility Model. Chúng là nội dung nguyên bản, được tạo từ các ví dụ quy luật trong Master Prompt (Phần II.2). Không phải nội dung đã duyệt. Có thể bị loại bỏ hoặc viết lại.

### A.1. `world.tan_lo` — Tàn Lô Giới

- Quy mô: Đại Giới. Bản chất: Võ hiệp + Cơ quan thuật.
- Điểm nhấn quy luật: **không có linh khí**, nhưng nội lực tồn tại. Nội lực sinh từ "hỏa tâm" trong cơ thể, cạn dần theo thời gian.
- Gameplay gợi ý: tài nguyên nội lực **không hồi phục tự nhiên** trong trận; phải đánh đổi giữa dốc sức và giữ lực.
- Điểm yếu thế giới: khách từ thế giới linh khí bị suy yếu mạnh (`compat.incompatible` giữa linh lực và môi trường).

### A.2. `world.ky_uc_hai` — Ký Ức Hải

- Quy mô: Tiểu Giới. Bản chất: Sinh thái dị giới + Huyền bí.
- Điểm nhấn quy luật: sinh vật mạnh lên bằng **hấp thụ ký ức**. Ký ức là tài nguyên có thể mất.
- Gameplay gợi ý: bài hấp thụ nâng chỉ số nhưng làm mất thẻ "ký ức" khỏi bộ bài trong cuộc thám hiểm.
- Rủi ro thiết kế: cần ngăn "thắng bằng cách xóa ký ức đối thủ" thành đòn tất thắng. Phải có giới hạn.

### A.3. `world.vo_chung_thanh` — Vô Chứng Thành

- Quy mô: Tiểu Giới. Bản chất: Huyền bí.
- Điểm nhấn quy luật: **pháp thuật chỉ hoạt động khi có người chứng kiến**.
- Gameplay gợi ý: World Effect đặt điều kiện lên việc kích hoạt Thần Thông. Cần định nghĩa chính xác "chứng kiến" là gì trong trận (ví dụ: có sinh linh đối phương hoặc trung lập ở Field).
- Rủi ro thiết kế: định nghĩa mơ hồ sẽ sinh tranh cãi luật. Phải có định nghĩa engine rõ ràng trước khi dùng.

### A.4. Ví dụ World Law Profile rút gọn cho `world.tan_lo` **[THỬ NGHIỆM]**

```json
{
  "world_id": "world.tan_lo",
  "scale": "scale.dai_gioi",
  "nature": ["nature.vo_hiep", "nature.co_quan"],
  "summary_profile": {
    "spirit_qi": "none",
    "internal_force": "native",
    "soul": "absent",
    "revival": "forbidden",
    "time_ratio": 1.0,
    "space": "bounded",
    "causality": "linear"
  },
  "law_domains": [
    {
      "domain": "energy",
      "exists": true,
      "summary": "Chỉ có nội lực sinh từ hỏa tâm; không có linh khí.",
      "rules": [
        { "id": "energy.001", "statement": "Nội lực không hồi phục tự nhiên trong trận.", "engine_hook": "world_effect.tan_lo_no_regen" }
      ],
      "limits": ["Nội lực cạn dần theo năm tháng, không cộng dồn vô hạn."],
      "gameplay_effects": ["world_effect.tan_lo_no_regen"],
      "interworld_behavior": "block",
      "status": "experimental"
    },
    {
      "domain": "soul",
      "exists": false,
      "summary": "Không tồn tại linh hồn theo nghĩa thông thường; chưa quy định thứ thay thế.",
      "rules": [],
      "limits": [],
      "gameplay_effects": [],
      "interworld_behavior": "block",
      "status": "open"
    }
  ],
  "status": "experimental"
}
```

Lưu ý: lĩnh vực `soul` đặt `status: open` vì chưa quyết định cơ chế thay thế. Đây là ví dụ cho nguyên tắc "không tự biến giả thuyết thành canon".

---

## PHỤ LỤC B — THUẬT NGỮ

| Tiếng Việt | Hán tự (tham khảo) | Ghi chú |
|---|---|---|
| Đại Vũ Trụ Vạn Đạo | 萬道大宇宙 | Tên hệ thống |
| Vạn Đạo Kỳ Bàn | 萬道棋盤 | Tên dự án |
| Tiểu Giới / Đại Giới / Tinh Giới | 小界 / 大界 / 星界 | Trục quy mô |
| Linh Khí | 靈氣 | Năng lượng tu tiên |
| Nội Công / Nội Lực | 內功 / 內力 | Hệ võ hiệp |
| Pháp Bảo | 法寶 | Loại thẻ |
| Thiên Kiếp | 天劫 | Loại thẻ / sự kiện |
| Đạo Tắc | 道則 | Loại thẻ / quy luật |
| World Law Profile | — | Hồ sơ quy luật thế giới |
| World Effect | — | Hiệu ứng áp dụng theo luật thế giới |
| Compatibility Model | — | Mô hình tương thích hệ thống |

Hán tự chỉ để tham khảo thẩm mỹ. Dữ liệu dùng ID ổn định, không dùng Hán tự làm khóa.
