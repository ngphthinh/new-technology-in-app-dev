# 03. Big Data
**New Technology in Application Development – Bản song ngữ + giải thích**

> Quy ước: **EN** = nội dung gốc · **VI** = bản dịch · **💡** = giải thích thêm.

## Mục lục
1. Big Data là gì, ai tạo ra, loại dữ liệu
2. Đặc trưng 3V → 6V → các V khác
3. CSDL quan hệ và vì sao không đủ cho Big Data
4. Hadoop
5. NoSQL
6. Data warehouse & Data mining
7. Data streams

---

# PHẦN 1. BIG DATA – KHÁI NIỆM

## 1.1 Big Data everywhere – Big Data ở khắp nơi
**EN** – Lots of data is being collected and warehoused: web data and e-commerce; purchases at department/grocery stores; bank/credit card transactions; social networks.
**VI** – Lượng dữ liệu khổng lồ đang được thu thập và lưu kho: dữ liệu web và thương mại điện tử; giao dịch mua tại cửa hàng/siêu thị; giao dịch ngân hàng/thẻ tín dụng; mạng xã hội.

## 1.2 Who is generating Big Data? – Ai tạo ra Big Data?
**EN** – Social; User Tracking & Engagement; Homeland Security; eCommerce; Financial Services; Real Time Search.
**VI** – Mạng xã hội; theo dõi và tương tác người dùng (doanh số, hỗ trợ khách hàng, phân khúc khách hàng, mức dùng tính năng); an ninh quốc gia; thương mại điện tử; dịch vụ tài chính; tìm kiếm thời gian thực (Google…).

## 1.3 Type of data – Các loại dữ liệu
| EN | VI | 💡 |
|---|---|---|
| Relational data (tables/transaction/legacy) | Dữ liệu quan hệ (bảng, giao dịch, hệ thống cũ) | Dữ liệu có cấu trúc trong MySQL, SQL Server |
| Text data (Web) | Dữ liệu văn bản (web) | Bài báo, bình luận, email |
| Semi-structured (XML) | Bán cấu trúc | Có thẻ/khóa nhưng không cố định (XML, JSON) |
| Graph data (social network, Semantic Web/RDF) | Dữ liệu đồ thị | Các nút và quan hệ: bạn bè trên Facebook |
| Streaming data: you can only scan the data once | Dữ liệu luồng: chỉ quét được **một lần** | Dòng dữ liệu liên tục, không lưu lại hết được |

## 1.4 What to do with these data? – Làm gì với dữ liệu?
**EN** – Aggregation and statistics (data warehouse and OLAP); Indexing, searching, querying (keyword-based search, pattern matching XML/RDF); Knowledge discovery (data mining, statistical modeling).
**VI** – Tổng hợp và thống kê (kho dữ liệu, OLAP); đánh chỉ mục, tìm kiếm, truy vấn (tìm theo từ khóa, so khớp mẫu XML/RDF); khám phá tri thức (khai phá dữ liệu, mô hình thống kê).
**💡** **OLAP** (Online Analytical Processing): phân tích dữ liệu nhiều chiều (ví dụ doanh thu theo vùng × tháng × sản phẩm) – khác OLTP là xử lý giao dịch hằng ngày.

---

# PHẦN 2. ĐẶC TRƯNG CỦA BIG DATA: 3V → 6V

## 2.1 3V
**EN** – **Volume** (large amounts of data), **Velocity** (needs to be analyzed quickly), **Variety** (different types of structured and unstructured data). Big Data = Transactions + Interactions + Observations.
**VI** – **Volume** (khối lượng lớn), **Velocity** (tốc độ, cần phân tích nhanh), **Variety** (đa dạng, nhiều loại có cấu trúc và phi cấu trúc). Big Data = Giao dịch + Tương tác + Quan sát.

**💡** Hình trên slide 7: từ Megabytes (ERP, CRM: giao dịch mua, thanh toán) → Gigabytes → Terabytes (Web: web logs, A/B testing, dynamic pricing) → **Petabytes** (cảm biến/RFID, mobile web, click stream, mạng xã hội, GPS, video HD, giọng nói…). Càng đi lên thì dữ liệu càng lớn, đa dạng, phức tạp.

