# BÀI 1: PHÂN TÍCH & LỰA CHỌN THIẾT KẾ METADATA DESCRIPTION

---

## 1. Phương án lựa chọn

**Phương án được chọn: Phương án B**

---

## 2. Phân tích phương án được chọn

### 2.1. Lý do lựa chọn

Phương án B được chọn vì cả hai description đều đáp ứng đầy đủ những gì một LLM cần biết trong quá trình Tool Calling (Function Calling):

**Với `getRoomAvailability`:**

```java
@Bean
@Description("Kiểm tra tính trạng còn phòng trống của khách sạn dựa trên ngày nhận phòng (checkInDate, định dạng yyyy-MM-dd), ngày trả phòng (checkOutDate, định dạng yyyy-MM-dd) và loại phòng (roomType, ví dụ: Deluxe, Standard). Trả về trạng thái và đơn giá mỗi đêm.")
public Function<RoomCheckRequest, RoomCheckResponse> getRoomAvailability() { ... }
```

Description này:
- Nêu rõ **mục đích nghiệp vụ** (kiểm tra tình trạng phòng trống).
- Liệt kê đầy đủ **các tham số đầu vào** (`checkInDate`, `checkOutDate`, `roomType`).
- Chỉ rõ **định dạng dữ liệu** cần truyền (`yyyy-MM-dd`).
- Cho ví dụ về giá trị hợp lệ của `roomType` (`Deluxe`, `Standard`).
- Mô tả rõ **output** của Tool (trả về trạng thái phòng và đơn giá mỗi đêm).

**Với `calculateTotalPrice`:**

```java
@Tool(description = "Tính toán tổng chi phí lưu trú của khách hàng tại khách sạn. Công cụ này chỉ được gọi sau khi đã xác định được loại phòng (roomType) và tổng số ngày lưu trú thực tế của khách hàng (numberOfDays, phải lớn hơn 0).")
public double calculateTotalPrice(String roomType, int numberOfDays) { ... }
```

Description này:
- Nêu rõ **mục đích nghiệp vụ** (tính tổng chi phí lưu trú).
- Liệt kê đầy đủ **các tham số đầu vào** (`roomType`, `numberOfDays`).
- Mô tả **điều kiện tiên quyết** trước khi gọi Tool (phải biết loại phòng trước).
- Mô tả **ràng buộc/constraint** cho tham số (`numberOfDays` phải lớn hơn 0).

> **Lưu ý kỹ thuật quan trọng:** Constraint `numberOfDays > 0` trong description là **thông tin hướng dẫn** để LLM sinh đúng argument khi gọi Tool. Đây **không phải** cơ chế validation runtime. Việc kiểm tra giá trị thực tế (`numberOfDays > 0`) vẫn phải được thực hiện ở tầng application/service trong code Java — không phải do description đảm bảo.

---

### 2.2. Khả năng phân biệt hai Tool

Trong Function Calling, LLM cần phân biệt rõ từng Tool dựa trên description khi xử lý yêu cầu của người dùng. Phương án B giúp LLM phân biệt tốt vì:

| | `getRoomAvailability` | `calculateTotalPrice` |
|---|---|---|
| **Mục đích** | Kiểm tra xem phòng có còn trống không | Tính tổng tiền cần trả |
| **Thời điểm gọi** | Khi cần xác nhận tình trạng phòng | Sau khi đã biết loại phòng và số ngày |
| **Input đặc trưng** | checkInDate, checkOutDate, roomType | roomType, numberOfDays |
| **Output** | Trạng thái phòng + đơn giá | Tổng chi phí (số tiền) |

Khi người dùng hỏi: *"Còn phòng Deluxe từ ngày 20 đến 25 tháng 8 không?"* → LLM biết cần gọi `getRoomAvailability`.

Khi người dùng hỏi: *"Đặt phòng Standard 3 đêm thì hết bao nhiêu tiền?"* → LLM biết cần gọi `calculateTotalPrice`.

Với Phương án A, cả hai description đều quá ngắn (`"Check phòng trống khách sạn"` và `"Tính toán giá tiền phòng"`), LLM khó phân biệt chính xác khi nào nên gọi Tool nào nếu yêu cầu người dùng phức tạp hơn.

---

### 2.3. Khả năng trích xuất tham số

