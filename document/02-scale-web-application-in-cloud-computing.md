# 02. Scale-Web Application Development in Cloud Computing
**New Technology in Application Development – Bản song ngữ + giải thích**

> Quy ước: **EN** = nội dung gốc · **VI** = bản dịch · **💡** = giải thích thêm.

## Mục lục
1. Kiến trúc Web-scale IT
2. Automation (tự động hóa)
3. Scalability và Elasticity
4. Các thành phần web app trên AWS

---

# PHẦN 1. WEB-SCALE IT

## 1.1 Speed, scale and consistency
**EN** – Now, all enterprise IT organizations must adopt approaches that enable resilient, flexible infrastructure. This infrastructure can support the kind of speed, scale and consistency that business demands in the new era of web-scale IT.

**VI** – Ngày nay, mọi tổ chức IT doanh nghiệp phải áp dụng các cách tiếp cận cho phép hạ tầng **bền bỉ (resilient)** và linh hoạt. Hạ tầng này đáp ứng được **tốc độ, quy mô và tính nhất quán** mà doanh nghiệp đòi hỏi trong kỷ nguyên web-scale IT.

**💡** Ba từ khóa của cả bài: **Speed – Scale – Consistency**. "Resilient" = có sự cố một phần vẫn chạy tiếp, tự hồi phục.

## 1.2 Web-scale IT là gì?
**EN**
- Customers, inside or outside the corporate firewall, expect speed, reliability, personalized content, fast response times and great customer service.
- Fast response to demand requires infrastructure that reacts quickly to changing business needs while maintaining resiliency and reliability. This type of infrastructure is called **web-scale IT**.
- By 2017, web-scale IT will be an architectural approach in 50 percent of global enterprises, up from less than 10 percent in 2013.

**VI**
- Khách hàng, dù ở trong hay ngoài tường lửa doanh nghiệp, đều kỳ vọng tốc độ, độ tin cậy, nội dung cá nhân hóa, phản hồi nhanh và chăm sóc khách hàng tốt.
- Để phản hồi nhanh cần hạ tầng thích ứng nhanh với thay đổi nhưng vẫn bền bỉ và đáng tin cậy. Loại hạ tầng này gọi là **web-scale IT**.
- Đến 2017, web-scale IT sẽ là hướng kiến trúc ở 50% doanh nghiệp toàn cầu, tăng từ dưới 10% năm 2013.

**💡** Web-scale IT là cách các công ty như Google, Amazon, Facebook vận hành hạ tầng, nay được các doanh nghiệp thường áp dụng theo. Con số 50% là **dự báo** (thường được trích từ Gartner) cho 2017, không phải số liệu hiện tại.

## 1.3 Định nghĩa Web-Scale IT: các chiều của "scale"
**EN**
- **Size**: often measured by number of physical and virtual servers.
- **Complexity**: sophistication of the technology stack and service interdependencies.
- **People**: number of people required to maintain and support infrastructure.
- **Agility and speed**: speed = time to market; agility = ability to respond quickly as business needs change.
- Web-scale IT also means web-speed IT. Business agility is central. Companies of all sizes can adopt web-scale principles.

**VI**
- **Kích thước**: thường đo bằng số server vật lý và ảo.
- **Độ phức tạp**: mức tinh vi của technology stack và sự phụ thuộc lẫn nhau giữa các dịch vụ.
- **Nhân lực**: số người cần để bảo trì, hỗ trợ hạ tầng.
- **Tính linh hoạt và tốc độ**: tốc độ = thời gian đưa sản phẩm ra thị trường; linh hoạt = khả năng đáp ứng nhanh khi nhu cầu kinh doanh đổi.
- Web-scale IT cũng là IT "tốc độ web"; sự linh hoạt kinh doanh là trung tâm. Công ty quy mô nào cũng áp dụng được.

**💡** "Scale" không chỉ là nhiều server mà còn là **quản lý được độ phức tạp với ít người**. Hệ thống 1.000 server mà cần 500 người vận hành thì chưa phải web-scale.

