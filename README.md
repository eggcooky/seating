# Classroom Seating Manager · 학급 스마트 자리 배치 매니저 (`v4.0.51`)

A zero-install, **single-file offline HTML** classroom seating chart manager for teachers.  
설치 없이 웹 또는 오프라인(`file://`) 단일 HTML 파일로 바로 사용할 수 있는 학급 자리 배치 도구입니다.

- **Web App (GitHub Pages)**: https://eggcooky.github.io/seating/
- **Offline Use** — Save [`index.html`](./index.html) and open it in Chrome or Edge. The in-app updater suggests `자리바꾸기(v4.0.51).html` for this release.
- **오프라인 실행** — 앱에서 [최신 버전 받기]로 저장한 `자리바꾸기(v4.0.51).html`을 Chrome 또는 Edge에서 열어 주세요. 인터넷 연결 없이 사용할 수 있습니다.

> This repository provides the single-file app and its update metadata (`version.json`). Source code is not publicly distributed here.

---

## Key Features · 주요 기능

- **Excel / NEIS Paste & File Import (`엑셀·파일`)** — Paste a roster or open a local `.xlsx`, `.cell`, `.hwpx`, `.csv`, `.tsv`, `.txt`, or HTML-based `.xls` file. Choose a sheet or table and import class numbers such as `3`, `1-3`, `1반 3`, `3-1-15`, or `30103`. The app detects column order and gender entries automatically.
- **Flexible Layouts (`책상 대형 · 통로 편집`)**: 5–8 column presets, up to 6 saved custom layouts, drag-free click swap/move, aisle insert/remove, lock seats, and fullscreen projector mode.
- **Smart Assignment & Roulette (`자동 배정 · 원형 룰렛`)** — Choose pairing options, prioritize front-row seats, exclude previous seats, draw one student or a full column at a time, and reveal names in sequence.
- **Print & Export (`출력 · 한글 · 캡처 · 표 복사`)**:
  - A4 landscape print (student / teacher orientation, optional left roster, 4 monochrome shading modes)
  - Direct **Hangul (`.hwpx`, KS X 6101)** export (A4 landscape, `7 mm` margins, auto-fit to 1 page, 100% offline)
  - High-resolution **PNG capture** + clipboard copy
  - **Table copy** for Hangul / Word / Excel (`Ctrl+V`)
- **Multi-Class & Backup (`다중학급 · JSON 백업`)**: Manage up to 7 classes locally in the browser with single-file JSON backup/restore.

## Offline & Privacy · 오프라인 및 개인정보 안내

- **Zero third-party CDNs, web fonts, or tracking scripts.**
- **Student data** — The app saves rosters and seating charts locally in your browser and does not upload them. JSON backups, HWPX documents, PNG captures, printouts, and clipboard copies can contain student information. Keep them private.
- **백업과 복원** — PC나 브라우저를 바꾸거나 브라우저 데이터를 지우기 전에 [백업 저장]으로 JSON 파일을 보관하세요. 새 환경에서는 [백업 복원]으로 불러올 수 있습니다. 프로그램 HTML에는 학급 데이터가 포함되지 않습니다.
- **Optional Update Check**: When online, the app performs a single read-only `GET` request to `https://eggcooky.github.io/seating/version.json` on startup to check for newer versions and verify `SHA-256` integrity. You can disable this anytime in **`[도움말]` → 「시작할 때 새 버전 확인」**.

## Latest Changes · 최신 변경 사항 (`v4.0.51` · 2026-12-13)

- **파일 읽기** — 새 명렬표를 읽는 동안 이전 명단을 적용하거나 시트·표를 바꿀 수 없습니다. 파일을 읽지 못하면 기존 입력이 유지됩니다.
- **제외 안내** — 성명이 빠진 줄과 제외 사유를 먼저 표시합니다. 안내가 20건을 넘으면 나머지도 펼쳐 볼 수 있습니다.
- **등록 결과** — 입력 오류로 제외한 줄, 정원 초과 인원, 성별을 임시 지정한 인원을 구분합니다. 나이스 기본형과 성별 포함형, 개인 명렬표의 입력 방법과 저장 형식은 그대로입니다.

<details>
<summary>Previous releases · 이전 버전 변경 이력</summary>

### Previous (`v4.0.50` · 2026-12-13)

