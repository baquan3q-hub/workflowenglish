<div align="center">

<img src="public/icon-192.png" width="96" alt="Logo VocabMaster" />

# VocabMaster (Work-FlowEnglish)

**Học từ vựng và luyện IELTS cho người Việt: ôn đúng lúc sắp quên, luyện đúng lỗi của chính mình.**

[**Dùng thử ngay →**](https://workflowenglish.vercel.app/)

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Edge%20Functions-3ECF8E?logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Vitest](https://img.shields.io/badge/Test-Vitest%20%2B%20fast--check-6E9F18?logo=vitest&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8?logo=pwa&logoColor=white)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel&logoColor=white)

<img src="public/ielts-composition-trimmed.png" width="640" alt="Minh hoạ phòng luyện IELTS của VocabMaster" />

</div>

<!-- KIỂM TRA: trên nhánh main chưa có ảnh chụp giao diện thật. Toàn bộ ảnh trong README là minh hoạ 3D có sẵn trong public/. Nên chụp màn hình thật (Dashboard, bài học, Ôn tập, IELTS Writing, Thống kê) rồi thay vào các mục bên dưới. -->

---

## Tóm tắt 30 giây

| | |
|---|---|
| **Sản phẩm** | Web app (PWA, cài được lên điện thoại) giúp người Việt học từ vựng bằng một bài học 5 bước, ôn lại theo lịch lặp lại ngắt quãng, và luyện đủ 4 kỹ năng IELTS với AI nhận xét theo tiêu chí. |
| **Vai trò của tôi** | Làm một mình: nghiên cứu, định nghĩa vấn đề, viết spec và tiêu chí nghiệm thu, chốt quyết định sản phẩm, điều phối AI viết code, kiểm thử, triển khai. |
| **Thời gian** | Bắt đầu 12/02/2026. Phần lớn sản phẩm được xây trong 16/10 – 26/11/2026. 96 commit trên `main`. |
| **Điểm khác biệt** | 1. Lấy **lỗi của người Việt** làm trung tâm (bẫy chuyển di từ tiếng Việt, sổ lỗi chung cho 4 kỹ năng). <br>2. **AI có rào chắn**: chấm tại chỗ khi được, chỉ gọi AI khi cần; điểm AI luôn ghi là "ước lượng"; có bộ eval để đo độ đúng. <br>3. Mỗi con số trên màn hình đều dẫn tới **một hành động tiếp theo**. |

---

## Vì sao tôi làm dự án này

<!-- KIỂM TRA: đoạn này viết từ tài liệu trong repo (thư toà soạn trên landing page, kế hoạch v3). Hãy sửa lại bằng trải nghiệm thật của bạn. -->

Nhiều người học tiếng Anh, trong đó có tôi, từng chép rất nhiều từ mới vào sổ nhưng không dùng được khi nói hay viết. Ứng dụng flashcard giúp nhớ nghĩa, nhưng nhớ nghĩa chưa phải là dùng được. Khi ôn IELTS, việc còn khó hơn: chấm Writing và Speaking cần giáo viên, mà không phải ai cũng có giáo viên chữa bài mỗi ngày.

Dự án bắt đầu từ một app nhỏ tạo bài học từ vựng bằng AI. Sau đó tôi dùng chính nó, rà lại code và dữ liệu, và thấy nhiều chỗ chưa đúng: con số thống kê sai, từ chưa học đã bị tính là "đến hạn ôn", AI key nằm lộ trong mã phía trình duyệt. Tôi viết lại kế hoạch, sửa nền móng trước, rồi mới mở rộng sang IELTS. Mục tiêu của tôi không phải làm thật nhiều tính năng. Mục tiêu là tập làm sản phẩm có kỷ luật: hiểu người dùng, chọn việc đáng làm, đo được kết quả.

---

## Người dùng và việc họ cần làm

Người dùng chính là **người Việt tự học tiếng Anh**, từ mất gốc đến khoảng band IELTS 6.5. Bảng dưới dùng khung **JTBD** (*Jobs To Be Done*: mô tả người dùng "thuê" sản phẩm để làm xong việc gì).

| Khi tôi… | Tôi muốn… | Để… |
|---|---|---|
| gặp một danh sách từ mới (theo chủ đề, theo đề thi) | biến nó thành một bài học có ví dụ, truyện, câu hỏi | nhớ từ trong ngữ cảnh, không chỉ nhớ nghĩa tiếng Việt |
| mở app mỗi ngày mà chỉ có 5–10 phút | biết ngay hôm nay cần làm đúng một việc gì | không mất thời gian suy nghĩ và không bị ngợp |
| đã học vài trăm từ | ôn đúng những từ sắp quên, đúng lúc | không phải ôn lại tất cả từ đầu |
| viết xong một bài IELTS Writing hoặc ghi âm một câu Speaking | nhận nhận xét theo 4 tiêu chí và cách sửa cụ thể | biết bài sau cần sửa gì để lên band |
| làm sai cùng một lỗi nhiều lần (mạo từ, thì, giới từ) | thấy các lỗi được gom lại và luyện lại đúng lỗi đó | sửa tận gốc thay vì làm thêm đề mới |
| mất gốc ngữ pháp | có lộ trình từ con số 0, biết mình đang ở đâu | học theo thứ tự, không học lan man |

<!-- KIỂM TRA: chưa có tài liệu phỏng vấn người dùng trong repo. Bảng JTBD suy ra từ docs/upgrade-plan-v3.md, docs/ielts-speaking-plan.md mục 2 và báo cáo nghiên cứu. Nếu bạn có phỏng vấn/khảo sát thật thì thêm vào đây. -->

---

## Nguyên tắc sản phẩm

Năm nguyên tắc này dùng để quyết định **làm gì** và **không làm gì**.

1. **Mỗi con số phải dẫn tới một hành động.** Chỉ số nào chưa đủ dữ liệu thì ghi "Cần thêm N lần ôn để tính", không hiện 0% hay 100% giả. *Không làm:* biểu đồ chỉ để trang trí.
2. **Chấm tại chỗ trước, gọi AI sau.** Câu trắc nghiệm, điền từ, câu khớp đáp án mẫu được chấm ngay trên trình duyệt. AI chỉ dùng cho câu mở. *Không làm:* gửi mọi thứ lên AI cho "thông minh".
3. **Trung thực với người học.** Điểm AI luôn ghi là "ước lượng", không phải điểm IELTS chính thức. Landing page không có số người dùng hay số điểm tăng, vì chưa có dữ liệu thật. *Không làm:* hứa hẹn kết quả không chứng minh được.
4. **Ít mà sâu, theo lỗi của người Việt.** Nội dung bám vào lỗi người Việt hay mắc (mạo từ, số nhiều, thì, "có" → "have"). *Không làm:* kho đề khổng lồ chép từ sách có bản quyền.
5. **Nền móng trước, tính năng sau.** Sửa dữ liệu sai và lỗ hổng bảo mật trước khi thêm màn hình mới. *Không làm:* đắp tính năng lên dữ liệu chưa đúng.

---

## Giải pháp: đi cùng người học một ngày

### 1. Mở app: một hành động chính

<img src="public/mascot/wave.png" width="120" align="right" alt="Mascot mèo vẫy tay" />

Trang chủ chỉ đưa ra **một** nút chính, chọn theo thứ tự ưu tiên: đang giữa bài thì "Tiếp tục bài Du lịch"; có từ đến hạn thì "Ôn 12 từ (~4 phút)"; có câu sai chưa luyện thì "Luyện 3 câu sai"; còn lại thì "Học bài mới". Kèm theo là mục tiêu hôm nay, chuỗi ngày học, và một linh vật phản ứng theo tiến độ.

<br clear="right" />

### 2. Học từ mới: bài học 5 bước

<img src="public/glossy-open-book.png" width="120" align="right" alt="Minh hoạ cuốn sách mở" />

Người học nhập danh sách từ, hoặc chọn 1 trong 62 bộ từ mẫu. AI tạo bài học theo cấp độ **CEFR** (khung trình độ châu Âu, từ A1 đến C2). Bài đi từ nhận biết đến tự dùng qua 5 bước: **Thẻ từ → Truyện → Trắc nghiệm → Điền từ → Đặt câu**. Ở bước Đặt câu, người học dịch câu Việt sang Anh; AI sửa tối thiểu trên chính câu của họ và giải thích bằng tiếng Việt. Cuối bài là màn Tổng kết, bài được lưu tự động.

<br clear="right" />

### 3. Ôn đúng lúc sắp quên

<img src="public/review-refresh.png" width="120" align="right" alt="Minh hoạ vòng ôn tập" />

App dùng **SRS** (*Spaced Repetition System*: lặp lại ngắt quãng, ôn mỗi từ ngay trước lúc sắp quên) theo thuật toán **SM-2**. Mỗi lần ôn có 4 mức chấm: Lại · Khó · Tốt · Dễ. Có thể ôn bằng lật thẻ, gõ từ (tô từng ký tự sai) hoặc viết tay trên bảng vẽ. Sổ từ cho tìm kiếm, lọc theo trạng thái, đổi trạng thái hàng loạt và hoàn tác trong 5 giây.

<br clear="right" />

### 4. Luyện IELTS 4 kỹ năng

<p>
<img src="public/listening-3d.png" width="72" alt="Listening" />
<img src="public/reading-3d.png" width="72" alt="Reading" />
<img src="public/writing-3d.png" width="72" alt="Writing" />
<img src="public/speaking-3d.png" width="72" alt="Speaking" />
</p>

- **Listening:** làm đề hoặc từng Part, chép chính tả từng câu (lộ dần đến chữ sai đầu tiên), chép chính tả từ video YouTube.
- **Reading:** đủ 12 dạng câu hỏi, bài chiến lược theo dạng, drill riêng cho "False vs Not Given", tra từ ngay trong bài.
- **Writing:** thư viện hướng dẫn, chế độ thi có đếm giờ, AI nhận xét theo 4 tiêu chí, vòng **viết lại → so band**.
- **Speaking:** ghi âm, chỉ số trôi chảy (từ/phút, từ đệm, khoảng ngừng), thi thử 3 Part có giám khảo đọc câu hỏi.
- **Trợ lý IELTS Mentor:** chat với AI, lưu lịch sử vào tài khoản, dùng dữ liệu học của người dùng để trả lời.

### 5. Sổ lỗi, ôn lỗi và thấy mình tiến bộ

<img src="public/analytics-pastel-3d.webp" width="120" align="right" alt="Minh hoạ biểu đồ tiến bộ" />

Lỗi từ cả 4 kỹ năng đổ về một **Sổ lỗi** chung, gắn nhãn (thì, mạo từ, giới từ…). Người học ôn lại lỗi qua các trò chơi ôn tập. Trang Thống kê có 3 tab: Tổng quan (4 chỉ số so với tuần trước, lịch hoạt động 12 tuần), Từ vựng (tỉ lệ nhớ, dự báo khối lượng ôn) và Kỹ năng (band IELTS theo tiêu chí).

<br clear="right" />

<details>
<summary><b>Các tính năng khác</b></summary>

<br>

| Tính năng | Mô tả ngắn |
|---|---|
| <img src="public/grammar-book.webp" width="40" alt="" /> **Ngữ pháp** | 64 bài, 7 chặng từ A1 đến C1. Bài chẩn đoán khoảng 7 phút để biết bắt đầu từ đâu. Câu luyện theo 5 mức: nhận biết, có khung, dịch, tự viết, tự nói. |
| <img src="public/lll-globe.webp" width="40" alt="" /> **Đọc tiếng Anh cùng AI** | Người học hỏi về chủ đề mình thích; AI tìm bài báo, video tiếng Anh thật (chỉ dùng link Google trả về, không dùng link do AI tự viết). Trước khi đọc có tóm tắt và từ khoá; sau khi đọc, người học viết vài câu và nhận phản hồi. |
| **Hồ sơ học tập** | Người học khai mục tiêu, trình độ, sở thích. Các thao tác AI đọc hồ sơ này để cá nhân hoá nội dung. |
| **Trang Quản trị** | Giáo viên soạn và xuất bản đề Listening, Reading, Writing; có nút kiểm tra AI còn chạy không. |
| **PWA, sáng/tối, phím tắt** | Cài được lên màn hình chính. Space lật thẻ, 1–4 chấm, Z hoàn tác. Vùng chạm ≥ 44px, tôn trọng `prefers-reduced-motion`. |
| **Landing page dạng tạp chí** | "VocabMaster, Số 01": người xem tự làm thử một bài học ngay trên trang, không cần đăng ký. |

</details>

---

## Các quyết định sản phẩm đáng kể

Mỗi quyết định theo mẫu **Vấn đề → Quyết định → Đánh đổi**.

### 1. Sửa nền móng dữ liệu trước khi làm thêm tính năng

- **Vấn đề:** Khi rà code, tôi thấy biểu đồ "Hoạt động 7 ngày" đếm theo lần ôn gần nhất, nên mỗi lần ôn lại thì số liệu của ngày cũ biến mất. Từ vừa tạo, chưa học, đã bị tính "cần ôn hôm nay". Từ chưa chấm lần nào hiện "Tỷ lệ: 100%". Lịch sử ôn tập lại không thể bù sau.
- **Quyết định:** Thêm một "Giai đoạn 0": bảng nhật ký `review_logs` ghi mọi lần chấm, gom logic chấm SRS đang viết lặp ở 2 nơi về một hàm duy nhất, và đưa lên sớm nhất để dữ liệu bắt đầu tích luỹ.
- **Đánh đổi:** Chậm ra tính năng mới khoảng 1–1,5 ngày. Đổi lại, mọi biểu đồ sau này đều đúng, và thêm nguồn chấm mới (gõ từ, viết tay, đặt câu) không sinh thêm bản sao logic.

### 2. Đưa AI key ra khỏi trình duyệt, kèm giới hạn tần suất

- **Vấn đề:** Gemini API key được nhúng vào mã JavaScript gửi xuống trình duyệt. Ai mở DevTools cũng lấy được. Tính năng Đặt câu sắp làm số lần gọi AI tăng gấp đôi.
- **Quyết định:** Tạo **Edge Function** `ai-proxy` (hàm chạy trên máy chủ của Supabase). Chỉ người đã đăng nhập mới gọi được. Hàm chỉ nhận một danh sách thao tác cố định, prompt dựng ở máy chủ. Mỗi thao tác có hạn mức số lần gọi mỗi giờ cho từng người. Model chính lỗi thì tự chuyển sang model dự phòng. Sau đó đổi key cũ.
- **Đánh đổi:** Mỗi lần gọi chậm thêm khoảng 100–300 ms và phải deploy thêm một thành phần. Đổi lại, key an toàn, chi phí AI có trần, và có bảng `ai_usage` để đo độ trễ thật.

### 3. Chấm 4 mức thay cho 2 nút nhanh

- **Vấn đề:** Bản spec đầu (`.kiro/specs/learning-quality-v2`) có 2 nút "Đã nhớ / Cần ôn lại" trên flashcard cho nhanh. Nhưng phiên Ôn tập lại dùng 4 mức. Hai cách chấm khác nhau làm dữ liệu SRS không đồng nhất.
- **Quyết định:** Ở kế hoạch v3, thay bằng 4 mức (Lại · Khó · Tốt · Dễ) dùng chung một component. Giữ vuốt trái/phải cho người muốn nhanh. Khi gõ từ, app **gợi ý sẵn** mức chấm (đúng → Tốt, gần đúng → Khó, sai → Lại) nhưng người học vẫn bấm xác nhận.
- **Đánh đổi:** Người học phải chọn giữa nhiều nút hơn. Đổi lại, dữ liệu chính xác hơn và người học vẫn giữ quyền tự đánh giá.

### 4. Đặt câu: chấm tại chỗ trước, chỉ gọi AI khi cần

- **Vấn đề:** Người học muốn biết câu mình viết đúng chưa, ngay lập tức. Gọi AI cho mọi câu thì chậm và tốn.
- **Quyết định:** AI tạo đề **ngay khi tạo bài**, chạy nền trong lúc người học làm flashcard, nên tới bước Đặt câu không phải chờ. Mỗi câu có sẵn 1–3 bản dịch mẫu; câu khớp mẫu được chấm "Đúng" tại chỗ. Câu khác mới gửi AI, kèm rubric rõ ràng: không trừ điểm cách diễn đạt khác nhưng đúng. Có bộ 40 câu do người chấm nhãn để đo AI.
- **Đánh đổi:** Mỗi bài tốn một lần gọi AI dù người học có thể bỏ ngang. Đổi lại: 0 giây chờ, ít lượt gọi AI hơn, và có cách chứng minh "chấm đúng" thay vì chỉ cảm nhận.

### 5. Ghi rõ "điểm AI ước lượng" và không bịa số liệu

- **Vấn đề:** AI chấm Writing/Speaking có thể khác giám khảo thật. Nghiên cứu cho thấy AI bám rubric tốt nhưng kém người ở khả năng ưu tiên lỗi, và cùng một bài có thể được chấm khác nhau giữa các lần.
- **Quyết định:** Mọi nơi đều gọi là "band ước lượng". FAQ trả lời thẳng câu "AI có thay được giám khảo không?" là "Không". Landing page không có số người học, số sao hay số điểm tăng.
- **Đánh đổi:** Trang giới thiệu kém "hấp dẫn" hơn kiểu quảng cáo thông thường. Đổi lại, người học có kỳ vọng đúng và sản phẩm không hứa điều chưa chứng minh.

### 6. Nội dung tự soạn, tôn trọng bản quyền

- **Vấn đề:** Cách nhanh nhất để có nội dung IELTS là chép đề từ sách. YouTube không cho tách audio ra khỏi trình phát.
- **Quyết định:** Tự soạn đề theo đúng format IELTS. Video YouTube chỉ nhúng bằng trình phát chính thức. Nguồn audio tự lưu lấy từ nguồn mở (VOA Learning English, LibriVox). Bài Reading do AI viết phải qua bộ kiểm tra tự động và được đọc lại.
- **Đánh đổi:** Ít nội dung hơn và tốn công soạn. Đổi lại, sản phẩm không vướng pháp lý khi mở rộng.

### 7. Thiết kế lặp lại dựa trên bản chạy thật

- **Vấn đề:** Trang chủ IELTS đã thử 3 hướng trong cùng một ngày (26/10/2026): kính mờ kiểu iOS, phẳng pastel, và 3D. Module Ngữ pháp bản đầu chỉ là thư viện chủ đề A1–A2, chưa trả lời được "tôi nên bắt đầu từ đâu".
- **Quyết định:** Trang chủ IELTS quay lại bản 3D. Module Ngữ pháp được dựng lại thành lộ trình 7 chặng, có bài chẩn đoán đầu vào.
- **Đánh đổi:** Tốn công làm lại. Đổi lại, quyết định dựa trên việc dùng thử bản chạy thật thay vì đoán trên giấy.

<!-- KIỂM TRA mục 7: lý do chọn bản 3D không được ghi trong commit. Hãy bổ sung lý do thật (ví dụ: ai góp ý, đã so sánh trên thiết bị nào). -->

> **Về vòng phản hồi người dùng:** repo hiện chưa có tài liệu phỏng vấn hay khảo sát người dùng bên ngoài. Phản hồi hiện có đến từ (1) tự dùng sản phẩm và rà code, (2) bộ eval có nhãn do người chấm, (3) phiếu duyệt nội dung ngữ pháp dành cho giáo viên ([docs/grammar-release.md](docs/grammar-release.md)).

<!-- KIỂM TRA: nếu bạn đã cho bạn bè/học viên dùng thử, thêm vài phản hồi cụ thể và thay đổi bạn đã làm theo phản hồi đó. Đây là phần nhà tuyển dụng BA quan tâm nhất. -->

---

## Mô hình kinh doanh

Hiện tại **chưa có mô hình thu tiền**. Người học dùng miễn phí, không cần thẻ thanh toán (theo FAQ trên landing page).

Dù chưa thu tiền, chi phí AI đã có trần ngay từ đầu, vì đây là chi phí biến đổi lớn nhất:

| Đòn bẩy chi phí | Cách làm trong sản phẩm |
|---|---|
| Giới hạn tần suất | Mỗi thao tác AI có hạn mức riêng mỗi giờ cho mỗi người (ví dụ tạo bài 20 lần, chấm Writing 15 lần, chấm câu 60 lần) |
| Chấm tại chỗ | Trắc nghiệm, điền từ, câu khớp đáp án mẫu không gọi AI |
| Tạo một lần, dùng nhiều lần | Đề Đặt câu lưu trong bài học; audio và phần hỗ trợ đọc được lưu cache, lần sau không tính lượt |
| Đổi model không cần sửa code | Danh sách model chính và dự phòng đặt bằng biến cấu hình |

<!-- KIỂM TRA: nếu bạn có ý tưởng mô hình kinh doanh (freemium theo lượt chấm AI, gói cho trung tâm/giáo viên…), hãy thêm vào đây kèm lý do. README không tự đặt ra mô hình vì repo chưa có tài liệu nào về giá. -->

---

## Đo lường

Mỗi câu hỏi sản phẩm đi kèm một chỉ số. Hạ tầng đo (các bảng `review_logs`, `ai_usage`, `sentence_attempts`, `ielts_attempts` và các script eval) đã có. **Chưa có số liệu người dùng thật để công bố.**

| Câu hỏi | Chỉ số | Nguồn dữ liệu | Mục tiêu |
|---|---|---|---|
| Người học có thật sự nhớ từ không? | Tỉ lệ nhớ 30 ngày: % lần chấm Tốt/Dễ trên từ đã qua giai đoạn học | `review_logs` | 85–90% (mức lành mạnh của SRS) |
| Người học có quay lại đều không? | Chuỗi ngày học, số ngày có hoạt động trong 12 tuần | `review_logs`, `user_goals` | Tăng so với tuần trước |
| Khối lượng ôn có làm người học ngợp không? | Dự báo số từ đến hạn trong 7/30 ngày tới | `word_mastery.next_review_date` | Không có ngày đột biến |
| AI chấm câu có đúng không? | % khớp nhãn của người chấm trên bộ 40 câu | `tests/eval/sentences.json`, `scripts/eval-sentences.ts` | ≥ 90% |
| AI chấm có đủ nhanh không? | Độ trễ p50 / p95 (*p95: 95% lượt gọi nhanh hơn mức này*) | `ai_usage.latency_ms` | p50 < 2 giây, p95 < 4 giây |
| AI chấm Speaking có ổn định không? | Độ lệch band giữa 3 lần chấm cùng một bài, và so với giáo viên | Script eval Speaking (trong kế hoạch) | Lệch ≤ 0,5 band |
| Bài Reading do AI viết có dùng được không? | % bài qua bộ kiểm tra tự động | `scripts/eval-reading.ts` | Theo dõi mỗi lần đổi prompt hoặc model |
| Người học có tiến bộ ở IELTS không? | Band ước lượng theo từng tiêu chí theo thời gian | `ielts_attempts` | Tăng dần ở tiêu chí yếu nhất |

---

## Cách tôi nghiên cứu và dùng AI

### Nghiên cứu trước khi làm

- **Báo cáo phương pháp ôn IELTS 4 kỹ năng** ([đọc báo cáo](reports/Ph%C6%B0%C6%A1ng%20ph%C3%A1p%20%C3%B4n%20t%E1%BA%ADp%20IELTS%204%20k%E1%BB%B9%20n%C4%83ng.md)): tổng hợp nghiên cứu về lỗi của người Việt (ví dụ: collocation 32,95%, word form 17,90%, giới từ 15,63% theo Le 2023), về cách chữa bài hiệu quả và về độ khó thích ứng. Mỗi kết luận có nguồn. Báo cáo cũng nói rõ các con số đề xuất chỉ là "giá trị khởi điểm để A/B test", chưa được kiểm chứng.
- **Quan sát trực tiếp các sản phẩm khác:** dailydictation.com (gõ → Check → lộ dần đến lỗi đầu tiên), Write & Improve (cố ý giới hạn số lỗi được chỉ ra để người học không nản), Duolingo (giữ khoảng 90% nội dung đã biết, 10% mới). Các quan sát này trở thành quyết định thiết kế cụ thể trong app.
- **Ghi chú nghiên cứu theo từng kỹ năng** trong [research_notes](research_notes/Ph%C6%B0%C6%A1ng%20ph%C3%A1p%20%C3%B4n%20t%E1%BA%ADp%20IELTS%204%20k%E1%BB%B9%20n%C4%83ng/): format đề, band descriptor chính thức, khung trả lời.
- **Rà soát chính sản phẩm của mình:** 8 vấn đề của trang Thống kê, xếp theo mức độ (sai dữ liệu, gây hiểu nhầm, lãng phí, UX) trong [kế hoạch v3](docs/upgrade-plan-v3.md).

### AI là đồng đội khi xây sản phẩm

<!-- KIỂM TRA: tên công cụ suy ra từ repo (.kiro/specs, nhánh codex/..., thư mục .claude/). Hãy sửa nếu chưa đúng. -->

Tôi không tự gõ từng dòng code. Tôi dùng các AI agent (Kiro, Claude Code, Codex) để viết code, còn tôi giữ phần việc của một BA/PO:

1. **Viết yêu cầu có tiêu chí nghiệm thu.** Ví dụ trong [.kiro/specs/](.kiro/specs/): user story kèm tiêu chí dạng "WHEN … THE hệ thống SHALL …".
2. **Chia việc thành phase có điều kiện "xong".** [Roadmap v3](docs/roadmap-v3.md) có 8 phase. Mỗi phase ghi rõ thiết kế, migration cần chạy, việc của tôi, và nghiệm thu đo được. Ví dụ: "Gõ `recieve` cho từ `receive` thì hiện Gần đúng, tô đúng cặp `ie`/`ei`, gợi ý Khó".
3. **Chốt quyết định và ghi lại.** Mỗi kế hoạch có bảng "Quyết định đã chốt" để agent không tự đổi phạm vi.
4. **Kiểm tra kết quả.** Duyệt trên bản chạy thử ở 375px và 1280px, sáng và tối. Test tự động phải qua hết (69 file test, có property test kiểm tra các bất biến).

### AI bên trong sản phẩm, có rào chắn

- AI trả về JSON theo **schema cố định**. Sai schema thì thử lại một lần, rồi chuyển model dự phòng.
- Prompt chấm luôn kèm câu gốc, đáp án mẫu, từ mục tiêu và trình độ, để AI chấm có căn cứ.
- AI tìm bài đọc chỉ được dùng link do Google Search trả về, không dùng link AI tự viết ra.
- Đo AI bằng **bộ eval** (tập câu có nhãn đúng/sai do người chấm) mỗi khi đổi prompt hoặc model.
- Tối ưu thực tế: rút thời gian chấm Speaking xuống khoảng 15–20 giây bằng cách gửi audio 16 kHz, chọn model theo độ dài bài, và yêu cầu AI trả lời gọn.

---

## Kiến trúc

```mermaid
flowchart LR
    U["Người học<br/>(trình duyệt / PWA)"] --> FE["React SPA<br/>Vite + TypeScript"]
    FE -->|"chấm tại chỗ"| LOCAL["Logic thuần<br/>SM-2, so khớp chính tả, chấm đề đóng"]
    FE -->|"đăng nhập, dữ liệu học"| SB[("Supabase<br/>Auth + Postgres + RLS")]
    FE -->|"op + payload + JWT"| EF["Edge Function<br/>ai-proxy (Deno)"]
    EF -->|"prompt dựng ở server"| GM["Google Gemini<br/>text, TTS, Search grounding"]
    EF -->|"ghi lượt gọi, độ trễ"| SB
    EF -->|"cache audio"| ST[("Supabase Storage")]
```

**RLS** (*Row Level Security*): quy tắc trong cơ sở dữ liệu để mỗi người chỉ đọc và ghi được dữ liệu của chính mình. **JWT**: mã đăng nhập gửi kèm mỗi yêu cầu để máy chủ biết ai đang gọi.

| Lớp | Công nghệ | Ghi chú |
|---|---|---|
| Giao diện | React 19, TypeScript 5.8, Tailwind (CDN), Lucide icons | Không dùng router, điều hướng bằng state |
| Build và PWA | Vite 6, vite-plugin-pwa | Cài được lên màn hình chính |
| Dữ liệu và đăng nhập | Supabase (Postgres, Auth, Storage) | 23 file migration SQL, chạy lại được, có RLS |
| AI | Google Gemini qua Edge Function `ai-proxy` | Khoảng 30 thao tác cố định, có hạn mức và model dự phòng |
| Kiểm thử | Vitest, fast-check (property test) | Logic thuần có test; eval AI chạy riêng bằng script |
| Triển khai | Vercel (frontend), Supabase (backend) | |

<details>
<summary><b>Cấu trúc thư mục rút gọn</b></summary>

```
├── App.tsx                    # Gốc ứng dụng, điều hướng theo AppPhase
├── views/                     # ~40 màn hình: Dashboard, Flashcards, ReviewSession, VocabLibrary,
│                              #   Ielts*Hub/Practice/Feedback, Grammar, LifelongLearning...
├── components/                # UI dùng chung và theo module: ielts/, grammar/, flashcards/, chat/, landing/
├── services/                  # Logic nghiệp vụ: SRS, thống kê, gọi AI (aiClient), Supabase
├── data/                      # Nội dung tự soạn: bộ từ mẫu, 64 bài ngữ pháp, đề IELTS
├── supabase/
│   ├── functions/ai-proxy/    # Edge Function giữ AI key, prompt nằm trong ops/
│   └── migrations/            # Migration mới
├── docs/                      # Kế hoạch, schema, migration cũ (001–018)
├── reports/, research_notes/  # Nghiên cứu phương pháp ôn IELTS
├── scripts/                   # Script eval AI (gọi API thật, không chạy trong test)
└── tests/eval/                # Bộ câu có nhãn để đo AI
```

</details>

---

## Bài học

<!-- KIỂM TRA: các bài học dưới đây suy ra từ tài liệu. Hãy giữ những ý đúng với bạn và thêm bài học riêng. -->

- **Dữ liệu sai thì mọi biểu đồ đều vô nghĩa.** Trang thống kê từng hiển thị đẹp nhưng sai từ gốc. Giờ tôi hỏi "dữ liệu này được ghi lại thế nào?" trước khi hỏi "hiển thị ra sao?".
- **Spec tốt là spec có ví dụ kiểm tra được.** Câu "chấm gần đúng" rất mơ hồ. Câu "gõ `recieve` thì hiện Gần đúng và gợi ý Khó" thì AI agent làm đúng ngay và tôi kiểm tra được.
- **AI cần được đo như một tính năng.** Không có bộ eval thì không biết đổi prompt là tốt lên hay tệ đi.
- **Bảo mật không để sau.** Key AI từng nằm lộ trong mã phía trình duyệt. Sửa sớm rẻ hơn nhiều so với sửa khi đã có người dùng.
- **Phạm vi dễ phình.** Từ một app từ vựng, dự án lan sang 4 kỹ năng IELTS, ngữ pháp, đọc báo. Lần sau tôi sẽ chọn một nhóm người dùng hẹp và kiểm chứng với họ trước khi mở rộng.

## Việc đang làm tiếp

- [ ] **Đưa sản phẩm cho người học thật dùng thử** và ghi lại phản hồi, để có số liệu thật cho phần Đo lường.
- [ ] **IELTS Speaking 2.0** ([kế hoạch](docs/ielts-speaking-plan.md)): nội dung lưu trong cơ sở dữ liệu thay vì nằm cứng trong code, vòng "nói lại → so band", Part 3 có hỏi vặn kiểu giám khảo, story bank cá nhân thay cho học thuộc bài mẫu.
- [ ] **Giáo viên duyệt nội dung ngữ pháp** theo phiếu duyệt trong [grammar-release.md](docs/grammar-release.md). Test tự động chỉ bảo đảm cấu trúc, chưa bảo đảm chất lượng sư phạm.
- [ ] Bổ sung ảnh chụp màn hình thật vào README.

---

## Chạy trên máy

Cần Node.js và một project Supabase.

```bash
npm install
```

Tạo file `.env.local` ở thư mục gốc:

```
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_ANON_KEY=<anon key>
```

```bash
npm run dev     # mở http://localhost:3000
npm test        # chạy toàn bộ test
npm run build   # build bản production
```

Phần AI chạy qua Edge Function. Làm theo [supabase/functions/ai-proxy/README.md](supabase/functions/ai-proxy/README.md) để chạy migration, đặt `GEMINI_API_KEY` làm secret và deploy. Gemini key **không bao giờ** đặt ở phía trình duyệt.

## Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [docs/upgrade-plan-v3.md](docs/upgrade-plan-v3.md) | Kế hoạch v3: rà soát vấn đề, đề xuất UX, rủi ro, quyết định đã chốt |
| [docs/roadmap-v3.md](docs/roadmap-v3.md) | Lộ trình 8 phase, mỗi phase có thiết kế, code và tiêu chí nghiệm thu |
| [docs/ielts_writing_speaking_webapp_idea.md](docs/ielts_writing_speaking_webapp_idea.md) | Ý tưởng module IELTS Writing và Speaking: tiêu chí chấm, khung bài, luồng phản hồi AI, MVP |
| [docs/ielts-speaking-plan.md](docs/ielts-speaking-plan.md) | Kế hoạch Speaking 2.0: người Việt band 5.0–6.5 vướng ở đâu, và thiết kế giải quyết |
| [docs/grammar-release.md](docs/grammar-release.md) | Module Ngữ pháp: cấu trúc nội dung, 5 mức luyện, phiếu duyệt của giáo viên |
| [docs/database-schema.md](docs/database-schema.md) | Sơ đồ cơ sở dữ liệu |
| [docs/context.md](docs/context.md) | Bối cảnh kỹ thuật và luồng ứng dụng |
| [Báo cáo phương pháp ôn IELTS](reports/Ph%C6%B0%C6%A1ng%20ph%C3%A1p%20%C3%B4n%20t%E1%BA%ADp%20IELTS%204%20k%E1%BB%B9%20n%C4%83ng.md) | Nghiên cứu có trích dẫn cho cả 4 kỹ năng |
| [.kiro/specs/](.kiro/specs/) | Spec yêu cầu, thiết kế và danh sách việc cho cá nhân hoá và chất lượng học |
| [supabase/functions/ai-proxy/README.md](supabase/functions/ai-proxy/README.md) | Danh sách thao tác AI, hạn mức, model và cách deploy |
