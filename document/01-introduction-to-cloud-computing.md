# 01. Introduction to Cloud Computing
**New Technology in Application Development – Bản song ngữ + giải thích**

> Quy ước: **EN** = nội dung gốc trên slide · **VI** = bản dịch · **💡** = giải thích thêm.

## Mục lục
1. Khái niệm Cloud Computing
2. Năm đặc tính thiết yếu
3. Mô hình dịch vụ (IaaS / PaaS / SaaS / XaaS)
4. Mô hình triển khai (Public / Private / Community / Hybrid)
5. Các nhà cung cấp public cloud
6. Amazon Web Services (AWS)
7. Kiến trúc mẫu, Free Tier, Training

---

# PHẦN 1. KHÁI NIỆM CLOUD COMPUTING

## 1.1 What is Cloud Computing? – Định nghĩa theo góc nhìn khách hàng
**EN**
- Anytime, anywhere, with any device, accessing any services
- How many of them do you still store on your local computer? Email, calendars and contacts, photo/video sharing, document sharing, or anything?

**VI**
- Bất cứ lúc nào, ở bất cứ đâu, bằng bất kỳ thiết bị nào, truy cập bất kỳ dịch vụ nào.
- Bạn còn lưu bao nhiêu thứ trong số này trên máy tính cá nhân? Email, lịch và danh bạ, chia sẻ ảnh/video, chia sẻ tài liệu, hay bất cứ thứ gì?

**💡** Bạn đã dùng cloud hằng ngày mà không để ý: Gmail, Google Drive, Google Photos, iCloud, Zalo/Facebook lưu ảnh… Dữ liệu nằm trên server của nhà cung cấp, thiết bị nào đăng nhập cũng thấy.

## 1.2 Định nghĩa theo góc nhìn doanh nghiệp
**EN**
- Key characteristics: universal access; scalable services (the infrastructure manages scaling, not applications; elasticity: expenses only incurred when needed); new application service models: XaaS = X as a Service, pay-as-you-go.

**VI**
- Đặc điểm chính: truy cập phổ quát; dịch vụ co giãn được (hạ tầng lo việc scale, không phải ứng dụng; tính **đàn hồi**: chỉ tốn chi phí khi thực sự cần); các mô hình dịch vụ mới: XaaS = "X như một dịch vụ", trả tiền theo mức dùng.

**💡** Trước đây công ty phải mua server (chi phí đầu tư lớn, CAPEX). Với cloud, thuê khi cần và trả theo giờ dùng (OPEX). Ví dụ: web bán hàng chỉ cần nhiều server vào dịp Black Friday, sau đó trả lại.

## 1.3 Cloud như một tiện ích (utility)
**EN** – "Making computing resources available as a utility service, just like the National Electricity Grid." Electricity: available through a well-defined interface; everywhere and for many devices; power output scales on demand; no need to know how/where it's generated; reliable; low capital expenditure for consumers; pay for what you use.

**VI** – "Cung cấp tài nguyên tính toán như một dịch vụ tiện ích, giống lưới điện quốc gia." Điện: có qua một giao diện chuẩn (ổ cắm); ở mọi nơi, cho nhiều thiết bị; công suất co giãn theo nhu cầu; không cần biết được sản xuất ở đâu, thế nào; ổn định; người dùng ít phải đầu tư ban đầu; dùng bao nhiêu trả bấy nhiêu.

**💡** Bạn cắm đèn vào ổ điện chứ không tự xây nhà máy điện. Cloud cũng vậy: bạn gọi API để lấy CPU/lưu trữ, không cần tự xây data center.

## 1.4 Định nghĩa của NIST
**EN** – Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (networks, servers, storage, applications, services) that can be rapidly provisioned and released with minimal management effort or service provider interaction.

**VI** – Cloud computing là mô hình cho phép truy cập mạng ở mọi nơi, thuận tiện, theo yêu cầu, tới một **kho tài nguyên dùng chung** có thể cấu hình (mạng, máy chủ, lưu trữ, ứng dụng, dịch vụ), cấp phát và thu hồi nhanh với rất ít công sức quản lý hay tương tác với nhà cung cấp.

