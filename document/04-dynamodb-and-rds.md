# 04. DynamoDB and RDS
**New Technology in Application Development – Bản song ngữ + giải thích**

> Quy ước: **EN** = nội dung gốc của slide · **VI** = bản dịch · **💡 Giải thích** = giải thích thêm bằng tiếng Việt.

## Mục lục
1. DynamoDB – tổng quan
2. Khái niệm cơ bản (Table/Item/Attribute, Primary Key, Secondary Index, Streams)
3. Truy cập và môi trường làm việc
4. Kiểu dữ liệu
5. Indexes: LSI và GSI
6. Thao tác: Create/Load/Query/Scan, Backup/Import, MapReduce, SDK
7. Amazon RDS – tổng quan và thành phần
8. Ưu điểm của RDS
9. Các engine: SQL Server, MySQL, Oracle
10. So sánh DynamoDB và RDS

---

# PHẦN 1. DYNAMODB – TỔNG QUAN

## 1.1 Overview (slide 3–4)
**EN**
- Amazon DynamoDB is a fully managed NoSQL service that works on key-value pairs and other document data structures, provided by Amazon.
- It requires only a primary key and doesn't require a schema to create a table. It can store any amount of data and serve any amount of traffic.
- You can expect good performance even when it scales up. It has a very small, simple API that follows the key-value method to store, access and perform advanced data retrieval.
- Three fundamental units: **table**, **attribute**, **item**. A table holds a set of items; an attribute is the simplest element that stores data without further division; an item holds a set of attributes.
- (Slide 3 là hình minh họa các thuật ngữ: DynamoDB, attribute(s), global secondary index, item(s), table.)

**VI**
- Amazon DynamoDB là dịch vụ NoSQL được quản lý hoàn toàn, hoạt động trên cặp key-value và các cấu trúc tài liệu khác, do Amazon cung cấp.
- Chỉ cần **primary key**, không cần schema để tạo bảng. Lưu lượng dữ liệu bất kỳ và phục vụ lưu lượng truy cập bất kỳ.
- Hiệu năng tốt kể cả khi mở rộng. API rất nhỏ gọn, theo phương pháp key-value để lưu, truy cập và truy xuất nâng cao.
- Ba đơn vị cơ bản: **table** (bảng), **attribute** (thuộc tính), **item** (mục). Bảng chứa các item; attribute là phần tử đơn giản nhất, không chia nhỏ hơn; item chứa một tập attribute.

**💡 Giải thích**
- "Fully managed": AWS lo máy chủ, cập nhật, sao lưu hạ tầng; bạn chỉ tạo bảng và dùng.
- So với SQL: *table ≈ bảng*, *item ≈ dòng (row)*, *attribute ≈ cột (column)*, nhưng **mỗi item có thể có attribute khác nhau**.

## 1.2 Overview (contd.) (slide 5)
**EN** – Managed NoSQL database service; supports both document and key-value data models; highly scalable; consistent, single-digit millisecond latency at any scale; highly available – 3x replication; simple and powerful API.
**VI** – Dịch vụ CSDL NoSQL được quản lý; hỗ trợ mô hình document và key-value; co giãn cao; độ trễ ổn định cỡ **một chữ số mili-giây** ở mọi quy mô; sẵn sàng cao – nhân bản 3 lần; API đơn giản mà mạnh.
**💡** "3x replication": dữ liệu được sao thành 3 bản (thường rải trên nhiều Availability Zone) nên mất một máy không mất dữ liệu. Liên hệ bài 03: đây là cách tiếp cận "chấp nhận lỗi phần cứng, scale out" của NoSQL.

---

# PHẦN 2. KHÁI NIỆM CƠ BẢN