## 2.2 Volume (Scale) – Khối lượng
**EN** – Data volume grows 40% per year; from 8 zettabytes (2016) to 44 ZB (2020). Increasing exponentially.
**VI** – Dữ liệu tăng 40%/năm; từ 8 zettabyte (2016) lên 44 ZB (2020). Tăng theo hàm mũ.
**💡** 1 ZB = 10²¹ byte = một tỷ terabyte. Slide minh họa bằng số tweet mỗi ngày: 35 triệu (2010) → 500 triệu (8/2013). Số liệu 2016/2020 là **dự báo của IDC** lúc làm slide.

## 2.3 Variety (Complexity) – Đa dạng
**EN**
- Different types (relational, text, semi-structured, graph, streaming); a single application can generate many types.
- Different sources: movie reviews from IMDB and Rotten Tomatoes; product reviews from different provider websites.
- To extract knowledge, all these types of data need to be **linked together**.
- A single view to the customer: social media, gaming, entertainment, banking/finance, known history, purchase.
- A global view of linked Big Data: diversified social network + heterogeneous information network (patient, doctors, drug, gene, protein, tissue, "Ebola").

**VI**
- Nhiều kiểu dữ liệu; một ứng dụng có thể sinh ra nhiều kiểu.
- Nhiều nguồn: review phim từ IMDB và Rotten Tomatoes; review sản phẩm từ nhiều website.
- Để rút ra tri thức, các loại dữ liệu này phải được **liên kết với nhau**.
- Cái nhìn thống nhất về khách hàng: mạng xã hội, game, giải trí, ngân hàng/tài chính, lịch sử đã biết, mua sắm.
- Cái nhìn toàn cục về dữ liệu liên kết: ví dụ mạng thông tin y tế nối bác sĩ – bệnh nhân – thuốc – gen – protein – mô – bệnh.

**💡** Ví dụ "Customer 360": ghép dữ liệu mua hàng, hoạt động mạng xã hội, giao dịch thẻ… để hiểu một khách hàng.

## 2.4 Velocity (Speed) – Tốc độ
**EN** – Data is generated fast and needs to be processed fast. Online data analytics. Late decisions → missing opportunities. Examples: **E-Promotions** (based on current location, purchase history, preferences, send promotions right now for the store next to you); **Healthcare monitoring** (sensors monitor activities and body; abnormal measurements need immediate reaction); disaster management and response.
**VI** – Dữ liệu sinh ra nhanh và cần xử lý nhanh. Phân tích trực tuyến. Quyết định chậm → mất cơ hội. Ví dụ: **khuyến mãi theo thời gian thực** (dựa vào vị trí, lịch sử mua, sở thích, gửi ưu đãi ngay cho cửa hàng gần bạn); **theo dõi sức khỏe** (cảm biến đo hoạt động và cơ thể, chỉ số bất thường cần phản ứng ngay); quản lý và ứng phó thảm họa.

**Real-time analytics/decision requirement (slide 13)**
- Product recommendations that are relevant & compelling → gợi ý sản phẩm phù hợp, hấp dẫn
- Improving marketing effectiveness of a promotion while it's still in play → cải thiện hiệu quả khuyến mãi khi đang diễn ra
- Preventing fraud as it is occurring & proactively → ngăn gian lận ngay khi đang xảy ra
- Learning why customers switch to competitors, in time to counter → biết vì sao khách bỏ đi để kịp giữ lại
- Friend invitations to join a game or activity that expands business → mời bạn bè tham gia để mở rộng kinh doanh

## 2.5 Extended: 6V
| V | EN | VI |
|---|---|---|
| **Volume** | Much larger amounts than typical relational databases | Lượng dữ liệu lớn hơn nhiều so với CSDL quan hệ thông thường |
| **Variety** | Rich variety of data types | Nhiều kiểu dữ liệu |
| **Velocity** | Arrives at high speed, from multiple sources simultaneously | Đến rất nhanh, từ nhiều nguồn cùng lúc |
| **Veracity** | Data quality issues are particularly challenging | Vấn đề chất lượng dữ liệu đặc biệt khó |
| **Visibility/Visualization** | After processing, present data in a readable, accessible manner | Sau xử lý, cần trình bày dễ đọc, dễ tiếp cận |
| **Value** | Meaningless if it does not provide value toward a meaningful goal | Vô nghĩa nếu không mang lại giá trị cho mục tiêu có ý nghĩa |