- **명렬표 미리보기** — 등록 인원과 성별 설정, 입력 경고를 적용 단계와 같은 기준으로 표시합니다. [한 번에 수정]에서 기존 학생의 성별을 생략하면 이전 값이 유지되며, 새로 추가되는 학생에게 기본값이 들어갈 때만 성별 경고가 표시됩니다.
- **전체 선택** — [한 번에 수정] 창을 열자마자 전체를 선택하고 붙여넣을 때 기존 줄이 남던 문제를 고쳤습니다.
- **삭제·교체 확인** — 확인창이 열린 뒤 명단이나 입력 내용이 바뀌면 적용을 멈춥니다. 미리보기를 다시 확인한 뒤 적용해 주세요.
- 나이스 기본형과 성별 포함형, 개인 명렬표의 입력 방법과 저장 형식은 그대로입니다.

### Previous (`v4.0.49` · 2026-12-13)

- **명렬표 가져오기** — 열 제목이 있는 표와 간편 입력의 처리 코드를 분리했습니다. 나이스 기본 양식과 개인 명렬표의 입력 방법은 그대로입니다.
- **입력 안내** — 비고가 있거나 열 순서가 다른 표는 열 제목까지 복사해 주세요. 이름에 공백이 있어도 마지막 성별 칸은 생략할 수 있습니다.

### Previous (`v4.0.48` · 2026-12-13)

- **명렬표 일괄 수정** — 번호 다음에는 이름 한 칸과 선택 성별만 입력합니다. 열 제목 없이 비고가 섞이거나 성별 칸에 다른 값이 들어가면 해당 줄을 안내하고 [한 번에 수정]을 보류합니다. 비고가 있거나 번호·성별·이름 순서로 입력할 때는 열 제목도 복사해 주세요.
- **영문 이름** — 이름·성별 표에서 마지막 성별 칸을 생략해도 공백을 포함한 영문 이름을 유지합니다.
- **합반** — 학년·반·번호·성명 순서로 여러 반에서 한 명씩 붙여넣어도 원래 학반과 번호를 유지합니다. 연번과 반을 구분하기 어려워 번호가 중복되면 열 제목을 요청합니다.

### Previous (`v4.0.47` · 2026-12-12)

- **나이스 명렬표** — 기본 양식은 학년 · 반 · 번호 · 성명 · 비고 순서입니다. 성별이 있으면 성명과 비고 사이에 둡니다.
- **개인 명렬표** — 열 제목을 포함하면 열 순서를 바꿔도 됩니다. 성별은 남·여, 남자·여자, 남성·여성, 남학생·여학생, M·F, Male·Female로 적거나 생략할 수 있습니다. 영문은 대소문자를 구분하지 않습니다.
- **성명 누락 방지** — 이름이 비어 있는 행은 비고에서 이름을 가져오지 않습니다. 일반 등록에서는 해당 행을 제외하고 [한 번에 수정]에서는 오류를 고칠 때까지 적용을 보류합니다.
- **간편 입력** — 열 제목이 없으면 한 표에서 같은 순서를 사용해 주세요. 예를 들어 `1 가상가람 남자`, `2 가상다솜 여자`, `3 가상보람`을 한 줄씩 입력할 수 있습니다.

### Previous (`v4.0.46` · 2026-12-12)

- **명렬표 보호** — 빈 학급에 새 명단을 등록하면 이전 명단의 되돌리기와 다시 실행 기록을 정리합니다.
- **엑셀·파일** — 마지막 빈 열이 생략된 표에서도 성명 누락을 안내합니다. [한 번에 수정]에서는 누락 행을 고칠 때까지 적용을 막습니다.
- **백업 저장** — 저장 중 편집하거나 학급을 전환하면 최신 내용을 다시 백업하도록 안내합니다. 이후 복원할 때 미저장 변경 확인이 유지됩니다.
- **확인 버튼** — 두 단계 확인이 필요한 작업에서 Enter를 길게 눌러도 첫 입력만 처리합니다.
- **학급 목록** — 상단에서 수정한 제목은 명단이 브라우저에 저장된 후 목록에 반영합니다.

### Previous (`v4.0.45` · 2026-12-12)