## 2.1 Table, Items, Attributes (slide 6–7)
**EN**
- A table is a group of items. Example: Employee records (Employee Name, ID, Address, Phone) are stored in a table.
- An item is a set of attributes in a table; it uniquely defines an entry (e.g., one employee).
- An attribute is a single field attached to an item (e.g., Employee Name).
- *Diagram (slide 7) "DynamoDB table structure"*: a table contains items; items contain attributes. **Partition key**: mandatory, key-value access pattern, determines data distribution. **Sort key**: optional, models 1:N relationships, enables rich query capabilities: all items for a key with `==, <, >, >=, <=`, "begins with", "between", "contains", "in", sorted results, counts, top/bottom N values.

**VI**
- Bảng là nhóm các item. Ví dụ: hồ sơ nhân viên (Tên, ID, Địa chỉ, SĐT) lưu trong một bảng.
- Item là tập attribute, xác định duy nhất một mục (ví dụ một nhân viên).
- Attribute là một trường gắn với item (ví dụ Employee Name).
- *Sơ đồ*: **Partition key** bắt buộc, quyết định cách phân phối dữ liệu; **Sort key** tùy chọn, mô hình hóa quan hệ 1:N, cho phép truy vấn phong phú: so sánh `==, <, >, >=, <=`, "begins with", "between", "contains", "in", kết quả sắp xếp, đếm, top/bottom N.

**💡** Một item có thể có 5 attribute, item khác có 8 attribute – không sao (schemaless). Chỉ thuộc tính khóa là bắt buộc phải có ở mọi item.

## 2.2 Primary Key (slide 8)
**EN** – A primary key is a unique attribute required when creating a table; it can never be null; inserting an item requires the key attribute; two items cannot share a primary key. Two types:
- **Simple primary key** = *Partition key*: a single attribute; DynamoDB uses its value to distinguish items.
- **Composite primary key** = *Partition key + Sort key*: two attributes; first is the partition key, second the sort key.

**VI** – Primary key là thuộc tính duy nhất, bắt buộc khi tạo bảng, không bao giờ null; chèn item phải có thuộc tính khóa; hai item không được trùng khóa. Hai loại: **khóa đơn** (chỉ partition key) và **khóa kép** (partition key + sort key).

| | Simple primary key | Composite primary key |
|---|---|---|
| Thành phần | Partition key | Partition key + Sort key |
| Tính duy nhất | Mỗi giá trị partition key là duy nhất | Cặp (partition, sort) là duy nhất |
| Ví dụ | `UserId` | `CustomerId` + `OrderDate` |

**💡** Với khóa kép, nhiều item có thể **cùng partition key** miễn là sort key khác nhau. Ví dụ "mọi đơn hàng của khách A, sắp theo ngày" = partition `CustomerId`, sort `OrderDate`. Slide dùng cặp `Artist` (HASH) + `SongTitle` (RANGE) cho bảng Music.

## 2.3 Secondary Index (slide 9)
**EN** – A secondary index is an attribute that lets you query data with or without the primary key; it allows querying by an alternate key. DynamoDB doesn't force their use, but they optimize querying. Two types: **Global Secondary Index** (partition and sort keys can differ from the table's) and **Local Secondary Index** (same partition key as the table, different sort key).
**VI** – Secondary index cho phép truy vấn theo khóa thay thế; không bắt buộc nhưng tối ưu truy vấn. **GSI**: partition/sort key có thể khác bảng. **LSI**: cùng partition key với bảng, khác sort key.
**💡** Giống "mục lục phụ": bảng Music khóa theo Artist, nhưng muốn tìm theo Genre thì tạo index theo Genre.

## 2.4 DynamoDB Streams (slide 10)
**EN** – An optional feature to track data modification events in a table. Each event is a stream record; when enabled you get a new event whenever an item is created, updated or deleted.
**VI** – Tính năng tùy chọn theo dõi các sự kiện thay đổi dữ liệu. Mỗi sự kiện là một stream record; bật lên thì mỗi lần tạo/cập nhật/xóa item đều sinh sự kiện.
**💡** Dùng để phản ứng khi dữ liệu đổi (gửi thông báo, đồng bộ sang nơi khác, kiểm toán).

