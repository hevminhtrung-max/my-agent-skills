# My Agent Skills

Kho tổng hợp trọn bộ **80 Agent Skills** từ 7 bộ kỹ năng phổ biến cho các AI coding agent (Antigravity, Claude Code, Codex, Cursor, OpenCode, v.v.), được chuẩn hóa trong thư mục `.agents/skills/`.

## Tổng quan 7 bộ Skill

| # | Bộ Skill | Nguồn chính thức | Commit | Số lượng | Công dụng chính |
|---|---|---|---|---:|---|
| 1 | **Ponytail** | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `c018488` | 7 | Chế độ "lazy senior dev": giảm code thừa, giảm token, audit/review ngắn gọn đi thẳng vào gốc rễ |
| 2 | **UI UX Pro Max** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `ec6f956` | 7 | Design intelligence (80 style, 194 bảng màu, 74 bộ font, 141 quy tắc UX, 23 stack) + bộ kỹ năng thiết kế mở rộng |
| 3 | **Graphify** | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | `9306010` | 1 | Quét mã nguồn & tài liệu thành Knowledge Graph truy vấn được, giảm đáng kể lượng token đọc file |
| 4 | **Agent Skills** | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `702dac3` | 26 | Bộ kỹ năng thực chiến toàn bộ vòng đời SDLC do Addy Osmani (cựu Engineering Lead tại Google) xây dựng |
| 5 | **Superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | `522986d` | 15 | Framework phát triển phần mềm có kỷ luật: brainstorm, lập kế hoạch, TDD, debug có hệ thống, xác minh trước khi kết luận |
| 6 | **HyperFrames** | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | `137cb87` | 10 | Dựng, tạo hiệu ứng, thêm caption và render video MP4 từ HTML bằng AI agent (kèm registry block, media, Figma, slideshow) |
| 7 | **Remotion** | [remotion-dev/skills](https://github.com/remotion-dev/skills) | `2d81424` | 14 | Tạo, xem trước, thêm phụ đề và render video bằng React code với Remotion (v4.0.551) |

> **Xử lý trùng tên:** Cả **Agent Skills** và **Superpowers** đều có skill `test-driven-development`. Để giữ trọn vẹn cả hai mà không ghi đè:
> - `test-driven-development` = phiên bản của **Addy Osmani Agent Skills**
> - `superpowers-tdd` = phiên bản của **Obra Superpowers** (các tham chiếu nội bộ trong Superpowers đã được cập nhật trỏ thẳng tới `superpowers-tdd`)

---

## Cách sử dụng

### 1. Cài toàn bộ bằng `skills` CLI (Antigravity, Claude Code, Codex, Cursor, Windsurf...)

```bash
# Cài toàn bộ 80 skill từ repo này
npx skills add hevminhtrung-max/my-agent-skills

# Xem danh sách trước khi chọn cài lẻ
npx skills add hevminhtrung-max/my-agent-skills --list

# Ví dụ chỉ cài 1 skill cụ thể
npx skills add hevminhtrung-max/my-agent-skills --skill hyperframes
npx skills add hevminhtrung-max/my-agent-skills --skill remotion-create
```

### 2. Dùng trực tiếp trong dự án (Project-scoped)

Sao chép thư mục `.agents/skills/` từ repo này vào thư mục gốc của dự án bất kỳ. Các công cụ hỗ trợ chuẩn Agent Skills (bao gồm Antigravity, Codex, Cursor, OpenCode) sẽ tự động nhận diện `.agents/skills/*/SKILL.md`.

### 3. Bật chế độ Ponytail luôn hoạt động (tùy chọn)

File quy tắc always-on của Ponytail được lưu sẵn tại `docs/ponytail-AGENTS.md`. Nếu bạn muốn AI luôn áp dụng phong cách Ponytail trong một dự án cụ thể, hãy sao chép file này vào thư mục gốc dự án đó với tên `AGENTS.md`.

### 4. Công cụ nền (Prerequisites) cho một số skill đặc thù

- **UI UX Pro Max (`ui-ux-pro-max`)**: Cần **Python 3** (không cần thư viện ngoài) để chạy `scripts/search.py`:
  ```bash
  python3 .agents/skills/ui-ux-pro-max/scripts/search.py "saas dashboard modern" --design-system
  ```
- **Graphify (`graphify`)**: Cần cài CLI Python chính thức `graphifyy` (lưu ý có 2 chữ `y`):
  ```bash
  uv tool install graphifyy
  # hoặc: pipx install graphifyy
  ```
- **HyperFrames (`hyperframes`)**: Cần **Node.js** (CLI `npx hyperframes` hoặc chạy qua script kèm theo trong skill).
- **Remotion (`remotion-create`)**: Cần **Node.js** để khởi tạo và render project Remotion (`npx create-video@latest`, `npx remotion render`).

---

## Danh mục đầy đủ 80 Skills

### 1. Ponytail (7 skills)
- `ponytail` — Chế độ lazy senior dev (`lite` / `full` / `ultra`)
- `ponytail-audit` — Kiểm tra chất lượng toàn bộ repo (lỗi, bảo mật, tải thực tế, code thừa)
- `ponytail-debt` — Thu thập mọi comment `shortcut:` thành sổ nợ kỹ thuật
- `ponytail-gain` — Hiển thị bảng đo lường hiệu quả benchmark của Ponytail
- `ponytail-help` — Bảng tra cứu nhanh các chế độ và lệnh Ponytail
- `ponytail-review` — Review diff tập trung vào bug, bảo mật, test và độ gọn
- `ponytail-task-to-pr` — Quy trình từ task đến GitHub PR đã qua review

### 2. UI UX Pro Max (7 skills)
- `ui-ux-pro-max` — Công cụ tra cứu & sinh Design System (style, palette, typography, UX guidelines, stack)
- `banner-design` — Thiết kế banner cho mạng xã hội, quảng cáo, hero website
- `brand` — Bộ nhận diện thương hiệu, voice & visual identity
- `design` — Điều phối thiết kế tổng hợp (brand, tokens, UI styling, logo, icon)
- `design-system` — Kiến trúc design token 3 lớp và đặc tả component
- `slides` — Tạo slide thuyết trình HTML có Chart.js và design tokens
- `ui-styling` — Xây dựng giao diện với shadcn/ui, Tailwind CSS và canvas design

### 3. Graphify (1 skill)
- `graphify` — Tạo và truy vấn Knowledge Graph từ mã nguồn, tài liệu, PDF, hình ảnh, video (kèm 8 tài liệu `references/`)

### 4. Agent Skills — Addy Osmani (26 skills + 5 reviewer personas trong `agents/`)
- `using-agent-skills` — Khám phá và kích hoạt skill phù hợp
- `interview-me` — Phỏng vấn từng câu để làm rõ yêu cầu thực sự
- `idea-refine` — Tinh chỉnh ý tưởng thô thành khái niệm sắc nét
- `spec-driven-development` — Viết PRD/Spec đầy đủ trước khi code
- `constraint-driven-development` — Thiết lập hợp đồng chất lượng dự án
- `planning-and-task-breakdown` — Chia nhỏ công việc thành các task có thứ tự
- `context-engineering` — Tối ưu ngữ cảnh phiên làm việc cho AI agent
- `source-driven-development` — Căn cứ quyết định kỹ thuật trên tài liệu chính thức
- `api-and-interface-design` — Thiết kế API và ranh giới module ổn định
- `frontend-ui-engineering` — Kiến trúc component, state, responsive, WCAG AA
- `accessibility-engineering` — Kiểm toán và khắc phục lỗi truy cập WCAG 2.2 AA
- `incremental-implementation` — Triển khai theo từng lát cắt dọc kiểm chứng được
- `test-driven-development` — Quy trình Red-Green-Refactor, test pyramid
- `doubt-driven-development` — Phản biện độc lập mọi quyết định quan trọng
- `code-simplification` — Đơn giản hóa code không làm thay đổi hành vi
- `debugging-and-error-recovery` — Gỡ lỗi theo nguyên nhân gốc rễ
- `browser-testing-with-devtools` — Kiểm thử trên trình duyệt thực qua Chrome DevTools MCP
- `code-review-and-quality` — Review code theo 5 trục chất lượng
- `security-and-hardening` — Phòng chống OWASP Top 10, bảo mật auth & secrets
- `performance-optimization` — Tối ưu hiệu năng dựa trên đo đạc (Core Web Vitals, query, bundle)
- `observability-and-instrumentation` — Bổ sung logging, metrics, tracing cho production
- `git-workflow-and-versioning` — Chuẩn hóa nhánh Git, commit và quản lý phiên bản
- `ci-cd-and-automation` — Thiết lập pipeline CI/CD tự động
- `documentation-and-adrs` — Ghi chép ADR và phát hiện tài liệu bị lệch so với code
- `deprecation-and-migration` — Quản lý lộ trình thay thế và di chuyển hệ thống cũ
- `shipping-and-launch` — Checklist trước khi phát hành, feature flag, rollout và rollback

### 5. Superpowers — Obra (15 skills)
- `using-superpowers` — Quy tắc phát hiện và bắt buộc nạp skill phù hợp
- `brainstorming` — Thảo luận thiết kế trước khi tạo tính năng mới
- `writing-plans` — Lập kế hoạch triển khai chi tiết trước khi sửa code
- `executing-plans` — Thực thi kế hoạch có kiểm soát và điểm dừng review
- `subagent-driven-development` — Điều phối subagent thực hiện từng task độc lập + review 2 bước
- `dispatching-parallel-agents` — Phân phối song song nhiều tác vụ độc lập
- `superpowers-tdd` — Quy trình TDD nghiêm ngặt của Superpowers (đổi tên từ `test-driven-development`)
- `systematic-debugging` — Điều tra nguyên nhân gốc 4 bước trước khi đề xuất sửa lỗi
- `verification-before-completion` — Bắt buộc chạy lệnh kiểm chứng thực tế trước khi báo hoàn thành
- `requesting-code-review` — Yêu cầu review code trước khi merge
- `receiving-code-review` — Tiếp nhận và đánh giá phản hồi review một cách khách quan
- `using-git-worktrees` — Cô lập nhánh phát triển bằng git worktree
- `finishing-a-development-branch` — Quy trình hoàn tất nhánh (merge, PR, giữ lại hoặc dọn dẹp)
- `writing-skills` — Hướng dẫn viết và kiểm thử skill mới
- `diagnosing-superpowers` — Chẩn đoán phiên làm việc Superpowers khi xảy ra sự cố

### 6. HyperFrames — HeyGen (10 skills)
- `hyperframes` — Quy trình chính dựng, tạo hiệu ứng, thêm caption và render video từ HTML ra MP4
- `hyperframes-cli` — CLI scaffold dự án, kiểm tra từng frame, chỉnh timeline, preview, render và chia sẻ
- `hyperframes-registry` — Tra cứu & cài ~450 block/component hiệu ứng video dựng sẵn dạng mã nguồn mở
- `media-use` — Tìm và tạo media cho video (nhạc nền, hiệu ứng âm thanh, hình ảnh, icon)
- `figma` — Đưa tài sản, design token và component từ Figma vào video HyperFrames
- `remotion-to-hyperframes` — Chuyển đổi mã video/footage sẵn có sang HyperFrames và kiểm chứng từng frame
- `reverse-any-video` — Tái dựng lại một video bất kỳ thành dự án HyperFrames chỉnh sửa được
- `slideshow` — Tạo bài thuyết trình slideshow trực tiếp bằng HyperFrames
- `style-sampling` — Tạo tập video mới theo phong cách mẫu đã được kiểm chứng
- `agent-wrapped` *(community)* — Tạo video tổng kết "Wrapped" cá nhân từ lịch sử/ghi chú agent

### 7. Remotion — Official Agent Skills (14 skills)
- `remotion-best-practices` — Skill điều phối tổng hợp cho toàn bộ hệ sinh thái Remotion
- `remotion-create` — Tạo dự án hoặc composition video mới bằng React với Remotion
- `remotion-markup` — Thực hành chuẩn khi viết React markup cho composition, animation, layout, typography, audio
- `remotion-studio` — Khởi chạy Remotion Studio để xem trước và chỉnh sửa video
- `remotion-render` — Render video/audio/ảnh tĩnh hoặc xuất timeline OpenTimelineIO
- `remotion-captions` — Thêm và tạo kiểu phụ đề/caption cho video
- `remotion-maps` — Tạo video hoạt hình bản đồ (Mapbox, MapLibre, GeoJSON, CesiumJS 3D)
- `remotion-elements` — Tìm và nhúng các component video tái sử dụng từ thư viện Elements
- `remotion-interactivity` — Cấu trúc mã để các thành phần có thể chọn và sửa trực tiếp trong Studio
- `remotion-saas` — Hướng dẫn kiến trúc khi tích hợp Remotion vào ứng dụng/SaaS
- `remotion-multimedia` — Xử lý đa phương tiện trên trình duyệt với Mediabunny
- `remotion-docs` — Tra cứu tài liệu API và hướng dẫn chính thức của Remotion
- `remotion-upgrade` — Nâng cấp Remotion và các gói phụ thuộc liên quan
- `remotion-license` — Tra cứu điều khoản giấy phép Remotion

---

## Lệnh Slash tích hợp sẵn của Google Antigravity (không cần cài thêm)

Các lệnh sau đã có sẵn trực tiếp trong Antigravity — chỉ cần gõ trong khung chat:
- `/plan` — Lập kế hoạch từng bước để duyệt trước khi sửa file
- `/grill-me` — Hỏi từng câu để làm rõ yêu cầu ngay từ đầu
- `/goal` — Giao mục tiêu lớn, tự chạy đến khi xác minh hoàn tất
- `/browser` — Mở trình duyệt phụ để click, kiểm thử và chụp màn hình web app
- `/learn` — Chuyển góp ý thành quy tắc/skill sau khi bạn phê duyệt
- `/swarm` — Điều phối nhiều agent chuyên trách + verifier kiểm tra kết quả
- `/automation` *(App)* / `/schedule` — Lập lịch tác vụ chạy nền định kỳ
- `/btw` — Hỏi nhanh một câu bên lề không làm ngắt luồng chính
- `/compact` — Tóm tắt cuộc hội thoại dài thành checkpoint để giải phóng context
- `/boost` *(gói trả phí)* — Suy luận sâu đa agent cho bài toán/lỗi hóc búa

---

## Giấy phép & Ghi nhận nguồn

Tất cả các skill giữ nguyên giấy phép gốc từ kho mã nguồn tương ứng (MIT, Apache-2.0 và Remotion License). Xem đầy đủ thông tin bản quyền và commit nguồn tại [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