### Veracity (Quality & Trust) – Chất lượng và độ tin cậy
**EN** – Data = quantity + quality. Talking about big data we typically mean quantity (system capacity, feasibility of queries, tractability). But can we trust the answers? Dirty data routinely lead to misleading financial reports and strategic decisions → loss of revenue, credibility and customers. The study of data quality is as important as data quantity.
**VI** – Dữ liệu = số lượng + chất lượng. Nói Big Data thường là nói số lượng (năng lực hệ thống, truy vấn có khả thi không…). Nhưng có tin được kết quả không? Dữ liệu bẩn thường dẫn đến báo cáo tài chính và quyết định chiến lược sai → mất doanh thu, uy tín, khách hàng. Nghiên cứu chất lượng dữ liệu quan trọng ngang số lượng.
**💡** "Garbage in, garbage out". Dữ liệu bẩn: trùng lặp, thiếu giá trị, sai định dạng, mâu thuẫn giữa các nguồn.

### Visibility/Visualization – Trực quan hóa
**EN** – Big Data without visibility = black hole? Example: visualization of Divvy bike rides across Chicago. Tools: Pentaho, Cognos, Tableau, SAS, Looker, Domo, ClearStory, QlikView, MicroStrategy, Business Objects.
**VI** – Big Data mà không "nhìn thấy" được thì như hố đen? Ví dụ: trực quan hóa các chuyến xe đạp Divvy ở Chicago. Công cụ: Tableau, QlikView, SAS… (liệt kê ở trên).

### Value – Giá trị
**EN** – Big data is meaningless if it does not provide value toward some meaningful goal ("Big Data to Big Value").
**VI** – Big data vô nghĩa nếu không đem lại giá trị cho mục tiêu nào đó ("từ Big Data đến Big Value").

### 6V in summary (slide 18)
| | Volume | Velocity | Variety | Veracity | Visibility | Value |
|---|---|---|---|---|---|---|
| EN | Data at Rest | Data in Motion | Data in Many Forms | Data in Doubt | Data in the Open | Data of Many Values |
| VI | Dữ liệu "nghỉ" (đã lưu) | Dữ liệu chuyển động | Dữ liệu nhiều dạng | Dữ liệu đáng ngờ | Dữ liệu mở | Dữ liệu nhiều giá trị |
| Mô tả | Terabyte đến exabyte cần xử lý | Streaming, mili-giây đến giây | Có cấu trúc, phi cấu trúc, văn bản, đa phương tiện | Bất định do thiếu nhất quán/không đầy đủ, mơ hồ, độ trễ, đánh lừa, xấp xỉ mô hình | Open data mở cho mọi người, kéo theo vấn đề riêng tư, bảo mật, nguồn gốc | Từ miễn phí (data philanthropy) đến kiếm tiền giá trị cao |

Bốn V đầu thuộc nhóm **Big Data**, hai V sau (Visibility, Value) thuộc nhóm **Open Data**.

### Other V's – Các V khác
| EN | VI |
|---|---|
| **Variability**: meaning of data constantly changing, esp. with language processing | **Tính biến thiên**: ý nghĩa của dữ liệu liên tục đổi, nhất là khi dựa vào xử lý ngôn ngữ |
| **Viscosity**: latency/lag relative to the event described (can be seen as part of Velocity) | **Độ nhớt**: độ trễ của dữ liệu so với sự kiện (có thể xem là một phần của Velocity) |
| **Virality**: rate at which data spreads; how often it's picked up and repeated | **Tính lan truyền**: tốc độ dữ liệu lan, mức được người khác nhặt lại và lặp lại |
| **Volatility**: how long data is valid and how long it should be stored | **Tính dễ bay hơi**: dữ liệu còn hiệu lực bao lâu, nên lưu bao lâu |

