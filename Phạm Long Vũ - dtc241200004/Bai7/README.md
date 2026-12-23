# Bài 7 – Event-driven và Pub/Sub với RabbitMQ (PI 7.2 – 7.3)

- **Sinh viên:** Phạm Long Vũ
- **MSSV:** `dtc241200004` (4 số cuối: `0004`, mã sự kiện: `EVT-0004-xxxxxx`, mã bài nộp bắt đầu từ `401`)
- **RabbitMQ Hostname:** `rmq-dtc241200004` (`rabbit@rmq-dtc241200004`)

---

## 1. Cấu trúc thư mục

```text
Bai7/
├── PubSubDemo/                       # Phần 2 – Pub/Sub với topic exchange demo.events (order.*, user.*, #)
├── EventDrivenNotificationSystem/    # Phần 3 – EduSubmit 7.3 (Submission.Api, Grading.Worker, Notification.Api + SignalR, RealtimeClient)
├── anh/                              # Ảnh minh chứng B1–B6 và PT1–PT4
└── README.md
```

---

## 2. Cách chạy nhanh

### Khởi động RabbitMQ mang MSSV
```powershell
docker run --name edusubmit-rabbitmq --hostname rmq-dtc241200004 --rm -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```
Trang quản trị: `http://localhost:15672` (`guest` / `guest`).

### Phần 2 – `PubSubDemo`
```powershell
cd PubSubDemo
dotnet build
dotnet run --project src/EventSubscriber -- "order.*"   # Terminal 1
dotnet run --project src/EventSubscriber -- "user.*"    # Terminal 2
dotnet run --project src/EventSubscriber -- "#"         # Terminal 3
dotnet run --project src/EventPublisher                 # Terminal 4 (hoặc -- dup / -- v2 / -- order.created.v2)
```

### Phần 3 – `EventDrivenNotificationSystem` (EduSubmit 7.3)
```powershell
cd EventDrivenNotificationSystem
dotnet build
dotnet run --project src/Submission.Api                 # Terminal 1 (cổng 5200)
dotnet run --project src/Notification.Api               # Terminal 2 (cổng 5300)
dotnet run --project src/Grading.Worker                 # Terminal 3
dotnet run --project src/Submission.RealtimeClient      # Terminal 4
```
Kiểm thử REST API: mở [EventDrivenNotificationSystem/requests.http](EventDrivenNotificationSystem/requests.http) và gửi lần lượt ca 1 → ca 8.

---

## 3. Ảnh minh chứng (B1 – B6)

| Ảnh | Mô tả | Minh chứng |
|---|---|---|
| **B1** | RabbitMQ mang MSSV `rabbit@rmq-dtc241200004` trên trang Overview | ![B1](anh/B1.png) |
| **B2** | PubSubDemo 4 cửa sổ: Publisher phát 5 sự kiện; `order.*` nhận 3, `user.*` nhận 2, `#` nhận 5 (mã `EVT-0004-...`) | ![B2](anh/B2.png) |
| **B3** | Trang quản trị RabbitMQ: exchange `demo.events` có 3 binding (`#`, `order.*`, `user.*`) | ![B3](anh/B3.png) |
| **B4** | EduSubmit 7.3 end-to-end: nộp bài `401` → chấm `score=8` → phát `submission.graded` → báo kết quả qua SignalR | ![B4](anh/B4.png) |
| **B5** | Tab Connections trên RabbitMQ hiển thị `Grading.Worker-dtc241200004` và `Notification.Api-dtc241200004` | ![B5](anh/B5.png) |
| **B6** | Kiểm thử `requests.http`: ca 5 `GET /api/submissions/401/notifications` trả `200 OK`, `"status": "Graded"`, `"score": 8` | ![B6](anh/B6.png) |

---

## 4. Phá thử (PT1 – PT4)

### PT1 – Phân biệt wildcard `*` và `#` với routing key 3 cấp (`order.created.v2`)
- **Dự đoán:** Chỉ subscriber bind `order.#` nhận được sự kiện `order.created.v2`, còn subscriber bind `order.*` không nhận được.
- **Kết quả thực tế:** Publisher phát `EVT-0004-74d5c1` với routing key `order.created.v2`. Cửa sổ `order.#` in `Nhan: EVT-0004-74d5c1 [order.created.v2]`, trong khi cửa sổ `order.*` không in dòng nào.
- **Giải thích:** Routing key `order.created.v2` gồm 3 từ ngăn cách bằng dấu chấm (`order`, `created`, `v2`). Trong topic exchange của RabbitMQ, `*` chỉ khớp **đúng 1 từ**, nên `order.*` chỉ khớp khóa có 2 từ; còn `#` khớp **0 hoặc nhiều từ**, nên `order.#` khớp được `order.created.v2`.
- **Ảnh minh chứng:**

![PT1](anh/PT1.png)

---