---

# PHẦN 3. TRUY CẬP VÀ MÔI TRƯỜNG

## 3.1 Accessing DynamoDB (slide 11)
**EN** – Via Console, CLI (command line interface), or API. With AWS SDKs (Java, JavaScript, .NET, Python, PHP, …) you make the most of DynamoDB.
**VI** – Truy cập qua Console (giao diện web), CLI (dòng lệnh) hoặc API; dùng AWS SDK với nhiều ngôn ngữ (Java, JavaScript, .NET, Python, PHP…).

## 3.2 Environment (slide 12–14)
**EN**
- **Local install**: AWS provides a local version of DynamoDB, so you can build applications without the web service or a connection; it also reduces provisioned throughput, storage and transfer fees. Command shown: `java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar –sharedDb`. Default port: 8000. A JavaScript shell is at `http://localhost/shell`.
- *Slide 13 (hình)*: DynamoDB JavaScript Shell. Ví dụ code `dynamodb.createTable(params, …)` tạo bảng **Music** với KeySchema `Artist` (HASH) và `SongTitle` (RANGE), AttributeDefinitions kiểu `"S"` (string), ProvisionedThroughput ReadCapacityUnits 1 / WriteCapacityUnits 1; bên phải là kết quả JSON TableDescription.
- **GUI Console**: `https://console.aws.amazon.com/dynamodb/home` (hình: màn hình chào với "Create tables", "Add and query items", "Monitor and manage tables").

**VI** – Cài **bản local** để phát triển không cần Internet và giảm chi phí; mặc định cổng 8000; có JavaScript shell; hoặc dùng GUI Console của AWS.

**💡**
- Thực tế địa chỉ shell của DynamoDB Local thường là `http://localhost:8000/shell` (kèm cổng 8000); slide ghi rút gọn.
- *ProvisionedThroughput* là số đơn vị đọc/ghi mỗi giây bạn đặt trước cho bảng. Trong ví dụ, 1/1 là rất nhỏ, chỉ để minh họa.
- "S" nghĩa là String; chỉ **thuộc tính khóa** mới cần khai báo kiểu.

---

# PHẦN 4. KIỂU DỮ LIỆU (slide 15–17)

**EN** – Each type falls in one of three categories:
- **Scalar** – single value: number, string, binary, Boolean, null.
- **Document** – complex structure with nested attributes: list, map.
- **Set** – multiple scalars: string set, number set, binary set.
- DynamoDB is schemaless: it needs no attribute or type definitions when creating a table; it only requires the primary key attribute types (unlike an RDBMS, which requires column types).

**VI** – Ba nhóm: **Scalar** (giá trị đơn), **Document** (cấu trúc lồng nhau: list, map), **Set** (tập nhiều scalar cùng loại). Khác RDBMS, DynamoDB chỉ yêu cầu kiểu cho thuộc tính khóa chính khi tạo bảng.

| Nhóm | Kiểu | Chi tiết theo slide |
|---|---|---|
| Scalar | Number | Tối đa 38 chữ số; dương, âm hoặc 0 |
| | String | Unicode UTF-8; độ dài tối thiểu > 0, tối đa 400KB |
| | Binary | Dữ liệu nhị phân bất kỳ (dữ liệu mã hóa, ảnh, text nén); byte coi là không dấu |
| | Boolean | true/false |
| | Null | Trạng thái không biết/không xác định |
| Document | List | Tập giá trị **có thứ tự**, dùng `[...]` |
| | Map | Tập cặp tên–giá trị **không có thứ tự**, dùng `{...}` |
| Set | String/Number/Binary set | Các phần tử cùng kiểu, **mỗi phần tử duy nhất**; giới hạn chỉ là item ≤ 400KB |

