# Báo cáo cá nhân — Lab 17: Problem Interview & Reverse Engineering

- **Họ và tên:** Huỳnh Thị Hải Châu
- **Mã học viên:** 2A202601912
- **Nhóm:** 2thanhvien
- **Case study:** Case B — AI Notes: Personal Learning Notes

> **Phạm vi báo cáo:** Reverse-engineering từ solution directive đến evidence cần kiểm tra. Phần chốt Problem Hypothesis và Solution Parking Lot sẽ được hoàn thiện sau trong Report của nhóm.

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

### Solution directive

Trong khi học, học viên có thể highlight một đoạn nội dung, đánh dấu “Chưa hiểu”, hoặc viết một câu hỏi hay ghi chú ngắn. Khi bài học kết thúc, AI Notes kết hợp những dấu vết này với nội dung bài để tạo một bản ghi chú có cấu trúc. Học viên có thể chỉnh sửa và xác nhận trước khi lưu.

### Capability trung tính

Giúp học viên lưu lại nhanh những nội dung họ thấy quan trọng, chưa hiểu hoặc muốn xem lại trong quá trình học, đồng thời giữ đủ ngữ cảnh và tổ chức thông tin để những nội dung đó có thể được sử dụng lại hiệu quả sau buổi học.

Capability này không phụ thuộc vào việc phải có AI, highlight hay một giao diện cụ thể. Cốt lõi là: **lưu nhanh trong lúc học nhưng vẫn có thể hiểu và sử dụng lại thông tin sau đó**.

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

### Chuỗi thay đổi

1. **Solution**
2. Học viên lưu lại nhanh các điểm mình quan tâm trong lúc học.
3. Những thông tin đã lưu giữ được ngữ cảnh và được tổ chức rõ hơn.
4. Học viên dễ hiểu và tìm lại những gì mình đã lưu.
5. Học viên sử dụng lại chúng hiệu quả hơn khi ôn tập.
6. **Outcome:** giảm effort ôn lại và xử lý tốt hơn những phần cần nhớ hoặc chưa hiểu.

### Các thay đổi được kỳ vọng

1. Học viên có thể lưu lại nhanh một nội dung quan trọng, chưa hiểu hoặc cần xem lại mà không phải dừng quá lâu để tạo một ghi chú hoàn chỉnh.
2. Những note, highlight, câu hỏi hoặc dấu vết được tạo trong lúc học vẫn giữ được đủ ngữ cảnh và được tổ chức để học viên hiểu lại khi quay lại sau.
3. Khi cần ôn tập, học viên có thể nhanh chóng tìm và sử dụng đúng những nội dung mình từng quan tâm thay vì phải tìm lại hoặc xem lại phần lớn bài học.

### Output và Outcome

**Output team có thể trực tiếp tạo ra:** Một bản ghi chú được tổ chức dựa trên nội dung bài học và các dấu vết mà học viên đã tạo trong quá trình học.

**Outcome team chỉ có thể ảnh hưởng:** Học viên ôn tập thuận tiện hơn, giảm công sức tìm lại nội dung và xử lý tốt hơn những phần mình từng chưa hiểu hoặc muốn ghi nhớ.

Nếu học viên không quay lại sử dụng note thì solution vẫn tạo được output, nhưng outcome mong muốn có thể không xảy ra.

## 3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Học viên có thói quen lưu nội dung trong lúc học để xem lại sau** | Ghi note nhanh, highlight, screenshot, bookmark hoặc copy nội dung cần nhớ/chưa hiểu. | Thông tin đã lưu có thể rời rạc, thiếu context hoặc khó sử dụng lại khi ôn. | Dễ tìm, hiểu và sử dụng lại những gì đã lưu. |
| **Học viên ít hoặc không ghi chú trong lúc học** | Chủ yếu đọc, nghe, làm bài và ít lưu lại nội dung. | Có thể quên nội dung nhưng chưa chắc gặp pain về quản lý note. | Có thể hưởng lợi ít hơn từ solution. |
| **Học viên đã có workflow ghi chú rất có hệ thống** | Sử dụng Notion, Docs, Obsidian hoặc cách riêng để tổ chức note. | Friction có thể thấp vì note hiện tại đã dễ tìm và sử dụng. | Giá trị bổ sung của solution có thể thấp. |

### Actor nhóm chọn để điều tra trước

**Học viên VLearn trong quá trình học có thói quen ghi chú, highlight, chụp màn hình hoặc lưu lại nội dung để xem lại sau.**

Khi tuyển interviewee, có thể thu hẹp thành:

> Học viên VLearn trong 7 ngày gần đây đã từng ghi chú, highlight, screenshot hoặc lưu ít nhất một nội dung trong lúc học để xem lại sau.

### Vì sao chọn nhánh này thay vì actor khác

Đây là nhóm trực tiếp thực hiện hành vi mà solution đang cố hỗ trợ. Họ là người tạo ra các dấu vết trong quá trình học và cũng có khả năng quay lại sử dụng chúng sau đó. Vì vậy, đây là nhóm phù hợp nhất để kiểm tra liệu việc lưu và sử dụng lại thông tin hiện tại có thực sự tạo ra pain đáng kể hay không.

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

### Chuỗi Situation & Job

1. Học viên đang học một bài.
2. Gặp nội dung quan trọng, chưa hiểu hoặc muốn xem lại.
3. Muốn lưu lại nhưng không muốn gián đoạn việc học quá lâu.
4. Ghi note, highlight, screenshot hoặc lưu sang nơi khác.
5. Sau đó cần quay lại hiểu và sử dụng thông tin đã lưu.

### Mô tả Situation & Job