Trong quá trình **Argument Generation** (LLM tạo ra các tham số để truyền vào Tool), description đóng vai trò gợi ý, bổ sung thêm context ngoài những gì input schema mô tả về kiểu dữ liệu.

**`checkInDate` và `checkOutDate`:**
- Phương án B nêu rõ định dạng `yyyy-MM-dd` → LLM sẽ tự động chuyển đổi input của người dùng (ví dụ: "ngày 20 tháng 8" → `"2026-08-20"`) thay vì truyền định dạng tùy ý.
- Nếu không có thông tin này (như Phương án A), LLM có thể truyền `"20/08/2026"` hoặc `"August 20"` → dẫn đến lỗi parse ở phía backend.

**`roomType`:**
- Phương án B đưa ra ví dụ `Deluxe`, `Standard` → LLM hiểu đây là giá trị enum/categorical, không phải chuỗi tự do.
- Khi người dùng nói *"phòng sang"*, LLM có thể ánh xạ thành `"Deluxe"` thay vì truyền `"phòng sang"` nguyên văn.

**`numberOfDays`:**
- Phương án B chỉ rõ `numberOfDays` phải lớn hơn 0 → LLM biết không được truyền giá trị âm hay bằng 0 khi sinh argument.
- LLM cũng hiểu Tool này chỉ được gọi khi đã xác định được số ngày thực tế.

---

### 2.4. Vai trò của Tool Description trong Spring AI

Trong Spring AI, khi ứng dụng thực hiện một cuộc hội thoại có sử dụng Tool Calling, Spring AI sẽ **xây dựng danh sách mô tả các Tool** (tool definitions) và **cung cấp chúng cho model** trong request. Thông tin này bao gồm:

- **Tool name:** Tên định danh của Tool (ví dụ: `getRoomAvailability`).
- **Tool description:** Chuỗi mô tả được lấy từ `@Description` (với `@Bean`) hoặc từ thuộc tính `description` của `@Tool`.
- **Input schema (Parameter schema):** Cấu trúc JSON Schema mô tả các tham số đầu vào mà Tool yêu cầu, bao gồm tên tham số, kiểu dữ liệu, và thông tin bắt buộc/tùy chọn.

> **Quan trọng:** `@Description` hay `@Tool` **không tự "huấn luyện" hay "train" LLM**. Chúng chỉ là metadata mà Spring AI đọc và dùng để tạo ra tool definitions gửi kèm trong prompt/request tới model. LLM đọc các tool definitions đó trong ngữ cảnh hội thoại để quyết định có cần gọi Tool không, và nếu có thì gọi Tool nào với tham số gì.

Quy trình Tool Calling trong Spring AI:

1. Spring AI thu thập tất cả các Tool đã đăng ký (qua `@Bean`/`@Tool`).
2. Spring AI tạo danh sách tool definitions (bao gồm name, description, input schema) và gửi kèm trong request tới LLM.
3. LLM đọc description và input schema để hiểu Tool, sau đó quyết định **Tool Selection** (có gọi Tool không, gọi Tool nào).
4. Nếu quyết định gọi Tool, LLM thực hiện **Argument Generation** (tạo ra JSON arguments phù hợp với input schema).
5. Spring AI nhận JSON arguments từ LLM, gọi method Java tương ứng, lấy kết quả trả về.
6. Spring AI đưa kết quả Tool vào ngữ cảnh hội thoại, LLM tổng hợp và trả lời người dùng.

---

### 2.5. Vai trò của Input Schema

`description` và `input schema` bổ trợ cho nhau trong quá trình Tool Calling:

- **`description`** giúp LLM hiểu **mục đích/ngữ cảnh** của Tool: Tool này dùng để làm gì, khi nào nên dùng, và các ràng buộc nghiệp vụ cần lưu ý.
- **`input schema`** giúp LLM hiểu **cấu trúc kỹ thuật** của arguments: tên tham số, kiểu dữ liệu (`String`, `int`), tham số nào bắt buộc/tùy chọn.

Ví dụ với `getRoomAvailability`:
- Input schema cho LLM biết: cần truyền `checkInDate` (String), `checkOutDate` (String), `roomType` (String).
- Description (Phương án B) bổ sung: `checkInDate` phải ở định dạng `yyyy-MM-dd`, `roomType` ví dụ là `Deluxe` hoặc `Standard`.