**Action data types (slide 17)** – các kiểu dùng trong API: AttributeDefinition (schema khóa của bảng/index), Capacity (lượng throughput đã dùng), CreateGlobalSecondaryIndexAction (thêm GSI mới), LocalSecondaryIndex (thuộc tính LSI), ProvisionedThroughput (throughput đã cấp phát), PutRequest (yêu cầu PutItem), TableDescription (thuộc tính bảng).

**💡**
- Ví dụ Map: `{"street":"1 Le Loi","city":"HCM","zip":"70000"}`; List: `["Java","React"]`; String set: `{"Java","React"}` (không trùng, không thứ tự, cùng kiểu).
- "400KB" là giới hạn kích thước **một item**.

---

# PHẦN 5. INDEXES: LSI vs GSI (slide 18–21)

## 5.1 Local Secondary Index (LSI)
**EN** – Alternate range (sort) key attribute; the index is local to a hash key (partition). Diagram: table has A1 (hash), A2 (range), A3, A4, A5; LSIs reuse A1 as hash but use another range key (A3, A4, A5); projections `KEYS_ONLY`, `INCLUDE A3`, `ALL`. **10 GB max per hash key**, i.e., LSIs limit the number of range keys.
**VI** – Dùng thuộc tính range khác; index nằm "cục bộ" trong từng partition. Giới hạn **10 GB tối đa cho mỗi hash key**.

## 5.2 Global Secondary Index (GSI)
**EN** – Alternate hash (+ range) key; the index spans all table hash keys (partitions). Features in diagram: online indexing; RCUs/WCUs provisioned separately for GSIs; projections KEYS_ONLY / INCLUDE A3 / ALL.
**VI** – Hash key (kèm range key) thay thế; index bao trùm mọi partition. Được lập chỉ mục online; **dung lượng đọc/ghi (RCU/WCU) cấp phát riêng** cho GSI.

## 5.3 How do GSI updates work? (slide 20)
**EN** – (1) Client sends an update request to the table; the table sends the update response. (2) The GSI is updated **asynchronously** ("in progress"). If GSIs don't have enough write capacity, **table writes will be throttled**!
**VI** – Client ghi vào bảng và nhận phản hồi ngay; việc cập nhật GSI chạy **bất đồng bộ** phía sau. Nếu GSI thiếu năng lực ghi thì ghi vào **bảng** cũng bị làm chậm/từ chối (throttle).

## 5.4 LSI or GSI? (slide 21)
**EN** – An LSI can be modeled as a GSI. If data size in an item collection > 10 GB, use GSI. If eventual consistency is OK for your scenario, use GSI.
**VI** – LSI có thể mô hình bằng GSI. Nếu một item collection > 10 GB → dùng GSI. Nếu chấp nhận eventual consistency → dùng GSI.

| | LSI | GSI |
|---|---|---|
| Partition key | **Giống** bảng | **Có thể khác** bảng |
| Sort key | Khác bảng | Có thể khác (tùy chọn) |
| Phạm vi | Trong một partition | Trên toàn bảng |
| Giới hạn | 10 GB mỗi hash key | Không giới hạn kiểu này |
| Throughput | Dùng chung của bảng | Cấp phát **riêng** |
| Cập nhật | — | Bất đồng bộ (eventual consistency) |

**💡**
- Ví dụ: bảng Orders khóa theo `CustomerId`+`OrderDate`. LSI theo `Status` (cùng CustomerId) giúp "đơn của khách này theo trạng thái". GSI theo `ProductId` giúp "tất cả đơn chứa sản phẩm này" xuyên mọi khách.
- Hệ quả của việc cập nhật bất đồng bộ: đọc từ GSI có thể thấy dữ liệu cũ trong khoảnh khắc. Hệ quả của throttle: khi thêm GSI nhớ cấp đủ WCU cho nó.

---

# PHẦN 6. THAO TÁC VỚI DỮ LIỆU