- **단축키 반복 입력** — 이름을 확정하고 입력칸을 떠난 뒤 되돌리기나 다시 실행 단축키를 길게 눌러도 첫 입력만 처리합니다.
- **학급 목록** — 명렬표 복원 후 브라우저 저장에 실패하면 학급을 바꿔도 기존 저장본의 제목을 유지합니다. 다시 저장하면 새 제목이 반영됩니다.
- **파일 읽기 오류** — 학급을 바꾸거나 다른 파일을 선택한 뒤에는 이전 파일의 오류 안내를 건너뜁니다.

### Previous (`v4.0.44` · 2026-12-11)

- **백업 복원** — 파일을 읽는 중 학급을 바꾸면 복원을 취소합니다. 파일을 다시 선택하면 마지막 선택을 적용합니다.
- **명렬표 되돌리기** — 일반 화면에서 명단을 바꾸면 다른 화면의 오래된 명단 복원 기록을 정리해 이후 추가한 학생을 보호합니다. 일반 화면에서 작업 순서대로 되돌릴 수 있습니다.
- **저장 실패 안내** — 가져온 명단을 브라우저에 저장할 수 없으면 현재 화면에서 [백업 저장]으로 보관할 수 있도록 안내합니다.

### Previous (`v4.0.43` · 2026-12-11)

- **Redo after name edits** — Pressing `Esc`, leaving a name blank, or retyping the original name preserves Redo. Confirming a different name clears Redo.
- **Undo and Redo buttons** — Tooltips and accessible labels identify the next action. When names are hidden, both buttons omit action details.
- **Read-only mode** — Use [출력] to print from the viewer. To edit here, close the existing editor and select [편집 다시 시도].

### Previous (`v4.0.42` · 2026-12-10)

- **Preserved confirmed inline roster edits across Undo / Redo**: When a teacher adds or removes a student and then edits an existing student's name (committed via `Enter` or blur), gender, or class/number inline, those confirmed field updates are synced into existing undo roster snapshots by matching student ID — so undoing or redoing the add/remove no longer reverts the unrelated student edit.
- **Kept canceled inline name drafts from mutating history**: In-progress typing, `Esc` cancellations, blank-input restorations, and reverting back to the original name before blur do not touch undo snapshots, preserving accurate rollback of earlier bulk roster edits.

### Previous (`v4.0.41` · 2026-12-10)

- **Cleared redo history on direct post-undo edits**: Inline roster updates (name, gender, class/number), single-seat lock toggles, and committed rule changes now invalidate the corresponding redo stack so newer edits cannot be overwritten by an older snapshot upon pressing Redo (`Ctrl+Y` / `↪`).
- **Scoped unlock-all 3-second confirmation**: Bound the footer unlock-all confirmation state (`정말 해제? (3)`) to the active class slot, screen mode, and exact set of locked seat IDs (also resetting on blur), and re-checked the wall-clock deadline (`Date.now()`) on the second click so switching classes or delayed timer callbacks can never trigger an accidental immediate unlock.
- **Blocked undo/redo controls during roulette spins & auto-column draws**: Applied the shared spin guard across the history restore/redo actions, split `[↩ | ↪]` sidebar buttons, header history popover items, keyboard shortcuts, and the unlock-all footer button.
- **Pair-modal selection re-validation & UI polish**: Re-validated pending two-student selections whenever pair rules change across tabs so newly conflicting selections are cleared and disabled before submission, and added consistent `transition` styling to modal clear/reset text buttons.

### Previous (`v4.0.40` · 2026-12-10)

- **Multi-select student chip grids for seating rules**: Replaced dropdown pickers in the seating rules and pair-rule modals with quick clickable check-chip grids using the same slim left gender stripe (`sky`/`rose`, or neutral when gender mode is off) while remaining 100% compatible with existing JSON backups (`schemaVersion: 1`). The front-row section (`max-w-xl`) now displays a live `앞줄 N / M석` capacity badge, an inline overflow notice (opening the overflow dialog only on the first crossing), and removable compact tags; the pair-rule modal switched to a spacious tabbed layout supporting batch selection (up to 8 students = 28 pairs at once, skipping duplicates/conflicts in a single save, 5+ warning notice, and one-click undo for the last added batch) and proactive chip disabling for already-assigned or conflicting pairs.
- **Redo (`Ctrl+Y` / `Ctrl+Shift+Z`) with split `[↩ | ↪]` toolbar buttons**: Replaced the single undo text button in row 3 of the left sidebar with a compact split icon group (`#undoSeatBtn` / `#redoSeatBtn`, zero extra row height) backed by symmetric restore history across normal/preset stacks and IME-safe shortcuts.
- **Conditional Unlock-All button (`N명 · 모두 해제`)**: Displayed inline next to the locked-seat legend in the classroom card footer only when at least 1 desk is locked (zero layout shift when unused; respects the 2-action top header rule). Unlocking 3 or more desks requires a 3-second inline confirmation (`정말 해제? (3)`), and every unlock-all action is reversible via Undo/Redo.
- **Removed optional rule-summary chip strip**: Cleanly removed the `v4.0.39` rule-summary header chips and browser-local toggle to keep the classroom card and rules dialog minimal (active rules continue to show the indicator dot on `배치 조건 설정`).