Nếu chỉ có input schema mà không có description tốt, LLM có thể truyền `checkInDate` với định dạng sai. Nếu chỉ có description mà không có schema, LLM không biết chính xác tên tham số để tạo JSON.

---

### 2.6. Giảm rủi ro khi Function Calling

Phương án B giúp giảm thiểu các rủi ro phổ biến trong Function Calling như sau:

**Gọi nhầm Tool:**
- Description rõ ràng, khác biệt về mục đích giúp LLM phân biệt `getRoomAvailability` (kiểm tra trạng thái phòng) với `calculateTotalPrice` (tính tổng tiền).
- LLM không nhầm lẫn hai Tool khi yêu cầu người dùng đề cập đến cả việc kiểm tra phòng lẫn tính tiền.

**Thiếu tham số:**
- Phương án B liệt kê đầy đủ các tham số cần có (`checkInDate`, `checkOutDate`, `roomType`, `numberOfDays`) ngay trong description, giúp LLM nhận biết cần thu thập đủ thông tin từ người dùng trước khi gọi Tool.

**Truyền sai kiểu/giá trị:**
- Chỉ rõ định dạng `yyyy-MM-dd` → LLM không truyền ngày ở định dạng sai.
- Cho ví dụ `Deluxe`, `Standard` → LLM không tự đặt tên phòng tùy ý.
- Chỉ rõ `numberOfDays > 0` → LLM không sinh ra giá trị 0 hoặc âm.

**Sử dụng Tool sai ngữ cảnh:**
- Description của `calculateTotalPrice` nêu rõ *"chỉ được gọi sau khi đã xác định được loại phòng và số ngày lưu trú"* → LLM biết không được gọi Tool này khi chưa có đủ thông tin từ người dùng.

---

## 3. Phân tích phương án A

### Phương án A (loại trừ):

```java
// Tool getRoomAvailability
@Bean
@Description("Check phòng trống khách sạn")
public Function<RoomCheckRequest, RoomCheckResponse> getRoomAvailability() { ... }

// Tool calculateTotalPrice
@Tool(description = "Tính toán giá tiền phòng")
public double calculateTotalPrice(String roomType, int numberOfDays) { ... }
```

**Các vấn đề của Phương án A:**

#### Description quá ngắn và thiếu thông tin

Cả hai description đều chỉ có một câu cực ngắn, không đủ để LLM phân biệt và sử dụng đúng Tool:

- `"Check phòng trống khách sạn"` và `"Tính toán giá tiền phòng"` gần như chỉ mô tả tên Tool bằng tiếng Việt, không cung cấp thêm thông tin gì mới.

#### Không mô tả đầy đủ input

- Không đề cập đến `checkInDate`, `checkOutDate`, `roomType` trong description của `getRoomAvailability`.
- Không đề cập đến `roomType` và `numberOfDays` trong description của `calculateTotalPrice`.
- LLM phải tự suy luận hoàn toàn từ input schema (tên tham số, kiểu dữ liệu), không có context nghiệp vụ bổ trợ.

#### Không chỉ rõ format ngày

- Không có thông tin về định dạng ngày (là `yyyy-MM-dd`, `dd/MM/yyyy`, hay chuỗi tự do?).
- LLM có thể truyền ngày theo nhiều định dạng khác nhau, gây lỗi parse tại backend.

#### Không giải thích `roomType`

- Không có ví dụ về các giá trị hợp lệ của `roomType`.
- LLM không biết đây là categorical value, có thể truyền bất kỳ chuỗi nào, ví dụ `"phòng đơn"`, `"luxury room"`, v.v.

#### Không chỉ rõ output

- Description `getRoomAvailability` không nói Tool trả về gì (trạng thái phòng, đơn giá, hay chỉ true/false?).
- LLM không thể dự đoán được thông tin gì có trong kết quả của Tool để sử dụng tiếp trong hội thoại.

#### Không thể hiện điều kiện `numberOfDays > 0`

- Description của `calculateTotalPrice` không có bất kỳ ràng buộc nào.
- LLM không được hướng dẫn rằng `numberOfDays` phải là số dương, có thể sinh ra giá trị 0 hoặc âm khi người dùng nhập thông tin chưa rõ.