**💡** NIST (Viện Tiêu chuẩn và Công nghệ Hoa Kỳ) là định nghĩa chuẩn được trích nhiều nhất. Mô hình NIST gồm **5 đặc tính, 3 mô hình dịch vụ, 4 mô hình triển khai** – cũng chính là cấu trúc của bài này.

## 1.5 Kiến trúc Cloud Computing (slide 9–10)
**EN/Hình** – Client (browser, mobile) → Interface layer → Application layer → Database layer → Cloud services / Cloud runtime → Infrastructure & Storage, tất cả do một *controller* quản lý. Slide 10 chia thành 3 tầng: SaaS (Application) / PaaS (Security Identity, Integration Workflow, Application Grid, UI Services, Database Grid) / IaaS (Virtual Machine, Virtual Storage, Virtual Network).

**VI** – Người dùng đi qua các tầng giao diện, ứng dụng, cơ sở dữ liệu, xuống dịch vụ/runtime của cloud rồi tới hạ tầng và lưu trữ thật.

**💡** Có thể hình dung như chồng bánh: IaaS là đáy (máy ảo, ổ đĩa, mạng), PaaS xây trên đó (môi trường chạy code, DB), SaaS ở trên cùng (ứng dụng hoàn chỉnh cho người dùng cuối).

---

# PHẦN 2. NĂM ĐẶC TÍNH THIẾT YẾU (5 Essential Characteristics)

| # | EN | VI | 💡 Ví dụ |
|---|---|---|---|
| 1 | On-demand self-service | Tự phục vụ theo yêu cầu | Đăng ký và bật một máy chủ EC2 trong vài phút, không cần gọi điện cho nhà cung cấp |
| 2 | Broad network access | Truy cập mạng rộng rãi | Dùng điện thoại, laptop, tablet đều vào được dịch vụ |
| 3 | Resource pooling | Gộp chung tài nguyên | Nhiều khách hàng dùng chung một cụm server (multi-tenant) nhưng dữ liệu tách biệt |
| 4 | Rapid elasticity | Co giãn nhanh | Traffic tăng đột biến thì tự thêm server, hết thì thu lại |
| 5 | Measured service | Dịch vụ đo lường được (pay per use) | Hóa đơn tính theo giờ CPU, GB lưu trữ, GB băng thông |

**EN chi tiết → VI**
- *On-demand self-service*: A consumer can unilaterally provision computing capabilities (server time, network storage) as needed, automatically, without human interaction with each provider. → Người dùng **tự đơn phương** cấp phát năng lực tính toán (thời gian server, lưu trữ mạng) khi cần, tự động, không cần người của nhà cung cấp can thiệp.
- *Broad network access*: Capabilities are available over the network and accessed through standard mechanisms that promote use by heterogeneous thin or thick client platforms. → Dịch vụ có sẵn qua mạng, truy cập bằng cơ chế chuẩn, dùng được từ nhiều loại thiết bị (thin client như trình duyệt, thick client như ứng dụng cài đặt).
- *Resource pooling*: Provider's resources are pooled to serve multiple consumers; dynamically assigned and reassigned by demand; customer generally doesn't care where resources are located but should be aware of risks if offshore. → Tài nguyên của nhà cung cấp được gộp để phục vụ nhiều khách; cấp phát/thu hồi động theo nhu cầu; khách thường không cần biết vị trí vật lý nhưng cần lưu ý rủi ro nếu dữ liệu đặt ở nước ngoài.
- *Rapid elasticity*: Capabilities can be expanded or released automatically (more CPU, more users); appears seamless, limitless to the customer. → Năng lực mở rộng/thu hồi tự động; với khách hàng trông như không giới hạn.
- *Measured service*: Customers are charged for what they use; a metering concept lets usage be monitored, controlled, reported – transparent to both sides. → Tính phí theo mức dùng thực tế; có cơ chế đo đếm (metering) để theo dõi, kiểm soát, báo cáo, minh bạch cho cả hai bên.