Khi đang học một bài trên VLearn và gặp một nội dung quan trọng, chưa hiểu hoặc muốn xem lại sau, học viên cần lưu nhanh nhưng vẫn giữ đủ thông tin để có thể hiểu và sử dụng lại sau này. Họ thường thực hiện việc này bằng cách ghi chú nhanh, highlight, chụp màn hình, bookmark hoặc lưu nội dung sang một công cụ khác.

### JTBD Hypothesis

> Khi gặp một nội dung trong bài mà tôi muốn nhớ, chưa hiểu hoặc muốn xem lại sau, tôi muốn lưu lại nó nhanh nhưng vẫn giữ đủ ngữ cảnh, để có thể hiểu ngay mình đã lưu gì và sử dụng lại nó hiệu quả khi ôn tập hoặc tiếp tục học.

## 5. Pain — Viết các cách giải thích cạnh tranh

### Pain Hypothesis A

Trong lúc học, học viên thường lưu nhanh những nội dung muốn xem lại sau. Tuy nhiên, khi quay lại, họ có thể gặp khó khăn trong việc sử dụng những gì mình đã lưu vì các note, highlight hoặc screenshot thường rời rạc và thiếu ngữ cảnh về nội dung gốc hoặc lý do được lưu. Họ phải mất thêm thời gian tìm lại bài, đọc lại nội dung hoặc tự tổng hợp trước khi có thể ôn tập.

**Tóm tắt Pain A:** Lưu được nhưng khi quay lại thì khó dùng.

Ví dụ:

- Trong lúc học: “Đoạn này quan trọng” → screenshot.
- Vài ngày sau: “Ảnh này nằm ở bài nào? Tại sao lúc đó mình lưu nó?”

### Pain Hypothesis B — Cách giải thích cạnh tranh

Khi gặp một nội dung muốn lưu lại, học viên phải cân bằng giữa việc duy trì sự tập trung và tạo một ghi chú đủ chi tiết để sử dụng sau. Việc dừng lại để viết, sắp xếp hoặc chuyển sang một công cụ khác có thể làm gián đoạn luồng học, khiến họ bỏ lỡ nội dung tiếp theo, phải học lại hoặc chỉ tạo được những ghi chú rất sơ sài.

**Tóm tắt Pain B:** Ghi đủ để dùng lại thì dễ mất tập trung; ghi quá nhanh thì sau này thiếu context.

### Điểm khác nhau giữa A và B

- **Pain A xảy ra chủ yếu sau khi đã lưu:** “Tôi đã lưu rồi, nhưng lúc cần thì khó sử dụng lại.”
- **Pain B xảy ra ngay trong lúc ghi:** “Việc ghi chú làm tôi bị gián đoạn quá trình học.”

### Giả thuyết nhóm chọn để điều tra trước

**Pain A — Khó sử dụng lại những gì đã lưu.**

Solution directive không chỉ cho học viên tạo các dấu vết trong lúc học mà còn có bước cuối buổi để kết hợp và tổ chức những dấu vết đó thành một bản ghi chú có cấu trúc. Điều này cho thấy một giả định quan trọng của solution là các note, highlight hoặc câu hỏi được tạo nhanh trong lúc học có thể chưa đủ dễ hiểu hoặc hữu ích khi học viên quay lại sử dụng. Vì vậy, nhóm ưu tiên kiểm tra xem friction chính có thực sự nằm ở giai đoạn sử dụng lại thông tin hay không.

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | User kể được một sự kiện gần đây họ đã ghi note, highlight, screenshot hoặc lưu một phần bài để xem lại. | User rất hiếm khi lưu nội dung hoặc không có nhu cầu ghi chú trong lúc học. |
| **Pain có ý nghĩa** | Khi quay lại, user không nhớ lý do đã lưu, thiếu context, khó hiểu note hoặc phải tìm lại nội dung gốc. | User luôn hiểu ngay note mình đã ghi và sử dụng lại dễ dàng. |
| **Workaround tồn tại** | User phải copy note sang Notion/Docs, viết lại, đặt tên screenshot, tự thêm context hoặc xem lại slide. | User không cần làm thêm bất kỳ bước nào sau khi lưu. |
| **Consequence tồn tại** | User mất thời gian tìm lại nội dung, phải xem lại nhiều slide, quên phần chưa hiểu hoặc bỏ luôn note. | Note hơi lộn xộn nhưng không gây ảnh hưởng đáng kể đến việc học. |
| **Pattern có lặp** | User kể được nhiều trường hợp tương tự trong các bài hoặc buổi học khác nhau. | Chỉ xảy ra một lần do một bài học đặc biệt hoặc tình huống bất thường. |

### Evidence mạnh làm nhóm tin Pain A hơn

- User từng mở lại screenshot nhưng không nhớ nó thuộc bài hoặc phần nào.
- User highlight một đoạn nhưng sau đó không nhớ tại sao mình highlight.
- User phải dành thời gian cuối buổi hoặc cuối tuần để tổng hợp lại note.
- User lưu câu hỏi nhưng sau đó không nhớ câu hỏi đó xuất phát từ context nào.
- User phải xem lại nhiều slide để hiểu một note rất ngắn mình đã ghi trước đó.

### Evidence làm nhóm nghi ngờ Pain A

- User đã có hệ thống ghi chú theo từng bài rất rõ.
- User luôn ghi đủ context nên việc xem lại gần như không tốn thêm effort.
- User rất ít note và mỗi note đều được sử dụng dễ dàng.
- User lưu rất nhiều nội dung nhưng thực tế không bao giờ quay lại xem.

Trường hợp cuối đặc biệt quan trọng: nếu user không có nhu cầu review, vấn đề có thể không phải “note khó dùng lại” mà là một job khác hoàn toàn.