### PT2 – Tắt `Notification.Api`, kiểm chứng hàng đợi bền (`durable: true`)
- **Dự đoán:** Khi tắt `Notification.Api`, `Grading.Worker` vẫn chấm bài và phát sự kiện bình thường không báo lỗi; 2 sự kiện nằm chờ trong hàng đợi bền `edusubmit.notifications.submission-graded` (`Ready = 2`, `Consumers = 0`). Khi bật lại `Notification.Api`, dịch vụ sẽ nhận bù ngay cả 2 sự kiện.
- **Kết quả thực tế:**
  - Khi tắt `Notification.Api` và gửi ca 3 hai lần (`401`, `402`), `Grading.Worker` vẫn chấm xong và phát `submission.graded` bình thường; tab **Queues** hiển thị hàng đợi `edusubmit.notifications.submission-graded` (`Features: D`) có `Ready = 2`, `Total = 2`.
  - Khi bật lại `Notification.Api`, cửa sổ lập tức in 2 dòng `Nhan event submission.graded` cho bài `401` và `402` (`score=8`).
- **Giải thích:** Khác với ca P4-3 (phát khi chưa có hàng đợi nào bind nên sự kiện bị mất hẳn ở exchange), hàng đợi của `Notification.Api` đã được khai báo **bền** (`durable: true`, `exclusive: false`, `autoDelete: false`) và đã bind vào `edusubmit.submission.events`. Vì vậy dù `Notification.Api` tắt, RabbitMQ vẫn lưu sự kiện trong hàng đợi để giao bù ngay khi dịch vụ chạy lại; đồng thời `Grading.Worker` không hề bị ảnh hưởng vì hai dịch vụ tách rời hoàn toàn qua broker.
- **Ảnh minh chứng:**

![PT2a](anh/PT2a.png)
![PT2b](anh/PT2b.png)

---

### PT3 – Sửa tạm routing key sai ở `Grading.Worker` (`"submission.grade"`, thiếu chữ `d`)
- **Dự đoán:** `Grading.Worker` vẫn chấm và phát sự kiện không báo lỗi, nhưng `Notification.Api` không nhận được sự kiện nào và máy khách `Submission.RealtimeClient` sẽ chờ quá 15 giây rồi báo hết thời gian.
- **Kết quả thực tế:** Sau khi sửa tạm `routingKey: "submission.grade"`, `Grading.Worker` vẫn chấm xong bài `401` (`score=8`) và in đã phát sự kiện mà không có lỗi. `Notification.Api` không nhận được sự kiện cho bài `401`, còn máy khách chờ hết 15 giây không nhận được thông báo `SubmissionGraded`. (Đã sửa lại về `MessagingNames.SubmissionGradedRoutingKey` sau khi chụp.)
- **Giải thích:** Trong RabbitMQ, với `mandatory: false`, khi sự kiện gửi lên exchange có routing key `"submission.grade"` không khớp với binding `"submission.graded"` của `Notification.Api`, broker sẽ âm thầm bỏ qua tin mà không báo lỗi cho publisher (`Grading.Worker`). Đây là lý do tên exchange và routing key phải đặt chung trong thư viện hợp đồng (`EduSubmit.Contracts`) để tránh gõ sai chuỗi tay.
- **Ảnh minh chứng:**

![PT3](anh/PT3.png)

---

### PT4 – Chống xử lý trùng (Idempotency) với chế độ `-- dup`
- **Dự đoán:**
  - Lần 1 (có kiểm tra `processedIds.TryAdd`): cùng một `EventId` gửi 2 lần, subscriber chỉ xử lý lần 1 và bỏ qua lần 2 (`Bo qua trung lap`).
  - Lần 2 (comment bỏ khối chống trùng): subscriber xử lý và in `Nhan` cả 2 lần với cùng `EventId`.
- **Kết quả thực tế:**
  - `PT4a` (có khối chống trùng): với `EVT-0004-72a2c9`, subscriber in 1 dòng `Nhan` (lần 1) và 1 dòng `Bo qua trung lap: EVT-0004-72a2c9`.
  - `PT4b` (đã comment khối chống trùng): với `EVT-0004-00e7ff`, subscriber in **2 dòng `Nhan`** liên tiếp cho cả `(lan 1)` và `(lan 2 - TRUNG)`. (Đã bỏ comment khôi phục khối chống trùng sau khi chụp.)
- **Giải thích:** RabbitMQ đảm bảo giao tin **ít nhất một lần (at-least-once)**, nên một sự kiện có thể bị giao trùng khi mạng chập chờn hoặc consumer sập trước lúc ack. Nếu không kiểm tra trùng theo `EventId` (idempotency), trong hệ thống thực tế việc xử lý 2 lần một sự kiện như `order.paid` ("đã thanh toán") sẽ gây hậu quả nghiêm trọng như trừ tiền 2 lần, giao hàng trùng hoặc cộng sai doanh thu. Khi phát hiện trùng, consumer bỏ qua nghiệp vụ nhưng **vẫn phải `BasicAckAsync`** để RabbitMQ xóa tin khỏi hàng đợi.
- **Ảnh minh chứng:**

![PT4a](anh/PT4a.png)
![PT4b](anh/PT4b.png)