## 1.4 Đặc điểm của Web-scale IT
**EN** – Characterized by: (1) open-source software and commodity hardware to create infrastructure that can be completely controlled; (2) factoring applications into resilient, independent services that use web protocols and architectural patterns; (3) eliminating the traditional silos of dev and ops; (4) adopting workflows that enable agility and speed.

**VI** – Đặc trưng bởi: (1) dùng phần mềm nguồn mở và phần cứng phổ thông để có hạ tầng kiểm soát hoàn toàn; (2) tách ứng dụng thành các dịch vụ độc lập, bền bỉ, dùng giao thức và mẫu kiến trúc web; (3) xóa bỏ ranh giới truyền thống giữa dev và ops; (4) áp dụng quy trình làm việc giúp nhanh và linh hoạt.

**💡** (2) chính là tư tưởng **microservices**; (3) chính là **DevOps**. Commodity hardware = máy chủ giá rẻ, chấp nhận hỏng và thay thế (giống triết lý Hadoop ở bài 03).

---

# PHẦN 2. AUTOMATION – TỰ ĐỘNG HÓA

## 2.1 Automation là gì?
**EN**
- Automation is a major underpinning of web-scale IT. An automation platform gives access to the patterns of success that web innovators had to develop themselves.
- When you automate infrastructure, you describe all tasks as **executable code**.
- Doing a manual task on 50, 500 or 50,000 servers is unimaginable; with automation you run the code once and all servers are configured.
- Automation platforms give a global view of the network, important for dependencies between components; scripts only give a piecemeal view.

**VI**
- Tự động hóa là nền tảng chính của web-scale IT. Dùng nền tảng tự động hóa giúp bạn có sẵn các mô hình thành công mà những đơn vị tiên phong phải tự phát triển.
- Khi tự động hóa hạ tầng, bạn mô tả mọi tác vụ thành **mã thực thi được**.
- Làm thủ công cho 50, 500 hay 50.000 server là không tưởng; với tự động hóa chỉ cần chạy code một lần, mọi server được cấu hình xong.
- Nền tảng tự động hóa cho **cái nhìn toàn cục** về mạng, quan trọng khi tính đến phụ thuộc giữa các thành phần; script đơn lẻ chỉ cho cái nhìn rời rạc.

**💡** Công cụ thực tế: Ansible, Puppet, Chef, Terraform, AWS CloudFormation. Ý tưởng này gọi là **Infrastructure as Code (IaC)**.

## 2.2 Lợi ích: Speed – Scale – Consistency

### SPEED (tốc độ)
**EN** – Replacing manual procedures with automated ones makes management more efficient; as automation gets more sophisticated, deployment rate and ease of managing resources (on-premises and cloud) increase markedly. Automated infrastructure makes techniques such as **A/B testing** possible: find out what works for customers before investing time and money. Quick response to changing business needs is essential.
**VI** – Thay thủ công bằng tự động giúp quản lý hiệu quả hơn; càng nâng cao thì tốc độ triển khai và khả năng quản lý tài nguyên (tại chỗ lẫn cloud) càng tăng. Hạ tầng tự động cho phép **A/B testing**: thử nhanh điều gì hiệu quả với khách trước khi đầu tư lớn. Phản hồi nhanh với thay đổi nhu cầu là sống còn.
**💡** A/B testing: cho 50% người dùng thấy giao diện A, 50% thấy B, rồi so sánh tỷ lệ mua hàng để chọn bản tốt hơn.

### SCALE (quy mô)
**EN** – Scale up or down in response to demand; critical for dynamic provisioning at scale; enables elastic scale on-premises, in public cloud, or hybrid.
**VI** – Mở rộng hoặc thu nhỏ theo nhu cầu; then chốt cho việc cấp phát hạ tầng động ở quy mô lớn; cho phép co giãn ở tại chỗ, public cloud hoặc hybrid.