**💡** *Variability* ví dụ: từ "cool" lúc là khen, lúc chỉ nhiệt độ; từ lóng thay đổi theo thời gian nên phân tích cảm xúc dễ sai. Slide nói "More V's in the future".

---

# PHẦN 3. CSDL QUAN HỆ VÀ BIG DATA

## 3.1 Advantages of relational databases – Ưu điểm
**EN** – Well-defined schema; flexible query language; maintain consistency in business transactions with concurrent multi-user processing (reading/updating, locking).
**VI** – Schema rõ ràng; ngôn ngữ truy vấn linh hoạt (SQL); giữ nhất quán trong giao dịch kinh doanh khi nhiều người dùng đồng thời (đọc/ghi, khóa).

| | Read | Write |
|---|---|---|
| **Read** | R/R (được, đọc chung) | R/W (xung đột) |
| **Write** | R/W (xung đột) | W/W (xung đột) |

**💡** Bảng này nói quy tắc khóa: hai người cùng **đọc** thì không sao; có ít nhất một bên **ghi** thì phải khóa để tránh sai dữ liệu. Đây là nguồn gốc của "overhead" bên dưới.

## 3.2 ACID
| Tính chất | EN | VI | 💡 |
|---|---|---|---|
| **Atomic** | Cannot be subdivided; all or nothing | Không chia nhỏ; hoặc làm hết hoặc không làm gì | Chuyển tiền: trừ A và cộng B cùng thành công hoặc cùng hủy |
| **Consistent** | Constraints don't change; moves DB from one consistent state to another | Ràng buộc không đổi; chuyển CSDL từ trạng thái nhất quán này sang trạng thái nhất quán khác | Tổng tiền hai tài khoản không đổi sau chuyển |
| **Isolated** | Transactions execute independently; changes not revealed until completed | Giao dịch chạy độc lập; thay đổi chưa lộ ra cho tới khi hoàn tất | Người khác không thấy trạng thái "trừ rồi mà chưa cộng" |
| **Durable** | Changes are permanent and must not be lost | Thay đổi là vĩnh viễn, không được mất | Mất điện sau khi commit, dữ liệu vẫn còn |

## 3.3 Problems with relational databases in managing Big Data – Hạn chế
**EN**
- High overhead in maintaining database consistency
- Do not support unstructured data search well (Google-type searching)
- Do not handle data in unexpected formats well
- Don't scale well to very large databases: expensive "scale up"; slow query response; data must move to the server; server failure
- Facebook, Yahoo, Google and Amazon were among the first to decide relational databases were not good solutions for their volume and types of data.

**VI**
- Chi phí cao để duy trì tính nhất quán
- Hỗ trợ kém việc tìm kiếm dữ liệu phi cấu trúc (kiểu Google)
- Xử lý kém dữ liệu có định dạng bất ngờ
- Không scale tốt với CSDL rất lớn: "scale up" (thêm CPU, ổ đĩa) đắt; truy vấn chậm; dữ liệu phải **di chuyển tới server** để xử lý; server hỏng
- Facebook, Yahoo, Google, Amazon là những nơi đầu tiên kết luận CSDL quan hệ không phù hợp với khối lượng và loại dữ liệu của họ.

**💡** Không có nghĩa là CSDL quan hệ "tệ": nó vẫn tốt nhất cho dữ liệu giao dịch cần ACID (ngân hàng, đơn hàng). Chỉ là Big Data cần công cụ khác.

## 3.4 What is needed in a new approach – Cần cách tiếp cận mới
**EN** – Deal with data size never imagined before; hardware failure should be expected; **data has gravity, compute has to move to data**.
**VI** – Xử lý kích thước dữ liệu chưa từng có; phải **coi lỗi phần cứng là điều chắc chắn xảy ra**; "dữ liệu có trọng lực": thay vì kéo dữ liệu về chỗ tính toán, hãy **đưa tính toán tới nơi có dữ liệu**.

---

# PHẦN 4. HADOOP

