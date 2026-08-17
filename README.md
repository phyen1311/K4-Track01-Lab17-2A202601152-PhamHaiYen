# Lab 17 — Problem Interview & Reverse Engineering

## 1. Thông tin cá nhân và nhóm

- **Họ và tên:** Phạm Hải Yến
- **Mã học viên:** 2A202601152
- **Tên nhóm:** 2thanhvien
- **Thành viên:**
  - Phạm Hải Yến — 2A202601152
  - Huỳnh Thị Hải Châu — 2A202601912
- **Case study:** Case B — AI Notes: Personal Learning Notes

Tài liệu liên quan:

- [Reverse-engineering cá nhân của Yến](individual/Yen.md)
- [Interview Record của Yến](interview/notesYen.md)
- [Reverse-engineering cá nhân của Châu](individual/Chau.md)
- [Interview Record của Châu](interview/notesChau.md)

## 2. Problem Hypothesis Brief — Kết quả Chặng 1

### Capability trung tính

Giúp học viên lưu nhanh nội dung trong lúc học nhưng vẫn giữ đủ ngữ cảnh để có thể tìm, hiểu và sử dụng lại nội dung đó khi ôn tập hoặc tra cứu.

Capability này không phụ thuộc vào AI, highlight hay một giao diện cụ thể.

### Actor ưu tiên

Học viên VLearn có thói quen ghi chú, highlight, chụp màn hình hoặc lưu nội dung trong lúc học để xem lại sau.

### Situation và Job

Khi cần dùng lại kiến thức từ một buổi học đã qua, học viên muốn nhanh chóng tìm và hiểu những nội dung mình từng lưu cùng ngữ cảnh của chúng để ôn tập hoặc tra cứu mà không phải xem lại phần lớn bài học.

### Problem Hypothesis

> Khi học một bài trên VLearn và lưu lại những nội dung quan trọng, chưa hiểu hoặc muốn xem lại sau, học viên có thể gặp khó khăn khi sử dụng lại thông tin đã lưu vì các note, highlight hoặc screenshot thường được tạo nhanh, rời rạc và thiếu ngữ cảnh về nội dung gốc hoặc lý do được lưu. Họ có thể phải mất thêm thời gian tìm lại bài, đọc lại nội dung hoặc tự tổng hợp trước khi sử dụng những ghi chú đó để ôn tập.

Đây là giả thuyết nhóm đưa sang Chặng 2 để kiểm chứng, chưa phải là một vấn đề đã được xác thực.

### Điều cần kiểm chứng

Giả thuyết chỉ được hỗ trợ khi có evidence cho thấy:

1. Học viên thực sự lưu nội dung trong lúc học.
2. Họ có nhu cầu quay lại sử dụng nội dung đã lưu.
3. Khi quay lại, họ gặp khó khăn do thiếu ngữ cảnh hoặc khó tìm nội dung gốc.
4. Họ phải dùng workaround hoặc bỏ thêm công sức để xử lý.
5. Friction tạo ra hậu quả thực tế và có dấu hiệu lặp lại.

Giả thuyết sẽ yếu đi nếu học viên dễ dàng sử dụng lại note, đã có workflow hiệu quả, không mất đáng kể thời gian hoặc hầu như không quay lại xem nội dung đã lưu.

### Các cách giải thích cạnh tranh

- Người học không biết nên ưu tiên ôn phần nào trước.
- Việc ghi chú đủ chi tiết làm gián đoạn luồng học ngay trong lúc học.

Nhóm giữ hai cách giải thích này để kiểm tra nhưng không gộp chúng vào Pain A và không mặc định chúng đúng.

## 3. Conversation Guide — Phiên bản cuối sau khi luyện

### Mục tiêu

Tìm evidence về hành vi đã xảy ra, cách người học sử dụng lại nội dung, workaround và hậu quả thực tế. Buổi phỏng vấn không dùng để giới thiệu hoặc xin ý kiến về AI Notes.

### Lời mở đầu

> Nhóm mình đang tìm hiểu cách học viên lưu và sử dụng lại nội dung trong quá trình học. Mình muốn nghe về một trải nghiệm thực tế gần đây của bạn. Không có câu trả lời đúng hay sai và mình không giới thiệu hoặc đánh giá một tính năng nào trong buổi này. Nếu bạn đồng ý, mình sẽ ghi âm chỉ để xem lại nội dung phỏng vấn và không chia sẻ công khai.

### Recruitment check

> Trong 7 ngày gần đây, bạn có từng lưu một nội dung khi học trên VLearn để xem lại sau không? Bạn có thể kể ngắn về lần đó không?

Câu hỏi này chỉ dùng để xác nhận người tham gia đúng tiêu chí, không được dùng riêng câu trả lời này làm evidence chính.

### Story opener

> Kể mình nghe về lần gần nhất trong 7 ngày qua bạn lưu một nội dung khi học trên VLearn. Khi đó bạn đang học gì và điều gì khiến bạn quyết định lưu nội dung đó?

### Câu hỏi chính theo trình tự thời gian

1. **Hành vi lưu:** “Lúc đó bạn đã lưu nội dung bằng cách nào?”
2. **Điều xảy ra tiếp theo:** “Sau khi lưu, chuyện gì diễn ra tiếp theo?”
3. **Nhu cầu dùng lại:** “Sau buổi học, bạn có quay lại phần đã lưu không?”
   - Nếu có: “Lần gần nhất là khi nào và bạn đã tìm, đọc hoặc dùng nội dung đó như thế nào?”
   - Nếu không: “Vì sao bạn không quay lại?”
