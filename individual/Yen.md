# Báo cáo cá nhân — Lab 17: Problem Interview & Reverse Engineering

- **Họ và tên:** Phạm Hải Yến
- **Mã học viên:** 2A202601152
- **Nhóm:** 2thanhvien
- **Case study:** Case B — AI Notes: Personal Learning Notes

> **Phạm vi báo cáo:** Reverse-engineering từ solution directive đến evidence cần kiểm tra. Phần chốt Problem Hypothesis và Solution Parking Lot sẽ được hoàn thiện sau trong Report của nhóm.

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

### Solution directive

Trong khi học, học viên có thể highlight một đoạn nội dung, đánh dấu “Chưa hiểu”, hoặc viết một câu hỏi hay ghi chú ngắn. Khi bài học kết thúc, AI Notes kết hợp những dấu vết này với nội dung bài để tạo một bản ghi chú có cấu trúc. Học viên có thể chỉnh sửa và xác nhận trước khi lưu.

### Capability trung tính

Giúp học viên tập hợp các dấu vết họ để lại trong lúc học, giữ được ngữ cảnh và tổ chức chúng để có thể hiểu, ôn tập hoặc tra cứu lại sau buổi học.

Capability này không phụ thuộc vào AI, highlight hay giao diện cụ thể. Cốt lõi là: **các thông tin được lưu nhanh trong lúc học vẫn có thể được hiểu và sử dụng lại sau đó**.

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

### Chuỗi thay đổi

1. **Solution**
2. Học viên để lại highlight, câu hỏi, điểm chưa hiểu hoặc ghi chú trong lúc học.
3. Các dấu vết này được kết nối với nội dung bài học và có cấu trúc rõ hơn.
4. Khi quay lại, học viên tìm và hiểu được các nội dung mình từng lưu.
5. Học viên dùng lại chúng để ôn tập hoặc tra cứu.
6. **Outcome giả thuyết:** giảm công sức tìm/tổng hợp lại thông tin và ôn tập có trọng tâm hơn.

### Các thay đổi được kỳ vọng

1. Sau buổi học, học viên có thể biết mình đã lưu những gì và phần nào còn chưa hiểu, thay vì phải tự tìm lại từng dấu vết rời rạc.
2. Khi cần ôn tập, học viên có thể hiểu lại ghi chú cùng ngữ cảnh của chúng mà không phải xem lại toàn bộ bài học.
3. Học viên có thể dùng lại các dấu vết đã lưu để xác định nội dung cần tra cứu hoặc ôn trước.

### Output và Outcome

**Output team có thể trực tiếp tạo ra:** Một tài liệu được tổ chức dựa trên nội dung bài học và các dấu vết học viên đã tạo trong quá trình học.

**Outcome team chỉ có thể ảnh hưởng:** Học viên giảm công sức tìm lại/tổng hợp thông tin và ôn tập có trọng tâm hơn.

Nếu học viên không quay lại sử dụng tài liệu thì solution có thể vẫn tạo được output, nhưng outcome mong muốn chưa chắc xảy ra.

## 3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Học viên có lưu nội dung trong lúc học để dùng lại sau** | Highlight, ghi note nhanh, lưu câu hỏi, screenshot, bookmark hoặc copy nội dung cần nhớ/chưa hiểu. | Dấu vết có thể rời rạc, thiếu ngữ cảnh hoặc khó tìm lại khi cần ôn. | Dễ tìm, hiểu và sử dụng lại nội dung đã lưu. |
| **Học viên ít hoặc không ghi chú trong lúc học** | Chủ yếu đọc, nghe hoặc làm bài; ít để lại dấu vết để xem lại. | Có thể quên nội dung, nhưng chưa chắc gặp pain về việc quản lý ghi chú. | Có thể nhận ít giá trị hơn từ capability này. |
| **Học viên đã có workflow ghi chú rõ ràng** | Dùng Notion, Docs, Obsidian, sổ tay hoặc một cách riêng để quản lý note. | Friction có thể thấp vì note hiện tại đã dễ tìm và sử dụng. | Giá trị bổ sung của capability có thể thấp. |

### Actor cá nhân chọn để điều tra trước

**Học viên VLearn có thói quen ghi chú, highlight, chụp màn hình hoặc lưu lại nội dung trong lúc học để xem lại sau.**

Khi tuyển interviewee, có thể thu hẹp thành:

> Học viên VLearn trong 7 ngày gần đây đã từng ghi chú, highlight, screenshot hoặc lưu ít nhất một nội dung trong lúc học để xem lại sau.

### Vì sao chọn nhánh này thay vì actor khác

Đây là nhóm trực tiếp tạo ra các dấu vết mà solution directive đề cập và có khả năng cần dùng lại chúng sau buổi học. Vì vậy, đây là nhóm phù hợp nhất để kiểm tra liệu việc tìm, hiểu và sử dụng lại thông tin đã lưu có thực sự gây friction đáng kể hay không.

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

### Chuỗi Situation & Job

1. Học viên đã học xong một bài hoặc cần dùng lại kiến thức từ bài đã học.
2. Họ cần ôn tập, tra cứu, làm bài hoặc tiếp tục học.
3. Họ cố tìm lại highlight, câu hỏi, điểm chưa hiểu hoặc ghi chú từng tạo.
4. Họ mở lại bài gốc, tìm ở nhiều nơi hoặc tự tổng hợp lại các dấu vết.
5. Họ cần hiểu và sử dụng được thông tin đó mà không phải xem lại toàn bộ bài học.

### Mô tả Situation & Job