## 6.1 Create Table và Load Table (slide 22–23)
**EN** – *Create Table*: in the console, enter the table name and primary key (Hash only, or Hash and Range; hash attribute name and type String/Number/Binary; optional range attribute); the console warns: choose a hash attribute that ensures your workload is evenly distributed across hash keys (e.g., "Customer ID" is a good key, "Game ID" would be bad if most traffic is to a few popular games). *Load Table*: via the GUI console or CLI: `aws dynamodb batch-write-item --request-items file://MyProductData.json`.
**VI** – Tạo bảng: nhập tên bảng và primary key (Hash, hoặc Hash + Range). Nạp dữ liệu: dùng console hoặc lệnh `batch-write-item` đọc từ file JSON.
**💡** Lời khuyên trong hình rất quan trọng: chọn partition key có **nhiều giá trị khác nhau, tải phân đều**; nếu phần lớn truy cập dồn vào vài giá trị (hot key) thì một partition bị quá tải.

## 6.2 Query (slide 24–25)
**EN** – *Query Table (GUI)*: Items tab, choose Scan/Query, select table/index, Add filter, Start. Queries locate items or secondary indices through primary keys. A query requires a partition key and specific value, or a sort key and value, with the option to filter with comparisons. Conditions in the slide's table: `x = y`, `x < y`, `x <= y`, `x > y`, `x >= y`, `x BETWEEN y AND z`.
**VI** – Query tìm item hoặc secondary index thông qua khóa; cần partition key và giá trị cụ thể (kèm điều kiện sort key tùy chọn); có thể lọc bằng các phép so sánh (=, <, <=, >, >=, BETWEEN).

## 6.3 Scan (slide 26–27)
**EN**
- Scan reads **all** items of a table or index; by default returns all attributes of all items. A scan always returns a result set (empty if no matches). A scan retrieves **no more than 1 MB** per call, with optional filtering.
- *Filtering*: filter expressions modify data after scan/query, before returning results; use comparison operators; **cannot use partition or sort key** in a filter expression. The 1 MB limit applies **before** filtering.
- *Throughput*: scans consume throughput based on **item size** read, not returned data.
- *Pagination*: results are split into pages; if you exceed 1 MB you need another scan call for the rest. *Limit parameter*: manages result size.
- *Consistency*: query and scan results are eventually consistent reads by default, but strongly consistent reads can be set.
- *Performance*: queries are faster than scans because scans crawl the full table/index, giving slow responses and heavy throughput use. Scans suit small tables and searches with fewer filters; lean scans: avoid sudden accelerated read activity and use **parallel scans**.

**VI** – Scan đọc toàn bộ bảng/index, mỗi lần tối đa 1 MB, lọc **sau khi đọc** (nên vẫn tốn tài nguyên theo dung lượng đã đọc); không dùng khóa trong biểu thức lọc; có phân trang; mặc định eventually consistent (có thể chọn strongly consistent); **Query nhanh hơn Scan**.

| | Query | Scan |
|---|---|---|
| Cách tìm | Theo partition key (+ điều kiện sort key) | Đọc toàn bộ bảng/index |
| Hiệu năng | Tốt | Chậm, tốn throughput |
| Lọc | Filter expression sau khi đọc | Filter expression sau khi đọc |
| Khi dùng | Truy vấn thông thường | Bảng nhỏ, tác vụ phân tích hiếm |

**💡** Ví dụ tính: bảng 5 GB (5.120 MB) quét hết ít nhất **5.120 lần gọi** (mỗi trang ≤ 1 MB). Bộ lọc "chỉ lấy 10 dòng" cũng không giảm chi phí đọc. Nguyên tắc: **thiết kế khóa/index để dùng Query**, tránh Scan trên bảng lớn.

