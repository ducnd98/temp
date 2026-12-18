# GitHub Spec Kit — Hướng dẫn dùng nhanh

> **Phiên bản:** `specify-cli 1.5.1`; kiểm chứng 2026-12-16 trên `1.5.2.dev0`, Windows 11, Claude Code, Gemini CLI. **Nguồn:** https://github.github.com/spec-kit/ và `specify ... --help`.
> **Ký hiệu:** **[Terminal]** = PowerShell · **[AI]** = ô chat Claude Code (CLI hoặc panel VS Code) / Gemini CLI · **✋** = bạn tự kiểm tra trước khi đi tiếp. Ở mục 4: lệnh bắt đầu bằng `/` gõ trong AI agent, lệnh khác gõ trong Terminal.

---

## 1. Tổng quan kỹ thuật

- **Loại công cụ:** CLI Python `specify` (khởi tạo, cài integration/extension) + bộ lệnh SDD chạy *trong AI agent*: Claude Code dùng Skill (`.claude/skills/speckit-*/`), Gemini CLI dùng slash command (`.gemini/commands/speckit.*.toml`).
- **Trạng thái & cấu hình:** `.specify/` chứa luật dự án `memory/constitution.md`, template, script và `feature.json` (con trỏ tới feature đang làm, bị gitignore). Artifact của từng feature: `specs/NNN-ten-ngan/`.
- **Phụ thuộc Git:** Không bắt buộc. Feature hiện tại lấy từ `.specify/feature.json` (hoặc biến `SPECIFY_FEATURE_DIRECTORY`), **không** theo nhánh Git. Nhánh chỉ được tạo khi cài extension `git`.
- **Pipeline:** `constitution → specify → [clarify] → plan → [checklist] → tasks → [analyze] → implement → [converge → implement]`; artifact: `constitution.md → spec.md → plan.md, research.md, data-model.md, contracts/, quickstart.md → tasks.md → code`.

---

## 2. Phạm vi áp dụng

| Khi nào NÊN dùng | Khi nào KHÔNG NÊN dùng |
|---|---|
| Tính năng mới có ≥ 2 user story, cần truy vết yêu cầu (FR/SC) → task → code | Việc dưới ~1 giờ: sửa typo, đổi text/UI nhỏ, nâng version thư viện, hotfix 1–2 file |
| Cần duyệt spec/plan *trước* khi cho AI viết code | Spike/prototype khám phá, yêu cầu còn đổi liên tục |
| Muốn AI tuân thủ bộ quy tắc chung của dự án (constitution) ở mọi feature | Refactor thuần kỹ thuật không đổi hành vi (template xoay quanh user story) |
| Thay đổi có ranh giới rõ trong dự án đã có mã nguồn (brownfield) | "Đặc tả ngược" toàn bộ hệ thống cũ: Spec Kit không suy ra spec từ code có sẵn |

---

## 3. Cài đặt & Khởi tạo nhanh

### Yêu cầu môi trường

| Hạng mục | Yêu cầu |
|---|---|
| Runtime | Python ≥ 3.11, `uv`. Git: tuỳ chọn, chỉ cần khi muốn tạo nhánh/commit |
| Shell | Windows PowerShell 5.1 (có sẵn) chạy được với `specify-cli` **1.5.x**. Bản minor tới sẽ bắt buộc PowerShell 7 → khi cài/nâng cấp luôn giữ `1.5.*` (hoặc init bằng `--script py`). Tự ghi file của Spec Kit: dùng `Set-Content -Encoding ascii` hoặc sửa trong VS Code; **không** dùng `>`, `Out-File`, `-Encoding utf8` (5.1 ghi UTF-16/BOM, Spec Kit không đọc được). Làm trong WSL: init bằng `--script sh` và chạy agent trong WSL, không trộn |
| Execution Policy | `Get-ExecutionPolicy` ra `Restricted` hoặc `AllSigned` thì chạy `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| AI Agent | Claude Code (CLI hoặc extension VS Code) và/hoặc Gemini CLI; hai agent cài song song được trong cùng dự án |

### Cài đặt — [Terminal]

```powershell
# 1. uv (bỏ qua nếu `uv --version` đã chạy được)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# 2. specify-cli
uv tool install specify-cli==1.5.1
#    Dự phòng, cài từ GitHub (cần Git): uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v1.5.1

# 3. Kiểm tra
specify version
specify check

