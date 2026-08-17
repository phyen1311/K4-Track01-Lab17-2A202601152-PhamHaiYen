# Báo cáo nhóm — Lab 17: Problem Interview & Reverse Engineering

- **Tên nhóm:** 2thanhvien
- **Thành viên:**
  - Huỳnh Thị Hải Châu — 2A202601912
  - Phạm Hải Yến — 2A202601152
- **Case study:** Case B — AI Notes: Personal Learning Notes

## Chốt Problem Hypothesis và park solution

### Problem Hypothesis

> Khi học một bài trên VLearn và lưu lại những nội dung quan trọng, chưa hiểu hoặc muốn xem lại sau, những học viên có thói quen ghi chú hoặc lưu nội dung trong lúc học có thể gặp khó khăn khi sử dụng lại những thông tin đã lưu, vì các note, highlight hoặc screenshot thường được tạo nhanh và có thể thiếu ngữ cảnh về nội dung gốc hoặc lý do chúng được lưu. Điều này có thể khiến họ mất thêm thời gian tìm lại bài, đọc lại nội dung hoặc tự tổng hợp trước khi có thể sử dụng những ghi chú đó để ôn tập.

Đây là giả thuyết nhóm mang sang Chặng 2 để kiểm chứng, chưa phải một problem đã được validated.

### Điều gì phải đúng để giả thuyết đứng vững

Học viên phải thực sự có hành vi lưu nội dung trong quá trình học và có nhu cầu quay lại sử dụng những nội dung đó. Khi sử dụng lại, họ phải gặp friction do thông tin rời rạc, thiếu ngữ cảnh hoặc khó tìm lại nội dung gốc. Friction này phải đủ đáng kể để tạo ra effort, workaround hoặc hậu quả thực tế như mất thời gian, phải xem lại bài hoặc bỏ sót nội dung cần ôn.

Cụ thể, cần có evidence cho thấy:

1. Học viên thực sự lưu nội dung trong lúc học.
2. Họ thực sự quay lại sử dụng nội dung đã lưu.
3. Họ gặp khó khăn khi sử dụng lại.
4. Họ phải bỏ thêm effort hoặc dùng workaround để khắc phục.
5. Tình huống có dấu hiệu lặp lại, không chỉ là một trường hợp đơn lẻ.

### Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết

Nhóm cần giảm mức độ của Pain A hoặc chuyển sang kiểm tra một cách giải thích khác nếu các học viên được phỏng vấn:

- Dễ dàng hiểu và sử dụng lại những gì mình đã ghi.
- Đã có workflow ghi chú hiệu quả.
- Không mất đáng kể thời gian để tìm lại ngữ cảnh.
- Hầu như không có nhu cầu quay lại sử dụng note sau buổi học.
- Gặp pain chính ở một bước khác, chẳng hạn việc ghi chú làm gián đoạn quá trình học.

Ba trường hợp cần phân biệt:

| Hành vi quan sát được | Ý nghĩa đối với giả thuyết |
|---|---|
| **Có lưu nhưng không bao giờ xem lại** | Job “sử dụng lại note” có thể không đủ quan trọng. |
| **Có lưu, có xem lại nhưng không gặp friction** | Pain A có thể yếu hoặc không tồn tại. |
| **Có lưu, có xem lại và gặp friction đáng kể** | Pain A được evidence hỗ trợ mạnh hơn. |

## Solution Parking Lot

Các hướng dưới đây chỉ được ghi nhận để tạm park. Nhóm chưa chọn hoặc đánh giá solution trong problem interview.

| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---:|---|---|
| 1 | Tự động tổng hợp các highlight, câu hỏi và note thành một bản ghi chú có cấu trúc sau bài học. | AI |
| 2 | Tự động bổ sung ngữ cảnh cho từng note, ví dụ chủ đề, slide liên quan và nội dung xung quanh. | AI |
| 3 | Cho học viên gắn tag như “Quan trọng”, “Chưa hiểu”, “Ôn lại” hoặc “Câu hỏi” khi lưu nội dung. | Không sử dụng AI |
| 4 | Mỗi note hoặc highlight tự động gắn liên kết quay lại đúng slide hoặc đoạn nội dung gốc. | Không sử dụng AI |
| 5 | Cung cấp template ghi chú cố định sau mỗi bài, chẳng hạn Key Ideas / Questions / Review Later. | Không sử dụng AI |
| 6 | Cuối bài hiển thị toàn bộ nội dung học viên đã lưu để họ tự chọn, loại bỏ hoặc sắp xếp lại. | Không sử dụng AI |
| 7 | Nhóm các note có nội dung liên quan và đề xuất chủ đề để học viên kiểm tra, chỉnh sửa và xác nhận. | AI |