## 6.4 Data Backup/Import (slide 28)
**EN** – Create an S3 bucket before an export (can export from one or more tables). Steps: (1) log in to AWS Management Console and open the Data Pipeline console; (2) if no pipelines in the region choose "Get started now", else "Create new pipeline"; (3) enter a pipeline name, choose "Build using a template", pick "Export DynamoDB table to S3" (`s3://nameOfBucket/region/nameOfFolder`); (4) select Activate after entering settings. Note: can only import **one** per operation.
**VI** – Cần S3 bucket trước khi export; dùng **AWS Data Pipeline** với template "Export DynamoDB table to S3"; mỗi thao tác import chỉ nhập được một bảng.

## 6.5 MapReduce (slide 29)
**EN** – Amazon Elastic MapReduce (EMR) processes big data quickly and efficiently. Prerequisites: an AWS account; a populated table in the same account; a custom Hive version with DynamoDB connectivity; DynamoDB connectivity support; optionally an S3 bucket, an SSH client, an EC2 key pair. Use Apache Hive to query MapReduce job flows with **HiveQL**, a SQL-like language.
**VI** – EMR xử lý dữ liệu lớn; dùng Hive với HiveQL (giống SQL) để truy vấn dữ liệu DynamoDB bằng MapReduce.
**💡** Liên hệ bài 03: đây là cách dùng Hadoop/MapReduce để **phân tích** dữ liệu trong DynamoDB (DynamoDB lo truy cập nhanh theo khóa, EMR lo phân tích khối lượng lớn).

## 6.6 DynamoDB SDK (slide 30)
**EN/VI** – Tài liệu Getting Started cho **Java**, **.NET**, **Node.js** (và tham chiếu `AWS.DynamoDB` của JavaScript SDK, phương thức query).

---

# PHẦN 7. AMAZON RDS – TỔNG QUAN

## 7.1 What is Amazon RDS? (slide 31–33)
**EN**
- Amazon RDS is a web service that makes it easier to set up, operate and scale a relational database in the cloud. It provides cost-efficient, resizable capacity for an industry-standard relational database and manages common database administration tasks.
- *Slide 32 (hình)*: các engine RDS hỗ trợ: Amazon Aurora, PostgreSQL, MySQL, MariaDB, Oracle, SQL Server. Slide kèm mô tả: **SQL Server** is a relational DBMS developed by Microsoft in 2005 for the enterprise environment; **Oracle** is an object-relational DBMS developed by Oracle Inc.
- *Slide 31 (hình)*: các loại tài nguyên RDS: instance MS SQL, MySQL, Oracle, PostgreSQL, instance dự phòng (standby, multi-AZ), **read replica**, PIOPS, SQL master/slave.

**VI**
- RDS là dịch vụ web giúp thiết lập, vận hành, mở rộng CSDL quan hệ trên cloud dễ hơn; cung cấp dung lượng tiết kiệm, đổi kích thước được cho CSDL chuẩn công nghiệp và lo các tác vụ quản trị CSDL thông thường.

**💡** Slide ghi SQL Server "phát triển năm 2005" – thực tế sản phẩm tồn tại từ trước đó, năm 2005 là phiên bản SQL Server 2005; hiểu là một dòng sản phẩm của Microsoft cho môi trường doanh nghiệp. "PIOPS" = Provisioned IOPS, ổ đĩa cấp phát tốc độ I/O cao.

## 7.2 RDS AWS Components (slide 34–35)
**EN**
- **DB Instances**; **Regions and Availability Zones**; **Security Groups**: *VPC Security Group* controls a DB instance **inside a VPC**; *EC2 Security Group* controls access to an EC2 instance and can be used with a DB instance; *DB Security Group* controls a DB instance **not in a VPC**; **DB Parameter Groups**; **DB Option Groups**.
- **DB instance**: an isolated database environment running in the cloud, the basic building block of RDS. It can contain multiple user-created databases and is accessed with the same client tools as a standalone instance. Created/modified with AWS command-line tools, RDS API or Management Console.

