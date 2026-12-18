# Bài tập 01 – Introduction to Cloud Computing

**Cấu trúc**: A. Trắc nghiệm (16 câu) · B. Trả lời ngắn (8 câu) · C. Tổng hợp / tình huống (3 câu) · Đáp án ở cuối file.
Làm bài trước, chỉ xem đáp án sau cùng.

---

## A. TRẮC NGHIỆM (chọn 1 đáp án đúng nhất)

**Câu 1.** Một startup muốn chạy ứng dụng web: chỉ cần upload code, không muốn quản lý hệ điều hành hay runtime. Mô hình dịch vụ phù hợp nhất?
- A. IaaS
- B. PaaS
- C. SaaS
- D. Private cloud

**Câu 2.** "Tài nguyên của nhà cung cấp được gộp lại để phục vụ nhiều khách hàng và được cấp phát/thu hồi động theo nhu cầu" là đặc tính nào của NIST?
- A. On-demand self-service
- B. Broad network access
- C. Resource pooling
- D. Measured service

**Câu 3.** Một bệnh viện muốn giữ hồ sơ bệnh nhân trong hệ thống nội bộ, nhưng cần thuê thêm năng lực tính toán trên Internet vào mùa cao điểm. Mô hình triển khai nào?
- A. Public cloud
- B. Private cloud
- C. Community cloud
- D. Hybrid cloud

**Câu 4.** Hóa đơn cloud được tính theo số giờ CPU và số GB băng thông đã dùng. Đây là đặc tính:
- A. Measured service
- B. Rapid elasticity
- C. Resource pooling
- D. Broad network access

**Câu 5.** Instance EC2 bị tắt thì dữ liệu bên trong mất. Dịch vụ nào cung cấp ổ đĩa dạng block, gắn vào instance và tồn tại độc lập với instance?
- A. Amazon S3
- B. Amazon EBS
- C. Amazon CloudFront
- D. Amazon SQS

**Câu 6.** Dịch vụ nào lưu trữ object (ảnh, video, backup) trong "bucket", truy cập qua HTTP, độ bền mặc định 99,9999999%?
- A. Amazon EBS
- B. AWS Storage Gateway
- C. Amazon S3
- D. Amazon RDS

**Câu 7.** Để người dùng ở xa tải nội dung nhanh hơn nhờ lưu bản sao tại các edge location, dùng dịch vụ:
- A. Amazon CloudFront
- B. Amazon VPC
- C. AWS CloudFormation
- D. Amazon SNS

**Câu 8.** Cần tạo user/group, chỉ cấp quyền tối thiểu vào những tài nguyên và API cụ thể. Dùng dịch vụ:
- A. Amazon CloudWatch
- B. AWS CloudTrail
- C. Elastic Beanstalk
- D. AWS IAM

**Câu 9.** Hai thành phần của hệ thống cần giao tiếp **bất đồng bộ**, tin cậy: bên gửi ném message vào hàng đợi, bên nhận xử lý khi sẵn sàng. Dịch vụ phù hợp:
- A. Amazon SNS
- B. Amazon SQS
- C. Amazon Route 53
- D. Amazon EBS

**Câu 10.** Phát biểu nào sau đây **SAI**?
- A. SaaS cung cấp ứng dụng hoàn chỉnh theo thuê bao, ví dụ Google Docs.
- B. IaaS cho phép thuê hạ tầng để tự dựng nền tảng ứng dụng.
- C. Elasticity chỉ có nghĩa là thêm tài nguyên khi tải tăng, không cần giải phóng khi tải giảm.
- D. Private cloud do một tổ chức quản lý và sử dụng.

**Câu 11.** Bạn thuê một máy ảo, tự cài hệ điều hành và cơ sở dữ liệu như một data center ảo. Đây là:
- A. IaaS
- B. PaaS
- C. SaaS
- D. XaaS chỉ dành cho phần mềm

**Câu 12.** Salesforce.com và QuickBooks điển hình cho mô hình:
- A. IaaS
- B. PaaS
- C. Community cloud
- D. SaaS

**Câu 13.** Dịch vụ DNS của AWS trả lời truy vấn tên miền với độ trễ thấp qua mạng toàn cầu là:
- A. Amazon CloudFront
- B. Amazon VPC
- C. Amazon Route 53
- D. AWS Direct Connect

**Câu 14.** Về hạ tầng toàn cầu của AWS, phát biểu đúng là:
- A. Edge location là nơi đặt các data center chính chạy EC2 và RDS.
- B. Region là vùng địa lý chứa các data center; edge location chủ yếu để đưa nội dung gần người dùng (CloudFront).
- C. Mỗi quốc gia chỉ có đúng một region.
- D. Region chỉ phục vụ khách hàng chính phủ.

