<div align="center">

<img src="docs/images/thumbnail.png" width="820" alt="VocabMaster: learn a word, use it in a sentence" />

# VocabMaster

**A vocabulary and IELTS practice web app for Vietnamese learners: review each word right before you forget it, and practise the mistakes you actually make.**

*Học từ vựng và luyện IELTS cho người Việt: ôn đúng lúc sắp quên, luyện đúng lỗi của chính mình.*

[![Live demo](https://img.shields.io/badge/Live%20demo-workflowenglish.vercel.app-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white)](https://workflowenglish.vercel.app/)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Edge%20Functions-3ECF8E?logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Vitest](https://img.shields.io/badge/Test-Vitest%20%2B%20fast--check-6E9F18?logo=vitest&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8?logo=pwa&logoColor=white)

</div>

---

## At a glance

| | |
|---|---|
| **Problem** | Vietnamese learners copy new words into notebooks but cannot use them when speaking or writing. Flashcard apps teach the meaning, not the use. IELTS Writing and Speaking need a teacher to mark them, and most learners do not have one every day. |
| **Solution** | A PWA with a 5-step lesson per word list (card → story → quiz → gap-fill → write your own sentence), SM-2 spaced repetition, practice for all 4 IELTS skills with AI feedback against the band criteria, and one error notebook shared by every skill. |
| **My role** | Solo product builder: user research, problem framing, specs with acceptance criteria, product decisions, directing AI coding agents, testing, deployment. |
| **Timeline** | Started 12 Feb 2026. Most of the product was built 16 Oct – 26 Nov 2026 (86 of 98 commits on `main`). |
| **Result** | Live on Vercel with 47 production deployments. 69 test files (Vitest, 9 with property tests in fast-check). About 30 server-side AI operations, each with an hourly limit per user. 64 grammar lessons in 7 stages, 62 ready-made word sets. |
| **Recognition** | None yet. This is a personal project, not yet tested with outside learners at scale (see [Honest limits](#results-and-honest-limits)). |

---

## Screenshots

All screenshots are from the live app, logged in as me. The interface is in Vietnamese because the users are Vietnamese.

| | |
|---|---|
| <img src="docs/images/dashboard.webp" alt="Dashboard with today's goals and mascot" /> | <img src="docs/images/lesson-story.webp" alt="Lesson step 2: story with highlighted target words" /> |
| **Dashboard.** One list of today's goals ("Review 219 words", "Practise IELTS"), the streak and the estimated band, so the learner knows the next step without thinking. | **Lesson, step 2 of 5 (Story).** The AI writes a short story with the target words highlighted. Tap a sentence to hear it, tap a blue word for its meaning. |
| <img src="docs/images/stats-vocabulary.webp" alt="Statistics, vocabulary tab: retention, review forecast, word states" /> | <img src="docs/images/ielts-hub.webp" alt="IELTS hub with estimated band, target band and exam date" /> |
| **Statistics, Vocabulary tab.** 30-day retention (65% over 20 reviews) shown against the healthy 85–90% band with a next action, a 7/30-day review forecast, and word states. | **IELTS hub.** Estimated band (always labelled "ước tính", estimated), target band, days to the exam, and a "review garden" that wilts when skills are overdue. |

---

## Skills in action

Skills follow the three groups of the **World Economic Forum, *Future of Jobs Report 2025***. Each one points to the place in this repo where you can check it.

### ![AI & Digital Fluency](https://img.shields.io/badge/%F0%9F%9F%A3%20AI%20%26%20Digital%20Fluency-8B5CF6?style=flat-square)

| Skill | Evidence | Where |
|---|---|---|
| **AI Literacy** | AI never runs in the browser. One Edge Function accepts only a fixed list of operations, builds the prompt on the server, checks the output against a schema, retries once on bad JSON, then falls back to another model. Every op has a per-user hourly limit. | [ai-proxy/index.ts#L189](supabase/functions/ai-proxy/index.ts#L189) (op whitelist), [#L209](supabase/functions/ai-proxy/index.ts#L209) (rate limit), [gemini.ts#L128](supabase/functions/ai-proxy/gemini.ts#L128) (retry + fallback), [limits table](supabase/functions/ai-proxy/README.md) |
| | AI scores are labelled **"estimated, not an official IELTS score"** everywhere they appear. | [IeltsWritingFeedback.tsx#L54](views/IeltsWritingFeedback.tsx#L54), [IeltsSpeakingFeedback.tsx#L56](views/IeltsSpeakingFeedback.tsx#L56) |
| | AI is measured like a feature: eval scripts for sentence grading, generated Reading passages and Listening sections. The 40-sentence grading set is built but **not yet labelled**, so accuracy is not measured yet. | [scripts/eval-sentences.ts](scripts/eval-sentences.ts), [eval-reading.ts](scripts/eval-reading.ts), [tests/eval/sentences.json](tests/eval/sentences.json) |
| | The "read real English with AI" feature only links pages that Google Search returned, never URLs the model wrote. | [ops/lll.ts#L261](supabase/functions/ai-proxy/ops/lll.ts#L261) |
| **AI Tools** | Built with AI coding agents (Kiro, Claude Code, Codex). I wrote the specs as user stories with "WHEN … THE system SHALL …" criteria, and phase plans with measurable acceptance tests. | [.kiro/specs/](.kiro/specs/), [docs/roadmap-v3.md](docs/roadmap-v3.md) |
| **AI Automation** | The "write your own sentence" prompts are generated in the background while the learner does flashcards, so step 5 has zero wait. Model lists can be swapped with a config secret, no code change. | [ops/sentences.ts#L25](supabase/functions/ai-proxy/ops/sentences.ts#L25), [models.ts](supabase/functions/ai-proxy/models.ts) |
| **Data Application** | A `review_logs` table records every rating, so retention, streaks and the review forecast are computed from real history, not from the last review date. | [005_review_logs.sql](docs/migrations/005_review_logs.sql), [analyticsLogic.ts#L140](services/analyticsLogic.ts#L140) |

### ![Human-centred Cognitive](https://img.shields.io/badge/%F0%9F%94%B5%20Human--centred%20Cognitive-2563EB?style=flat-square)

| Skill | Evidence | Where |
|---|---|---|
| **Analytical & Systems Thinking** | Audited my own statistics page and found 8 problems ranked by severity: the 7-day chart lost old days on every review, unstudied words counted as "due", unrated words showed 100%. Added a "Phase 0" to fix the data first and merged two copies of the SRS logic into one function. | [upgrade-plan-v3.md §1](docs/upgrade-plan-v3.md), [srsService.ts#L73](services/srsService.ts#L73) |
| **Creative Thinking** | The 5-step lesson moves from recognising a word to producing it. Mistakes from all 4 IELTS skills flow into one error notebook, then into review games. | [Lesson flow](#how-it-works) |
| **Curiosity & Lifelong Learning** | A cited research report on how Vietnamese learners prepare for IELTS (e.g. collocation errors 32.95%, word form 17.90%, prepositions 15.63%, Le 2023). Studied dailydictation.com, Write & Improve and Duolingo and turned each observation into a design rule. | [Research report](reports/Ph%C6%B0%C6%A1ng%20ph%C3%A1p%20%C3%B4n%20t%E1%BA%ADp%20IELTS%204%20k%E1%BB%B9%20n%C4%83ng.md), [research_notes/](research_notes/) |

### ![Self & Social](https://img.shields.io/badge/%F0%9F%9F%A2%20Self%20%26%20Social-16A34A?style=flat-square)

| Skill | Evidence | Where |
|---|---|---|
| **Agility, Flexibility & Resilience** | When Google retired `gemini-2.0-flash`, every AI feature failed with "AI is busy". I moved to current models, added a fallback chain and a health check, and made model lists configurable so the next retirement needs no code change. | [ai-proxy README, Models](supabase/functions/ai-proxy/README.md#models), [models.ts](supabase/functions/ai-proxy/models.ts) |
| **Cooperation** | Interviewed classmates about how they study, and asked an English teacher to review the lesson flow and IELTS practice. Wrote a review checklist so a teacher can approve grammar content before release. | [grammar-release.md](docs/grammar-release.md) |
| **Product Thinking** | Rule: every number on screen must lead to an action ("Below target. Try recalling the meaning before flipping the card"). The landing page shows no user counts or score gains because there is no real data yet. AI cost has a ceiling from day one. | [Product thinking](#product-thinking) |

---

## Product thinking

### Who it is for

Vietnamese adults learning English on their own, from beginner to about IELTS band 6.5, with 5–10 minutes a day.

I started from my own study needs, then interviewed classmates about how they learn words and prepare for IELTS, and asked an English teacher for feedback on the lesson flow and the IELTS practice. (Interview notes are in my Notion, not in this repo.) What I heard: learners remember meanings but cannot use words, they do not know what to do when they open an app, and they repeat the same grammar mistakes across skills.

That led to modules that feed each other instead of separate tools:

**Vocabulary lesson → Flashcard review (SRS) → Skill practice (IELTS 4 skills) → Error notebook → Dashboard**

The work was planned as a phased roadmap: 8 phases in [roadmap-v3](docs/roadmap-v3.md), each with its design, database migration and a measurable "done" test.

### Key decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| **Fix the data before adding features** (Phase 0: `review_logs`, one SRS function) | Charts were wrong at the source and review history cannot be back-filled later. | About 1–1.5 days later on new features. In return every chart after that is correct. |
| **Move the AI key to the server, with hourly limits per user** | The Gemini key was shipped in the browser bundle, and the new sentence feature would double AI calls. | +100–300 ms per call and one more thing to deploy. In return the key is safe and AI cost has a ceiling. |
| **Grade locally first, call AI only when needed** | Learners want instant feedback. Quizzes, gap-fills and sentences that match a reference answer are graded in the browser; only open answers go to AI. | One AI call per lesson even if the learner quits early. In return step 5 has no wait and fewer AI calls overall. |
| **4 rating buttons (Again · Hard · Good · Easy) instead of 2** | The first spec had 2 buttons on flashcards but the review session had 4, so SRS data was inconsistent. When typing, the app pre-selects a rating but the learner confirms it. | More buttons to choose from. In return the data is consistent and the learner keeps control. |
| **Call AI scores "estimated", promise nothing unproven** | AI follows rubrics but ranks errors worse than examiners and can score the same essay differently. | The landing page is less "salesy". In return learners have the right expectations. |

<details>
<summary><b>Two more decisions</b> (original content, copyright)</summary>

- **Self-written content.** IELTS-format tests are written from scratch, YouTube is only embedded through the official player, saved audio comes from open sources (VOA Learning English, LibriVox), and AI-written Reading passages must pass automatic checks ([readingRules.ts](supabase/functions/ai-proxy/ops/readingRules.ts)). Less content, but no legal risk.
- **Iterate on the running app.** On 26 Oct 2026 I tried three styles for the IELTS home page (frosted glass, flat pastel, 3D) and kept 3D. The first grammar module was only a topic library; it was rebuilt as a 7-stage path with a ~7-minute placement test, because the library did not answer "where do I start?".

</details>

---

## How it works

```mermaid
flowchart LR
    U["Learner<br/>(browser / PWA)"] --> FE["React SPA<br/>Vite + TypeScript"]
    FE -->|"graded locally"| LOCAL["Pure logic<br/>SM-2, spelling match, closed questions"]
    FE -->|"auth, learning data"| SB[("Supabase<br/>Auth + Postgres + RLS")]
    FE -->|"op + payload + JWT"| EF["Edge Function<br/>ai-proxy (Deno)"]
    EF -->|"whitelisted op, server-built prompt,<br/>rate limit, schema check, fallback"| GM["Google Gemini<br/>text, TTS, Search grounding"]
    EF -->|"log call + latency"| SB
    EF -->|"cache audio"| ST[("Supabase Storage")]
```

```mermaid
flowchart LR
    A["Word list or<br/>1 of 62 sets"] --> L1["1 Cards"] --> L2["2 Story"] --> L3["3 Quiz"] --> L4["4 Gap-fill"] --> L5["5 Write a sentence"]
    L5 --> R["SM-2 review<br/>Again · Hard · Good · Easy"]
    I["IELTS<br/>L · R · W · S"] --> E["Error notebook"]
    L5 --> E
    R --> D["Dashboard + Statistics"]
    E --> D
```

---

## Results and honest limits

**What is true today**

- Live and installable as a PWA. 47 production deployments on Vercel, 98 commits on `main`.
- 69 automated test files; pure logic (SRS, statistics, review sessions) is covered, including property tests that check invariants with random input.
- The measurement tables exist: `review_logs`, `ai_usage` (latency per call), `sentence_attempts`, `ielts_attempts`.
- Speaking grading time cut to about 15–20 s by sending 16 kHz audio, routing by answer length and asking for shorter output.

**What is not proven yet**

- **No outside users at scale.** Feedback so far comes from my own use, classmates and one teacher. There is no retention or band-improvement data to publish.
- **AI grading accuracy is not measured.** The 40-sentence eval set and script exist, but the human labels are still empty, so the ≥ 90% agreement target has not been tested.
- **Grammar content is checked for structure, not teaching quality.** Teacher review via the [checklist](docs/grammar-release.md) is still pending.
- **Scope grew fast.** From a vocabulary app to 4 IELTS skills, grammar and news reading. Next time I would validate with a narrower group first.
- **I did not type most of the code myself.** I used AI coding agents and kept the BA/PO work: specs, acceptance criteria, decisions, review on 375 px and 1280 px, light and dark, and requiring all tests to pass.

**Next:** put the app in front of real learners and record feedback; IELTS Speaking 2.0 ([plan](docs/ielts-speaking-plan.md)); teacher sign-off for grammar.

---

## Tech stack

| Layer | Technology |
|---|---|
| Front end | React 19, TypeScript 5.8, Tailwind (CDN), Lucide icons. No router, navigation by app state |
| Build and PWA | Vite 6, vite-plugin-pwa |
| Data and auth | Supabase (Postgres, Auth, Storage), 23 SQL migrations with Row Level Security |
| AI | Google Gemini through the `ai-proxy` Edge Function |
| Testing | Vitest, fast-check; AI evals run separately as scripts |
| Hosting | Vercel (front end), Supabase (back end) |

## Run locally

You need Node.js and a Supabase project.

```bash
npm install
```

Create `.env.local` in the project root:

```
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_ANON_KEY=<anon key>
```

```bash
npm run dev     # http://localhost:3000
npm test        # all tests
npm run build   # production build
```

AI runs through the Edge Function. Follow [supabase/functions/ai-proxy/README.md](supabase/functions/ai-proxy/README.md) to run the migrations, set `GEMINI_API_KEY` as a secret and deploy. The Gemini key is **never** placed in the browser.

## Documents

| Document | Contents |
|---|---|
| [docs/upgrade-plan-v3.md](docs/upgrade-plan-v3.md) | Plan v3: audit findings, UX proposals, risks, locked decisions |
| [docs/roadmap-v3.md](docs/roadmap-v3.md) | 8-phase roadmap, each with design, code and acceptance tests |
| [docs/ielts_writing_speaking_webapp_idea.md](docs/ielts_writing_speaking_webapp_idea.md) | IELTS Writing and Speaking module: criteria, feedback flow, MVP |
| [docs/ielts-speaking-plan.md](docs/ielts-speaking-plan.md) | Speaking 2.0: where band 5.0–6.5 learners get stuck |
| [docs/grammar-release.md](docs/grammar-release.md) | Grammar module structure and teacher review checklist |
| [docs/database-schema.md](docs/database-schema.md) | Database schema |
| [docs/context.md](docs/context.md) | Technical context and app flow |
| [Research report](reports/Ph%C6%B0%C6%A1ng%20ph%C3%A1p%20%C3%B4n%20t%E1%BA%ADp%20IELTS%204%20k%E1%BB%B9%20n%C4%83ng.md) | Cited research for all 4 IELTS skills (Vietnamese) |

---

<details>
<summary><b>🇻🇳 Bản tiếng Việt chi tiết</b></summary>

<br>

## Tóm tắt 30 giây

| | |
|---|---|
| **Sản phẩm** | Web app (PWA, cài được lên điện thoại) giúp người Việt học từ vựng bằng một bài học 5 bước, ôn lại theo lịch lặp lại ngắt quãng, và luyện đủ 4 kỹ năng IELTS với AI nhận xét theo tiêu chí. |
| **Vai trò của tôi** | Làm một mình: nghiên cứu, định nghĩa vấn đề, viết spec và tiêu chí nghiệm thu, chốt quyết định sản phẩm, điều phối AI viết code, kiểm thử, triển khai. |
| **Thời gian** | Bắt đầu 12/02/2026. Phần lớn sản phẩm được xây trong 16/10 – 26/11/2026 (86 trên 98 commit của `main`). 47 lần deploy production lên Vercel. |
| **Điểm khác biệt** | 1. Lấy **lỗi của người Việt** làm trung tâm (bẫy chuyển di từ tiếng Việt, sổ lỗi chung cho 4 kỹ năng). <br>2. **AI có rào chắn**: chấm tại chỗ khi được, chỉ gọi AI khi cần; điểm AI luôn ghi là "ước lượng"; có bộ eval để đo độ đúng. <br>3. Mỗi con số trên màn hình đều dẫn tới **một hành động tiếp theo**. |

## Vì sao tôi làm dự án này

Nhiều người học tiếng Anh, trong đó có tôi, từng chép rất nhiều từ mới vào sổ nhưng không dùng được khi nói hay viết. Ứng dụng flashcard giúp nhớ nghĩa, nhưng nhớ nghĩa chưa phải là dùng được. Khi ôn IELTS, việc còn khó hơn: chấm Writing và Speaking cần giáo viên, mà không phải ai cũng có giáo viên chữa bài mỗi ngày.

Tôi bắt đầu từ nhu cầu học của chính mình, sau đó phỏng vấn bạn cùng lớp về cách họ học từ và ôn IELTS, và xin góp ý của một giáo viên tiếng Anh về luồng bài học và phần luyện IELTS (ghi chép phỏng vấn nằm trong Notion của tôi, không nằm trong repo này). Từ đó tôi thiết kế các module nối nhau: **từ vựng → flashcard → luyện kỹ năng → sổ lỗi → dashboard**, và viết roadmap theo giai đoạn.

Dự án bắt đầu từ một app nhỏ tạo bài học từ vựng bằng AI. Sau đó tôi dùng chính nó, rà lại code và dữ liệu, và thấy nhiều chỗ chưa đúng: con số thống kê sai, từ chưa học đã bị tính là "đến hạn ôn", AI key nằm lộ trong mã phía trình duyệt. Tôi viết lại kế hoạch, sửa nền móng trước, rồi mới mở rộng sang IELTS. Mục tiêu không phải làm thật nhiều tính năng, mà là tập làm sản phẩm có kỷ luật: hiểu người dùng, chọn việc đáng làm, đo được kết quả.

## Người dùng và việc họ cần làm

Người dùng chính là **người Việt tự học tiếng Anh**, từ mất gốc đến khoảng band IELTS 6.5. Bảng dưới dùng khung **JTBD** (*Jobs To Be Done*).

| Khi tôi… | Tôi muốn… | Để… |
|---|---|---|
| gặp một danh sách từ mới | biến nó thành một bài học có ví dụ, truyện, câu hỏi | nhớ từ trong ngữ cảnh, không chỉ nhớ nghĩa tiếng Việt |
| mở app mỗi ngày mà chỉ có 5–10 phút | biết ngay hôm nay cần làm việc gì | không mất thời gian suy nghĩ và không bị ngợp |
| đã học vài trăm từ | ôn đúng những từ sắp quên, đúng lúc | không phải ôn lại tất cả từ đầu |
| viết xong một bài Writing hoặc ghi âm một câu Speaking | nhận nhận xét theo 4 tiêu chí và cách sửa cụ thể | biết bài sau cần sửa gì để lên band |
| làm sai cùng một lỗi nhiều lần | thấy các lỗi được gom lại và luyện lại đúng lỗi đó | sửa tận gốc thay vì làm thêm đề mới |
| mất gốc ngữ pháp | có lộ trình từ con số 0, biết mình đang ở đâu | học theo thứ tự, không lan man |

## Nguyên tắc sản phẩm

1. **Mỗi con số phải dẫn tới một hành động.** Chỉ số nào chưa đủ dữ liệu thì ghi "Cần thêm N lần ôn để tính", không hiện 0% hay 100% giả.
2. **Chấm tại chỗ trước, gọi AI sau.** Trắc nghiệm, điền từ, câu khớp đáp án mẫu được chấm ngay trên trình duyệt. AI chỉ dùng cho câu mở.
3. **Trung thực với người học.** Điểm AI luôn ghi là "ước lượng". Landing page không có số người dùng hay số điểm tăng vì chưa có dữ liệu thật.
4. **Ít mà sâu, theo lỗi của người Việt** (mạo từ, số nhiều, thì, "có" → "have"). Không chép kho đề có bản quyền.
5. **Nền móng trước, tính năng sau.** Sửa dữ liệu sai và lỗ hổng bảo mật trước khi thêm màn hình mới.

## Giải pháp: đi cùng người học một ngày

1. **Mở app: một danh sách việc hôm nay.** Mục tiêu hôm nay (ví dụ "Ôn 219 từ vựng", "Luyện IELTS"), chuỗi ngày học, band ước tính, và linh vật phản ứng theo tiến độ.
2. **Học từ mới: bài học 5 bước.** Nhập danh sách từ hoặc chọn 1 trong 62 bộ từ mẫu. AI tạo bài theo cấp độ CEFR, đi qua **Thẻ từ → Truyện → Trắc nghiệm → Điền từ → Đặt câu**. Ở bước Đặt câu, AI sửa tối thiểu trên chính câu của người học và giải thích bằng tiếng Việt.
3. **Ôn đúng lúc sắp quên.** SRS theo thuật toán SM-2, 4 mức chấm Lại · Khó · Tốt · Dễ. Ôn bằng lật thẻ, gõ từ (tô từng ký tự sai) hoặc viết tay. Sổ từ có tìm kiếm, lọc, đổi trạng thái hàng loạt và hoàn tác 5 giây.
4. **Luyện IELTS 4 kỹ năng.** Listening (đề, chép chính tả, chép chính tả từ YouTube); Reading (12 dạng câu hỏi, drill "False vs Not Given"); Writing (chế độ thi có giờ, AI nhận xét theo 4 tiêu chí, vòng viết lại → so band); Speaking (ghi âm, chỉ số trôi chảy, thi thử 3 Part). Có trợ lý IELTS Mentor dùng dữ liệu học của người dùng.
5. **Sổ lỗi và Thống kê.** Lỗi từ 4 kỹ năng đổ về một sổ lỗi chung, gắn nhãn, ôn lại qua trò chơi. Trang Thống kê có 3 tab: Tổng quan, Từ vựng (tỉ lệ nhớ, dự báo ôn), Kỹ năng (band theo tiêu chí).

Các tính năng khác: **Ngữ pháp** 64 bài, 7 chặng A1–C1, bài chẩn đoán khoảng 7 phút; **Đọc tiếng Anh cùng AI** chỉ dùng link Google trả về; **Hồ sơ học tập** để cá nhân hoá; **Trang Quản trị** cho giáo viên soạn đề; **PWA, sáng/tối, phím tắt**; **Landing page dạng tạp chí** cho làm thử một bài học không cần đăng ký.

## Mô hình chi phí

Hiện **chưa thu tiền**. Dù vậy chi phí AI đã có trần ngay từ đầu: hạn mức mỗi thao tác mỗi giờ cho từng người (ví dụ tạo bài 20 lần, chấm Writing 15 lần, chấm câu 60 lần), chấm tại chỗ khi được, lưu cache đề và audio, đổi model bằng biến cấu hình.

## Đo lường

Hạ tầng đo đã có, **chưa có số liệu người dùng thật để công bố.**

| Câu hỏi | Chỉ số | Nguồn | Mục tiêu |
|---|---|---|---|
| Người học có nhớ từ không? | Tỉ lệ nhớ 30 ngày | `review_logs` | 85–90% |
| Có quay lại đều không? | Chuỗi ngày học, số ngày hoạt động trong 12 tuần | `review_logs`, `user_goals` | Tăng so với tuần trước |
| Khối lượng ôn có làm ngợp không? | Dự báo số từ đến hạn 7/30 ngày | `word_mastery.next_review_date` | Không có ngày đột biến |
| AI chấm câu có đúng không? | % khớp nhãn người chấm trên bộ 40 câu | `tests/eval/sentences.json` | ≥ 90% (**chưa đo: bộ câu chưa được gắn nhãn**) |
| AI có đủ nhanh không? | Độ trễ p50 / p95 | `ai_usage.latency_ms` | p50 < 2 s, p95 < 4 s |
| Bài Reading do AI viết có dùng được không? | % bài qua bộ kiểm tra tự động | `scripts/eval-reading.ts` | Theo dõi mỗi lần đổi prompt/model |

## Cách tôi dùng AI khi xây sản phẩm

Tôi không tự gõ từng dòng code. Tôi dùng các AI agent (Kiro, Claude Code, Codex) để viết code, còn tôi giữ phần việc của một BA/PO:

1. **Viết yêu cầu có tiêu chí nghiệm thu** dạng "WHEN … THE hệ thống SHALL …" trong [.kiro/specs/](.kiro/specs/).
2. **Chia việc thành phase có điều kiện "xong"** trong [roadmap v3](docs/roadmap-v3.md). Ví dụ: "Gõ `recieve` cho từ `receive` thì hiện Gần đúng, tô đúng cặp `ie`/`ei`, gợi ý Khó".
3. **Chốt quyết định và ghi lại** trong bảng "Quyết định đã chốt" để agent không tự đổi phạm vi.
4. **Kiểm tra kết quả** trên bản chạy thử ở 375px và 1280px, sáng và tối; test tự động phải qua hết.

## Bài học

- **Dữ liệu sai thì mọi biểu đồ đều vô nghĩa.** Giờ tôi hỏi "dữ liệu này được ghi lại thế nào?" trước khi hỏi "hiển thị ra sao?".
- **Spec tốt là spec có ví dụ kiểm tra được.** "Chấm gần đúng" thì mơ hồ; "gõ `recieve` thì hiện Gần đúng và gợi ý Khó" thì AI agent làm đúng ngay.
- **AI cần được đo như một tính năng.** Không có bộ eval thì không biết đổi prompt là tốt lên hay tệ đi; việc tiếp theo là gắn nhãn đủ 40 câu.
- **Bảo mật không để sau.** Sửa key AI lộ ra sớm rẻ hơn nhiều so với khi đã có người dùng.
- **Phạm vi dễ phình.** Lần sau tôi sẽ chọn một nhóm người dùng hẹp và kiểm chứng trước khi mở rộng.

<details>
<summary><b>Cấu trúc thư mục rút gọn</b></summary>

```
├── App.tsx                    # Gốc ứng dụng, điều hướng theo AppPhase
├── views/                     # Các màn hình: Dashboard, Flashcards, ReviewSession, Ielts*, Grammar...
├── components/                # UI dùng chung và theo module
├── services/                  # Logic nghiệp vụ: SRS, thống kê, gọi AI, Supabase (+ __tests__)
├── data/                      # Nội dung tự soạn: bộ từ mẫu, 64 bài ngữ pháp, đề IELTS
├── supabase/
│   ├── functions/ai-proxy/    # Edge Function giữ AI key, prompt nằm trong ops/
│   └── migrations/            # Migration mới
├── docs/                      # Kế hoạch, schema, migration cũ, ảnh chụp màn hình
├── reports/, research_notes/  # Nghiên cứu phương pháp ôn IELTS
├── scripts/                   # Script eval AI (gọi API thật, không chạy trong test)
└── tests/eval/                # Bộ câu để đo AI
```

</details>

</details>