### Previous (`v4.0.39` · 2026-12-09)

- **Modernized copy, visual hierarchy, and outline SVG icons**: Shortened primary toolbar labels (`엑셀·파일`, `학생용 (위)` / `교탁용 (아래)` for extra single-row headroom at 1280px, `백업 저장` / `백업 복원`, `자리 바꾸기`, `이름 가리기` / `효과음` with `aria-pressed`, `명렬표 열기`), softened the backup-save button to a light emerald secondary tone, and replaced mixed OS emojis on core toolbar and seat-lock controls with unified `stroke="currentColor"` outline SVG icons.
- **Rounded on-screen desk cards with synchronized row gaps**: Updated on-screen seat cards to `rounded-lg` with soft borders, hover elevation, and a `6px` vertical gap — fully synchronized with aisle hover guides, row buttons, and automatic row-height calculation (A4 print and `.hwpx` export retain crisp square black borders).
- **Optional rule-summary chip strip (default `OFF`)**: Added a browser-local toggle inside `배치 조건 설정` (`교실 화면 상단에 적용 조건 요약 표시`, off by default for clean classroom projection) showing clickable general-rule pills above the seating chart.
- **Updated Help Guide & self-diagnostics**: Synced help guide references with `.hwpx` export, `엑셀·파일`, and `백업 저장`; added `DecompressionStream` capability reporting and a lightweight `.hwpx` generation smoke check inside the built-in 5-item diagnostics suite.

### Previous (`v4.0.38` · 2026-12-09)

- **Replaced paste-modal dropzone icon**: Switched from the cloud upload graphic to a clean, neutral **table sheet + drop arrow (`↓`) outline SVG** with a transparent mask cutout — avoiding any false impression of cloud uploads while representing all supported offline roster formats (`.xlsx`, `.cell`, `.hwpx`, `.csv`, `.tsv`).
- **Polished HTML `.xls` parsing**: Excluded nested `<table>` text per cell rather than skipping entire data rows (preserving rows and `rowspan` alignment while still filtering pure layout wrapper tables), and stripped `<script>`, `<style>`, and `<noscript>` nodes right after `DOMParser` so stray inline code strings never leak into cell text.

### Previous (`v4.0.37` · 2026-12-08)

- **Hardened offline roster file import**: Preserved column alignment for merged cells in Hangul **`.hwpx`** (`colAddr`/`rowSpan`/`colSpan`) and HTML **`.xls`** (`rowspan`/`colspan`), added **UTF-16LE / UTF-16BE BOM** support for Excel Unicode Text (`.txt`), strictly enforced the `20 MB` cumulative inflate cap via sequential decompression, excluded empty formatted cells from column counts, fixed extension detection for long filenames (>120 chars), added 500-row truncation notices for `.hwpx` / HTML `.xls`, and improved ZIP comment/CDH boundary and HTML leading-comment handling.
- **Added top-level React ErrorBoundary recovery screen**: Prevents blank screens on unexpected render exceptions and provides a read-only **emergency JSON backup** download alongside safe page reload without modifying saved data.
- **UX, sync & storage safety polish**: Cancels in-flight file loads when the user edits/clears text, blocks accidental browser navigation when dropping files outside the modal dropzone, aligns >45-student class-label preview with the 45-student cap, preserves the `warn` toast when switching back to a corrupted-and-backed-up slot 1, clears stale sync badges before post-load UI refresh, and shows a one-time `warn` toast on `localStorage` save failure (such as `QuotaExceededError`).

### Previous (`v4.0.36` · 2026-12-08)