#### Dễ khiến LLM khó phân biệt mục đích giữa hai Tool

- Trong trường hợp người dùng hỏi phức tạp như *"Phòng Deluxe từ 20 đến 25 tháng 8 hết bao nhiêu tiền?"*, LLM cần gọi `getRoomAvailability` trước để lấy đơn giá, rồi mới gọi `calculateTotalPrice`. Với description quá ngắn, LLM không rõ thứ tự gọi Tool và có thể bỏ qua bước kiểm tra phòng trống.

#### Phân tích rủi ro khi Function Calling phải tự suy luận tham số

Khi description không đủ thông tin, LLM chỉ dựa vào tên tham số trong input schema (`checkInDate: String`, `numberOfDays: int`) để suy luận. Điều này dẫn đến:

- **Sai định dạng:** `checkInDate = "20-8-2026"` thay vì `"2026-08-20"`.
- **Sai giá trị:** `roomType = "standard room"` thay vì `"Standard"`.
- **Thiếu tham số:** LLM không chắc `checkOutDate` có bắt buộc không → có thể bỏ qua.
- **Gọi nhầm thứ tự Tool:** Gọi `calculateTotalPrice` mà chưa qua bước kiểm tra `getRoomAvailability`.

---

## 4. Phân tích phương án C

### Phương án C (loại trừ):

```java
// Tool getRoomAvailability
@Bean
@Description("Thực thi phương thức getRoomAvailability từ class BookingService, kết nối tới bảng room_status trong MySQL DB qua JPA để đếm số bản ghi thỏa mãn điều kiện checkin và checkout.")
public Function<RoomCheckRequest, RoomCheckResponse> getRoomAvailability() { ... }

// Tool calculateTotalPrice
@Tool(description = "Gọi hàm calculateTotalPrice nhận vào String roomType và int numberOfDays, trả về kiểu double đại diện cho tích của đơn giá phòng nhân với số ngày.")
public double calculateTotalPrice(String roomType, int numberOfDays) { ... }
```

**Các vấn đề của Phương án C:**

#### Description thiên về implementation detail, không phải nghiệp vụ

LLM cần biết Tool dùng để làm gì trong **ngữ cảnh nghiệp vụ**, không cần biết Tool được implement như thế nào bên trong. Description lý tưởng phải trả lời câu hỏi: *"Khi nào thì gọi Tool này?"* và *"Cần truyền thông tin gì vào?"* — không phải *"Tool này kết nối đến cơ sở dữ liệu nào?"*

#### Phân tích riêng từng Tool trong Phương án C:

**Tool `getRoomAvailability`:**

- Description đề cập: `BookingService`, `MySQL DB`, `JPA`, bảng `room_status`, `đếm số bản ghi`.
- **Vấn đề:** Đây là implementation detail thuần túy. LLM không thể rút ra từ đây:
  - Tool dùng để làm gì (kiểm tra phòng trống).
  - Cần truyền tham số nào (`checkInDate`, `checkOutDate`, `roomType`).
  - Định dạng của ngày là gì.
  - Output là gì (không phải "số bản ghi" mà là trạng thái phòng và đơn giá).
- **Thông tin gây nhiễu:** LLM biết ứng dụng dùng MySQL và JPA, nhưng thông tin này không liên quan gì đến quyết định gọi Tool.
- **Mô tả output sai:** "đếm số bản ghi" không phản ánh đúng ý nghĩa nghiệp vụ (trả về trạng thái còn phòng hay không).

**Tool `calculateTotalPrice`:**

- Description đề cập: kiểu dữ liệu đầu vào (`String roomType`, `int numberOfDays`), kiểu trả về (`double`), công thức tính (`đơn giá x số ngày`).
- **Vấn đề:**
  - Phần mô tả kiểu dữ liệu (`String roomType`, `int numberOfDays`) trùng lặp với input schema — LLM đã biết điều này từ schema, không cần nhắc lại trong description.
  - Không mô tả mục đích nghiệp vụ (tính tổng chi phí lưu trú).
  - Không mô tả điều kiện tiên quyết (cần biết loại phòng và số ngày trước).
  - Không có ràng buộc `numberOfDays > 0`.
  - Công thức `đơn giá x số ngày` là chi tiết implementation, không phải thông tin nghiệp vụ mà LLM cần để quyết định gọi Tool.