4. **Friction:** “Trong quá trình đó, có bước nào khiến bạn mất thêm công sức, khó nhớ hoặc khó tìm không?”
5. **Workaround:** “Bạn đã làm gì tiếp theo để xử lý?”
6. **Hậu quả:** “Việc đó kéo theo hậu quả gì đối với việc học hoặc ôn tập của bạn?”
7. **Pattern:** “Trước đó có lần nào tương tự không? Nếu có, lần gần nhất là khi nào?”

### Probe bank

- Lúc đó chuyện gì xảy ra tiếp theo?
- Bạn đã làm gì?
- Vì sao bạn chọn cách đó?
- Phần nào khó nhất?
- Bạn đã thử cách nào khác chưa?
- Việc đó kéo theo điều gì?
- Bạn có thể cho một ví dụ cụ thể không?

### Cách đưa cuộc trò chuyện về evidence

| Tình huống | Cách xử lý |
|---|---|
| Người tham gia trả lời chung chung hoặc nói về tương lai | Hỏi: “Lần gần nhất chuyện đó thực sự xảy ra là khi nào?” |
| Người tham gia đưa ra lời khen | Cảm ơn ngắn rồi hỏi lại việc họ đã làm trong tình huống gần nhất. |
| Người tham gia đề xuất một feature | Hỏi: “Điều đó giúp bạn làm được gì? Hiện tại bạn đang xử lý việc đó như thế nào?” |

## 4. Practice Reflection — Chặng 4

### 1. Câu hỏi nào mở ra câu chuyện cụ thể nhất? Vì sao?

Story opener neo vào **lần gần nhất trong 7 ngày qua** mở ra câu chuyện cụ thể nhất. Mốc thời gian này giúp người tham gia nhớ lại một sự kiện thật, gồm bối cảnh, hành vi và lý do lưu nội dung, thay vì chỉ mô tả thói quen chung chung.

### 2. Câu hỏi nào cần sửa sau khi luyện? Tôi đã sửa thế nào?

Các câu hỏi cũ thường gộp nhiều ý hoặc ngầm giả định người tham gia đã quay lại dùng note và đã gặp khó khăn. Tôi tách câu hỏi về cách lưu khỏi câu hỏi về việc xảy ra sau đó; thêm hai nhánh “có quay lại/không quay lại”; và đổi “Khi gặp khó khăn...” thành câu trung tính hơn: “Có bước nào khiến bạn mất thêm công sức, khó nhớ hoặc khó tìm không?”.

### 3. Tôi học được gì và Conversation Guide đã thay đổi ra sao?

Tôi học được rằng problem interview cần đi theo hành vi đã xảy ra, không pitch solution và không cố tìm lời xác nhận cho giả thuyết. Guide cuối được sắp theo trình tự: **lưu nội dung → điều xảy ra tiếp theo → có/không dùng lại → friction → workaround → hậu quả → pattern**. Trình tự này giúp phân biệt Pain A với các cách giải thích cạnh tranh và giúp evidence dễ đối chiếu hơn.

## 5. AI Support Log

| AI đã hỗ trợ gì? | Điểm sai hoặc hời hợt | Tôi đã kiểm tra và tự sửa như thế nào? |
|---|---|---|
| Hỗ trợ hệ thống hóa reverse-engineering thành capability, actor, situation/job, pain và evidence cần tìm. | Một số bản nháp diễn đạt quá dài và trộn nhiều khái niệm tiếng Anh, khiến Problem Hypothesis thiếu trọng tâm. | Tôi đối chiếu hai bản cá nhân, giữ capability trung tính và rút gọn giả thuyết quanh hành vi “lưu rồi nhưng khó dùng lại”. |
| Hỗ trợ rà soát Conversation Guide và phát hiện câu hỏi dẫn dắt hoặc hỏi gộp. | Bản nháp từng gộp cách lưu với hành vi sau khi lưu, đồng thời có câu ngầm giả định người học chắc chắn đã dùng lại note hoặc gặp pain. | Tôi dựa trên phần luyện nội bộ để tách câu hỏi, thêm nhánh “nếu không” và chuyển sang cách hỏi trung tính theo trình tự thời gian. |
| Hỗ trợ trình bày Interview Record và README bằng Markdown. | Bản ghi chú đầu tiên của Yến dùng cấu trúc chưa đồng nhất với `notesChau.md`; một chi tiết bối cảnh ban đầu ghi bài “quản lý dự án” trong khi thông tin đúng của cuộc phỏng vấn là bài về RAG. | Tôi đọc lại kịch bản, đối chiếu format của Châu, sửa bối cảnh thành RAG và chỉ giữ các hành vi, workaround, hậu quả cùng exact quote có trong dữ liệu phỏng vấn. |
| Hỗ trợ tóm tắt evidence và nhận định tạm thời về Pain A. | AI có thể diễn đạt evidence như một kết luận rộng hơn dữ liệu thực tế. | Tôi giữ cách gọi “evidence ủng hộ” thay vì “đã xác thực”, nêu rõ phần chưa biết về Notion và không suy rộng từ một người tham gia thành kết luận cho toàn bộ người học. |

AI chỉ hỗ trợ cấu trúc, diễn đạt và rà soát tính nhất quán. Nội dung phỏng vấn, việc đánh giá evidence và các chỉnh sửa cuối cùng do tôi chịu trách nhiệm.