**💡** *Resource pooling* vs *Rapid elasticity* hay bị nhầm: pooling là "nhiều người dùng chung một kho", elasticity là "kho đó co giãn theo nhu cầu từng người".

---

# PHẦN 3. MÔ HÌNH DỊCH VỤ (Service Models)

| Mô hình | EN | VI | Ví dụ |
|---|---|---|---|
| **SaaS** (Consume) | End-to-end IT solution hosted on cloud, provided by a service provider on subscription basis | Giải pháp IT trọn gói đặt trên cloud, thuê bao theo kỳ | Google Docs, Salesforce, QuickBooks, Groupon |
| **PaaS** (Build) | Application platform hosted on cloud, provided by service providers for developing solutions | Nền tảng để phát triển và chạy ứng dụng | Heroku, Force.com, Google Apps, MS Azure |
| **IaaS** (Host) | Cloud infrastructure provided to the client for deploying application platform, building solutions, using as data center | Hạ tầng (máy ảo, lưu trữ, mạng) thuê để tự dựng nền tảng, như một data center ảo | Amazon EC2 |

**💡 Ai quản lý cái gì?**
- IaaS: bạn quản lý hệ điều hành, runtime, ứng dụng; nhà cung cấp lo phần cứng.
- PaaS: bạn chỉ lo code và dữ liệu; nhà cung cấp lo cả OS và runtime.
- SaaS: bạn chỉ dùng; nhà cung cấp lo tất cả.
- Mẹo nhớ: **Host – Build – Consume** (IaaS – PaaS – SaaS).

## Everything as a Service (XaaS)
**EN** – Everything as a service (EaaS, XaaS, *aaS) is a concept of being able to call up re-usable, fine-grained software components across a network. It is a subset of cloud computing. The most common and successful example is SaaS; the "as a service" moniker has been associated with many other functions including communication, infrastructure and platforms.

**VI** – XaaS là khái niệm có thể gọi các thành phần phần mềm nhỏ, tái sử dụng được qua mạng. Nó là tập con của cloud computing. Ví dụ phổ biến và thành công nhất là SaaS; hậu tố "as a service" còn gắn với nhiều chức năng khác như truyền thông, hạ tầng, nền tảng.

Một số biến thể (slide 16): AaaS Architecture, BaaS Business, CaaS Computing, DaaS Data, DBaaS Database, EaaS Ethernet, FaaS Frameworks, GaaS Globalization/Governance, HaaS Hardware, IMaaS Information, **IaaS Infrastructure**, IDaaS Identity, LaaS Lending, MaaS Mashups, OaaS Organization/Operations, **SaaS Software**, **PaaS Platform**, TaaS Technology/Testing, VaaS Voice.

**💡** Chỉ cần nắm chắc 3 cái in đậm (IaaS, PaaS, SaaS); phần còn lại chỉ để thấy xu hướng "cái gì cũng thành dịch vụ".

---

# PHẦN 4. MÔ HÌNH TRIỂN KHAI (Deployment Models)

| Mô hình | EN | VI | Ví dụ |
|---|---|---|---|
| **Public** | Resources available to the general public over the internet on pay-as-you-go basis | Tài nguyên mở cho công chúng qua Internet, trả theo mức dùng | Amazon EC2, IBM |
| **Private** | Resources managed and used by one organization | Tài nguyên do một tổ chức tự quản lý và dùng riêng | MS Azure (private), HP Data Centers |
| **Community** | Resources shared by several organizations with common concerns | Chia sẻ giữa nhiều tổ chức có mối quan tâm chung | Google GovCloud cho hội đồng thành phố LA |
| **Hybrid** | Resources partly managed by the provider, partly by the organization | Một phần do nhà cung cấp, một phần do tổ chức quản lý | Kết hợp private + public |

**EN (slide 18)** – Public cloud: services delivered via the Internet from a third party; example Amazon. Private cloud: services managed within the organization; fewer restrictions on network bandwidth, fewer security exposures and legal requirements compared with public cloud; example HP Data Centers.