## 4.1 What is Hadoop?
**EN** – Open source project by Apache Foundation; based on Google papers: Google File System (Oct 2003) and MapReduce (Dec 2004); two core components: Hadoop Distributed File System (storage) and MapReduce (compute).
**VI** – Dự án mã nguồn mở của Apache Foundation; dựa trên các bài báo của Google: Google File System (10/2003) và MapReduce (12/2004); gồm hai thành phần lõi: **HDFS** (lưu trữ phân tán) và **MapReduce** (tính toán).

**💡** MapReduce chia việc làm hai bước: **Map** (mỗi máy xử lý phần dữ liệu của mình song song) rồi **Reduce** (gom kết quả lại). Ví dụ đếm từ trong 1 TB văn bản: mỗi máy đếm phần mình, sau đó cộng dồn.

## 4.2 How Hadoop fits in the new approach
**EN**
- Runs on a cluster of low-cost commodity servers, so can accommodate petabytes cost-effectively
- Embraces partial failures
- Data locality (computation on the local node where data resides)
- Horizontally scales (scale out)
- A Hadoop file is **distributed** (stored on many servers) and **replicated** (many copies)

**VI**
- Chạy trên cụm máy chủ phổ thông giá rẻ, chứa petabyte với chi phí hợp lý
- Chấp nhận lỗi một phần (máy hỏng thì hệ thống vẫn chạy)
- **Data locality**: tính toán ngay trên node đang chứa dữ liệu
- Mở rộng ngang (thêm máy)
- File **phân tán** (lưu trên nhiều server) và **nhân bản** (nhiều bản sao)

**💡** Mỗi khối dữ liệu mặc định có thêm bản sao trên các máy khác, nên một máy hỏng không làm mất dữ liệu. Mỗi ý trên đáp lại đúng một vấn đề ở mục 3.3 và 3.4.

---

# PHẦN 5. NoSQL

## 5.1 NoSQL Database
**EN** – "Not Only SQL" is a broad class of DBMSs identified by non-adherence to the widely used relational model. Useful when working with a huge quantity of data when the data's nature does not require a relational model.
**VI** – NoSQL ("Not Only SQL" = không chỉ SQL) là nhóm rộng các hệ quản trị CSDL không tuân theo mô hình quan hệ phổ biến. Hữu ích khi dữ liệu rất lớn và bản chất dữ liệu không đòi hỏi mô hình quan hệ.

## 5.2 Types of NoSQL databases
**EN** – Column-oriented (example: Cassandra); document-oriented (examples: MongoDB, CouchDB); data stored in JSON (JavaScript Object Notation) format.
**VI** – Hướng cột (ví dụ Cassandra); hướng tài liệu (ví dụ MongoDB, CouchDB); dữ liệu lưu dạng JSON.

**💡** Document store: mỗi bản ghi là một tài liệu JSON, không cần schema cố định, ví dụ `{"name":"An","age":20,"skills":["Java","React"]}`; hai tài liệu cùng collection có thể có trường khác nhau. Ngoài ra còn key-value (Redis, DynamoDB) và graph (Neo4j) mà slide không liệt kê.

---

# PHẦN 6. DATA WAREHOUSE & DATA MINING

## 6.1 Warehouse architecture
**EN/Hình** – Several **Sources** → **Integration** → **Warehouse** (with **Metadata**) → **Query & Analysis** → **Clients**.
**VI** – Nhiều nguồn dữ liệu → tích hợp → kho dữ liệu (kèm siêu dữ liệu) → truy vấn và phân tích → người dùng.
**💡** Bước tích hợp thường là ETL (Extract – Transform – Load): lấy dữ liệu, làm sạch/chuyển đổi, nạp vào kho. Metadata là "dữ liệu mô tả dữ liệu" (nguồn, định nghĩa cột…).