### CONSISTENCY (nhất quán)
**EN**
- Consistency means conformance to business policies. The platform checks each server is within policy and corrects it if not.
- Makes infrastructure robust, reduces risk; standardized process for provisioning servers.
- Infrastructure as code can be tested, kept in version control, tracked, and **rolled back** to a previous version.
- A consistent environment makes migrating to the cloud easier; moving legacy applications becomes an orderly process.
- Because infrastructure is code, you can always recover it – even recreate everything from bare metal after a disaster.

**VI**
- Nhất quán nghĩa là tuân thủ chính sách của doanh nghiệp. Nền tảng kiểm tra từng server có đúng chính sách không và tự sửa nếu sai.
- Hạ tầng vững chắc hơn, giảm rủi ro; có quy trình chuẩn để cấp phát server.
- Hạ tầng viết bằng code thì kiểm thử được, lưu trong hệ quản lý phiên bản (Git…), theo dõi thay đổi và **quay lui (rollback)** nếu bản mới sai.
- Môi trường nhất quán giúp chuyển lên cloud dễ hơn; chuyển ứng dụng legacy thành quy trình có trật tự.
- Vì hạ tầng là code nên luôn khôi phục được, kể cả dựng lại toàn bộ từ phần cứng trống sau thảm họa.

**💡** Tránh hiện tượng "snowflake server" (mỗi máy cấu hình khác nhau do chỉnh tay, không ai nhớ đã làm gì).

## 2.3 Đặc điểm của một automation platform tốt
**EN** – (1) dependable view of the entire network state; (2) handles complex dependencies among nodes; (3) fault tolerant; (4) secure; (5) supports multiple platforms (Linux, Ubuntu, Windows Server) and legacy systems; (6) manages cloud resources; (7) provides a foundation for innovation.
**VI** – (1) cho cái nhìn đáng tin về trạng thái toàn mạng; (2) xử lý phụ thuộc phức tạp giữa các node; (3) chịu lỗi; (4) an toàn; (5) hỗ trợ nhiều nền tảng (Linux, Ubuntu, Windows Server) và hệ thống cũ; (6) quản lý tài nguyên cloud; (7) là nền tảng cho đổi mới.

---

# PHẦN 3. SCALABILITY VÀ ELASTICITY

## 3.1 Scalability – Khả năng mở rộng
**EN** – A desirable property of a system indicating its ability to gracefully handle increasing demand, and to increase its capacity (transactions, processing, storage, throughput) proportionally with the addition of more resources (nodes, CPU, storage, bandwidth).
**VI** – Thuộc tính mong muốn của hệ thống, thể hiện khả năng xử lý tốt nhu cầu tăng và tăng năng lực (giao dịch, xử lý, lưu trữ, thông lượng) **tỷ lệ thuận** khi thêm tài nguyên (node, CPU, lưu trữ, băng thông).

| | **Scaling up** (mở rộng dọc) | **Scaling out** (mở rộng ngang) |
|---|---|---|
| EN | Add resources to a single node | Add more nodes to the system |
| VI | Thêm tài nguyên (CPU, RAM) cho **một** máy | Thêm **nhiều máy** vào hệ thống |
| Ưu | Trong suốt với phần mềm, gần như tuyến tính, sửa nhanh vấn đề hiệu năng | Rẻ, gần như không ảnh hưởng dịch vụ, scale "vô hạn" |
| Nhược | Rủi ro, có thể ảnh hưởng dịch vụ, có thể rất đắt, không scale vô hạn | Hệ thống phải thiết kế đúng, vận hành phức tạp hơn |

**💡** Ví dụ đời thường: quán ăn đông khách. *Scale up* = thuê đầu bếp giỏi hơn, mua bếp to hơn (có trần giới hạn, đắt). *Scale out* = mở thêm nhiều chi nhánh (rẻ hơn, gần như không giới hạn nhưng phải quản lý nhiều nơi). Cloud và web-scale ưu tiên **scale out**; để scale out được, ứng dụng nên **stateless** (không lưu trạng thái trong từng server) và dùng load balancer.

