# Phân tích nhu cầu thuê xe đạp bằng kỹ thuật khai phá dữ liệu
## Bike Sharing Demand Analysis

> **Đồ án học phần Khai phá dữ liệu (Data Mining)**  
> Khung phân tích tích hợp EDA, phân lớp Decision Tree, phân cụm K-Means và khai phá luật kết hợp Apriori nhằm khám phá quy luật nhu cầu thuê xe theo thời gian và điều kiện thời tiết, từ đó đề xuất định hướng hỗ trợ tái cân bằng đội xe trong hệ thống chia sẻ xe đạp.

**Đơn vị đào tạo:** Khoa Toán ứng dụng, Trường Đại học Sài Gòn  
**Học phần:** Khai phá dữ liệu · **Lớp:** Khoa học dữ liệu – DDU1231  
**Giảng viên hướng dẫn:** TS. Đỗ Như Tài  
**Thời gian:** Tháng 12/2025

| Thành viên | MSSV | Vai trò |
|---|---:|---|
| Nguyễn Quốc Kỳ | 3123580020 | Nhóm trưởng |
| Nguyễn Hiếu Ngân | 3123580027 | Thành viên |
| Nguyễn Đức Quang | 3123580037 | Thành viên |

---

## Mục lục

1. [Tóm tắt dự án](#1-tóm-tắt-dự-án)
2. [Bối cảnh và bài toán nghiên cứu](#2-bối-cảnh-và-bài-toán-nghiên-cứu)
3. [Câu hỏi nghiên cứu và mục tiêu](#3-câu-hỏi-nghiên-cứu-và-mục-tiêu)
4. [Dữ liệu và từ điển biến](#4-dữ-liệu-và-từ-điển-biến)
5. [Tiền xử lý và kiểm soát rò rỉ dữ liệu](#5-tiền-xử-lý-và-kiểm-soát-rò-rỉ-dữ-liệu)
6. [Phương pháp luận](#6-phương-pháp-luận)
7. [Kết quả thực nghiệm](#7-kết-quả-thực-nghiệm)
8. [Diễn giải tổng hợp và hàm ý vận hành](#8-diễn-giải-tổng-hợp-và-hàm-ý-vận-hành)
9. [Giới hạn nghiên cứu](#9-giới-hạn-nghiên-cứu)
10. [Hướng phát triển](#10-hướng-phát-triển)
11. [Cài đặt và tái lập](#11-cài-đặt-và-tái-lập)
12. [Cấu trúc repository](#12-cấu-trúc-repository)
13. [Tài liệu tham khảo và nguồn dữ liệu](#13-tài-liệu-tham-khảo-và-nguồn-dữ-liệu)

---

## 1. Tóm tắt dự án

Hệ thống chia sẻ xe đạp công cộng (Bike Sharing System – BSS) phải đáp ứng nhu cầu sử dụng thay đổi theo giờ, ngày trong tuần, mùa và điều kiện thời tiết. Nhu cầu không đồng đều có thể dẫn đến mất cân đối cung – cầu: một số khu vực hoặc thời điểm thiếu xe, trong khi nơi khác tồn đọng xe.

Đồ án xây dựng một khung phân tích khai phá dữ liệu đa phương pháp trên bộ UCI Bike Sharing Dataset. Thay vì chỉ sử dụng một mô hình dự báo, nghiên cứu phối hợp bốn hướng tiếp cận có chức năng khác nhau:

- **EDA:** mô tả phân bố, chu kỳ thời gian, tương quan và khác biệt giữa các điều kiện.
- **Decision Tree:** phân lớp mức nhu cầu thuê xe và trích xuất các yếu tố có ích cho việc giải thích dự đoán.
- **K-Means:** khám phá các nhóm trạng thái nhu cầu dựa trên đặc trưng thời gian và thời tiết.
- **Apriori:** tìm các tổ hợp điều kiện thường xuất hiện cùng mức nhu cầu cao.

Kết quả chính được báo cáo gồm Accuracy 0,849 của Decision Tree; K-Means với (K=3) và Silhouette Score xấp xỉ 0,162; cùng các phát hiện EDA về hai khung giờ cao điểm và mối liên hệ giữa nhu cầu với nhiệt độ, độ ẩm. Các kết quả này cung cấp góc nhìn bổ trợ về hành vi thuê xe, nhưng không đồng nghĩa với việc đã xây dựng một hệ thống dự báo nhu cầu theo từng trạm hoặc một bộ điều phối xe đã được triển khai thực tế.

### Phạm vi và cách đọc kết quả

| Nội dung | Phạm vi |
|---|---|
| Đối tượng phân tích | Nhu cầu thuê xe theo giờ của toàn hệ thống trong bộ dữ liệu |
| Dữ liệu chính | `hour.csv`, 17.379 quan sát, 17 thuộc tính |
| Bài toán phân lớp | Phân loại `demand_level` thành Low, Medium, High |
| Bài toán phân cụm | Khám phá nhóm trạng thái nhu cầu không giám sát |
| Khai phá luật | Luật đồng xuất hiện giữa điều kiện thời gian/thời tiết và mức nhu cầu |
| Đầu ra hướng tới | Bằng chứng phân tích hỗ trợ lập kế hoạch vận hành |
| Không thuộc phạm vi | Chẩn đoán nhân quả, định vị thiếu/thừa xe theo trạm, triển khai điều phối thời gian thực |

---

## 2. Bối cảnh và bài toán nghiên cứu

Trong hệ thống Bike Sharing System, số lượt thuê xe chịu ảnh hưởng của nhiều yếu tố đồng thời. Thời gian trong ngày phản ánh nhịp sinh hoạt và di chuyển; ngày làm việc/cuối tuần phản ánh khác biệt hành vi; mùa và thời tiết có thể làm thay đổi mức độ thuận tiện khi sử dụng xe.

Một mô hình đơn lẻ khó cung cấp đầy đủ các góc nhìn cần thiết cho người quản lý. Ví dụ, mô hình phân lớp có thể dự đoán mức nhu cầu nhưng không nhất thiết cho thấy các nhóm trạng thái tự nhiên; phân cụm phát hiện nhóm dữ liệu nhưng không tạo ra quy tắc dự đoán có giám sát; luật kết hợp cho biết các điều kiện đồng xuất hiện nhưng không chứng minh quan hệ nguyên nhân.

Do đó, đề tài đặt trọng tâm vào **phân tích bổ trợ lẫn nhau** giữa các kỹ thuật khai phá dữ liệu, đồng thời giữ đúng ý nghĩa thống kê của từng phương pháp.

### 2.1. Bốn vấn đề phân tích

1. **Tính chu kỳ và biến động:** nhu cầu thay đổi thế nào theo giờ, ngày trong tuần, mùa và thời tiết?
2. **Khả năng phân lớp:** các đặc trưng đầu vào có giúp phân biệt các mức nhu cầu hay không?
3. **Cấu trúc nhóm:** dữ liệu có hình thành các nhóm trạng thái thuê xe tự nhiên hay không?
4. **Quy luật đồng xuất hiện:** những tổ hợp thời gian và thời tiết nào thường đi kèm nhu cầu cao?

### 2.2. Giá trị ứng dụng kỳ vọng

Các phát hiện có thể hỗ trợ:
- Nhận diện khung giờ có nguy cơ nhu cầu tăng cao.
- Phân biệt các bối cảnh nhu cầu thấp, trung bình và cao.
- Xây dựng quy tắc tham khảo để chuẩn bị nguồn xe trước giờ cao điểm.
- Hỗ trợ điều chỉnh kế hoạch vận hành theo thời gian và điều kiện thời tiết.

Đây là các hàm ý vận hành rút ra từ dữ liệu tổng hợp; dữ liệu hiện tại không có định danh và tọa độ từng trạm nên chưa thể xác định chính xác nơi cần chuyển xe.

---

## 3. Câu hỏi nghiên cứu và mục tiêu

Đề tài tổ chức thành ba câu hỏi nghiên cứu chính:

| Mã | Câu hỏi nghiên cứu | Phương pháp cung cấp bằng chứng |
|---|---|---|
| RQ1 | Nhu cầu thuê xe biến động như thế nào theo thời gian và thời tiết? | EDA, thống kê mô tả, tương quan, ANOVA |
| RQ2 | Các đặc trưng đầu vào có thể phân biệt ba mức nhu cầu đến đâu và yếu tố nào đóng góp nhiều vào mô hình? | Decision Tree, Accuracy, Feature Importance |
| RQ3 | Có thể nhận diện các nhóm trạng thái nhu cầu và các tổ hợp điều kiện thường đi kèm nhu cầu cao hay không? | K-Means, Silhouette, Apriori |

### Mục tiêu cụ thể

- Khám phá cấu trúc và chất lượng dữ liệu thuê xe theo giờ.
- Phân tích chu kỳ nhu cầu và mối liên hệ thống kê với thời tiết.
- Xây dựng mô hình Decision Tree có khả năng giải thích.
- Sử dụng K-Means để khám phá cấu trúc nhóm trong dữ liệu.
- Sử dụng Apriori để khai phá các luật kết hợp có ý nghĩa phân tích.
- Tổng hợp kết quả thành các khuyến nghị vận hành có giới hạn và điều kiện áp dụng rõ ràng.

---

## 4. Dữ liệu và từ điển biến

### 4.1. Nguồn dữ liệu

Nghiên cứu sử dụng **UCI Bike Sharing Dataset**, được thu thập từ hệ thống Capital Bikeshare tại Washington, D.C. trong giai đoạn 2011–2012.

Nguồn chính thức: [UCI Machine Learning Repository – Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset).

Tập dữ liệu phân tích chính là `hour.csv`:

| Đặc điểm | Giá trị được báo cáo |
|---|---:|
| Số quan sát | 17.379 |
| Số thuộc tính | 17 |
| Đơn vị quan sát | Một giờ |
| Giá trị thiếu ở các biến chính | Không có |

### 4.2. Các nhóm biến

| Nhóm | Biến tiêu biểu | Ý nghĩa |
|---|---|---|
| Định danh/thời gian | `instant`, `dteday`, `season`, `yr`, `mnth`, `hr`, `weekday) | Thứ tự và bối cảnh thời gian |
| Lịch làm việc | `holiday`, `workingday) | Ngày nghỉ và ngày làm việc |
| Thời tiết | `weathersit`, `temp`, `atemp`, `hum`, `windspeed) | Điều kiện khí tượng |
| Thành phần người thuê | `casual`, `registered` | Lượt thuê không đăng ký và đã đăng ký |
| Mục tiêu tổng | `cnt` | Tổng số lượt thuê xe |

**Lưu ý:** `cnt = casual + registered`. Vì vậy, hai biến thành phần này không được đưa vào làm đặc trưng đầu vào khi dự đoán `cnt), do sẽ gây rò rỉ thông tin mục tiêu.

### 4.3. Phân bố biến mục tiêu

Biến `cnt` có phân bố lệch phải. Các thống kê được báo cáo:

| Thống kê | Giá trị |
|---|---:|
| Mean | ≈ 189,46 |
| Standard deviation | ≈ 181,39 |
| Median | 142 |
| Minimum | 1 |
| Maximum | 977 |

Các giá trị cực đại được giữ lại vì có thể đại diện cho giờ cao điểm thực tế, không tự động xem là lỗi dữ liệu chỉ vì chúng nằm xa trung tâm phân bố.

---

## 5. Tiền xử lý và kiểm soát rò rỉ dữ liệu

Tiền xử lý được thiết kế nhằm bảo đảm các đặc trưng đầu vào phản ánh thông tin có thể sử dụng hợp lệ, tránh đưa trực tiếp hoặc gián tiếp kết quả cần dự đoán vào mô hình.

### 5.1. Loại bỏ biến không phù hợp

| Biến | Quyết định | Lý do |
|---|---|---|
| `instant` | Loại khỏi đặc trưng | Chỉ số định danh/thứ tự bản ghi |
| `dteday` | Loại khỏi đặc trưng | Thông tin ngày đã được biểu diễn qua các biến thời gian khác |
| `casual` | Loại khỏi đặc trưng dự đoán `cnt` | Là thành phần trực tiếp của biến mục tiêu |
| `registered` | Loại khỏi đặc trưng dự đoán `cnt` | Là thành phần trực tiếp của biến mục tiêu |

### 5.2. Tạo nhãn phân lớp

Biến mục tiêu số `cnt` được chuyển thành biến phân loại `demand_level` gồm ba mức:

- `Low`: nhu cầu thấp.
- `Medium`: nhu cầu trung bình.
- `High`: nhu cầu cao.

Việc rời rạc hóa sử dụng phân vị theo thiết kế phân tích được mô tả. Ngưỡng phân vị cụ thể cần được đọc từ mã nguồn/notebook thực thi để tái lập chính xác; README không tự đặt thêm ngưỡng chưa được xác nhận.

### 5.3. Chuẩn hóa và mã hóa

- Sử dụng `StandardScaler` cho các đặc trưng số trong quy trình K-Means.
- Các biến phân loại được mã hóa One-Hot khi cần.
- Với đánh giá mô hình, các bước học tham số tiền xử lý cần được fit trên tập huấn luyện rồi áp dụng lên tập kiểm tra, tránh rò rỉ thông tin từ tập kiểm tra.

### 5.4. Chia tập dữ liệu

Decision Tree sử dụng tỷ lệ 80% train và 20% test, có phân tầng (`stratified`) theo nhãn lớp. Việc phân tầng giúp duy trì tỷ lệ các lớp giữa hai tập.

Để tái lập chính xác, cần ghi nhận thêm random seed và bảo đảm mọi bước lựa chọn ngưỡng/biến đổi dựa trên tập huấn luyện, không dựa trên tập kiểm tra.

---

## 6. Phương pháp luận

Khung thực nghiệm gồm bốn giai đoạn. Mỗi phương pháp trả lời một loại câu hỏi khác nhau; không nên xem các đầu ra là các thước đo có thể thay thế cho nhau.

### 6.1. Giai đoạn 1 – Phân tích dữ liệu thăm dò (EDA)

**Mục đích:** hiểu cấu trúc dữ liệu, phân bố nhu cầu, chu kỳ theo thời gian và mối liên hệ giữa các biến khí tượng với số lượt thuê.

Các kỹ thuật được sử dụng:
- Thống kê mô tả.
- Boxplot và biểu đồ phân tán.
- Phân tích tương quan Pearson.
- Kiểm định ANOVA.
- So sánh nhu cầu theo `hr`, `weekday`, `season` và `weathersit`.

**Vai trò:** EDA tạo cơ sở diễn giải và định hướng phân tích cho các mô hình tiếp theo. Tương quan và ANOVA phản ánh bằng chứng thống kê trong dữ liệu, không tự chứng minh quan hệ nhân quả.

### 6.2. Giai đoạn 2 – Phân lớp bằng Decision Tree

**Thuật toán:** Decision Tree theo tiêu chí CART/Gini.

| Thiết lập | Giá trị |
|---|---:|
| Train/test | 80% / 20% |
| Chia phân tầng | Có |
| Criterion | `gini` |
| `max_depth` | 8 |
| `min_samples_split` | 50 |
| `min_samples_leaf` | 25 |
| Nhãn dự đoán | Low / Medium / High |

**Đầu ra phân tích:**
- Nhãn mức nhu cầu dự đoán.
- Accuracy trên tập kiểm tra.
- Ma trận nhầm lẫn (nếu được xuất trong notebook).
- Feature Importance.
- Cấu trúc cây để diễn giải các nhánh quyết định.

Decision Tree được lựa chọn vì có cấu trúc trực quan và dễ trình bày. Tuy nhiên, Feature Importance của cây là mức đóng góp theo cơ chế của mô hình, không phải bằng chứng về tác động nhân quả của biến.

### 6.3. Giai đoạn 3 – Phân cụm bằng K-Means

**Mục đích:** khám phá các nhóm quan sát có đặc trưng tương đồng mà không cần nhãn lớp có sẵn.

Quy trình:
1. Chọn các đặc trưng phù hợp cho phân cụm.
2. Chuẩn hóa dữ liệu bằng `StandardScaler`.
3. Khảo sát số cụm (K) trong khoảng 1–9 bằng Elbow Method.
4. Đối chiếu chất lượng phân cụm bằng Silhouette Score.
5. Diễn giải các cụm theo thời gian, thời tiết và mức nhu cầu.

K-Means tối ưu hóa cấu trúc cụm dựa trên khoảng cách trong không gian đặc trưng. Vì vậy, kết quả phụ thuộc vào lựa chọn biến, thang đo và số cụm. Silhouette thấp không nhất thiết làm kết quả vô nghĩa, nhưng cho thấy các cụm có thể chồng lấn và ranh giới phân tách chưa rõ.

### 6.4. Giai đoạn 4 – Khai phá luật kết hợp bằng Apriori

**Thư viện:** `mlxtend`.

Mỗi quan sát theo giờ được chuyển thành một giao dịch gồm các thuộc tính đã rời rạc hóa, chẳng hạn:
- Nhóm giờ trong ngày.
- Nhóm nhiệt độ.
- Nhóm điều kiện thời tiết.
- Mức nhu cầu.

Apriori tìm các tập mục phổ biến và sinh luật kết hợp. Các tiêu chí được sử dụng:

| Chỉ số | Ý nghĩa |
|---|---|
| Support | Tỷ lệ giao dịch chứa đồng thời các mục trong luật |
| Confidence | Tỷ lệ giao dịch có vế phải trong số giao dịch chứa vế trái |
| Lift | Mức độ xuất hiện của vế phải khi có vế trái so với tần suất nền |

Nghiên cứu lọc luật theo `min_support`, `min_confidence` và `lift >= 1`, đồng thời chú ý các luật có vế phải là `Demand_High`.

**Cách diễn giải:** luật `{Hour_Evening, Temp_High, Weather_Clear} => {Demand_High}` là ví dụ minh họa dạng luật được quan tâm. Đây không phải khẳng định rằng ba điều kiện này gây ra nhu cầu cao. Muốn đánh giá khả năng áp dụng cần xem đồng thời support, confidence, lift, số giao dịch hỗ trợ và tính ổn định trên dữ liệu khác.

---

## 7. Kết quả thực nghiệm

Các số liệu dưới đây là kết quả được cung cấp trong báo cáo đồ án. README không bổ sung số liệu chưa được xác nhận từ kết quả chạy.

### 7.1. Kết quả EDA

**Chu kỳ theo giờ.** Nhu cầu thấp, gần bằng 0 trong khoảng 0h–5h; xuất hiện hai đỉnh cao điểm chính:
- 6h–9h: gắn với hoạt động đi làm/đi học.
- 17h–19h: gắn với hoạt động sau giờ làm và giải trí.

Trong khoảng 10h–16h, nhu cầu ở mức trung bình đến cao và có thể thay đổi theo thời tiết cũng như ngày trong tuần.

**Liên hệ với thời tiết.**

| Biến | Tương quan Pearson với `cnt` được báo cáo | Diễn giải |
|---|---:|---|
| `temp` | ≈ +0,39 | Tương quan dương mức trung bình |
| `atemp` | ≈ +0,40 | Tương quan dương mức trung bình |
| `hum` | ≈ −0,32 | Tương quan âm |
| `windspeed` | ≈ +0,09 | Tương quan tuyến tính thấp |

Tương quan giữa `temp` và `atemp` xấp xỉ (r=0,99), cho thấy hai biến mang thông tin rất gần nhau. Cần lưu ý khả năng đa cộng tuyến khi diễn giải mô hình.

### 7.2. Kết quả Decision Tree

<|>

| Chỉ số | Kết quả |
|---|---:|
| Accuracy | **0,849 (84,9%)** |

Mô hình phân loại tốt hơn ở hai lớp cực trị Low và High; nhầm lẫn chủ yếu xảy ra giữa các lớp liền kề, đặc biệt quanh ranh giới Medium.

Theo Feature Importance được báo cáo, `hr` là đặc trưng quan trọng nhất, tiếp theo là `temp`, `workingday`, `yr` và `season`.

**Diễn giải:** cấu trúc thời gian trong ngày là tín hiệu nổi bật để phân biệt mức nhu cầu. Accuracy tổng thể không cho biết đầy đủ chất lượng từng lớp; khi đánh giá mở rộng nên báo cáo thêm precision, recall, F1-score theo lớp và ma trận nhầm lẫn.

### 7.3. Kết quả K-Means

| Chỉ số | Kết quả |
|---|---:|
| Số cụm được chọn | **K = 3** |
| Silhouette Score | **≈ 0,162** |

Ba cụm được diễn giải theo các trạng thái:
1. **Nhu cầu thấp:** chủ yếu ở đêm và sáng sớm.
2. **Nhu cầu trung bình:** các thời điểm ban ngày tương đối ổn định.
3. **Nhu cầu cao:** tập trung ở các khung giờ cao điểm, đặc biệt trong ngày làm việc.

Silhouette khoảng 0,162 cho thấy mức phân tách còn hạn chế và các cụm có sự chồng lấn. Vì vậy, kết quả nên được xem là phân nhóm khám phá, không phải ba kiểu hành vi tách biệt tuyệt đối.

### 7.4. Kết quả Apriori

Apriori được dùng để tìm các luật kết hợp giữa thời gian, thời tiết và mức nhu cầu. Các luật có Lift lớn hơn 1 biểu thị vế phải xuất hiện thường xuyên hơn trong các giao dịch thỏa vế trái so với tần suất nền.

Một dạng luật được quan tâm là:

`{Hour_Evening, Temp_High, Weather_Clear} => {Demand_High}`

Kết quả định tính được báo cáo cho thấy các luật có Lift cao thường kết hợp nhiều điều kiện, thay vì chỉ dựa trên một yếu tố đơn lẻ.

**Giới hạn báo cáo số liệu:** tài liệu mô tả hiện có chưa cung cấp bảng đầy đủ các luật cùng Support, Confidence, Lift và số giao dịch hỗ trợ. Do đó README không tự gán giá trị số cho từng luật. Khi công bố kết quả cuối cùng, nên bổ sung bảng top-k luật được sắp xếp theo tiêu chí đã nêu, kèm ngưỡng lọc thực tế.

### 7.5. Bảng tổng hợp kết quả

| Phương pháp | Kết quả chính | Ý nghĩa | Lưu ý |
|---|---|---|---|
| EDA | Hai đỉnh 6h–9h và 17h–19h; nhiệt độ tương quan dương, độ ẩm tương quan âm | Nhận diện chu kỳ và yếu tố liên hệ | Không suy luận nhân quả |
| Decision Tree | Accuracy = 0,849 | Phân lớp mức nhu cầu; `hr` quan trọng nhất theo mô hình | Cần thêm chỉ số theo lớp để đánh giá đầy đủ |
| K-Means | K = 3; Silhouette ≈ 0,162 | Khám phá ba trạng thái nhu cầu | Cụm chồng lấn, mức phân tách thấp |
| Apriori | Khai phá luật có Lift ≥ 1, tập trung Demand_High | Phát hiện tổ hợp điều kiện đồng xuất hiện | Cần công bố Support/Confidence/Lift cụ thể |

---

## 8. Diễn giải tổng hợp và hàm ý vận hành

Bốn phương pháp tạo thành một chuỗi phân tích có tính bổ trợ:

- **EDA** cho biết nhu cầu biến động ở đâu trong chu kỳ thời gian và liên hệ thế nào với điều kiện thời tiết.
- **Decision Tree** chuyển các đặc trưng thành quy tắc phân lớp có thể đọc và giải thích.
- **K-Means** cung cấp góc nhìn không giám sát về các trạng thái tương đồng.
- **Apriori** chỉ ra các tổ hợp điều kiện thường xuất hiện cùng nhu cầu cao.

### 8.1. Hàm ý tái cân bằng chủ động (proactive rebalancing)

Có thể dùng các khung giờ cao điểm và điều kiện thường đi kèm nhu cầu cao làm tín hiệu lập kế hoạch trước:
- Chuẩn bị năng lực phục vụ trước các khung 6h–9h và 17h–19h.
- Theo dõi các ngày làm việc và điều kiện thời tiết thuận lợi.
- Dùng kết quả phân lớp/luật kết hợp như tín hiệu tham khảo, không phải lệnh điều phối tự động.

### 8.2. Hàm ý tái cân bằng phản ứng (reactive rebalancing)

Khi có dữ liệu vận hành cập nhật, có thể đối chiếu mức nhu cầu quan sát với trạng thái dự kiến để phát hiện thời điểm bất thường. Tuy nhiên, dữ liệu `hour.csv` hiện tại chỉ phản ánh tổng lượt thuê theo giờ, không có vị trí trạm và lượng xe tồn tại từng trạm. Vì thế, đề tài chưa thể xác định tuyến vận chuyển xe hoặc phân bổ số xe cụ thể giữa các trạm.

### 8.3. Không diễn giải quá mức

- Feature Importance không chứng minh tác động nhân quả.
- Correlation không đồng nghĩa causation.
- Association rules mô tả đồng xuất hiện, không phải quy luật nguyên nhân.
- K-Means tạo nhóm theo khoảng cách trong không gian đặc trưng, không khẳng định tồn tại các loại người dùng cố định.
- Accuracy 84,9% không thay thế việc xem xét lỗi theo từng lớp và chi phí của từng loại dự đoán sai.

---

## 9. Giới hạn nghiên cứu

1. **Thiếu chiều không gian:** `hour.csv` cung cấp tổng nhu cầu theo giờ, không có tọa độ hoặc lượng xe tồn tại tại từng trạm. Do đó không thể trực tiếp đánh giá mất cân đối cung – cầu giữa các trạm.
2. **Phạm vi dữ liệu:** dữ liệu Capital Bikeshare thuộc Washington, D.C. giai đoạn 2011–2012; kết quả không mặc nhiên khái quát cho các thành phố, hệ thống hoặc giai đoạn khác.
3. **Mô hình nền tảng:** Decision Tree đơn lẻ, K-Means và Apriori có ưu điểm dễ diễn giải nhưng chưa đại diện cho toàn bộ các phương pháp hiện đại.
4. **Phân cụm chồng lấn:** Silhouette xấp xỉ 0,162 cho thấy cấu trúc cụm chưa phân tách rõ.
5. **Giới hạn đánh giá phân lớp:** Accuracy tổng thể chưa thể hiện đầy đủ chất lượng dự đoán từng lớp.
6. **Giới hạn luật kết hợp:** cần báo cáo đầy đủ Support, Confidence, Lift, số giao dịch và độ ổn định của luật.
7. **Không có suy luận nhân quả:** các kết quả chỉ phản ánh cấu trúc và mối liên hệ quan sát được trong dữ liệu.

---

## 10. Hướng phát triển

### 10.1. Mở rộng dữ liệu không gian – thời gian

- Thu thập dữ liệu ở cấp trạm: số xe sẵn có, số bến trống, lượt nhận/trả.
- Xây dựng ma trận nhu cầu theo trạm và thời gian.
- Phân tích luồng đi – đến để xác định khu vực có nguy cơ thiếu hoặc thừa xe.

### 10.2. Mở rộng mô hình dự báo

So sánh Decision Tree với các phương pháp tổ hợp và mô hình chuỗi thời gian:
- Random Forest.
- Gradient Boosting, XGBoost hoặc LightGBM.
- LSTM hoặc Transformer khi có đủ dữ liệu chuỗi và thiết kế đánh giá phù hợp.

Các mô hình mới cần được so sánh trên cùng cách chia dữ liệu và cùng bộ chỉ số để bảo đảm công bằng.

### 10.3. Cải thiện đánh giá

- Báo cáo precision, recall, F1-score theo từng lớp và macro-F1.
- Dùng cross-validation hoặc đánh giá theo thời gian khi mục tiêu là dự báo tương lai.
- Kiểm tra độ nhạy của K-Means theo số cụm, biến đầu vào và seed.
- Đánh giá độ ổn định của luật Apriori trên các giai đoạn dữ liệu khác nhau.
- Công bố random seed, ngưỡng rời rạc hóa, `min_support`, `min_confidence` và toàn bộ cấu hình chạy.

### 10.4. Hướng tới tối ưu điều phối

Khi có dữ liệu theo trạm, có thể kết hợp dự báo nhu cầu với bài toán tối ưu vận chuyển/tái phân bổ xe, có xét đến khoảng cách, chi phí, sức chứa và giới hạn nhân lực. Đây là hướng phát triển tiếp theo, chưa phải chức năng đã được kiểm chứng trong đồ án hiện tại.

---

## 11. Cài đặt và tái lập

### 11.1. Yêu cầu môi trường

- Python 3.8 trở lên.
- Jupyter Notebook.
- Các thư viện phân tích dữ liệu và học máy: pandas, NumPy, SciPy, Matplotlib, Seaborn, scikit-learn, mlxtend.

### 11.2. Cài đặt thư viện

Tạo môi trường ảo (khuyến nghị):

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows
# .venv\Scripts\activate

python -m pip install --upgrade pip
pip install pandas numpy scipy matplotlib seaborn scikit-learn mlxtend jupyter
```

### 11.3. Chuẩn bị dữ liệu

Tải UCI Bike Sharing Dataset từ nguồn chính thức:

https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset

Giải nén và đặt `hour.csv` tại vị trí mà notebook trong repository yêu cầu. Cần đối chiếu đường dẫn dữ liệu trong notebook trước khi chạy; README không giả định một cấu trúc thư mục dữ liệu chưa được xác nhận.

### 11.4. Khởi chạy notebook

Từ thư mục repository:

```bash
jupyter notebook
```

Mở notebook tương ứng và chạy lần lượt các cell từ đầu đến cuối. Nếu repository có nhiều notebook cho từng giai đoạn, nên thực hiện theo thứ tự:
1. Nạp dữ liệu và kiểm tra chất lượng.
2. EDA và trực quan hóa.
3. Tiền xử lý, tạo nhãn và chia tập.
4. Decision Tree.
5. K-Means.
6. Apriori.
7. Tổng hợp bảng và biểu đồ kết quả.

**Lưu ý tái lập:** tên notebook, đường dẫn dữ liệu, thứ tự thực thi, random seed và tham số Apriori phải được xác nhận trực tiếp trong mã nguồn của repository. Các lệnh trên là hướng dẫn môi trường tổng quát; không phải bằng chứng rằng mọi notebook đã được chạy lại trong môi trường sạch.

---

## 12. Cấu trúc repository

Repository GitHub là nơi lưu trữ mã nguồn, notebook và tài liệu của đồ án:

[QuocKy306/Nh-m-KPDL-](https://github.com/QuocKy306/Nh-m-KPDL-)

Các thành phần nên được tổ chức theo chức năng:

| Thành phần | Nội dung |
|---|---|
| Notebook EDA | Thống kê mô tả, trực quan hóa và phân tích tương quan |
| Notebook Decision Tree | Tiền xử lý, huấn luyện, đánh giá và diễn giải cây |
| Notebook K-Means | Chuẩn hóa, Elbow, Silhouette và phân tích cụm |
| Notebook Apriori | Rời rạc hóa, sinh tập mục phổ biến và luật kết hợp |
| Data | Dữ liệu đầu vào hoặc hướng dẫn tải dữ liệu |
| Results/Figures | Biểu đồ, bảng kết quả được sinh từ notebook |
| README.md | Mô tả khoa học, hướng dẫn và giới hạn dự án |

Bảng trên là cấu trúc chức năng khuyến nghị để người đọc định hướng; tên thư mục và tệp thực tế cần đối chiếu với cây thư mục đang có trên nhánh mặc định của repository.

---

## 13. Tài liệu tham khảo và nguồn dữ liệu

1. **UCI Machine Learning Repository.** *Bike Sharing Dataset.*  
   https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset
2. **Capital Bikeshare.** Hệ thống chia sẻ xe đạp công cộng tại Washington, D.C.  
   https://capitalbikeshare.com/
3. **scikit-learn documentation.** Decision Trees, preprocessing, clustering và model evaluation.  
   https://scikit-learn.org/stable/
4. **mlxtend documentation.** Frequent Patterns và Association Rules.  
   https://rasbt.github.io/mlxtend/

---

## Ghi chú về tính minh bạch khoa học

README này trình bày các kết quả định lượng theo thông tin báo cáo của nhóm. Các giá trị Accuracy, Silhouette và tương quan được giữ nguyên như đã cung cấp; không được xem là kết quả đã được kiểm toán độc lập trong lần cập nhật tài liệu này.

Để nâng mức độ tái lập và khả năng kiểm chứng, phiên bản hoàn thiện của repository nên đính kèm:
- Notebook chạy từ đầu đến cuối và dữ liệu/đường dẫn tải dữ liệu.
- Bảng kết quả phân lớp theo từng lớp cùng ma trận nhầm lẫn.
- Biểu đồ Elbow và Silhouette theo từng giá trị (K).
- Bảng luật Apriori đầy đủ Support, Confidence, Lift và số giao dịch hỗ trợ.
- Random seed, phiên bản thư viện và cấu hình thực nghiệm.

**Nguyên tắc báo cáo:** phân biệt kết quả đã chạy, diễn giải từ kết quả, đề xuất ứng dụng và hướng phát triển; không trình bày đề xuất như một chức năng đã triển khai hoặc một kết luận nhân quả.
