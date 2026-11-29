# Changelog

## 0.0.16 · 2026-11-28

- Hướng dẫn cài đổi tên thành `INSTALL-GUIDE.md` và gọi người đọc là thành viên. Link cũ `HUONG-DAN-HOC-VIEN.md` vẫn mở được, trỏ sang file mới.

## 0.0.15 · 2026-11-22

- `bto-competitor-watch`: file `.env` chứa token mà quên `chmod 600` (người dùng khác trên máy đọc được) thì script in cảnh báo kèm lệnh sửa, ở cả Terminal và đầu báo cáo. Báo cáo vẫn được viết. Thêm eval B6.

## 0.0.14 · 2026-11-22

- Thêm `bto-competitor-watch` cho vai Growth: một script Python (chỉ dùng thư viện chuẩn) kéo tin 24 giờ qua về đối thủ và sản phẩm thay thế từ Hacker News (không cần key), Product Hunt (token tuỳ chọn), X (tuỳ chọn, không có token thì báo cáo có link tìm kiếm), ghi `reports/competitors-<ngày>.md` có mục "Video ra mắt đáng học". Skill in lệnh hẹn giờ launchd/cron để bạn tự cài, máy ngủ thì lần sau kéo bù tối đa 72 giờ. Cấu hình và token nằm ở `~/.bto-skills/competitor-watch/`, không bao giờ in ra.
- Đã cài bằng `setup` thì chạy `git pull` rồi `./setup` để nhận skill mới.

## 0.0.13 · 2026-11-22

- Thêm eval đo được cho `bto-sdlc`, `bto-agent-team`, `bto-secret-guard`, `bto-page-quality`, `bto-teardown`: mỗi skill một file `evals/<skill>.md` (9 câu routing, 3-4 ca behaviour), kết quả ở `evals/RESULTS.md` (routing 45/45, mỗi skill đã chạy một ca behaviour). Mỗi skill có thêm mục Eval, Sổ feedback, Tự cải tiến.
- `bto-secret-guard`: lệnh quét giờ bắt cả key dạng `sk_live_`/`sk_test_` của Stripe, thêm bước đọc diff bằng mắt và việc phải làm khi quét ra key.
- `bto-teardown`: mỗi tính năng trong SPEC bắt buộc có dòng "Không làm".
- Đã cài bằng `setup` thì chạy `git pull` là nhận bản mới.

## 0.0.12 · 2026-11-22

- `bto-whats-next` giờ kéo được tín hiệu của team về khi bạn hỏi "làm gì tiếp": ticket Linear mới giao hoặc vừa đổi trong cycle, comment tag tên bạn chưa trả lời, ticket sắp hết hạn (khi agent có Linear MCP; chưa có thì skill in một dòng cách nối), PR chờ bạn review, issue giao cho bạn và PR của bạn đang mở trên GitHub, checklist chưa tick trong repo, và việc còn dở từ 1-3 phiên agent trước của chính repo đó (Claude Code, Codex, Cursor). Output có thêm mục đầu "📥 Việc mới từ team". Skill nhớ lần chạy trước bằng một file nhỏ ở `~/.bto-skills/whats-next/`, nằm ngoài repo. Vẫn chỉ đọc: không đổi ticket, không comment.
- Thêm mục Eval, Sổ feedback, tự cải tiến cho `bto-whats-next`, kèm bộ ca thử ở `evals/bto-whats-next.md` và sổ kết quả `evals/RESULTS.md`.
- Đã cài bằng `setup` thì chạy `git pull` là nhận bản mới, không cần chạy lại `setup`.

## 0.0.11 · 2026-10-17

- Đổi tên hai skill cho khớp cách đặt tên chung (tiếng Anh, các chữ nối bằng gạch ngang, trùng tên skill gốc): `bto-researchmarket` → `bto-research-market`, `bto-secrets` → `bto-secret-guard`. Nội dung không đổi.
- Tên cũ vẫn chạy: repo giữ `bto-researchmarket` và `bto-secrets` dưới dạng lối tắt tới tên mới, nên máy đã cài chưa cần làm gì. Muốn gọn thì chạy `git pull` rồi `./setup`: setup gỡ tên cũ khỏi `~/.claude/skills` và link tên mới, không bị hai skill trùng nhau.
- Mỗi skill thêm khối `metadata` trong phần đầu `SKILL.md`: nhóm (`category`), phạm vi, người giữ, version. Claude Code và Cursor bỏ qua khối này, không ảnh hưởng cách gọi.

## 0.0.10 · 2026-09-28

- Thêm `bto-create-skill`, skill tạo skill: hỏi trước việc này có nên là skill không (việc một lần thì viết prompt, lỗi máy chặn được thì làm hook hoặc script), rồi hỏi năm câu, viết `SKILL.md`, chạy thử trên một ca thật trong phiên mới, thêm eval đếm được và sổ feedback, cài vào Claude Code hoặc Cursor. Kèm `bto-create-skill/TEMPLATE.md`, template `SKILL.md` một trang có ghi chú hướng dẫn tiếng Việt. Đã cài bằng `setup` thì chạy lại `git pull` và `setup` để nhận skill mới.