## Chốt sau thảo luận nội bộ — Yến và Châu

Nhóm đã đối chiếu hai bản reverse-engineering cá nhân trước khi chuẩn bị phỏng vấn. Cả hai thành viên thống nhất rằng capability cần kiểm tra là việc **lưu nhanh trong lúc học nhưng vẫn có thể hiểu và sử dụng lại nội dung sau đó**; actor ưu tiên là học viên VLearn có hành vi lưu nội dung để xem lại; và Pain A là giả thuyết ưu tiên.

Hai bản cá nhân đưa ra hai cách giải thích cạnh tranh cần giữ mở:

| Nguồn giả thuyết | Cách giải thích cạnh tranh | Ý nghĩa khi phỏng vấn |
|---|---|---|
| Phạm Hải Yến | Người học không biết nên ưu tiên ôn phần nào trước. | Kiểm tra liệu nhu cầu thực sự là ưu tiên nội dung, thay vì quản lý note bị thiếu ngữ cảnh. |
| Huỳnh Thị Hải Châu | Việc ghi chú đủ chi tiết làm gián đoạn luồng học. | Kiểm tra liệu pain chính xảy ra ngay khi ghi chú, thay vì sau đó khi dùng lại note. |

Quyết định của nhóm: **không gộp hai cách giải thích này vào Pain A và không mặc định chúng đúng**. Trong phỏng vấn, nhóm sẽ hỏi theo trình tự thời gian để evidence có thể củng cố, làm yếu hoặc chuyển hướng khỏi Pain A.

## Chặng 2 — Chuẩn bị phỏng vấn

Mục tiêu của phần này là tìm bằng chứng về hành vi, workaround và hậu quả thực tế của người học; không dùng buổi phỏng vấn để xin ý kiến về AI Notes hoặc bất kỳ hướng giải pháp nào trong Parking Lot.

### Big 3 — Ba điều nhóm cần học

| Điều cần học | Evidence cần tìm | Điều khiến nhóm xem lại giả thuyết |
|---|---|---|
| **1. Situation có thật và có nhu cầu dùng lại nội dung đã lưu** | Người được phỏng vấn kể được một lần gần đây họ lưu note, highlight, screenshot hoặc câu hỏi trong lúc học trên VLearn và sau đó cần mở lại để ôn, làm bài hoặc tra cứu. | Họ hiếm khi lưu nội dung, hoặc có lưu nhưng gần như không bao giờ quay lại sử dụng. Khi đó job “sử dụng lại note” có thể không quan trọng. |
| **2. Pain A thực sự xảy ra khi dùng lại** | Khi quay lại, họ không nhớ vì sao đã lưu, note thiếu ngữ cảnh, khó tìm bài gốc hoặc phải đọc lại nội dung để hiểu phần đã lưu. | Note luôn có đủ ngữ cảnh, dễ tìm và được sử dụng lại ngay mà gần như không cần thêm effort. |
| **3. Friction có hậu quả và lặp lại** | Họ dùng workaround như copy sang Notion/Docs, đặt tên screenshot, tự tổng hợp hoặc xem lại slide; việc này tốn thời gian, bỏ sót nội dung hoặc khiến họ bỏ luôn note. Họ kể được nhiều lần tương tự. | Đây chỉ là bất tiện nhỏ, xảy ra một lần trong tình huống đặc biệt hoặc không ảnh hưởng đáng kể đến việc học. |

### Tiêu chí tuyển người

Nhóm cần nói chuyện với **học viên VLearn trong 7 ngày gần đây đã từng ghi chú, highlight, chụp màn hình hoặc lưu ít nhất một nội dung trong lúc học để xem lại sau**.

**Recruitment check:**

> Trong 7 ngày gần đây, bạn có từng lưu lại một nội dung khi học trên VLearn để xem lại sau không? Bạn có thể kể ngắn về lần đó không?

Câu này chỉ dùng để xác nhận đúng đối tượng; không dùng câu trả lời này làm evidence chính.

### Conversation Guide — phiên bản cuối sau luyện nội bộ

#### Lời mở đầu

> Nhóm mình đang tìm hiểu cách học viên lưu và sử dụng lại nội dung trong quá trình học. Mình muốn nghe về một trải nghiệm thực tế gần đây của bạn; không có câu trả lời đúng hay sai và mình không giới thiệu hay đánh giá một tính năng nào trong buổi này. Nếu bạn đồng ý, mình sẽ ghi âm chỉ để xem lại nội dung phỏng vấn, không chia sẻ công khai.