**VI** – Public: dịch vụ do bên thứ ba cung cấp qua Internet. Private: dịch vụ do chính tổ chức quản lý; ít hạn chế băng thông, ít rủi ro bảo mật và ràng buộc pháp lý hơn public.

**💡** Chọn private khi dữ liệu nhạy cảm (ngân hàng, y tế); chọn public cho tính linh hoạt và chi phí; **hybrid** phổ biến nhất: dữ liệu nhạy cảm giữ nội bộ, phần đột biến tải đẩy lên public cloud (gọi là *cloud bursting*). SME trong sơ đồ slide 19 là doanh nghiệp vừa và nhỏ kết nối tới cloud qua mạng.

---

# PHẦN 5. CÁC NHÀ CUNG CẤP PUBLIC CLOUD

## Amazon
**EN** – EC2: virtual servers for rent, called Amazon Machine Images (AMIs), based on Xen, priced per hour from $0.085 to $1. S3: Simple Storage Service, up to $0.18 per GB storage, from $0.10 per GB transfer, via REST, SOAP, BitTorrent.
**VI** – EC2: máy chủ ảo cho thuê (AMI), dựa trên Xen, giá theo giờ từ 0,085 đến 1 USD. S3: dịch vụ lưu trữ đơn giản, tới 0,18 USD/GB lưu trữ, từ 0,10 USD/GB truyền dữ liệu, truy cập qua REST, SOAP, BitTorrent.
**💡** Giá trong slide là số liệu cũ (thời điểm làm slide), giá hiện tại khác; mục đích là minh họa mô hình tính tiền theo giờ và theo GB. AMI là "ảnh đĩa" dùng làm khuôn tạo máy ảo.

## Google
**EN** – A web application development framework and hosting solution rolled into one, using Google's infrastructure (servers + storage: BigTable). Charges: 500MB storage, up to 5 million page views/month, 10 applications per developer account free; pay for extension. Python/Java and GAE SDK.
**VI** – Framework phát triển web kèm hosting trong một, chạy trên hạ tầng Google (server + BigTable). Gói miễn phí: 500MB lưu trữ, tới 5 triệu lượt xem trang/tháng, 10 ứng dụng/tài khoản; vượt thì trả phí. Dùng Python/Java và GAE SDK.
**💡** Đây là **Google App Engine (GAE)** – ví dụ điển hình của **PaaS**: bạn chỉ viết code, Google lo server và scale.

## Microsoft Azure
**EN** – Released Feb 2010. A cloud service operating system supporting service development/hosting/management: .Net Services, SQL Services, Live Services.
**VI** – Ra mắt tháng 2/2010. Là "hệ điều hành dịch vụ cloud" hỗ trợ phát triển/lưu trữ/quản lý dịch vụ: .Net Services, SQL Services, Live Services.

---

# PHẦN 6. AMAZON WEB SERVICES (AWS)

## 6.1 Tổng quan
**EN** – Mission: enable businesses and developers to use web services ("the cloud") to build scalable, sophisticated applications. AWS is Amazon's umbrella description of its web-based technology services, mainly infrastructure: EC2, S3, SQS, CloudFront, SimpleDB. AWS is a comprehensive platform offering compute power, storage, content delivery… to deploy applications cost-effectively with flexibility, scalability, reliability. Self-service lets you proactively address internal plans and react to external demands.

**VI** – Sứ mệnh: giúp doanh nghiệp và lập trình viên dùng dịch vụ web ("cloud") để xây ứng dụng co giãn, phức tạp. AWS là tên chung cho các dịch vụ công nghệ trên web của Amazon, chủ yếu là hạ tầng. AWS là nền tảng toàn diện cung cấp sức mạnh tính toán, lưu trữ, phân phối nội dung… để triển khai ứng dụng tiết kiệm, linh hoạt, co giãn, đáng tin cậy. Tự phục vụ giúp bạn chủ động theo kế hoạch nội bộ và đáp ứng nhu cầu bên ngoài.