# Nâng cấp về sau
uv tool install --force "specify-cli==1.5.*"   # thiếu --force thì KHÔNG nâng cấp; giữ 1.5.x vì dùng PowerShell 5.1
# rồi ở gốc TỪNG dự án:
specify integration upgrade claude      # lặp lại cho gemini; thêm --force nếu bạn đã sửa file Spec Kit quản lý
specify extension update
```

### Khởi tạo dự án — [Terminal]

**Dự án mới (Greenfield):**

```powershell
specify init my-app --integration claude --script ps --extension git
cd my-app
specify integration install gemini --script ps      # tuỳ chọn: thêm Gemini CLI
```

**Dự án đã có mã nguồn (Brownfield):**

```powershell
cd D:\duong-dan\repo-hien-co
git status                                           # ✋ working tree sạch (commit/stash trước), nên tạo nhánh riêng
specify init --here --force --integration claude --script ps --extension git
git status                                           # ✋ chỉ có thêm .specify/, .claude/skills/ (và .gemini/ nếu cài)
```

`--force` gộp vào thư mục không rỗng mà không hỏi lại; không đụng `specs/`, mã nguồn, `.git`, giữ nguyên constitution đã có. Tiếp theo: tình huống 1; trước mỗi `/speckit-plan` xem cạm bẫy 5.

- Không có `--extension git` thì vẫn chạy, chỉ không tạo nhánh; thêm sau bằng `specify extension add git`. Auto-commit của extension này mặc định **tắt**, bật trong `.specify/extensions/git/git-config.yml`.
- Lệnh `specify integration|extension ...` phải chạy ở **thư mục gốc dự án** (nơi có `.specify/`), nếu không sẽ báo `Not a Spec Kit project`.

### Cách gọi lệnh

| Nơi chạy | Cú pháp | Ví dụ |
|---|---|---|
| [Terminal] PowerShell (kể cả terminal trong VS Code) | `specify <lệnh>` | `specify init --here --integration claude` |
| [AI] Claude Code (CLI `claude` hoặc panel VS Code) | `/speckit-<lệnh> <nội dung>` | `/speckit-specify Thêm đăng nhập bằng Google` |
| [AI] Gemini CLI (`gemini`, chạy trong terminal VS Code) | `/speckit.<lệnh> <nội dung>` | `/speckit.specify Thêm đăng nhập bằng Google` |

- Tài liệu này viết lệnh AI theo cú pháp Claude Code; với Gemini CLI thay `-` bằng `.` (`/speckit-git-commit` → `/speckit.git.commit`).
- Mở agent **tại thư mục gốc dự án**. Lệnh không hiện ra: kiểm tra có `.claude/skills/` hoặc `.gemini/commands/`, rồi khởi động lại hẳn IDE/agent.

---

## 4. Tình huống & Quy trình sử dụng

### Nhóm A — Chuẩn hoá dự án

| Tình huống | Chuỗi lệnh / Quy trình | Đầu ra chính |
|---|---|---|
| **1. Thiết lập bộ quy tắc chung (Constitution)** | 1. `/speckit-constitution <stack, quy tắc test, chuẩn API…>`<br>**Brownfield thay bằng:** `/speckit-constitution Rút ra nguyên tắc ĐANG đúng từ README, CONTRIBUTING, CI, lint/test. Không bịa chuẩn mới.`<br>2. ✋ Mở `.specify/memory/constitution.md`: hết token `[VIET_HOA]`, xoá khối `Sync Impact Report` đầu file<br>3. `git add .specify/memory/constitution.md; git commit -m "docs: constitution v1.0.0"`<br>*Ghi chú: muốn sửa constitution về sau thì chạy lại bước 1 với điều cần đổi (version tự tăng).* | `constitution.md` có version, kèm báo cáo tác động. |

### Nhóm B — Phát triển tính năng

| Tình huống | Chuỗi lệnh / Quy trình | Đầu ra chính |
|---|---|---|
| **2. Làm nhanh tính năng nhỏ (Fast path)** | 1. `/speckit-specify <cái gì + để làm gì>`<br>2. ✋ Đọc lướt `spec.md`; có câu hỏi thì trả lời gọn: `Q1: A, Q2: B`<br>3. `/speckit-plan <stack + ràng buộc, 1–2 câu>`<br>4. `/speckit-tasks`<br>5. `/speckit-implement`<br>6. `/speckit-converge` → có task mới thì quay lại bước 5<br>7. ✋ Chạy build/test | `specs/NNN-x/` gồm `spec.md`, `plan.md`, `tasks.md` + code; task xong đánh `[X]`. |
| **3. Làm tính năng production chặt chẽ (Full path)** | 1. `/speckit-specify <mô tả nghiệp vụ, KHÔNG nêu công nghệ>`<br>2. ✋ Duyệt `spec.md` (ưu tiên P1/P2/P3, Given/When/Then, FR/SC đo được) và `checklists/requirements.md`<br>3. `/speckit-clarify` → trả lời bằng chữ cái; `yes` = nhận đề xuất, `done` = dừng<br>4. `/speckit-plan <stack, kiến trúc, hạ tầng, ràng buộc hiệu năng>`<br>5. ✋ Duyệt `plan.md` (Constitution Check đạt, hết `NEEDS CLARIFICATION`), `data-model.md`, `contracts/`<br>6. `/speckit-checklist <security / ux / api / performance>` (tuỳ chọn) → ✋ tự đánh `[x]` (cạm bẫy 3)<br>7. `/speckit-tasks` (muốn có test: thêm *"TDD: viết test trước cho mọi user story"*)<br>8. `/speckit-analyze` → ✋ hết lỗi CRITICAL (sửa rồi chạy lại)<br>9. `/speckit-implement [phạm vi, vd "chỉ Phase 1–3"]`<br>10. `/speckit-converge` → có task mới thì quay lại bước 9, tới khi `✅ Converged`<br>11. ✋ Chạy kịch bản `quickstart.md` + test → commit/PR | Đủ bộ artifact trong `specs/NNN-x/`; báo cáo analyze; code khớp spec. |
| **4a. Đổi yêu cầu khi đang làm dở**<br>*Không hỗ trợ sẵn lệnh "sửa spec"* | 1. ✋ `Get-Content .specify\feature.json` → đúng feature đang làm<br>2. Sửa trực tiếp `spec.md` (tự sửa hoặc chat thường với AI). **Không** chạy lại `/speckit-specify` (cạm bẫy 2)<br>3. `/speckit-plan <điều thay đổi>` (chỉ khi đổi công nghệ/kiến trúc)<br>4. Cập nhật task:<br>**Nếu** chưa có task nào `[X]`: `/speckit-tasks` → `/speckit-analyze`<br>**Nếu** đã có task `[X]`: `/speckit-converge`<br>5. `/speckit-implement` | `spec.md`/`plan.md` đã cập nhật; `tasks.md` sinh lại hoặc nối thêm Phase Convergence; code cập nhật theo. |
| **4b. Chỉnh sửa tính năng đã hoàn tất** | **Thay đổi lớn (khuyến nghị):**<br>1. `/speckit-specify Mở rộng tính năng ở specs/003-x: <thay đổi>`<br>2. Đi tiếp Fast path hoặc Full path<br>**Chỉnh nhỏ trên spec cũ:**<br>1. Trỏ `feature.json` về `specs/003-x` (lệnh ở cạm bẫy 1)<br>2. Sửa `spec.md`<br>3. `/speckit-plan` (nếu cần)<br>4. `/speckit-converge`<br>5. `/speckit-implement` | Feature mới `specs/NNN+1-y/` (giữ lịch sử spec cũ), hoặc spec cũ được cập nhật kèm task Convergence và code. |

### Nhóm C — Vận hành & Kiểm soát chất lượng

| Tình huống | Chuỗi lệnh / Quy trình | Đầu ra chính |
|---|---|---|
| **5. Debug và sửa lỗi** | **Lỗi thông thường:**<br>1. `specify extension add bug` (chỉ cần một lần)<br>2. `/speckit-bug-assess <triệu chứng, bước tái hiện, log; hoặc URL issue> slug=<ten-loi>`<br>3. ✋ Đọc `assessment.md`<br>4. `/speckit-bug-fix slug=<ten-loi>` → ✋ review diff<br>5. `/speckit-bug-test slug=<ten-loi>` → `failed` thì quay lại bước 2<br>**Code lệch spec, hoặc spec sai:**<br>1. Trỏ `feature.json` về feature đó (cạm bẫy 1)<br>2. Sửa `spec.md` nếu spec sai<br>3. `/speckit-converge`<br>4. `/speckit-implement` | `.specify/bugs/<slug>/assessment.md`, `fix.md`, `test.md` + code đã sửa; hoặc task sửa trong `tasks.md`. |
| **6. Tạm dừng / nối lại**<br>*Không hỗ trợ sẵn lệnh pause/resume* | **Tạm dừng:**<br>1. Đợi agent xong task đang làm<br>2. ✋ `tasks.md`: chỉ task xong thật mới được `[X]`<br>3. `git add -A; git commit -m "wip(003-x): T001-T012"` (hoặc `/speckit-git-commit` nếu có extension `git`)<br>4. `/clear` hoặc mở chat mới<br>**Nối lại:**<br>1. ✋ `Get-Content .specify\feature.json` → đúng feature (sai thì xem cạm bẫy 1)<br>2. Chạy lệnh tiếp theo theo file đang có trong `specs/NNN-x/`:<br>**Nếu** đã có `tasks.md`: `/speckit-implement Tiếp tục: bỏ qua task đã [X], bắt đầu từ task [ ] đầu tiên`<br>**Nếu** mới có `plan.md`: `/speckit-tasks`<br>**Nếu** mới có `spec.md`: `/speckit-plan` | Phiên mới làm tiếp đúng task đang dở (đọc lại ngữ cảnh từ `spec.md`, `plan.md`, `tasks.md`). |

---

## 5. Cạm bẫy thường gặp & Cách khắc phục

- **Lỗi:** `/speckit-plan`, `/speckit-tasks`, `/speckit-implement` chạy trên **feature cũ**, hoặc báo lỗi bắt đầu bằng `ERROR: Feature directory not found`.
  **Nguyên nhân:** Feature hiện tại chỉ lấy từ `SPECIFY_FEATURE_DIRECTORY` hoặc `.specify/feature.json`, **không** theo nhánh Git. File này bị gitignore, bị ghi đè sau mỗi lần `/speckit-specify`, và không đổi khi `git checkout` hay clone sang máy khác.
  **Cách xử lý:** Đầu mỗi phiên **[Terminal]** `Get-Content .specify\feature.json`. Sai thì ghi lại: `'{"feature_directory":"specs/003-x"}' | Set-Content -Encoding ascii .specify\feature.json`. Dùng file thay vì biến môi trường, vì biến đặt trong terminal không truyền sang panel Claude Code của VS Code.

- **Lỗi:** Muốn "sửa spec" thì lại xuất hiện thư mục mới `specs/004-…`; spec cũ y nguyên, các lệnh sau chuyển sang feature mới.
  **Nguyên nhân:** `/speckit-specify` luôn tạo **feature mới** và trỏ `feature.json` sang đó. Claude Code còn có thể *tự* gọi skill này khi bạn chỉ chat *"cập nhật spec…"*.
  **Cách xử lý:** Xoá thư mục thừa, trỏ `feature.json` về feature cũ (cạm bẫy 1), sửa `spec.md` trực tiếp (hoặc `/speckit-clarify`) rồi làm tiếp như 4a. Chặn tự gọi skill: **[Terminal]** `specify integration upgrade claude --integration-options="--no-model-invocation"` (bỏ lại bằng `--integration-options=""`).

- **Lỗi:** `/speckit-implement` dừng lại hỏi *"Some checklists have unchecked items. Do you want to proceed…?"* dù spec/plan không có vấn đề.
  **Nguyên nhân:** `/speckit-checklist` **không bao giờ** tự đánh `[x]` (việc của reviewer), còn implement coi mọi `[ ]` trong `checklists/` là chưa đạt.
  **Cách xử lý:** Mục nào đạt thì tự đánh `[x]`; mục chưa đạt thì sửa `spec.md`/`plan.md` rồi mới đánh `[x]`. Chỉ trả lời `yes` khi bạn chủ động chấp nhận rủi ro.

- **Lỗi:** `tasks.md` không có task viết test, code sinh ra cũng không có test.
  **Nguyên nhân:** Test là **tuỳ chọn**: `/speckit-tasks` chỉ sinh task test khi spec yêu cầu rõ hoặc người dùng đòi TDD.
  **Cách xử lý:** Ghi nguyên tắc test vào constitution (ví dụ *"Test-First (NON-NEGOTIABLE)"*), hoặc chạy `/speckit-tasks Bao gồm test, TDD: test viết trước implementation`. Đã có task `[X]` thì dùng `/speckit-converge` thay vì sinh lại `tasks.md`.

- **Lỗi (brownfield):** `plan.md`/`tasks.md` dựng cấu trúc thư mục mới (`src/models`, `backend/`…) song song với code sẵn có, gây trùng module và sai quy ước.
  **Nguyên nhân:** `/speckit-plan` chỉ đọc spec, constitution và template; không tự quét codebase nếu bạn không yêu cầu.
  **Cách xử lý:** Luôn truyền ngữ cảnh: `/speckit-plan Dự án đã có: <stack>. Tuân theo cấu trúc hiện tại <thư mục chính>. Tái sử dụng <module/service>. Không tạo project mới.` ✋ Kiểm tra mục *Project Structure* trong `plan.md` trước khi chạy `/speckit-tasks`.