## 0.0.9 · 2026-09-28

- Thêm `bto-posthog`: kiểm PostHog của sản phẩm bạn theo một chuẩn đầy đủ (cài đặt project, SDK theo loại site, identify/reset, event quan trọng, reverse proxy), dựng dashboard tổng quan đặt làm trang Home, rồi đo lại để chắc số về đúng project. Kèm ví dụ bố cục dashboard và checklist một trang. Đã cài bằng `setup` thì chạy `git pull` rồi `setup` để nhận skill mới.

## 0.0.8 · 2026-09-28

- `HUONG-DAN-HOC-VIEN.md`: đếm đúng chín skill (lệnh cài và tiêu đề Cách A còn ghi tám), thêm `bto-event-review` vào bảng dùng khi nào. README đã đúng từ 0.0.6.

## 0.0.7 · 2026-09-28

- Mô tả (`description`) của `bto-event-review` và `bto-optimize-mac` chuyển sang tiếng Việt, cho khớp bảy skill còn lại. Tên skill giữ tiếng Anh, mô tả tiếng Việt để bạn đọc là biết khi nào gọi. Sửa luôn lỗi frontmatter của `bto-event-review` (mô tả cũ có dấu hai chấm làm YAML không đọc được). Tên và cách gọi không đổi, không cần cài lại.

## 0.0.6 · 2026-09-27

- `bto-event-review`: từ ghi âm hoặc video của một buổi talk cùng ảnh slide, viết lại trọn từng talk (không tóm tắt), có agent duyệt độc lập và script đo độ đầy đủ. Ví dụ đầu ra: https://homus.dev. Bản gốc: https://github.com/sonpiaz/event-review

## 0.0.5 · 2026-09-15

Sửa theo review bảo mật/nội dung công khai (Grok, 15/09):

- `HUONG-DAN-HOC-VIEN.md`: bỏ tên cá nhân; thêm cảnh báo `bto-optimize-mac` (cache `rm -rf`, không file cá nhân, không `sudo`).
- Gỡ `CLAUDE.md` — ghi chú nội bộ, không ship cho học viên.

## 0.0.4 · 2026-09-15

Năm skill wave 2 cho học viên Build to Own (Buổi 4–8):

- `bto-sdlc` — chuỗi artifact intent → plan → build → verify → ship
- `bto-agent-team` — duyệt một lần, nhiều role agent, chạy tới xong
- `bto-whats-next` — triage session, đề xuất việc kế (read-only)
- `bto-page-quality` — đo chất lượng trang, Core Web Vitals, sau launch
- `bto-optimize-mac` — dọn RAM/ổ đĩa macOS an toàn (body tiếng Anh)

Thêm `HUONG-DAN-HOC-VIEN.md`: cài Claude Code + Cursor, kiểm skill, lỗi hay gặp.
README cập nhật bảng 8 skill.

## 0.0.1 · 2026-08-30

Ba skill đầu tiên, phát cho Build to Own cohort 01 sau Buổi 3:

- `giu-khoa` — giữ API key an toàn khi giao việc cho agent
- `research-market` — research thị trường bằng agent, số có nguồn, có TAM SAM SOM
- `teardown` — phân rã sản phẩm và build lại đúng luật clean-room

## 0.0.2 · 2026-08-30

Đổi tên cả ba skill theo hai luật mới của Sơn: tiền tố thương hiệu `bto-`
(theo pattern OMC prefix bằng tên sản phẩm) và phần tên bằng tiếng Anh.

- `giu-khoa` → `bto-secrets`
- `research-market` → `bto-researchmarket`
- `teardown` → `bto-teardown`

README thêm phần giới thiệu chương trình, dẫn về build2own.dev.

## 0.0.3 · 2026-08-30

Bốn yêu cầu của Sơn sau Buổi 3, cộng nội dung đối chiếu từ transcript thật:

- Mỗi skill thêm mục "Dùng khi nào" và mục "Skill này phải tự tốt lên":
  eval sau mỗi lần chạy, thi thoảng lookup để update, không biết thì hỏi
  cộng đồng Build to Own hoặc Sơn Piaz
- `bto-researchmarket` thêm chiêu lọc review 1 sao 2 sao và ba cách validate
  (landing cộng waitlist, nói chuyện 5 khách thật, bán trước), đúng như dạy
  live ở Buổi 3
- `bto-teardown` thêm án lệ IBM clean-room kể ở Buổi 3
- Thêm CONTRIBUTING.md: fork, clone, mở PR, luật đóng góp, kẹt thì hỏi ở đâu