Khi vừa kết thúc một bài học hoặc cần quay lại kiến thức đã học để ôn tập/tra cứu, học viên cần tìm và hiểu các nội dung họ từng lưu cùng ngữ cảnh của chúng. Hiện tại, họ có thể mở lại bài gốc, tìm highlight/câu hỏi/ghi chú, xem screenshot, hoặc chép lại thông tin vào Notion, Word hay sổ tay.

### JTBD Hypothesis

> Khi cần dùng lại kiến thức từ một buổi học đã qua, tôi muốn nhanh chóng tìm và hiểu các ý mình từng lưu cùng ngữ cảnh của chúng, để có thể ôn tập hoặc tra cứu mà không phải xem lại toàn bộ bài học.

## 5. Pain — Viết các cách giải thích cạnh tranh

### Pain Hypothesis A

Sau khi đã lưu thông tin trong lúc học, học viên có thể gặp khó khăn khi quay lại sử dụng vì highlight, câu hỏi và ghi chú thường rời rạc, quá ngắn hoặc thiếu ngữ cảnh về nội dung gốc/lý do đã lưu. Họ có thể phải mở lại nhiều nguồn, đọc lại bài hoặc tự tổng hợp trước khi ôn tập.

**Tóm tắt Pain A:** Đã lưu thông tin nhưng khi cần thì khó tìm, khó hiểu hoặc khó dùng lại.

Ví dụ:

- Trong lúc học: highlight một đoạn vì thấy quan trọng.
- Vài ngày sau: không nhớ đoạn đó thuộc bài nào, hoặc không nhớ vì sao mình cần xem lại.

### Pain Hypothesis B — Cách giải thích cạnh tranh

Khi chuẩn bị ôn tập trong thời gian hạn chế, học viên có thể khó xác định phần nào nên xem trước vì họ không chắc mình đã hiểu đến đâu hoặc nội dung nào thực sự quan trọng. Trong trường hợp này, pain chính có thể là khó ưu tiên nội dung, không phải khó quản lý các dấu vết đã lưu.

**Tóm tắt Pain B:** Không biết nên ôn phần nào trước.

### Điểm khác nhau giữa A và B

- **Pain A:** “Tôi đã lưu rồi, nhưng lúc cần thì khó sử dụng lại.”
- **Pain B:** “Tôi không biết nên ưu tiên xem lại phần nào.”

### Giả thuyết cá nhân ưu tiên kiểm chứng trước

**Pain A — Khó sử dụng lại những gì đã lưu.**

Solution directive có bước kết hợp các dấu vết với nội dung bài để tạo một bản ghi chú có cấu trúc. Điều này gợi ý giả định rằng các note, highlight hoặc câu hỏi được tạo nhanh trong lúc học có thể chưa đủ dễ hiểu/hữu ích khi học viên quay lại. Vì vậy, tôi ưu tiên kiểm tra xem friction chính có thực sự nằm ở giai đoạn sử dụng lại thông tin hay không. Pain B vẫn được giữ để tránh mặc định nguyên nhân là thông tin phân mảnh.

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm giả thuyết mạnh hơn | Evidence làm giả thuyết yếu đi hoặc bị bác bỏ |
|---|---|---|
| **Situation có thật** | User kể được một sự kiện gần đây đã ghi note, highlight, screenshot hoặc lưu một phần bài để xem lại. | User hiếm khi lưu nội dung hoặc không có nhu cầu ghi chú trong lúc học. |
| **Pain A có ý nghĩa** | Khi quay lại, user không nhớ lý do đã lưu, thiếu ngữ cảnh, khó hiểu note hoặc phải tìm lại nội dung gốc. | User luôn hiểu ngay note mình đã ghi và sử dụng lại dễ dàng. |
| **Workaround tồn tại** | User phải copy note sang Notion/Docs, viết lại, đặt tên screenshot, tự thêm context hoặc xem lại slide. | User không cần làm thêm bước nào sau khi lưu. |
| **Consequence tồn tại** | User mất thời gian tìm lại nội dung, phải xem lại nhiều slide, quên phần chưa hiểu hoặc bỏ luôn note. | Note hơi lộn xộn nhưng không ảnh hưởng đáng kể đến việc học. |
| **Pattern có lặp** | User kể được nhiều trường hợp tương tự ở các bài/buổi học khác nhau. | Chỉ xảy ra một lần do bài học đặc biệt hoặc tình huống bất thường. |

### Evidence mạnh làm giả thuyết Pain A đáng tin hơn

- User từng mở lại screenshot nhưng không nhớ nó thuộc bài hoặc phần nào.
- User highlight một đoạn nhưng sau đó không nhớ tại sao mình highlight.
- User phải dành thời gian cuối buổi/cuối tuần để tổng hợp lại note.
- User lưu câu hỏi nhưng sau đó không nhớ câu hỏi đó xuất phát từ ngữ cảnh nào.
- User phải xem lại nhiều slide để hiểu một note rất ngắn mình đã ghi trước đó.

### Evidence làm giả thuyết Pain A yếu đi

- User đã có hệ thống ghi chú theo từng bài rất rõ.
- User luôn ghi đủ ngữ cảnh nên việc xem lại gần như không tốn thêm effort.
- User rất ít note và mỗi note đều được sử dụng dễ dàng.
- User lưu nhiều nội dung nhưng thực tế không bao giờ quay lại xem.

Trường hợp cuối đặc biệt quan trọng: nếu user không có nhu cầu review, vấn đề có thể không phải “note khó dùng lại” mà là một job khác hoàn toàn.