**VI** – DB instance là khối xây dựng cơ bản của RDS: môi trường CSDL cô lập, có thể chứa nhiều database, truy cập bằng công cụ client quen thuộc. Ba loại security group tùy vị trí DB instance: **trong VPC → VPC Security Group; ngoài VPC → DB Security Group**; EC2 Security Group kiểm soát truy cập tới EC2 và có thể dùng cùng DB instance.

**💡** Security group là "tường lửa ảo" mở/đóng cổng và nguồn truy cập. Nhớ bằng **vị trí**: trong VPC → VPC SG; ngoài VPC → DB SG. Parameter Group chứa cấu hình engine; Option Group bật các tính năng tùy chọn.

---

# PHẦN 8. ƯU ĐIỂM CỦA RDS (slide 36–37)

| Ưu điểm | EN (tóm lược theo slide) | VI |
|---|---|---|
| **Easy to administer** | From project conception to deployment via Management Console, CLI or simple API calls, production-ready relational DB in minutes | Dễ quản trị: có CSDL sẵn sàng production trong vài phút qua Console/CLI/API |
| **Highly scalable** | Scale compute and storage with a few clicks or an API call, often with no downtime; launch **Read Replicas** to offload read traffic | Co giãn tính toán và lưu trữ chỉ vài cú nhấp, thường không downtime; có read replica để gánh tải đọc |
| **Available and durable** | Runs on the same reliable infrastructure as other AWS services | Chạy trên hạ tầng đáng tin cậy của AWS |
| **Fast** | Two SSD-backed storage options: one for high-performance OLTP, one cost-effective general-purpose | Hai loại lưu trữ SSD: cho OLTP hiệu năng cao hoặc đa dụng tiết kiệm |
| **Secure** | Control network access; run in **Amazon VPC** to isolate and connect to existing IT via encrypted IPsec VPN; many engines offer encryption at rest and in transit | Kiểm soát truy cập mạng; chạy trong VPC cách ly; mã hóa lúc lưu và lúc truyền |
| **Inexpensive** | (tiêu đề, slide không có nội dung chi tiết) | Chi phí thấp, trả theo mức dùng |

**💡** Liên hệ bài 02: *read replica* = cách "tăng khả năng đọc" cho web đọc nhiều; còn **Multi-AZ standby** (xuất hiện trong hình và danh sách quản trị) phục vụ **tính sẵn sàng** khi một Availability Zone gặp sự cố. Đừng nhầm: replica để tăng tải đọc, standby để dự phòng.

---

# PHẦN 9. CÁC ENGINE

## 9.1 Microsoft SQL Server on RDS (slide 38–39)
**EN** – RDS supports several versions and editions of SQL Server. Most recent supported versions listed (as of the slide): SQL Server **2017** RTM (CU13) 14.00.3049.1 (Jan 1, 2019); **2016** SP2 (CU3) 13.00.5216.0 (Sep 20, 2018); **2014** SP2 CU10 12.00.5571.0 (Jan 16, 2018); **2012** SP4 GDR 11.00.7462.6 (Jan 12, 2017); **2008**: can no longer provision new instances in any region; RDS is migrating existing instances off.
Common management tasks: Instance classes, storage and PIOPS; Multi-AZ deployments; Amazon VPC; Security groups; Backup and restore; Monitoring; Log files.
**VI** – RDS hỗ trợ nhiều phiên bản/edition SQL Server; SQL Server 2008 không còn tạo mới được. Các tác vụ quản trị thường gặp: instance class/lưu trữ/PIOPS, Multi-AZ, VPC, security group, backup/restore, giám sát, log.
**💡** Danh sách phiên bản là số liệu **tại thời điểm làm slide (khoảng đầu 2019)**; hiện nay AWS hỗ trợ các phiên bản mới hơn và đã ngừng hỗ trợ nhiều bản cũ, hãy kiểm tra tài liệu RDS hiện hành.