**Câu 15.** Xếp theo mức kiểm soát của khách hàng **từ cao xuống thấp**:
- A. IaaS > PaaS > SaaS
- B. SaaS > PaaS > IaaS
- C. PaaS > IaaS > SaaS
- D. SaaS > IaaS > PaaS

**Câu 16.** Ứng dụng cần JOIN nhiều bảng và giao dịch ACID cho đơn hàng; một module khác lưu dữ liệu rất lớn, truy cập theo khóa, không muốn khai báo schema trước. Lựa chọn hợp lý trên AWS?
- A. Cả hai dùng DynamoDB
- B. Cả hai dùng S3
- C. Cả hai dùng RDS
- D. Đơn hàng dùng RDS, module dữ liệu lớn dùng DynamoDB

---

## B. TRẢ LỜI NGẮN (2–4 câu mỗi ý)

**B1.** Nêu 5 đặc tính thiết yếu của cloud computing theo NIST, mỗi đặc tính một câu giải thích.

**B2.** So sánh public, private, community và hybrid cloud. Cho một ví dụ tình huống nên chọn hybrid.

**B3.** Với IaaS, PaaS, SaaS: nhà cung cấp quản lý phần nào, khách hàng quản lý phần nào? Cho 1 ví dụ cho mỗi loại.

**B4.** Vì sao AWS chia hạ tầng thành Region và Edge Location? Khi chọn region cho ứng dụng cần cân nhắc những gì?

**B5.** Phân biệt Amazon S3 và Amazon EBS (loại lưu trữ, cách truy cập, khi nào dùng).

**B6.** Giải thích phép so sánh "cloud giống lưới điện quốc gia" bằng ít nhất 3 điểm tương đồng.

**B7.** Hãy nêu vai trò của CloudWatch, Auto Scaling và Elastic Load Balancing, và chúng phối hợp với nhau thế nào để ứng dụng chịu được tải tăng.

**B8.** Khi nào chọn RDS, khi nào chọn DynamoDB? Nêu ít nhất 2 tiêu chí.

---

## C. TỔNG HỢP / TÌNH HUỐNG

**C1. Hệ thống bán vé concert.** Mỗi lần mở bán, lượng truy cập tăng gấp hàng chục lần trong vài phút rồi giảm. Hãy:
1. Đề xuất kiến trúc trên AWS (liệt kê dịch vụ cho: web server, cơ sở dữ liệu, ảnh/poster, phân phối nội dung, tác vụ nền như gửi email vé, giám sát).
2. Chỉ ra ít nhất 3 trong 5 đặc tính NIST được thể hiện.
3. Giải thích vì sao cloud phù hợp hơn tự mua server cho kiểu tải này.

**C2. Chuyển hệ thống nội bộ lên cloud.** Một ngân hàng nhỏ muốn đưa hệ thống chăm sóc khách hàng (CRM) và website tin tức lên cloud, nhưng dữ liệu giao dịch phải giữ chặt. Hãy chọn deployment model và service model cho **từng** hệ thống, lập luận và nêu một rủi ro cần quản lý.

**C3. Chi phí.** Giải thích sự khác nhau về cách bỏ tiền (đầu tư ban đầu và trả theo mức dùng) giữa tự xây data center và dùng public cloud. Nêu một trường hợp tự xây vẫn có lý hơn.

---
---

# ĐÁP ÁN

## A. Trắc nghiệm
| Câu | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Đáp án | B | C | D | A | B | C | A | D | B | C | A | D | C | B | A | D |

**Giải thích**
1. PaaS: chỉ lo code và dữ liệu, nhà cung cấp lo OS/runtime.
2. Đó là định nghĩa resource pooling (mô hình multi-tenant).
3. Hybrid: dữ liệu nhạy cảm giữ nội bộ, mở rộng tạm thời sang public.
4. Measured service: tính phí theo mức dùng đo đếm được.
5. EBS là block storage gắn vào EC2; S3 là object storage, không gắn như ổ đĩa.
6. S3: object, bucket, HTTP, durability 99,9999999%.
7. CloudFront là CDN với edge location.
8. IAM quản lý danh tính và quyền (nguyên tắc least privilege).
9. SQS là hàng đợi message; SNS là publish/subscribe gửi thông báo.
10. Sai ở C: elasticity gồm cả **giải phóng** tài nguyên khi nhu cầu giảm.
11. IaaS: thuê hạ tầng (máy ảo, lưu trữ, mạng).
12. Ứng dụng trọn gói theo thuê bao là SaaS.
13. Route 53 là DNS.
14. Region = cụm data center theo khu vực; edge location để phân phối nội dung gần người dùng.
15. IaaS cho khách kiểm soát nhiều nhất, SaaS ít nhất.
16. RDS cho quan hệ/ACID, DynamoDB cho NoSQL quy mô lớn không cần schema.