## 3.2 Elasticity – Tính đàn hồi
**EN** – The ability to quickly and gracefully increase capacity by adding resources, and to quickly and gracefully release resources when required capacity decreases. In a few words: scaling capacity up and down based on demand in an almost real-time fashion.
**VI** – Khả năng tăng năng lực nhanh và êm bằng cách thêm tài nguyên, và nhanh chóng giải phóng khi nhu cầu giảm. Nói gọn: co giãn năng lực hệ thống lên/xuống theo nhu cầu gần như **theo thời gian thực**.

**💡** Phân biệt: *scalability* là hệ thống **có thể** mở rộng; *elasticity* là nó **tự động mở rộng và thu hẹp** theo tải. Elasticity giúp tiết kiệm tiền vì không giữ tài nguyên thừa.

---

# PHẦN 4. CÁC THÀNH PHẦN WEB APP TRÊN AWS

## 4.1 Tổng quan các thành phần
**EN → VI**
| Thành phần | VI | Dịch vụ AWS |
|---|---|---|
| Web/Application servers: serve dynamic pages | Máy chủ web/ứng dụng: phục vụ trang động | EC2 |
| Databases: store user data | CSDL: lưu dữ liệu người dùng | RDS, DynamoDB |
| File storage: images, videos, documents | Lưu file: ảnh, video, tài liệu | S3 |
| Computing nodes: background tasks (image conversion, video transcoding, email delivery) | Node tính toán: tác vụ nền (đổi định dạng ảnh, transcode video, gửi email) | EC2 |
| Messaging infrastructure: asynchronous, reliable communication between nodes | Hạ tầng nhắn tin: giao tiếp bất đồng bộ, tin cậy giữa các node | SQS |
| Load balancers: distribute requests | Cân bằng tải: phân phối request | Elastic Load Balancing |
| Monitoring: check everything works, track usage | Giám sát: kiểm tra hệ thống, theo dõi mức dùng | CloudWatch |

**Sơ đồ (slide 16)**: request từ người dùng vào **Elastic Load Balancer** → chia cho nhóm **EC2** (web/app) → EC2 đọc/ghi **RDS** (dữ liệu) và **S3** (file); EC2 web đẩy công việc nặng vào **SQS** → nhóm **EC2 worker** lấy việc ra xử lý. **CloudWatch** giám sát và **Auto Scaling** tự thêm/bớt EC2.

**💡** Ví dụ luồng thực tế: người dùng upload ảnh → web server lưu ảnh vào S3 và gửi message "resize ảnh X" vào SQS, trả lời người dùng ngay → worker EC2 lấy message, resize ảnh, lưu lại S3. Web không bị chậm vì việc nặng chạy nền.

## 4.2 EC2 – Máy chủ web/ứng dụng
**EN**
- EC2 is the Elastic Compute Cloud; launch virtual machines (instances) with a CLI tool or API.
- Dynamic IPs, but you can reserve fixed IPs and associate them with an instance.
- Instances are created from customizable "images" and come in many sizes (memory and CPU).
- You pay for CPU time and bandwidth.
- When an instance is turned off, you lose the data in it (volatile storage).

**VI**
- EC2 là Elastic Compute Cloud; chạy máy ảo (instance) bằng công cụ dòng lệnh hoặc API.
- IP động, nhưng có thể đặt trước IP cố định gắn vào instance.
- Instance được tạo từ "image" tùy chỉnh, có nhiều cỡ (RAM, CPU).
- Trả tiền theo thời gian CPU và băng thông.
- Tắt instance là **mất dữ liệu** bên trong (lưu trữ tạm thời).

**💡** Vì dữ liệu trong instance mất khi tắt, dữ liệu quan trọng phải để ở RDS/S3/EBS. Đây là lý do server nên **stateless**. IP cố định trên AWS gọi là Elastic IP.

## 4.3 Cơ sở dữ liệu
**RDS – Relational Database Service**
- EN: fully managed MySQL; scale CPU and storage as needed; automatically patched; supports multi-master and replication; periodic backups or a single API call; pay for CPU, dedicated primary storage, optional backup storage, bandwidth.
- VI: MySQL được quản lý hoàn toàn; scale CPU và dung lượng khi cần; tự vá lỗi; hỗ trợ multi-master và replication; backup định kỳ hoặc chỉ bằng một lệnh API; trả tiền theo CPU, dung lượng chính, backup (tùy chọn) và băng thông.