## 9.2 MySQL on RDS (slide 40–41)
**EN** – RDS supports major versions MySQL 8.0, 5.7, 5.6, 5.5. **Features not supported by RDS MySQL**: Authentication Plugin; Error Logging to the System Log; Group Replication Plugin; InnoDB Tablespace Encryption; MariaDB Audit Plugin (not supported for MySQL 8.0 only; supported for 5.5, 5.6, 5.7); Password Strength Plugin; Persisted system variables; Replication filters; Semisynchronous replication; Transportable tablespace; X Plugin.
**VI** – RDS hỗ trợ MySQL 8.0, 5.7, 5.6, 5.5 nhưng **không hỗ trợ** một số tính năng (liệt kê ở trên); MariaDB Audit Plugin chỉ không hỗ trợ ở 8.0.
**💡** Vì RDS là dịch vụ quản lý nên bạn **không có quyền** tùy ý cài plugin hoặc chỉnh mọi thứ như tự cài MySQL. Trước khi chuyển CSDL MySQL lên RDS phải kiểm tra DB hiện tại có dùng các tính năng này không. Số liệu phiên bản cũng là thời điểm làm slide.

## 9.3 Oracle on RDS (slide 42)
**EN** – RDS supports several versions and editions of Oracle Database: Oracle **12c** 12.2.0.1; Oracle **12c** 12.1.0.2; Oracle **11g** 11.2.0.4.
**VI** – Hỗ trợ Oracle 12c (12.2.0.1, 12.1.0.2) và 11g (11.2.0.4) – số liệu thời điểm làm slide.
*(Trang 43, cuối file PDF, là slide trống.)*

---

# PHẦN 10. SO SÁNH DYNAMODB VÀ RDS

| Tiêu chí | DynamoDB | RDS |
|---|---|---|
| Loại | NoSQL (key-value + document) | CSDL quan hệ (SQL) |
| Schema | Không cần; chỉ khai báo khóa chính | Có schema, khai báo kiểu cột |
| Engine | Dịch vụ riêng của AWS | SQL Server, MySQL, Oracle, PostgreSQL, MariaDB, Aurora |
| Truy vấn | Query theo khóa/index, Scan; API đơn giản | SQL linh hoạt, JOIN |
| Mở rộng | Tự scale theo throughput | Scale compute/storage, read replica |
| Phù hợp | Dữ liệu rất lớn, truy cập theo khóa, độ trễ thấp | Dữ liệu quan hệ phức tạp, giao dịch ACID |

**💡** Hai dịch vụ **bổ sung** cho nhau chứ không thay thế: đơn hàng/thanh toán ở RDS (cần ACID, JOIN), session/giỏ hàng/danh mục sản phẩm lượng lớn ở DynamoDB.

---

# 🎯 Tóm tắt ôn thi
1. **DynamoDB**: NoSQL được quản lý hoàn toàn, key-value + document, không cần schema (chỉ cần primary key), độ trễ vài ms, nhân bản 3 lần.
2. **Cấu trúc**: table → item → attribute; primary key = partition key (đơn) hoặc partition + sort key (kép); không null, không trùng.
3. **Index**: LSI (cùng partition key, khác sort key, tối đa 10 GB/hash key) vs GSI (khóa khác, toàn bảng, cập nhật bất đồng bộ, throughput riêng; thiếu WCU thì ghi bảng bị throttle).
4. **Query nhanh hơn Scan**; Scan đọc toàn bảng, ≤ 1 MB/lần, lọc sau khi đọc, tốn throughput theo dung lượng đã đọc.
5. **RDS**: dịch vụ CSDL quan hệ quản lý (SQL Server, MySQL, Oracle…), ưu điểm: dễ quản trị, co giãn (read replica), sẵn sàng, nhanh, bảo mật (VPC, mã hóa), rẻ; security group theo vị trí (VPC SG vs DB SG).
6. Chọn **RDS cho quan hệ/ACID/JOIN**, **DynamoDB cho quy mô lớn truy cập theo khóa**.

📝 **Bài tập (tiếng Anh)**: xem file `04-exercises-dynamodb-and-rds.md`