**Platform overview (slide 25)**: Deployment & Administration → App Services → Compute / Storage / Database → Networking → AWS Global Infrastructure.
**Global infrastructure (slide 26)**: các **Region** (GovCloud, US West Bắc California và Oregon, US East Bắc Virginia, South America São Paulo, EU Ireland, Asia Pacific Singapore và Tokyo) cùng các **Edge Location**.
**💡** Region = cụm data center ở một khu vực địa lý; chọn region gần người dùng để giảm độ trễ và theo luật lưu trữ dữ liệu. Edge location là điểm đệm nội dung (CloudFront) gần người dùng hơn.

## 6.2 Storage – Lưu trữ
| Dịch vụ | EN | VI | 💡 |
|---|---|---|---|
| **S3** | Storage for the Internet, HTTP access; store/retrieve any amount of data anytime, anywhere; highly scalable, reliable, fast, durable (99.9999999%) | Lưu trữ cho Internet, truy cập HTTP; lưu/lấy lượng dữ liệu bất kỳ từ bất cứ đâu; độ bền mặc định 99,9999999% | Lưu object (ảnh, video, backup) trong bucket; "9 con số 9" nghĩa là gần như không bao giờ mất dữ liệu |
| **EBS** | Block storage volumes for EC2; attach to running instance as block device; persists independently of instances; snapshots stored in S3 | Ổ đĩa dạng block cho EC2; gắn vào instance như một ổ đĩa; tồn tại độc lập với instance; snapshot lưu trong S3 | Giống "ổ cứng gắn ngoài" của máy ảo; tắt máy ảo, ổ vẫn còn |
| **Storage Gateway** | Backup on-premises data to AWS; snapshots in S3 for backup and disaster recovery; software appliance, no change to on-premises architecture | Sao lưu dữ liệu tại chỗ lên AWS; snapshot ở S3 để backup và khôi phục thảm họa; là phần mềm, không phải đổi kiến trúc nội bộ | Cầu nối giữa hệ thống trong công ty và cloud |

Hình còn có: EFS (file system dùng chung), Glacier (lưu trữ dài hạn, rất rẻ), Snowball (thiết bị vật lý chuyển dữ liệu khối lượng lớn).

## 6.3 Compute – Tính toán
| Dịch vụ | EN | VI | 💡 |
|---|---|---|---|
| **EC2** | Resizable compute capacity; complete control; boot new instances in minutes; scale as needed; pay only for what you use | Năng lực tính toán thay đổi kích thước được; toàn quyền kiểm soát; khởi tạo máy mới trong vài phút; trả tiền theo mức dùng | Máy ảo trên cloud, dịch vụ nền tảng của AWS |
| **EMR** | Process vast amounts of data cost-effectively; hosted Hadoop framework | Xử lý lượng dữ liệu rất lớn tiết kiệm; dùng Hadoop được host sẵn | Dành cho Big Data (xem bài 03) |
| **Auto Scaling** | Scale EC2 capacity automatically; suited to variable usage; no additional charge | Tự động co giãn EC2; hợp với ứng dụng có tải biến động; không tính phí thêm | Tải tăng thì tự thêm máy, giảm thì bớt |
| **Elastic Load Balancing** | Routes/load-balances HTTP, HTTPS, TCP to EC2; health checks remove failing instances; grows/shrinks with traffic; integrates with Auto Scaling; single CNAME as stable DNS entry | Định tuyến và cân bằng tải HTTP, HTTPS, TCP tới EC2; kiểm tra sức khỏe để loại máy lỗi; tự co giãn theo traffic; tích hợp Auto Scaling; một CNAME làm điểm vào ổn định cho DNS | "Người điều phối" chia request đều cho các server |

Hình còn có: ECR, ECS (container), Lightsail, Batch, Elastic Beanstalk, Lambda.

