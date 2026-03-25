# Kịch Bản Promotion: Kéo Thợ DSS Club Sang App Lắp Đặt 247

> **Phiên bản:** 1.3 | **Ngày:** 2026-03-25 | **Bộ phận:** CBO + COO | **Trạng thái:** CONFIRMED
> **UX Demo:** [Promotion_UX_Demo.html](Promotion_UX_Demo.html) - Interactive visual cho tất cả màn hình UX

---

## Mục lục

1. [Tổng quan chương trình](#1-tổng-quan-chương-trình)
2. [Giá trị nổi bật của 247 cho Thợ](#2-giá-trị-nổi-bật-của-247-cho-thợ)
3. [Cơ chế thưởng chi tiết](#3-cơ-chế-thưởng-chi-tiết)
4. [Kịch bản Pop-up trên DSS Club](#4-kịch-bản-pop-up-trên-dss-club)
5. [Phễu chuyển đổi](#5-phễu-chuyển-đổi)
6. [Kịch bản nội dung](#6-kịch-bản-nội-dung)
7. [Xử lý phản đối](#7-xử-lý-phản-đối)
8. [Kế hoạch triển khai](#8-kế-hoạch-triển-khai)
9. [KPI](#9-kpi)
10. [Rủi ro và chống trục lợi](#10-rủi-ro-và-chống-trục-lợi)
11. [Câu hỏi đã xác nhận](#11-câu-hỏi-đã-xác-nhận)
12. [Phụ lục - Nguyên lý tâm lý học](#phụ-lục-nguyên-lý-tâm-lý-học-đã-áp-dụng)

---

## 1. Tổng quan chương trình

### Bối cảnh

DSS Club và Lắp Đặt 247 đều thuộc **hệ sinh thái DSS**. DSS Club đã đồng ý hỗ trợ tích hợp pop-up miễn phí, không phát sinh chi phí. Đây là lợi thế lớn giúp tiếp cận trực tiếp đội thợ hiện tại của DSS.

### Mục tiêu

| Chỉ tiêu | Target |
|----------|--------|
| Số thợ đăng ký mới | 500 thợ (HCM + HN) |
| Tỷ lệ chuyển đổi Pop-up → Đăng ký | >= 8% |
| Tỷ lệ kích hoạt (hoàn thành đơn đầu tiên) | >= 40% |
| Tỷ lệ giữ chân sau 3 tháng | >= 60% |
| Chi phí mỗi thợ (CAC) | <= 300,000 VND |

### Đối tượng

- **Primary:** Thợ lắp đặt (điều hòa, camera, điện, nước) đang dùng DSS Club
- **Khu vực:** HCM và HN (tối đa 500 thợ cho 2 khu vực)
- **Ràng buộc:** DSS Club KHÔNG có phân loại user → Pop-up hiển thị cho TẤT CẢ người dùng → Cần thiết kế để thợ TỰ NHẬN DIỆN mình

### Thời gian

- **Pilot:** 4 tuần (tuần 1-4)
- **Scale:** Tùy theo KPI pilot

### Ngân sách

- 300,000 VND/thợ x 500 thợ = **150,000,000 VND** (pilot)
- Ngân sách tối đa tài khoản tạm giữ: **50,000,000 VND**
- Bao gồm: 200K tài khoản khả dụng + 100K tài khoản tạm giữ

---

## 2. Giá trị nổi bật của 247 cho Thợ

> Đây là những USP (Unique Selling Points) thực tế của nền tảng 247, dùng làm nền tảng cho mọi nội dung truyền thông trong chương trình promotion.

### 2.1. Nhận đơn thông minh - Không phải tự tìm khách

| Giá trị | Chi tiết | Ghi chú |
|---------|---------|---------|
| Nguồn đơn dồi dào | Đơn từ mạng lưới đại lý MD, khách hàng lẻ, tương lai tích hợp API với sàn TMĐT | |
| Thuật toán phân bổ công bằng | Trọng số: 40% khoảng cách + 40% đơn đang xử lý + 20% điểm KPI | |
| Ưu tiên thợ mới | Thợ mới đăng ký được cộng thêm 5 điểm ưu tiên để dễ nhận đơn đầu tiên | Cần check lại team Dev có thêm được cái này ngay không |
| Rollover thông minh | Thợ không phản hồi trong 120 giây → đơn tự chuyển cho thợ phù hợp tiếp theo | |
| Cam kết đơn đầu tiên | Thợ mới nhận ít nhất 1 đơn trong 7 ngày, nếu không có đơn tự nhiên → 247 tạo "đơn hạt giống" hoặc đền bù 100K tín dụng |

### 2.2. Tối ưu thu nhập - Bảo vệ giá

| Giá trị | Chi tiết | Ghi chú |
|---------|---------|---------|
| Không đấu giá ngược | App niêm yết giá minh bạch, KHÔNG để thợ tự dìm giá cạnh tranh | |
| Phí sàn 5% chỉ trên tiền công | Không thu phí trên vật tư - thợ giữ 100% chi phí vật tư/phụ phí | |
| Không cọc đầu vào | Không yêu cầu nạp tiền cọc trước khi đăng ký | Check với BP Kế toán, không cọc thì đơn đầu cũng phải giữ lại trước khi thanh toán tránh xung đột với khách hàng |
| Chiết khấu mua thiết bị DSS | Thợ thăng hạng (Đồng → Bạc → Vàng) được giảm 5-15% khi mua Camera, đầu ghi từ DSS | |

### 2.3. Thanh toán minh bạch

| Giá trị | Chi tiết | Ghi chú |
|---------|---------|---------|
| Đối soát rõ ràng | Mỗi giao dịch hiển thị chi tiết: Tiền công, Phát sinh, Phí sàn, Thuế TNCN, Thực nhận |
| Đa dạng luồng thanh toán | Tiền mặt: thợ thu trực tiếp, hệ thống ghi nhận. Chuyển khoản: ghi vào tài khoản khả dụng để rút |

### 2.4. Bảo vệ & Hỗ trợ thợ

| Giá trị | Chi tiết | Ghi chú |
|---------|---------|---------|
| Bảo vệ KPI oan | Khách không có nhà, đổi lịch, từ chối → thợ không bị trừ điểm, không mất tiền |
| Giải quyết tranh chấp 4 cấp | Nền tảng làm trọng tài trung lập, xử lý dựa trên bằng chứng |
| Hỗ trợ thợ thay thế | Nếu thợ trước bỏ dở, 247 tìm thợ thay thế |

### 2.5. Xây dựng "Hồ sơ năng lực số"

| Giá trị | Chi tiết |
|---------|---------|
| Huy hiệu DSS Elite | Thợ từ DSS Club được huy hiệu riêng, khởi điểm 4.0 sao, ưu tiên top 3 kết quả tìm kiếm |
| KPI 5 yếu tố | Tỷ lệ nhận đơn + Đơn hoàn thành + Đánh giá khách + Kỷ luật + Bài kiểm tra chuyên môn |
| Hồ sơ năng lực số (Digital Portfolio) | Lưu trữ lịch sử thi công, chứng chỉ, đánh giá → đủ điều kiện nhận dự án B2B lớn (chung cư, tòa nhà) |
| Đào tạo & Trang bị | Bài test chuyên môn đầu vào, cấp đồng phục + túi đồ nghề chuyên dụng |

> **Tóm tắt USP cho truyền thông:** Nền tảng giúp thợ tiết kiệm 40% thời gian tìm khách, bảo vệ giá, phân bổ đơn công bằng, thanh toán minh bạch, và xây dựng hồ sơ nghề nghiệp số - tất cả không cọc, không ràng buộc.

---

## 3. Cơ chế thưởng chi tiết

### 3.1. Miễn phí sàn 3 tháng (Tháng 1-3)

| Hạng mục | Chi tiết |
|----------|---------|
| Phí sàn bình thường | 5% giá trị đơn (chỉ tính trên tiền công, không tính vật tư) |
| Áp dụng | Miễn 100% phí sàn trong 3 tháng đầu |
| Điều kiện | Đăng ký thành công + Xác minh CCCD (thủ công) |
| Tâm lý học | **Zero-Price Effect** - "Miễn phí" có sức hút gấp 3-5 lần so với "giảm 95%" |

> **Lưu ý vận hành:** Hệ thống vẫn ghi nhận phí sàn 5% trong sổ sách, nhưng đặt trạng thái "Miễn phí khuyến mại" để đối soát.

### 3.2. Thưởng 200,000 VND vào Tài khoản Khả Dụng (Tháng 4)

| Hạng mục | Chi tiết |
|----------|---------|
| Số tiền | 200,000 VND |
| Thời điểm | Đầu tháng thứ 4 (sau khi hết miễn phí sàn) |
| Tài khoản | Tài khoản khả dụng - dùng để trừ phí sàn 5% |
| Mục đích | Bù phí sàn cho thợ khi chuyển sang giai đoạn trả phí → giảm shock |
| Tâm lý học | **Endowment Effect** - Khi đã "sở hữu" 200K, thợ sẽ không muốn rời đi vì mất nó |

**Ví dụ tính toán:**
- Thợ làm 10 đơn/tháng, trung bình 500K/đơn
- Phí sàn 5% = 25K/đơn x 10 đơn = 250K/tháng
- 200K bonus ≈ bù được ~0.8 tháng phí sàn → Thợ cảm giác được miễn phí thêm

### 3.3. Thưởng 100,000 VND vào Tài khoản Tạm Giữ (Mở khóa sau 10 đơn)

| Hạng mục | Chi tiết |
|----------|---------|
| Số tiền | 100,000 VND |
| Tài khoản | Tài khoản tạm giữ (KHÔNG rút được cho đến khi đạt điều kiện) |
| Điều kiện mở khóa | Hoàn thành 10 đơn hợp lệ (xem tiêu chí bên dưới) |
| Thời hạn | 90 ngày kể từ ngày đăng ký |
| Ngân sách tối đa | 50,000,000 VND (tương đương 500 thợ) |
| Tâm lý học | **Goal-Gradient Effect** - Càng gần 10 đơn, thợ càng cố gắng hoàn thành |

**Tiêu chí "đơn hợp lệ" để tính vào tiến trình:**
- Đơn hoàn thành đầy đủ
- Có hình ảnh nghiệm thu đầy đủ
- Có đánh giá từ phía khách hàng
- Không có khiếu nại nào xảy ra

**Thiết kế UX Mở khóa thưởng:**

> 📐 **Interactive demo:** Mở file [Promotion_UX_Demo.html](Promotion_UX_Demo.html) → Section "3.3 Tiến trình Mở khóa thưởng 100K"
> Kéo slider để xem trạng thái từ 0 → 10 đơn (thay đổi thanh tiến trình, countdown, trạng thái mở khóa)

> **Tâm lý học áp dụng:**
> - **Zeigarnik Effect:** Thanh tiến trình dở dang khiến thợ muốn hoàn thành
> - **Loss Aversion:** Hiển thị "Còn X ngày" tạo áp lực mất 100K nếu không hành động
> - **Goal-Gradient Effect:** Càng gần mục tiêu, tốc độ hoàn thành càng nhanh

### 3.4. Tổng hợp dòng tiền

```mermaid
gantt
    title Dòng tiền khuyến mại theo thời gian
    dateFormat  YYYY-MM
    section Miễn phí sàn
    Tháng 1-3 Miễn phí 100%       :active, m1, 2026-04, 90d
    section TK Khả Dụng
    +200K (bù phí sàn ~0.8 tháng) :m4, after m1, 30d
    section TK Tạm Giữ
    100K - mở khóa sau 10 đơn QA  :m5, 2026-04, 90d
```

| Giai đoạn | Tháng 1-3 | Tháng 4 | Tháng 5+ |
|-----------|-----------|---------|----------|
| Phí sàn | Miễn phí 100% | Trừ từ 200K bonus | Thợ tự trả |
| TK khả dụng | 0 | +200,000 VND | 0 |
| TK tạm giữ | +100,000 VND (khóa) | Đang tiến trình | Mở khóa khi đạt 10 đơn |
| Cảm nhận của thợ | "Hoàn toàn miễn phí" | "Vẫn được hỗ trợ" | "Đã quen, có thu nhập ổn định" |

---

## 4. Kịch bản Pop-up trên DSS Club

> 📐 **Interactive demo:** Mở file [Promotion_UX_Demo.html](Promotion_UX_Demo.html) → Section "4.2" và "4.3" để xem Pop-up visual thực tế

### 4.1. Ràng buộc kỹ thuật

- DSS Club **KHÔNG** phân loại người dùng (thợ vs. khách hàng vs. đại lý)
- Pop-up hiển thị cho **TẤT CẢ** người dùng
- Cần thiết kế để thợ **TỰ NHẬN DIỆN** mình ngay từ bước đầu
- DSS Club đã đồng ý tích hợp, **KHÔNG** phát sinh chi phí (cùng hệ sinh thái DSS)

### 4.2. Pop-up - Màn hình 1: Lọc đối tượng

**Tiêu đề:** "Bạn là Thợ Lắp Đặt?"

**Nội dung:**

> Lắp Đặt 247 đang tìm thợ chuyên nghiệp.
> **Miễn phí sàn 3 tháng + Thưởng 300K.**
>
> Bạn là thợ ngành nào?

**Các nút CTA:**

| STT | Nút | Hành động |
|-----|-----|-----------|
| 1 | Điều hòa | → Màn hình 2 (truyền ngành = "dieu_hoa") |
| 2 | Camera / An ninh | → Màn hình 2 (truyền ngành = "camera") |
| 3 | Điện dân dụng | → Màn hình 2 (truyền ngành = "dien") |
| 4 | Nước / Cấp thoát | → Màn hình 2 (truyền ngành = "nuoc") |
| 5 | Tôi không phải thợ | → Đóng pop-up, đánh dấu "skip" |

**Tâm lý học:**
- **Commitment & Consistency:** Khi chọn ngành, thợ đã "cam kết" bản thân là thợ → tăng tỷ lệ hoàn thành đăng ký
- Nút "Tôi không phải thợ" giảm nhiễu (noise) và tăng chất lượng lead

### 4.3. Pop-up - Màn hình 2: Giá trị & CTA chính

**Tiêu đề:** "Chào Thợ [Ngành]! Đây là quyền lợi của bạn:"

**Nội dung:**

> ✅ Miễn phí sàn 3 tháng đầu (tiết kiệm ~750K)
> ✅ Thưởng 300K vào tài khoản (200K dùng ngay + 100K mở khóa)
> ✅ Nhận đơn tự động theo bán kính gần nhà
> ✅ Giá niêm yết minh bạch - không bị dìm giá
> ✅ Huy hiệu DSS Elite - ưu tiên hiển thị top 3
>
> **1,247 thợ đã tham gia tuần này**

**CTA:** `[ĐĂNG KÝ NGAY - MIỄN PHÍ]`

**Tâm lý học:**
- **Anchoring:** "Tiết kiệm ~750K" neo giá trị cao trước
- **Bandwagon:** "1,247 thợ đã tham gia" (số real-time hoặc milestone gần nhất)
- **Scarcity:** "tuần này" tạo cảm giác có thời hạn
- **Zero-Price Effect:** "MIỄN PHÍ" trong CTA
- **Social Proof:** Huy hiệu DSS Elite tạo cảm giác đặc quyền cho thợ DSS

### 4.4. Tần suất hiển thị Pop-up

| Lần | Thời điểm | Điều kiện |
|-----|-----------|-----------|
| Lần 1 | Mở app DSS Club | Tất cả user chưa thấy pop-up |
| Lần 2 | Sau 3 ngày | User đã thấy nhưng chưa click |
| Lần 3 | Sau 7 ngày | User đã click nhưng chưa đăng ký xong |
| Sau đó | Không hiện nữa | Tránh gây phiền - đánh dấu "dismissed" |

> Nếu user chọn "Tôi không phải thợ" → **KHÔNG** hiện lại.

---

## 5. Phễu chuyển đổi

### 5.1. Funnel tổng thể

```mermaid
graph TD
    A["AWARENESS<br/>Pop-up DSS Club<br/>100% user DSS"] --> B["INTEREST<br/>Chọn ngành nghề<br/>Target: 25%"]
    B --> C["CONVERSION<br/>Đăng ký App 247<br/>Target: 40% của Interest"]
    C --> D["ACTIVATION<br/>Đơn đầu tiên trong 7 ngày<br/>Target: 50% của Conversion"]
    D --> E["RETENTION<br/>10 đơn hợp lệ / 90 ngày<br/>Target: 60% của Activation"]
    E --> F["REFERRAL<br/>(Chưa triển khai pilot này)<br/>Đánh giá sau pilot"]

    style A fill:#008B98,color:#fff
    style B fill:#008B98,color:#fff
    style C fill:#FDB813,color:#2D3436
    style D fill:#FDB813,color:#2D3436
    style E fill:#00B894,color:#fff
    style F fill:#E2E8F0,color:#2D3436
```

### 5.2. Chỉ số funnel và hành động

| Giai đoạn | Chỉ số | Target | Hành động nếu dưới target |
|-----------|--------|--------|---------------------------|
| Awareness → Interest | Click rate pop-up | >= 25% | A/B test tiêu đề, hình ảnh |
| Interest → Conversion | Tỷ lệ hoàn thành đăng ký | >= 40% | Giảm bước đăng ký, hỗ trợ Zalo |
| Conversion → Activation | Đơn đầu tiên trong 7 ngày | >= 50% | Push noti "Đơn gần bạn", cam kết đơn đầu tiên |
| Activation → Retention | 10 đơn hợp lệ trong 90 ngày | >= 60% | Gamification mở khóa thưởng, milestone bonus |

> **Lưu ý:** Referral bonus chưa triển khai trong pilot này. Sẽ đánh giá sau khi có kết quả pilot.

---

## 6. Kịch bản nội dung

> 📐 **Interactive demo:** Mở file [Promotion_UX_Demo.html](Promotion_UX_Demo.html) → Section "6.1" và "6.3" để xem Push Notification và App Home Card

### 6.1. Push Notification (sau đăng ký)

**Ngày 1:** "Chào mừng [Tên]! Bạn đã được miễn phí sàn + huy hiệu DSS Elite. Xem đơn gần bạn ngay 👉"

**Ngày 3 (chưa có đơn):** "Có [X] đơn [Ngành] cách bạn [Y]km đang chờ nhận. Miễn phí sàn - bạn giữ trọn 100%!"

**Ngày 7 (chưa nhận đơn):** "[Tên] ơi, cam kết đơn đầu tiên trong 7 ngày! Nhận đơn ngay hoặc nhận 100K tín dụng."

### 6.2. Zalo OA Message

**Template đăng ký thành công:**
> Chúc mừng [Tên] đã tham gia Lắp Đặt 247!
> Quyền lợi của bạn:
> - Miễn phí sàn 3 tháng (còn [X] ngày)
> - Huy hiệu DSS Elite - ưu tiên nhận đơn
> - 200K vào tài khoản tháng 4
> - 100K mở khóa sau 10 đơn hợp lệ
> Nhận đơn đầu tiên ngay: [link]

**Template nhắc nhở milestone:**
> [Tên] ơi, bạn đã hoàn thành [X]/10 đơn!
> Còn [Y] đơn nữa để mở khóa 100,000 VND.
> ⏰ Còn [Z] ngày. Xem đơn mới: [link]

### 6.3. Nội dung trên App 247 - Trang chủ thợ

**Banner:** "Miễn phí sàn - Còn [X] ngày | Mở khóa: [Y]/10 đơn"

**Card tiến trình:** Xem interactive demo tại [Promotion_UX_Demo.html](Promotion_UX_Demo.html) → Section "6.3 App 247 - Trang chủ thợ"

Bao gồm:
- Status bar: Xin chào + Huy hiệu DSS Elite
- Banner: Miễn phí sàn countdown + Mở khóa tiến trình
- Card: 4 dòng trạng thái (Miễn phí sàn / 200K thưởng / Mở khóa 100K / DSS Elite)
- Progress bar tổng tiến trình
- CTA: [XEM ĐƠN GẦN BẠN]

---

## 7. Xử lý phản đối

### 7.1. Bảng xử lý phản đối thường gặp

| Phản đối | Phân tích tâm lý | Cách xử lý |
|----------|-----------------|------------|
| "Tôi đã có đủ khách rồi" | **Status-Quo Bias** - Không muốn thay đổi | "Thêm kênh = thêm thu nhập. Miễn phí 3 tháng, không cọc, không ràng buộc." |
| "App mới không biết có đơn không" | **Loss Aversion** - Sợ mất thời gian | "247 cam kết đơn đầu tiên trong 7 ngày. Không có đơn → đền 100K. Bạn không mất gì." |
| "Phí sàn 5% sau 3 tháng là đắt" | **Anchoring** - Cần neo giá trị mới | "5% chỉ tính trên tiền công, không tính vật tư. Đơn 500K → phí chỉ 25K. App mang đến 10 đơn/tháng = 5 triệu doanh thu." |
| "Đăng ký phức tạp quá" | **Hick's Law** - Quá nhiều bước | "Chỉ 3 bước: SĐT → CCCD → Chọn ngành. Xong trong 2 phút." |
| "Tôi không tin app mới" | **Social Proof** cần mạnh hơn | "247 thuộc hệ sinh thái DSS. Thợ DSS Club được huy hiệu Elite, ưu tiên top 3. Đọc đánh giá tại [link]." |
| "Sao phải dùng app, khách cứ gọi trực tiếp" | **Endowment Effect** inversion | "App giúp bạn nhận đơn từ khách mới, giá minh bạch không bị ép giá. Thêm kênh = thêm tiền." |
| "Sợ bị đánh giá thấp, trừ điểm" | **Loss Aversion** về KPI | "247 bảo vệ thợ: khách không có nhà, đổi lịch → không bị trừ điểm. Tranh chấp có 247 làm trọng tài trung lập." |

### 7.2. FAQ cho đội CSKH/Hotline

**Q: Miễn phí sàn là sao?**
A: Trong 3 tháng đầu, bạn nhận 100% giá trị đơn. Lắp Đặt 247 không thu phí sàn.

**Q: 200K thưởng là tiền thật không?**
A: 200K được tặng vào tài khoản khả dụng đầu tháng thứ 4 để bù phí sàn 5%, vì 3 tháng đầu bạn đã được miễn phí sàn.

**Q: 100K tạm giữ là gì?**
A: 100K sẽ được cộng ngay khi đăng ký, nhưng chỉ mở khóa và rút về tài khoản ngân hàng sau khi hoàn thành 10 đơn hợp lệ trong vòng 90 ngày.

**Q: Thế nào là đơn hợp lệ?**
A: Đơn hoàn thành, có hình ảnh nghiệm thu đầy đủ, có đánh giá từ khách hàng, và không có khiếu nại nào.

**Q: Nếu không đủ 10 đơn trong 90 ngày thì sao?**
A: 100K tạm giữ sẽ bị thu hồi. Nhưng bạn vẫn giữ 200K tài khoản khả dụng và quyền lợi thợ bình thường.

**Q: Phí sàn 5% tính trên gì?**
A: Chỉ tính trên tiền công lắp đặt. Vật tư, phụ phí phát sinh bạn giữ 100%.

**Q: Tôi từ DSS Club qua có được gì khác không?**
A: Bạn được huy hiệu DSS Elite, khởi điểm 4.0 sao, ưu tiên hiển thị top 3 kết quả tìm kiếm cho đại lý. Đây là đặc quyền riêng cho thợ DSS Club.

---

## 8. Kế hoạch triển khai

### 8.1. Timeline

| Tuần | Nhiệm vụ | Phụ trách | Output |
|------|----------|-----------|--------|
| T1 | Thiết kế pop-up UI/UX | CBO + CTO | Mockup + API spec |
| T1 | Dev hệ thống tài khoản (khả dụng + tạm giữ) - **cần dev mới** | CTO (Dev) | Feature tài khoản hoàn thành |
| T1 | Soạn nội dung push noti + Zalo template | CBO (MKT) | Content approved |
| T1 | Thiết lập luồng xác minh CCCD thủ công | COO + CTO | SOP xác minh |
| T2 | Tích hợp pop-up vào DSS Club (cùng hệ sinh thái, không mất phí) | CTO (Dev) | Build test |
| T2 | Training đội CSKH FAQ | COO (QA & ĐT) | SOP + Quiz |
| T3 | Go pilot 10% user DSS Club (HCM + HN) | CBO + CTO | A/B test |
| T3 | Theo dõi funnel, fix drop-off | CBO + COO | Dashboard daily |
| T4 | Đánh giá KPI pilot, quyết định scale | BOD + CBO + COO | Báo cáo pilot |

### 8.2. Phân công RACI

| Nhiệm vụ | Responsible | Accountable | Consulted | Informed |
|----------|-------------|-------------|-----------|----------|
| Thiết kế cơ chế thưởng | COO | BOD | CBO, CTO | TCKT |
| Nội dung pop-up & MKT | CBO (MKT) | CBO | COO | BOD |
| Dev hệ thống tài khoản (mới) | CTO (Dev) | CTO | COO, CBO | BOD |
| Tích hợp DSS Club | CTO | CTO | DSS Club PM | CBO |
| Xác minh CCCD (thủ công) | COO (Điều phối) | COO | CTO | BOD |
| Vận hành & QA | COO (Điều phối + QA) | COO | CBO | BOD |
| Đối soát tài chính | TCKT | CFO | COO | BOD |

---

## 9. KPI

### 9.1. KPI chính (Pilot 4 tuần)

| KPI | Target | Đo lường | Tần suất |
|-----|--------|----------|----------|
| Số thợ đăng ký (HCM + HN) | 500 | App 247 DB | Daily |
| Tỷ lệ pop-up → đăng ký | >= 8% | Analytics | Daily |
| Tỷ lệ kích hoạt (đơn đầu tiên trong 7 ngày) | >= 40% | App 247 DB | Weekly |
| Tỷ lệ 10 đơn hợp lệ / 90 ngày | >= 60% | App 247 DB | Monthly |
| CSAT thợ mới | >= 4.0/5.0 | Khảo sát | Tuần 4 |
| CAC (Chi phí/thợ) | <= 300K | TCKT | Tuần 4 |

### 9.2. KPI phụ (theo dõi, không phải target cứng)

| KPI | Mục đích |
|-----|----------|
| Thời gian từ đăng ký → đơn đầu tiên | Đo tốc độ kích hoạt |
| Số đơn trung bình/thợ/tháng | Đo mức độ active |
| Tỷ lệ thợ dùng hết 200K rồi nghỉ | Đo độ trục lợi |
| Tỷ lệ thợ HCM vs HN | Đo phân bổ khu vực |

---

## 10. Rủi ro và chống trục lợi

### 10.1. Rủi ro chính

| Rủi ro | Mức độ | Giải pháp |
|--------|--------|-----------|
| **Đăng ký giả** - Tạo nhiều tài khoản lấy thưởng | CAO | CCCD verification thủ công: 1 CCCD = 1 tài khoản |
| **Cobra Effect** - Thợ tự tạo đơn giả để lấy 100K | CAO | Chỉ tính đơn hợp lệ: hoàn thành + ảnh nghiệm thu + đánh giá khách + 0 khiếu nại |
| **Cannibalization** - Thợ cũ đòi chuyển sang gói mới | TRUNG BÌNH | Giới hạn: chỉ thợ ĐĂNG KÝ MỚI từ DSS Club |
| **Rút tiền rồi bỏ** - Lấy 200K rồi không làm tiếp | TRUNG BÌNH | 200K chỉ để trừ phí sàn, không rút tiền mặt → Mất ít |
| **Budget vượt** - Nhiều thợ đăng ký hơn dự kiến | THẤP | Cap 500 thợ cho HCM + HN, ngân sách tạm giữ tối đa 50 triệu |

### 10.2. Cơ chế chống gian lận (Anti-fraud)

```mermaid
graph TD
    A["Đăng ký"] --> B{"CCCD đã tồn tại?"}
    B -- Có --> C["TỪ CHỐI - Thông báo trùng CCCD"]
    B -- Không --> D["Xác minh CCCD thủ công"]
    D --> E["Tạo tài khoản + Cấp thưởng + Huy hiệu DSS Elite"]
    E --> F["Thợ nhận đơn"]
    F --> G{"Đơn hợp lệ?<br/>Hoàn thành + Ảnh nghiệm thu<br/>+ Đánh giá khách + 0 khiếu nại"}
    G -- Không --> H["Đơn KHÔNG tính vào tiến trình"]
    G -- Có --> I["Tăng đếm +1"]
    I --> J{"Đạt 10 đơn?"}
    J -- Có --> K["MỞ KHÓA 100K → Rút về tài khoản ngân hàng"]
    J -- Không --> L{"Quá 90 ngày?"}
    L -- Có --> M["THU HỒI 100K tạm giữ"]
    L -- Không --> F
```

### 10.3. Red flags cần cảnh báo

| Dấu hiệu | Hành động |
|----------|-----------|
| Nhiều đơn từ 1 địa chỉ khách hàng | Review thủ công |
| Hoàn thành 10 đơn trong < 5 ngày | Tạm giữ tài khoản, QA kiểm tra |
| Đơn giá trị thấp bất thường (< 100K) | Không tính vào tiến trình |
| Cùng 1 số điện thoại khách cho nhiều đơn | Flag + review |
| Đơn không có ảnh nghiệm thu hoặc đánh giá khách | Không tính vào tiến trình |

---

## 11. Câu hỏi đã xác nhận

> Các câu hỏi dưới đây đã được xác nhận (ngày 2026-03-25).

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---------|---------|------------|
| 1 | DSS Club có đồng ý tích hợp pop-up không? Chi phí? | **Đồng ý, không mất phí.** DSS Club thuộc hệ sinh thái DSS, cùng hệ sinh thái với 247. | ✅ Xác nhận |
| 2 | Hệ thống tài khoản (khả dụng + tạm giữ) đã có sẵn hay cần dev mới? | **Cần dev mới.** Chưa có sẵn, cần CTO lên timeline phát triển. | ✅ Xác nhận |
| 3 | Luồng CCCD verification tự động hay thủ công? | **Thủ công.** Đội vận hành xác minh CCCD bằng tay. | ✅ Xác nhận |
| 4 | 200K có cho rút tiền mặt hay chỉ dùng trong app? | **Dùng để trừ phí sàn 5%.** Được tặng vào tháng thứ 4, sau khi hết miễn phí sàn 3 tháng đầu. | ✅ Xác nhận |
| 5 | QA xác nhận đơn - tiêu chí cụ thể? | **Đơn hoàn thành + Ảnh nghiệm thu đầy đủ + Đánh giá từ khách hàng + Không có khiếu nại.** | ✅ Xác nhận |
| 6 | 100K tạm giữ - cơ chế? | **Mở khóa và rút về tài khoản ngân hàng** sau khi hoàn thành 10 đơn hợp lệ. Ngân sách tối đa 50 triệu. | ✅ Xác nhận |
| 7 | Có giới hạn số thợ/khu vực không? | **Tối đa 500 thợ cho 2 khu vực HCM và HN.** | ✅ Xác nhận |
| 8 | Referral bonus (nếu có) - cơ chế? | **Chưa có.** Sẽ đánh giá sau pilot. | ✅ Xác nhận |

---

## Phụ lục: Nguyên lý tâm lý học đã áp dụng

| # | Nguyên lý | Mô tả | Áp dụng trong kịch bản |
|---|-----------|-------|----------------------|
| 1 | **Zero-Price Effect** | "Miễn phí" hấp dẫn gấp bội so với "giảm giá" | CTA "MIỄN PHÍ", miễn phí sàn 3 tháng |
| 2 | **Loss Aversion** | Mất mát đau hơn được lợi | "Còn X ngày", "100K sắp hết hạn" |
| 3 | **Endowment Effect** | Đã có rồi thì không muốn mất | 200K vào tài khoản → thợ cảm thấy đã "sở hữu" |
| 4 | **Goal-Gradient Effect** | Càng gần đích càng cố gắng | Thanh tiến trình 8/10 đơn |
| 5 | **Zeigarnik Effect** | Việc dở dang ám ảnh hơn việc xong | Thanh tiến trình dở dang trên app |
| 6 | **Anchoring** | Số đầu tiên neo nhận thức | "Tiết kiệm 750K" trước khi nói phí sàn |
| 7 | **Bandwagon Effect** | Nhiều người làm → đúng | "1,247 thợ đã tham gia" |
| 8 | **Scarcity** | Khan hiếm tăng giá trị cảm nhận | "Tuần này", giới hạn 500 thợ/đợt |
| 9 | **Commitment & Consistency** | Đã cam kết → muốn nhất quán | Chọn ngành nghề = micro-commitment |
| 10 | **Social Proof** | Tin người giống mình | Đánh giá từ thợ cùng ngành, huy hiệu DSS Elite |
| 11 | **Status-Quo Bias** | Thích giữ nguyên trạng | Xử lý phản đối "đã có đủ khách" |
| 12 | **Cobra Effect** | Khuyến khích sai → hành vi xấu | Anti-fraud: chỉ tính đơn hợp lệ (4 tiêu chí) |

---

> **Người soạn:** Tuyết Chinh (COO) + Claude AI
> **Review:** CBO, CTO, BOD
> **Trạng thái:** Đã xác nhận các câu hỏi - sẵn sàng chuyển sang triển khai.
> **Lưu ý:** Hệ thống tài khoản cần dev mới, luồng CCCD thủ công, chưa có referral bonus.
> **UX Demo:** [Promotion_UX_Demo.html](Promotion_UX_Demo.html)