## 6.2 What is data mining?
**EN** – Discovery of useful, possibly unexpected patterns in data; non-trivial extraction of implicit, previously unknown and potentially useful information; exploration and analysis, by automatic or semi-automatic means, of large quantities of data to discover meaningful patterns.
**VI** – Khám phá các mẫu hữu ích, có thể bất ngờ trong dữ liệu; trích xuất không tầm thường thông tin ẩn, chưa biết trước và có thể hữu ích; khám phá và phân tích bằng phương pháp tự động hoặc bán tự động lượng lớn dữ liệu để tìm mẫu có ý nghĩa.

**Các tác vụ**: Classification (phân loại), Clustering (phân cụm), Association Rule Discovery (luật kết hợp), Sequential Pattern Discovery (mẫu tuần tự), Regression (hồi quy), Deviation Detection (phát hiện bất thường), Collaborative Filtering (lọc cộng tác).

## 6.3 Classification – Phân loại
**EN** – Given a collection of records (training set), each with attributes, one attribute being the **class**. Find a model for the class attribute as a function of other attributes. Goal: previously unseen records should be assigned a class as accurately as possible. A **test set** determines accuracy; usually the data is split into training set (build model) and test set (validate).
**VI** – Cho tập bản ghi (tập huấn luyện), mỗi bản ghi có các thuộc tính, một thuộc tính là **lớp (class)**. Tìm mô hình dự đoán lớp từ các thuộc tính còn lại. Mục tiêu: gán lớp chính xác nhất cho bản ghi **chưa từng thấy**. Dùng **tập kiểm tra** để đo độ chính xác; thường chia dữ liệu thành tập huấn luyện (xây mô hình) và tập kiểm tra (đánh giá).

**Ví dụ Decision Tree (slide 33)** – khảo sát xem khách quan tâm mẫu xe mới (newCar) để chọn khách cho chiến dịch quảng cáo:
| custId | car | age | city | newCar |
|---|---|---|---|---|
| c1 | taurus | 27 | sf | yes |
| c2 | van | 35 | la | yes |
| c3 | van | 40 | sf | yes |
| c4 | taurus | 22 | sf | yes |
| c5 | merc | 50 | la | no |
| c6 | taurus | 25 | la | no |

**💡** Mô hình học được từ bảng này là một cây quyết định kiểu "nếu thành phố là sf thì quan tâm; nếu la thì xét tiếp theo loại xe/tuổi…". Dùng cây đó để dự đoán khách mới có quan tâm xe không. Lưu ý: với 6 dòng, đây chỉ là ví dụ minh họa.

## 6.4 Clustering – Phân cụm
**EN** – Group data points that are close together (e.g., along age, income, education). K-Means clustering.
**VI** – Gom các điểm dữ liệu gần nhau thành cụm (ví dụ theo tuổi, thu nhập, học vấn). Thuật toán **K-Means**.
**💡** Khác phân loại: phân cụm **không có nhãn sẵn**, thuật toán tự tìm nhóm. K-Means: chọn K tâm cụm → gán mỗi điểm vào tâm gần nhất → tính lại tâm = trung bình cụm → lặp tới khi ổn định (các mũi tên xanh trong hình là tâm cụm di chuyển dần).

## 6.5 Association rule mining – Luật kết hợp
**EN** – Market-basket data. Trends: products p5, p8 are often bought together; customer 12 likes product p9.
**VI** – Dữ liệu giỏ hàng. Xu hướng: p5 và p8 thường được mua cùng nhau; khách 12 thích p9.

| transaction | customer | products |
|---|---|---|
| tran1 | cust33 | p2, p5, p8 |
| tran2 | cust45 | p5, p8, p11 |
| tran3 | cust12 | p1, p9 |
| tran4 | cust40 | p5, p8, p11 |
| tran5 | cust12 | p2, p9 |
| tran6 | cust12 | p9 |

**Ứng dụng** với luật `{Bagels, …} → {Potato Chips}`:
- **Consequent** (vế sau, Potato Chips): xác định cần làm gì để tăng doanh số nó.
- **Antecedent** (vế trước, Bagels): xem sản phẩm nào bị ảnh hưởng nếu ngừng bán bagels.
- Cả hai vế: xem nên bán gì cùng Bagels để thúc đẩy bán Potato Chips.
- Còn dùng cho bố trí kệ siêu thị, quản lý tồn kho.