#### Story opener

> Kể mình nghe về lần gần nhất, trong 7 ngày qua, bạn lưu một nội dung khi học trên VLearn được không? Khi đó bạn đang học gì và điều gì khiến bạn quyết định lưu nội dung đó?

#### Ba câu hỏi chính

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| Hành vi lưu nội dung | “Lúc đó bạn đã lưu nội dung bằng cách nào? Sau khi lưu, chuyện gì diễn ra tiếp theo?” |
| Nhu cầu và cách dùng lại nội dung | “Sau buổi học, bạn có quay lại phần đã lưu không? Nếu có, lần gần nhất là khi nào và bạn đã tìm, đọc, dùng nó như thế nào? Nếu không, vì sao?” |
| Friction, workaround, hậu quả và pattern | “Trong quá trình đó có bước nào khiến bạn mất thêm công sức, khó nhớ hoặc khó tìm không? Bạn đã làm gì tiếp theo, và lần tương tự trước đó là khi nào?” |

#### Probe bank

- Lúc đó chuyện gì xảy ra tiếp theo?
- Bạn đã làm gì?
- Vì sao bạn chọn cách đó?
- Phần nào khó nhất?
- Bạn đã thử cách nào khác chưa?
- Việc đó kéo theo hậu quả gì?
- Lần gần nhất trước đó là khi nào?

#### Cách xử lý khi người được phỏng vấn nói lệch khỏi evidence

| Người được phỏng vấn đưa ra | Phản xạ của interviewer | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi quay lại việc họ đã làm trong lần gần nhất. |
| Câu chung chung hoặc lời hứa tương lai | Anchor | “Lần gần nhất chuyện đó xảy ra là khi nào?” |
| Ý tưởng hoặc feature request | Dig | “Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý việc đó ra sao?” |

## Chặng 3 — Kế hoạch phỏng vấn của nhóm

Nhóm có hai thành viên nên thực hiện **hai lượt phỏng vấn độc lập** với hai người ngoài nhóm, mỗi lượt do một thành viên làm interviewer.

| Interviewer | Nhiệm vụ | Yêu cầu đầu ra |
|---|---|---|
| Huỳnh Thị Hải Châu | Tuyển một người đúng tiêu chí và thực hiện một buổi problem interview. | Một Interview Record, ghi âm hoặc recording link sau khi đã được consent. |
| Phạm Hải Yến | Tuyển một người đúng tiêu chí khác và thực hiện một buổi problem interview. | Một Interview Record, ghi âm hoặc recording link sau khi đã được consent. |

Trước khi bắt đầu, interviewer phải xin phép rõ ràng nếu muốn ghi âm. Trong buổi phỏng vấn, không cho người được phỏng vấn xem solution directive, không pitch AI Notes và không hỏi họ có muốn một feature hay không. Mỗi người tự ghi lại câu chuyện gần nhất, hành vi thực tế, difficulty/workaround, hậu quả và một điểm bất ngờ hoặc exact quote.

### Luyện nội bộ giả lập trước khi đi phỏng vấn

Phần dưới đây là kết quả **mô phỏng cách hỏi giữa Yến và Châu**, dùng để sửa guide; đây không phải evidence về user và không thay thế phỏng vấn với người ngoài nhóm.

| Quan sát khi luyện | Rủi ro nếu giữ cách hỏi cũ | Điều chỉnh trong guide cuối |
|---|---|---|
| Câu “Lúc đó bạn đã lưu thế nào? Sau buổi học bạn làm gì?” có hai ý trong một lượt. | Interviewee có thể chỉ trả lời một nửa hoặc kể lẫn các mốc thời gian. | Tách thành câu về hành vi lưu và câu về điều xảy ra sau khi lưu. |
| Câu “Lần gần nhất bạn cần xem lại…” ngầm giả định người đó chắc chắn đã quay lại dùng note. | Bỏ mất evidence quan trọng: họ có lưu nhưng không bao giờ dùng lại. | Thêm nhánh “Nếu không, vì sao?” để kiểm tra mức độ quan trọng của job. |
| Câu “Khi gặp khó khăn…” ngầm giả định pain tồn tại. | Dễ dẫn dắt interviewee tìm một bất tiện để trả lời. | Đổi sang hỏi bước nào tốn công sức/khó nhớ/khó tìm, sau đó mới dùng probe để đào sâu. |

### Cách nhóm tổng hợp evidence