#### Tại sao LLM cần "Tool làm gì" hơn "Tool được implement như thế nào"

Khi LLM nhận được danh sách tool definitions, nó sử dụng description để thực hiện **Tool Selection** — quyết định Tool nào phù hợp với yêu cầu người dùng. Quyết định này dựa trên:

- Mục đích nghiệp vụ của Tool (giải quyết vấn đề gì cho người dùng).
- Tình huống nào nên dùng Tool này.
- Loại thông tin đầu vào cần có.

LLM không cần biết và không sử dụng các thông tin như:
- Class nào implement Tool.
- Database nào được dùng.
- ORM nào được dùng.
- Công thức tính toán bên trong.

Những thông tin implementation detail này:
1. **Không giúp** LLM quyết định khi nào gọi Tool.
2. **Không giúp** LLM tạo đúng arguments.
3. **Có thể gây nhiễu** (confusion) khi LLM cố giải nghĩa những thông tin không liên quan đến nghiệp vụ.

---

## 5. So sánh tổng hợp A - B - C

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|---|---|---|---|
| **Mức độ rõ ràng** | Rất thấp — quá ngắn, mơ hồ | Cao — đủ thông tin, dễ hiểu | Trung bình — rõ về kỹ thuật nhưng sai hướng |
| **Mục đích nghiệp vụ** | Mơ hồ, không đủ để phân biệt | Rõ ràng, mô tả đúng mục đích từng Tool | Không rõ — thiên về implementation |
| **Input parameters** | Không mô tả trong description | Mô tả đầy đủ, có ví dụ và định dạng | Mô tả kiểu dữ liệu (trùng schema), thiếu context nghiệp vụ |
| **Output** | Không mô tả | Mô tả rõ (trạng thái + đơn giá / tổng chi phí) | Sai (`getRoomAvailability` mô tả là "đếm bản ghi") |
| **Constraint** | Không có | Có (`numberOfDays > 0`, điều kiện tiên quyết gọi Tool) | Không có constraint nghiệp vụ |
| **Khả năng Tool Selection** | Kém — LLM khó phân biệt khi yêu cầu phức tạp | Tốt — LLM phân biệt rõ khi nào gọi Tool nào | Kém — description không tập trung vào mục đích nghiệp vụ |
| **Khả năng Argument Extraction** | Kém — LLM tự suy luận, dễ sai định dạng | Tốt — định dạng rõ, có ví dụ giá trị hợp lệ | Trung bình — schema đủ nhưng thiếu context định dạng và ví dụ |
| **Mức độ gây nhiễu** | Thấp (quá ngắn nên ít thông tin) | Thấp — tập trung vào thông tin cần thiết | Cao — nhiều implementation detail không cần thiết |
| **Rủi ro Function Calling** | Cao — sai định dạng, thiếu tham số, gọi sai Tool | Thấp — description hướng dẫn đủ để tránh lỗi phổ biến | Cao — LLM không biết mục đích nghiệp vụ, có thể hiểu sai Tool |
| **Đánh giá cuối cùng** | Không đạt | Tối ưu | Không đạt |

---

## 6. Kết luận

**Phương án B là phương án tối ưu** vì nó cung cấp đúng loại thông tin mà LLM cần trong quá trình Tool Calling:

1. **Mục đích nghiệp vụ rõ ràng** giúp LLM thực hiện Tool Selection chính xác.
2. **Mô tả đầy đủ input** (tên tham số, định dạng, ví dụ giá trị) giúp LLM thực hiện Argument Generation đúng.
3. **Mô tả output** giúp LLM biết cách sử dụng kết quả của Tool trong hội thoại.
4. **Constraint và điều kiện tiên quyết** giúp LLM tránh gọi Tool sai ngữ cảnh hoặc sinh argument không hợp lệ.

Phương án A thất bại vì quá ngắn, thiếu thông tin. Phương án C thất bại vì mô tả sai hướng — tập trung vào implementation detail thay vì nghiệp vụ. Phương án B cân bằng đúng giữa **đủ thông tin** và **không gây nhiễu**, phù hợp với nguyên tắc thiết kế Tool description cho hệ thống AI Booking Agent sử dụng Spring AI.