## 6.4 Database – Cơ sở dữ liệu
| Dịch vụ | EN | VI | 💡 |
|---|---|---|---|
| **DynamoDB** | Fully-managed NoSQL; store any amount of data; easily provision request capacity per table; fast, predictable performance | NoSQL quản lý hoàn toàn; lưu không giới hạn; dễ chỉnh năng lực request cho từng bảng; hiệu năng nhanh, ổn định | Key-value/document, scale rất lớn |
| **SimpleDB** | Data indexing and querying; no schema, automatic indexing; removes burden of modeling, index maintenance, tuning; real-time lookup | Lập chỉ mục và truy vấn; không schema, tự index; bỏ gánh nặng mô hình hóa, bảo trì index, tuning; tra cứu real-time | Dịch vụ cũ, đơn giản hơn DynamoDB |
| **RDS** | Cost-efficient, resizable; manages admin tasks; full MySQL, Oracle or SQL Server; existing code/tools work; auto patching and backup | Tiết kiệm, đổi kích thước được; lo các việc quản trị; dùng đủ MySQL, Oracle, SQL Server; code/công cụ cũ chạy bình thường; tự vá lỗi và backup | CSDL quan hệ (SQL) do AWS quản lý, bạn không phải cài đặt hay admin |

Hình còn có: ElastiCache (cache bộ nhớ), Redshift (data warehouse), AWS DMS (di chuyển CSDL).

## 6.5 Networking & Content Delivery
| Dịch vụ | EN | VI | 💡 |
|---|---|---|---|
| **VPC** | Provision a private, isolated section of AWS Cloud with a virtual network you define; topology like a traditional datacenter; control IP range, subnets, route tables, gateways | Tạo vùng riêng, cách ly trong AWS với mạng ảo do bạn định nghĩa; giống mạng datacenter truyền thống; tự chọn dải IP, subnet, bảng định tuyến, gateway | "Mạng LAN riêng" của bạn trên cloud |
| **Route 53** | Route end users to Internet applications; answers DNS queries with low latency via global DNS servers | Điều hướng người dùng tới ứng dụng; trả lời truy vấn DNS độ trễ thấp qua mạng DNS toàn cầu | Dịch vụ DNS (đổi tên miền thành IP); số 53 là cổng DNS |
| **CloudFront** | Content delivery with low latency, high transfer speeds, no commitments; global edge locations; download, streaming, live streaming | Phân phối nội dung độ trễ thấp, tốc độ cao, không ràng buộc; mạng edge toàn cầu; hỗ trợ download, streaming, live | CDN: lưu bản sao nội dung gần người dùng nên tải nhanh hơn |

## 6.6 Application Services
- **SWF** – Run application workflows and business processes; manage processes across cloud, mobile, on-premises; any language for workflow logic. → Chạy workflow và quy trình nghiệp vụ; quản lý xuyên cloud, di động, tại chỗ; dùng ngôn ngữ bất kỳ.
- **SNS** – Set up, operate, send notifications; publish a message and instantly deliver to subscribers or applications. → Thiết lập và gửi thông báo; phát một message và gửi ngay tới các bên đăng ký. **💡** Mô hình publish/subscribe (như push notification).
- **SQS** – Hosted queue storing messages as they travel between computers; moves data between distributed components. → Hàng đợi message lưu thông điệp khi chuyển giữa các máy; chuyển dữ liệu giữa các thành phần phân tán. **💡** Giúp các thành phần giao tiếp **bất đồng bộ**: bên gửi cứ ném vào queue, bên nhận xử lý khi sẵn sàng.