**💡** Bài toán kinh điển "người mua tã cũng mua bia". Hai độ đo thường dùng: **support** (luật xuất hiện thường xuyên cỡ nào) và **confidence** (khi có vế trước thì vế sau xuất hiện bao nhiêu %). Trong bảng, {p5,p8} xuất hiện trong 3/6 giao dịch (support 50%).

## 6.6 Collaborative filtering – Lọc cộng tác
**EN** – Goal: predict what movies/books a person may like, based on their past preferences, other people with similar past preferences, and those people's preferences for a new item. One approach uses repeated clustering: cluster people by movie preferences → cluster movies by being liked by the same clusters of people → cluster people again by new movie clusters → repeat until equilibrium. Users collaborate in filtering information.
**VI** – Mục tiêu: dự đoán phim/sách… một người có thể thích, dựa trên sở thích quá khứ của họ, của những người có sở thích tương tự, và sở thích của những người ấy với mục mới. Một cách làm là phân cụm lặp: phân cụm người theo sở thích phim → phân cụm phim theo nhóm người thích → phân cụm lại người theo nhóm phim mới → lặp tới khi ổn định. Người dùng "cộng tác" lọc thông tin giúp nhau.
**💡** Đây là nền tảng của hệ gợi ý: "người giống bạn cũng xem phim này" (Netflix, YouTube, Shopee).

## 6.7 Other types of mining
**EN** – **Text mining**: data mining on textual documents (cluster web pages to find related pages; cluster pages a user visited to organize history; classify web pages into a directory). **Graph mining**: deals with graph data.
**VI** – **Khai phá văn bản**: áp dụng data mining cho tài liệu văn bản (phân cụm trang web liên quan, phân cụm trang đã truy cập để sắp xếp lịch sử, tự động phân loại trang web vào thư mục). **Khai phá đồ thị**: xử lý dữ liệu đồ thị.

---

# PHẦN 7. DATA STREAMS – DỮ LIỆU LUỒNG

**EN**
- What: continuous streams; huge, fast and changing.
- Why: arrival speed and volume are beyond our capability to store them; "real-time" processing.
- Window models: **Landscape window** (entire stream), **Sliding window**, **Damped window**.
- Mining data streams.

**VI**
- Là gì: dòng dữ liệu liên tục; khổng lồ, nhanh và luôn thay đổi.
- Vì sao cần: tốc độ đến và khối lượng vượt quá khả năng lưu trữ; cần xử lý "thời gian thực".
- Các mô hình cửa sổ: **Landscape window** (toàn bộ luồng), **Sliding window** (cửa sổ trượt), **Damped window** (cửa sổ suy giảm).
- Khai phá dữ liệu luồng.

**💡**
- *Landscape*: tính trên toàn bộ dữ liệu từ lúc bắt đầu.
- *Sliding*: chỉ xét N phần tử/khoảng thời gian gần nhất (ví dụ 5 phút cuối) và "trượt" theo thời gian.
- *Damped*: xét mọi dữ liệu nhưng dữ liệu cũ có trọng số giảm dần, dữ liệu mới quan trọng hơn.

---

# 🎯 TÓM TẮT ÔN THI
1. **Big Data** = dữ liệu quá lớn/nhanh/đa dạng so với CSDL truyền thống. **3V**: Volume, Velocity, Variety; **6V** thêm Veracity, Visibility, Value; còn Variability, Viscosity, Virality, Volatility.
2. CSDL quan hệ (ACID) khó scale: scale up đắt, overhead nhất quán, kém với dữ liệu phi cấu trúc.
3. Hướng giải quyết: **scale out**, chấp nhận lỗi, đưa **tính toán tới dữ liệu** → **Hadoop** (HDFS + MapReduce), **NoSQL** (column: Cassandra; document: MongoDB, CouchDB; JSON).
4. **Data mining**: classification, clustering (K-Means), association rules, collaborative filtering; text/graph mining.
5. **Data stream**: chỉ quét một lần; cửa sổ landscape/sliding/damped.

---
📝 **Bài tập tự luyện bài này**: xem file `03-bai-tap-big-data.md`