## B. Trả lời ngắn (gợi ý)
**B1.** On-demand self-service (tự cấp phát không cần người của nhà cung cấp); Broad network access (truy cập qua mạng từ nhiều thiết bị); Resource pooling (tài nguyên gộp chung, multi-tenant); Rapid elasticity (co giãn nhanh, như vô hạn); Measured service (đo đếm, tính tiền theo mức dùng).

**B2.** Public: bên thứ ba cung cấp qua Internet, trả theo mức dùng (EC2). Private: một tổ chức tự quản lý, ít ràng buộc băng thông và pháp lý hơn. Community: nhiều tổ chức cùng mối quan tâm dùng chung (GovCloud cho thành phố). Hybrid: kết hợp; ví dụ: giữ dữ liệu khách hàng trong private cloud, đẩy phần tải đột biến của website lên public cloud.

**B3.** IaaS: nhà cung cấp lo phần cứng/ảo hóa, khách lo OS, runtime, ứng dụng (EC2). PaaS: nhà cung cấp lo cả OS và runtime, khách lo code và dữ liệu (Heroku, App Engine). SaaS: nhà cung cấp lo tất cả, khách chỉ dùng (Google Docs).

**B4.** Region đặt data center theo khu vực địa lý để giảm độ trễ, chịu lỗi theo vùng và đáp ứng quy định lưu trữ dữ liệu; edge location đặt nội dung gần người dùng cuối (CloudFront). Khi chọn region: khoảng cách tới người dùng, quy định pháp lý về vị trí dữ liệu, dịch vụ khả dụng, chi phí.

**B5.** S3: object storage, truy cập qua HTTP/API, lưu file lớn, bền vững cao, dùng cho ảnh/video/backup. EBS: block storage gắn trực tiếp vào instance EC2 như ổ đĩa, dùng cho hệ điều hành/cơ sở dữ liệu trên EC2; snapshot được lưu trong S3.

**B6.** Có sẵn qua giao diện chuẩn (ổ cắm / API); không cần biết sản xuất ở đâu; công suất co giãn theo nhu cầu; ổn định; người dùng ít đầu tư ban đầu; dùng bao nhiêu trả bấy nhiêu.

**B7.** CloudWatch giám sát (CPU, đĩa, mạng) theo thời gian thực. Auto Scaling dựa vào chỉ số đó để tự thêm/bớt instance EC2. Elastic Load Balancing chia request đều cho các instance khỏe, và instance mới được tự động thêm vào/bỏ khỏi bộ cân bằng tải.

**B8.** RDS khi cần mô hình quan hệ, JOIN, giao dịch ACID, dùng MySQL/Oracle/SQL Server sẵn có. DynamoDB khi dữ liệu rất lớn, truy cập theo khóa, không cần schema cố định, cần scale tự động.

## C. Tổng hợp (gợi ý chấm điểm)
**C1.**
1. ELB → nhóm EC2 (web) có Auto Scaling; RDS cho đơn hàng/vé (DynamoDB nếu cần scale cực lớn theo khóa); S3 cho poster/ảnh; CloudFront phân phối nội dung tĩnh; SQS + EC2 worker để gửi email vé, xử lý ngầm; CloudWatch giám sát.
2. Rapid elasticity (Auto Scaling), measured service (trả theo mức dùng), on-demand self-service (bật instance khi cần), resource pooling, broad network access.
3. Tải đột biến ngắn: tự mua server phải dựng theo đỉnh nên phần lớn thời gian nhàn rỗi; cloud thuê khi cần, trả lại khi hết, chi phí tỷ lệ theo mức dùng.

**C2.** Gợi ý: CRM chứa dữ liệu giao dịch nhạy cảm → private cloud (hoặc hybrid) với IaaS/PaaS do ngân hàng kiểm soát; website tin tức công khai → public cloud, có thể SaaS/PaaS (CMS) kèm CDN. Rủi ro: lộ dữ liệu/tuân thủ pháp lý, phụ thuộc nhà cung cấp, vị trí lưu dữ liệu. Chấp nhận các lập luận hợp lý khác miễn nhất quán.

**C3.** Tự xây: chi phí đầu tư ban đầu lớn (CAPEX), phải mua theo đỉnh, tốn nhân lực vận hành. Cloud: gần như không đầu tư trước, trả theo mức dùng (OPEX), co giãn. Tự xây vẫn hợp lý khi tải ổn định, rất lớn và dự đoán được, hoặc ràng buộc pháp lý/bảo mật nghiêm ngặt khiến không thể dùng public cloud.