- Added **100% offline, zero-dependency roster file import** inside the paste modal (**`📂 파일 열기`** button + centered cloud drag-and-drop zone): supports **`.xlsx`**, Hancom Cell **`.cell`** (OOXML), Hangul **`.hwpx`**, **`.csv` / `.tsv` / `.txt`** (UTF-8 / EUC-KR), and HTML-based `.xls` files with automatic multi-sheet / multi-table selection, `10 MB` file / `20 MB` inflated safety caps, and clear copy-paste guidance for legacy `.hwp`/`.xls` or password-protected files.
- Turning off **Multi-Class Mode (`다중학급`)** from slots `2–7` now shows a **`warn`** toast when slot `1` is under future-schema or corrupted-data protection.
- Refined the class-label-strip preview note wording to **`중복 번호 자동 보정`**.

### Previous (`v4.0.35` · 2026-12-07)

- Turning off **Multi-Class Mode (`다중학급`)** while viewing class slots `2–7` now safely switches back to slot `1` before saving (keeping slots `2–7` intact), matching startup and read-only view behavior; if slot switching is blocked (e.g., while a roulette draw is spinning or edits are pending), the toggle remains on so UI and active class never go out of sync.
- Narrowed cross-tab storage sync error handling so post-load UI refresh exceptions can no longer falsely flag valid saved data as corrupted.
- Standardized keyboard focus trapping (`Tab`/`Shift+Tab` cycling, nested dialogs, and focus restoration on close) across all application modals.

### Previous (`v4.0.34` · 2026-12-07)

- Added automatic gender recognition for **`남성` / `여성`** (and **`Male` / `Female`**) in Excel and PDF roster pastes while keeping real names (`김남성`, `이여성`) unaffected.
- Added a smart **`학년·반 함께 표시`** checkbox inside the Excel paste preview whenever class labels are detected: defaults to **OFF** (number only) for a single class and **ON** for multi-class / mixed rosters, with automatic sequential renumbering if unchecking causes duplicate numbers.

### Previous (`v4.0.33` · 2026-12-07)

- Renamed the `.hwpx` export button label in the print modal to **`📄 한글 문서 저장`** for clearer action intent.
- Added keyboard focus trap to the integrity warning modal, improved keyboard shortcut convenience, added Chrome/Edge/HTTPS guidance for read-only browsers without Web Locks, sanitized tab/newline characters in TSV table-copy titles, and isolated post-save handling in the JSON file picker flow.

### Previous (`v4.0.32` · 2026-12-07)

- Added offline standard **Hangul (`.hwpx`)** direct export (A4 landscape, `7 mm` margins on all four sides, single-page fit, synced with orientation/roster/shading options; zero storage writes in read-only view).
- Updated the print options modal actions to a clean `2×2` layout (**출력 · 한글 / 캡처 · 표 복사**) with a bottom **닫기** button.
- Switched distribution license to **Freeware** (`Copyright (c) 2026 eggcooky. All rights reserved.`) and added Third-Party Open-Source Notices (MIT).

</details>

---

## License

Copyright (c) 2026 **eggcooky**. All rights reserved.

This distributed software is released as **Freeware** for personal, classroom, and non-commercial educational use. It is **not** open-source software.

- **Allowed**: Download, run, and share unmodified copies for personal, classroom, or non-commercial educational purposes with copyright attribution (`Copyright (c) 2026 eggcooky`) kept intact.
- **Not allowed without prior written permission**: Modification, derivative works, rebranding, removal of copyright notices, or commercial resale.
- **Warranty**: Provided **"AS IS"**, without warranty of any kind. See [`LICENSE`](./LICENSE) for full terms.

### AI-Assisted Development Note

This software was planned, specified, reviewed, and tested by **eggcooky** (including classroom workflow design, UI/UX decisions, iterative bug triage, and verification) with assistance from AI coding tools.

---

## Third-Party Open-Source Notices

The bundled single-file HTML incorporates the following runtime libraries distributed under the **MIT License** (build-time dev tools are not included in the distributed HTML):

- **React**, **React DOM**, **Scheduler** — Copyright (c) Meta Platforms, Inc. and affiliates. (MIT License)
- **Zustand** — Copyright (c) 2019 Paul Henschel. (MIT License)
- **Tailwind CSS** (compiled utility stylesheet) — Copyright (c) Tailwind Labs, Inc. (MIT License)

```text
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