**DynamoDB – NoSQL**
- EN: fully managed, scalable data store; simple web service API, no SQL; no need to define schema in advance; scales automatically, just keep adding data; pay for CPU time, storage, bandwidth.
- VI: kho dữ liệu co giãn, quản lý hoàn toàn; API web đơn giản, không dùng SQL; không cần định nghĩa schema trước; tự scale, cứ thêm dữ liệu; trả tiền theo thời gian CPU, dung lượng và băng thông.

**💡** Chọn RDS khi cần quan hệ giữa các bảng, JOIN, giao dịch ACID; chọn DynamoDB khi cần dữ liệu cực lớn, truy cập nhanh theo khóa, cấu trúc linh hoạt (xem NoSQL trong bài 03).

## 4.4 S3, cân bằng tải, nhân bản đọc
**EN**
- S3 = Simple Storage Service; simple API (REST, SOAP) to write objects (files) in buckets (similar to directories).
- Scaling out: Elastic Load Balancing distributes requests; monitors available instances and routes to "healthy" ones; supports sticky sessions and SSL termination; pay for time and bandwidth.
- With RDS we can set up **read replicas** to scale read capacity.

**VI**
- S3 là dịch vụ lưu trữ đơn giản; API đơn giản (REST, SOAP) để ghi object (file) vào bucket (tương tự thư mục).
- Mở rộng ứng dụng: Elastic Load Balancing phân phối request; theo dõi các instance còn hoạt động và định tuyến tới instance "khỏe"; hỗ trợ sticky session và SSL termination; trả tiền theo thời gian và băng thông.
- Với RDS có thể tạo **bản sao chỉ đọc (read replica)** để tăng khả năng đọc.

**💡** *Sticky session*: giữ một người dùng luôn vào cùng một server (hữu ích nếu server giữ session). *SSL termination*: load balancer giải mã HTTPS, server phía sau chỉ xử lý HTTP thường, đỡ tốn CPU. *Read replica*: phù hợp web đọc nhiều hơn ghi; ghi vẫn vào DB chính.

## 4.5 Enabling Elasticity – Bật tính đàn hồi
**EN** – With AWS CloudWatch we can monitor server usage in real time: CPU, disk and network for EC2 instances and databases. This information enables **Auto Scaling**: automatically scale EC2 capacity up or down according to conditions you define (average CPU utilization, network activity, disk utilization). New EC2 instances are automatically added to or removed from the Elastic Load Balancer.

**VI** – Với CloudWatch, ta giám sát mức dùng server theo thời gian thực: CPU, ổ đĩa và mạng của EC2 và database. Thông tin này kích hoạt **Auto Scaling**: tự động tăng/giảm số EC2 theo điều kiện bạn định nghĩa (CPU trung bình, hoạt động mạng, mức dùng đĩa). Instance mới tự động được thêm vào hoặc gỡ khỏi Elastic Load Balancer.

**💡** Ví dụ quy tắc: "nếu CPU trung bình > 70% trong 5 phút thì thêm 2 instance; nếu < 30% thì bớt 1". Chuỗi hoàn chỉnh: **CloudWatch đo → Auto Scaling quyết định → EC2 thêm/bớt → ELB phân phối tải**.

---

# 🎯 TÓM TẮT ÔN THI
1. Web-scale IT: nhanh, bền bỉ, linh hoạt; dùng open source + commodity hardware, microservices, DevOps.
2. Automation = hạ tầng là code → **speed, scale, consistency** (rollback, version control, khôi phục).
3. Scale up (dọc, một máy mạnh hơn) vs scale out (ngang, thêm nhiều máy); **elasticity** = tự co giãn theo nhu cầu.
4. Web app trên AWS: **ELB → EC2 → RDS/DynamoDB + S3, SQS cho tác vụ nền, CloudWatch + Auto Scaling cho co giãn**.

---
📝 **Bài tập tự luyện bài này**: xem file `02-bai-tap-scale-web-application.md`