Sau khi cả hai lượt phỏng vấn kết thúc, nhóm dùng mã **I-01** và **I-02** thay cho tên người được phỏng vấn. Nhóm chỉ ghi nhận sự kiện, hành vi và trích dẫn có trong Interview Record; không suy diễn từ lời khen, ý tưởng về feature hoặc câu trả lời nói về tương lai.

| Điều cần kiểm tra | I-01 | I-02 | Kết luận tạm thời của nhóm |
|---|---|---|---|
| Có hành vi lưu nội dung và quay lại dùng lại | Điền bằng sự kiện cụ thể từ Interview Record. | Điền bằng sự kiện cụ thể từ Interview Record. | Supported / Weak / Unknown |
| Khó dùng lại do thiếu ngữ cảnh hoặc khó tìm nội dung gốc | Điền bằng hành vi, workaround hoặc exact quote. | Điền bằng hành vi, workaround hoặc exact quote. | Supported / Weak / Unknown |
| Có effort/hậu quả thực tế và pattern lặp lại | Điền bằng thời gian, bước xử lý, hậu quả hoặc lần tương tự. | Điền bằng thời gian, bước xử lý, hậu quả hoặc lần tương tự. | Supported / Weak / Unknown |

Quy tắc quyết định:

- **Supported:** Có ít nhất một câu chuyện gần đây, cụ thể, chứa hành vi và hậu quả phù hợp; càng có ở cả hai cuộc phỏng vấn thì giả thuyết càng đáng tin hơn.
- **Weak:** Có hành vi lưu và dùng lại, nhưng friction không đáng kể hoặc chỉ là sự cố đơn lẻ.
- **Unknown:** Chưa có đủ chi tiết để kết luận; không được tự coi là evidence ủng hộ.
- Nếu người được phỏng vấn có workflow hiện tại hiệu quả hoặc không có nhu cầu dùng lại note, nhóm phải ghi nhận đó là evidence làm yếu giả thuyết thay vì bỏ qua.

## Chặng 4 — Cập nhật sau khi luyện và phỏng vấn

Sau khi hoàn thành hai lượt phỏng vấn, nhóm sẽ cùng rà lại Conversation Guide. Nhóm chỉ sửa guide khi có trải nghiệm cụ thể cho thấy một câu hỏi đã dẫn dắt, quá chung chung, làm lộ solution hoặc chưa đào sâu được hành vi thực tế.

### Tiêu chí sửa Conversation Guide

| Nếu trong buổi luyện/phỏng vấn xuất hiện | Nhóm sửa như thế nào |
|---|---|
| Interviewee trả lời chung chung, không kể được tình huống cụ thể | Thêm hoặc đổi câu hỏi thành câu neo vào “lần gần nhất”. |
| Câu hỏi khiến interviewee suy đoán hoặc nói về tương lai | Hỏi tiếp về hành vi đã xảy ra, không dùng câu “bạn có muốn/dùng không?”. |
| Interviewer nhắc AI Notes, tóm tắt tự động hoặc một feature trong Parking Lot | Bỏ tên solution, chỉ hỏi về việc hiện tại họ làm và outcome họ cần. |
| Chưa làm rõ workaround hoặc hậu quả | Bổ sung probe: “Bạn đã làm gì tiếp theo?”, “Việc đó kéo theo điều gì?” và “Lần tương tự trước đó là khi nào?”. |

### Reflection của nhóm sau luyện nội bộ

1. Câu hỏi mở được câu chuyện cụ thể nhất là story opener neo vào **lần gần nhất trong 7 ngày qua**, vì nó yêu cầu interviewee nhớ một sự kiện thay vì nói về thói quen chung chung.
2. Nhóm cần tránh hỏi gộp nhiều hành vi trong một câu và tránh giả định rằng người học đã gặp pain hoặc chắc chắn quay lại dùng note.
3. Guide được sửa theo hướng đi tuần tự: **lưu nội dung → điều xảy ra sau đó → có/không quay lại dùng → friction, workaround và hậu quả**. Cách này giúp phân biệt Pain A với hai cách giải thích cạnh tranh của Yến và Châu.

### Handoff cho bài nộp cá nhân

Phiên bản guide sau chỉnh sửa được dùng trong README cá nhân của từng thành viên. Mỗi người tự hoàn thành Practice Reflection, AI Support Log, `interview/notes.md` và file/link ghi âm của **lượt mình làm interviewer**. Báo cáo nhóm này chỉ giữ Problem Hypothesis, Solution Parking Lot, guide chung, kế hoạch phỏng vấn và cách tổng hợp evidence.