## 6.7 Deployment & Management
- **Elastic Beanstalk (beta)** – Handles deployment details (capacity provisioning, load balancing, auto-scaling, health monitoring); full control retained; runs existing PHP apps unchanged. → Tự lo chi tiết triển khai; bạn vẫn toàn quyền kiểm soát tài nguyên; chạy được ứng dụng PHP hiện có không đổi code. **💡** Upload code là chạy, gần với PaaS.
- **CloudFormation** – Create templates of a stack of resources; deploy from template with runtime parameters; CloudFormer generates templates from running environments. → Tạo template mô tả cả bộ tài nguyên; triển khai từ template; CloudFormer sinh template từ môi trường đang chạy. **💡** Đây là **Infrastructure as Code** (xem bài 02).
- **CloudWatch** – Visibility into resource utilization, performance, demand patterns; metrics like CPU, disk, network; custom metrics; via Console, API, SDK, CLI. → Giám sát mức dùng tài nguyên, hiệu năng; các chỉ số CPU, ổ đĩa, mạng; chỉ số tùy chỉnh. **💡** Dữ liệu CloudWatch là đầu vào cho Auto Scaling.
- **IAM** – Create users and groups with restricted access to specific resources and APIs; user-specific credentials; identity federation with corporate directory. → Tạo user/group với quyền giới hạn; thông tin đăng nhập riêng; liên kết danh tính với thư mục công ty. **💡** Nguyên tắc **least privilege**: chỉ cấp quyền tối thiểu cần thiết.

Hình còn có: CodeStar/Commit/Build/Deploy/Pipeline (CI/CD), X-Ray, CloudTrail (ghi log hành động), Config, OpsWorks, Service Catalog, Trusted Advisor.

## 6.8 Analytics, AI, Mobile, IoT, SDK
- **Analytics**: Athena, EMR, CloudSearch, Elasticsearch, Kinesis (xử lý stream), Redshift, QuickSight (BI), Data Pipeline, Glue.
- **Other**: Artificial Intelligence, Mobile Services, **IoT** (kết nối thiết bị, rule, shadow, giao thức MQTT/HTTP, Alexa/Echo, Lambda).
- **SDKs**: Android, iOS, Java, JavaScript, .NET, Node.js, PHP, Python (boto), Ruby, Xamarin, CLI, plugin cho Eclipse/Visual Studio/PowerShell. **💡** SDK để gọi dịch vụ AWS từ code bằng ngôn ngữ bạn dùng.

---

# PHẦN 7. KIẾN TRÚC MẪU & FREE TIER

## Sample Architecture – Web Application Design
**EN** – A typical web application could need: compute power, storage for images/music, content distribution, database storage, messaging between components, payment options for e-commerce, load balancing.
**VI** – Web app điển hình cần: sức tính toán, lưu trữ ảnh/nhạc, phân phối nội dung, lưu CSDL, nhắn tin giữa các thành phần, thanh toán thương mại điện tử, cân bằng tải.

| Nhu cầu | Dịch vụ AWS |
|---|---|
| Compute power | EC2 |
| Storage images, music | S3 |
| Content distribution | CloudFront |
| Database | EBS, DynamoDB, RDS |
| Messaging | SQS |
| Payment e-commerce | FPS (Flexible Payments Service) |
| Load balancing | Elastic Load Balancing |

## AWS Free Tier
- **12 tháng miễn phí**: EC2 750 giờ/tháng; S3 5GB standard; EFS 5GB.
- **Luôn miễn phí**: Lambda 1 triệu request/tháng; DynamoDB 25GB; KMS 20.000 request.

**💡** 750 giờ/tháng ≈ chạy 1 instance nhỏ liên tục cả tháng (24 × 31 = 744 giờ). Hạn mức có thể thay đổi, kiểm tra trang AWS Free Tier hiện hành trước khi dùng.

## AWS Training and Certification
Bắt đầu học (labs/video giới thiệu) · Thực hành với online lab · Tham gia lớp học với instructor · Lấy chứng chỉ AWS Certified.

---

# 🎯 TÓM TẮT ÔN THI
1. **5 đặc tính**: on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.
2. **3 service model**: IaaS (hạ tầng, ví dụ EC2) – PaaS (nền tảng, ví dụ App Engine) – SaaS (phần mềm, ví dụ Google Docs).
3. **4 deployment model**: public, private, community, hybrid.
4. **Ba nhóm dịch vụ AWS cốt lõi**: EC2 (compute), S3 (storage), RDS/DynamoDB (database); cộng ELB + Auto Scaling + CloudWatch để co giãn.

---
📝 **Bài tập tự luyện bài này**: xem file `01-bai-tap-cloud-computing.md`
