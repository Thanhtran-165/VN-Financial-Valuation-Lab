## VN Financial Valuation Lab là gì?

**VN Financial Valuation Lab** là một chỉ báo TradingView được xây dựng để quan sát dữ liệu tài chính doanh nghiệp theo tinh thần:

> **What I see, not What I think.**

Chỉ báo không đưa ra tín hiệu mua/bán, không chấm điểm cổ phiếu, không kết luận cổ phiếu “tốt” hay “xấu”.

Mục tiêu của chỉ báo là giúp người dùng nhìn thấy rõ hơn:

```text
Một cổ phiếu đang có P/E, P/B, EPS và các chỉ tiêu tài chính khác ở mức nào so với chính lịch sử của nó.
```

---

## Ý tưởng cốt lõi

Thông thường, nhà đầu tư nhìn P/E hoặc P/B như một con số tĩnh:

```text
P/E = 12
P/B = 1.5
EPS = 3,000
```

Nhưng các con số này chỉ thực sự có ý nghĩa hơn khi được đặt trong bối cảnh lịch sử:

```text
P/E hiện tại đang cao hơn hay thấp hơn trung bình lịch sử?
P/B hiện tại đang lệch bao nhiêu so với vùng quen thuộc?
EPS hiện tại đang cao hơn hay thấp hơn trung bình nhiều năm?
```

VN Financial Valuation Lab được thiết kế để trả lời các câu hỏi đó một cách trực quan.

---

## Triết lý thiết kế: What I See

Chỉ báo này không cố gắng “nghĩ thay” người dùng.

Nó chỉ hiển thị:

```text
Giá trị hiện tại
Trung bình lịch sử
Mức lệch so với trung bình
Mô tả trực tiếp: cao hơn TB / thấp hơn TB / gần TB
```

Vì vậy, khi chỉ báo ghi:

```text
P/E cao hơn trung bình lịch sử
```

điều đó **không có nghĩa là cổ phiếu xấu**.

Khi chỉ báo ghi:

```text
P/B thấp hơn trung bình lịch sử
```

điều đó **không có nghĩa là cổ phiếu đáng mua**.

Nó chỉ đơn giản mô tả điều đang thấy từ dữ liệu.

---

## Ba panel chính

### Panel 1 — Quan sát một cổ phiếu

Panel này tập trung vào cổ phiếu đang mở trên chart.

Các chỉ tiêu chính:

```text
EPS TTM
BVPS
P/E
P/B
```

Mỗi chỉ tiêu được hiển thị cùng:

```text
Giá trị hiện tại
Mức lệch so với trung bình lịch sử
Mô tả trạng thái
```

Ví dụ:

```text
P/E lệch TB: -8%
P/B lệch TB: +12%
EPS lệch TB: +15%
```

Điều này giúp người dùng biết cổ phiếu đang ở đâu so với chính lịch sử định giá và lợi nhuận của nó.

---

### Panel 2 — So sánh hai cổ phiếu

Panel này cho phép so sánh cổ phiếu đang mở trên chart với một cổ phiếu khác.

Cấu trúc:

```text
A = cổ phiếu đang mở trên chart
B = cổ phiếu được chọn để so sánh
```

Các tiêu chí so sánh gồm:

```text
EPS TTM
BVPS
P/E
P/B
EPS lệch trung bình
P/E lệch trung bình
P/B lệch trung bình
```

Phần mô tả chỉ ghi nhận dữ liệu trực tiếp, ví dụ:

```text
A EPS cao hơn
B P/E thấp hơn
A P/B lệch TB thấp hơn
```

Không có kết luận rằng A hay B là cổ phiếu tốt hơn.

---

### Panel 3 — Tùy chọn chỉ tiêu tài chính

Panel này cho phép người dùng tự chọn các chỉ tiêu tài chính muốn quan sát.

Một số chỉ tiêu hỗ trợ:

```text
ROE
ROA
ROIC
Gross Margin
Operating Margin
Net Margin
Revenue TTM
Net Income TTM
EBITDA TTM
Free Cash Flow TTM
Debt/Equity
Debt/Asset
Net Debt/EBITDA
Current Ratio
Quick Ratio
Revenue Growth YoY
EPS Growth YoY
```

Mỗi chỉ tiêu được trình bày theo cùng một chuẩn:

```text
Giá trị hiện tại
Mức lệch so với trung bình lịch sử
Mô tả: cao hơn TB / thấp hơn TB / gần TB
```

Panel này giúp người dùng tự xây góc nhìn riêng, thay vì bị ép theo một mô hình đánh giá cố định.

---

## Cách đọc chỉ báo

Logic đọc rất đơn giản:

```text
Lệch TB > 0  = cao hơn trung bình lịch sử
Lệch TB < 0  = thấp hơn trung bình lịch sử
Lệch TB gần 0 = gần trung bình lịch sử
```

Ngưỡng mặc định:

```text
+15% = cao hơn trung bình rõ rệt
-15% = thấp hơn trung bình rõ rệt
```

Người dùng có thể tự điều chỉnh ngưỡng này trong phần cài đặt.

---

## Điều quan trọng cần hiểu

Không phải chỉ tiêu nào “cao hơn trung bình” cũng là tốt.

Ví dụ:

```text
ROE cao hơn trung bình → chỉ là ROE cao hơn lịch sử.
Debt/Equity cao hơn trung bình → chỉ là nợ/vốn chủ cao hơn lịch sử.
P/E cao hơn trung bình → chỉ là P/E cao hơn lịch sử.
Revenue cao hơn trung bình → chỉ là doanh thu cao hơn lịch sử.
```

Chỉ báo giữ nguyên vai trò mô tả dữ liệu, còn việc đánh giá ý nghĩa đầu tư thuộc về người dùng.

---

## Dữ liệu sử dụng

VN Financial Valuation Lab sử dụng dữ liệu tài chính do TradingView cung cấp qua Pine Script:

```text
request.financial()
request.security()
```

Một số dữ liệu có thể phụ thuộc vào từng cổ phiếu, từng thị trường và mức độ hỗ trợ dữ liệu của TradingView.

Nếu chỉ tiêu hiển thị:

```text
N/A
```

thì có thể TradingView chưa có dữ liệu hoặc chưa hỗ trợ chỉ tiêu đó cho mã đang xem.

---

## Phạm vi sử dụng

Chỉ báo phù hợp cho:

```text
Quan sát định giá tương đối
Theo dõi P/E, P/B, EPS, BVPS
So sánh hai cổ phiếu cùng ngành
Theo dõi ROE, margin, nợ, dòng tiền
Kiểm tra một cổ phiếu đang cao/thấp hơn lịch sử ở tiêu chí nào
```

Chỉ báo không nhằm thay thế phân tích doanh nghiệp đầy đủ, báo cáo tài chính chi tiết, hay dữ liệu chuyên nghiệp như Bloomberg, FiinPro, Refinitiv, WiChart.

---

## Một câu mô tả ngắn

**VN Financial Valuation Lab** là chỉ báo TradingView giúp quan sát P/E, P/B, EPS và các chỉ tiêu tài chính doanh nghiệp theo cách trực quan, so sánh với trung bình lịch sử, nhưng không áp đặt kết luận đầu tư.
