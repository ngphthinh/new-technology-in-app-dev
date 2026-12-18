# Bài tập 02 – Scale-Web Application Development in Cloud Computing

**Cấu trúc**: A. Trắc nghiệm (16 câu) · B. Trả lời ngắn (8 câu) · C. Tổng hợp / tình huống (3 câu) · Đáp án ở cuối file.

---

## A. TRẮC NGHIỆM

**Câu 1.** Đặc điểm nào **KHÔNG** thuộc web-scale IT?
- A. Dựa vào phần cứng độc quyền đắt tiền, tách biệt hoàn toàn dev và ops
- B. Dùng open-source software và commodity hardware
- C. Tách ứng dụng thành các dịch vụ độc lập, bền bỉ dùng web protocol
- D. Áp dụng workflow giúp nhanh và linh hoạt

**Câu 2.** Ưu điểm của **scale out** so với scale up là:
- A. Trong suốt hoàn toàn với phần mềm, không cần thiết kế lại
- B. Luôn đơn giản hơn để vận hành
- C. Rẻ, gần như không ảnh hưởng dịch vụ, có thể scale gần như vô hạn
- D. Không cần load balancer

**Câu 3.** Nhược điểm của **scale up** là:
- A. Hệ thống phải được thiết kế để chạy trên nhiều node
- B. Không tăng được hiệu năng
- C. Vận hành phức tạp vì có quá nhiều node
- D. Rủi ro, có thể ảnh hưởng dịch vụ, đắt và không scale vô hạn

**Câu 4.** Elasticity khác scalability ở chỗ:
- A. Elasticity chỉ dùng cho cơ sở dữ liệu
- B. Elasticity là khả năng tăng và cũng giảm/giải phóng tài nguyên nhanh theo nhu cầu, gần thời gian thực
- C. Elasticity chỉ nói về thêm CPU cho một máy
- D. Hai khái niệm hoàn toàn giống nhau

**Câu 5.** Việc lưu mô tả hạ tầng như code trong hệ quản lý phiên bản, kiểm thử và quay lui khi cần đem lại lợi ích chính nào?
- A. Speed
- B. Scale
- C. Chỉ giảm số người vận hành
- D. Consistency

**Câu 6.** Hạ tầng tự động giúp thử nhanh hai phiên bản giao diện trên hai nhóm khách hàng để biết bản nào hiệu quả hơn (A/B testing). Lợi ích này thuộc nhóm:
- A. Speed
- B. Consistency
- C. Durability
- D. Veracity

**Câu 7.** Vì sao dữ liệu người dùng upload không nên chỉ lưu trong ổ của instance EC2?
- A. EC2 không có ổ đĩa
- B. S3 rẻ hơn EC2 trong mọi trường hợp
- C. Lưu trữ trong instance là tạm thời, tắt instance sẽ mất dữ liệu
- D. EC2 không thể ghi file

**Câu 8.** "Sticky session" ở Elastic Load Balancing là:
- A. Mã hóa HTTPS tại load balancer
- B. Giữ một người dùng luôn được định tuyến tới cùng một instance
- C. Tự tăng số instance
- D. Sao lưu session sang S3

**Câu 9.** "SSL termination" tại load balancer có nghĩa:
- A. Chặn mọi kết nối HTTPS
- B. Dừng instance khi chứng chỉ hết hạn
- C. Xóa session cũ
- D. Load balancer giải mã HTTPS, các server phía sau xử lý HTTP thường để đỡ tốn CPU

**Câu 10.** Website đọc nhiều hơn ghi rất nhiều, database chính bị quá tải vì truy vấn đọc. Giải pháp phù hợp với RDS:
- A. Tạo read replica
- B. Scale up instance web
- C. Chuyển toàn bộ sang S3
- D. Tắt Auto Scaling

**Câu 11.** Thứ tự đúng của chuỗi tự co giãn trên AWS:
- A. Auto Scaling đo → CloudWatch quyết định → ELB thêm máy
- B. ELB đo → EC2 quyết định → CloudWatch thêm máy
- C. CloudWatch đo chỉ số → Auto Scaling thêm/bớt EC2 → ELB phân phối tải tới instance mới
- D. S3 đo → RDS thêm máy → CloudFront phân phối

**Câu 12.** Người dùng upload video, cần transcode nhưng không muốn làm chậm trang web. Thiết kế hợp lý:
- A. Transcode ngay trong request của web server
- B. Web server lưu file vào S3 và đưa message vào SQS; nhóm EC2 worker lấy việc ra xử lý
- C. Dùng Route 53 để transcode
- D. Dùng CloudWatch để lưu video

**Câu 13.** Đặc điểm của DynamoDB:
- A. Chỉ chạy MySQL
- B. Bắt buộc khai báo schema và dùng SQL JOIN
- C. Chỉ dành cho lưu file video
- D. Không cần định nghĩa schema trước, tự scale, truy cập qua API web

**Câu 14.** Các chiều của "scale" trong web-scale IT gồm:
- A. Size, complexity, số người vận hành, agility/speed
- B. Màu sắc giao diện, tên miền, ngôn ngữ lập trình
- C. Chỉ số lượng người dùng
- D. Chỉ dung lượng ổ cứng

**Câu 15.** Vì sao automation platform tốt hơn việc chạy script rời rạc ở từng server?
- A. Platform không dùng code
- B. Script luôn nhanh hơn platform
- C. Platform cho cái nhìn toàn cục về trạng thái mạng và phụ thuộc giữa các node, tự kiểm tra và sửa cho đúng chính sách
- D. Platform chỉ hỗ trợ Linux

**Câu 16.** Để scale out ứng dụng web dễ dàng, web server nên:
- A. Lưu toàn bộ session và file người dùng trên ổ cục bộ của từng server
- B. Stateless: trạng thái và dữ liệu đặt ở dịch vụ dùng chung (RDS, S3, cache), server nào cũng xử lý được request
- C. Chỉ chạy một instance rất lớn
- D. Không dùng load balancer

---

## B. TRẢ LỜI NGẮN

**B1.** Nêu 4 đặc điểm của web-scale IT.

**B2.** "Speed – Scale – Consistency": mỗi lợi ích của automation được thể hiện thế nào? Một ý cho mỗi lợi ích.

**B3.** Lập bảng so sánh scale up và scale out (cách làm, ưu, nhược). Cho ví dụ đời thường.

**B4.** Nêu 7 thành phần của một web application trên AWS và dịch vụ tương ứng.

**B5.** Vì sao dùng message queue (SQS) giữa web server và worker là tốt? Nêu 2 lợi ích.

**B6.** Tình huống: nhóm 3 EC2 đang chạy, mỗi instance xử lý tối đa 100 request/giây. Tải đỉnh dự kiến 1.250 request/giây. Cần tối thiểu bao nhiêu instance? Nếu muốn dự phòng chịu mất 1 instance thì cần bao nhiêu?

**B7.** Hạ tầng của bạn có 500 server cần cấu hình giống hệt nhau. Nếu làm thủ công thì có rủi ro gì? Automation giải quyết thế nào?

**B8.** Viết một quy tắc Auto Scaling mẫu (điều kiện, hành động) và nói rõ chỉ số lấy từ đâu.

---

## C. TỔNG HỢP / TÌNH HUỐNG

**C1. Thiết kế website tin tức đột biến.** Website tin tức bình thường có 200 người truy cập đồng thời, nhưng khi có tin nóng tăng lên 20.000. Vẽ (mô tả) kiến trúc trên AWS, nêu cách xử lý: tải trang, ảnh, database đọc nhiều, tác vụ nền (gửi bản tin email), và giám sát. Chỉ rõ cơ chế elasticity.

**C2. Điều tra sự cố.** Sau khi thêm máy thứ hai phía sau load balancer, người dùng liên tục bị "đăng xuất" ngẫu nhiên và ảnh vừa upload đôi khi không hiện. Đưa ra ít nhất 2 nguyên nhân khả dĩ và cách sửa (gợi ý: session, lưu file cục bộ).

**C3. Liên kết với bài 01.** Giải thích vì sao các đặc tính NIST (rapid elasticity, measured service, resource pooling) là nền tảng giúp web-scale IT và Auto Scaling hoạt động được. Đồng thời nêu một rủi ro khi tự động co giãn không kiểm soát (gợi ý: chi phí).

---
---

# ĐÁP ÁN

## A. Trắc nghiệm
| Câu | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Đáp án | A | C | D | B | D | A | C | B | D | A | C | B | D | A | C | B |

**Giải thích**
1. Web-scale IT **xóa bỏ silo** dev/ops và dùng commodity hardware; A sai cả hai ý.
2. Scale out: rẻ, ít ảnh hưởng, gần như vô hạn (nhưng phải thiết kế đúng).
3. Scale up: rủi ro, đắt, có trần.
4. Elasticity gồm cả tăng và giảm nhanh, gần thời gian thực.
5. Version control, kiểm thử, rollback, khôi phục là lợi ích **consistency**.
6. A/B testing: thử nhanh nên thuộc **speed**.
7. Lưu trữ của instance là volatile; dữ liệu cần bền để ở S3/RDS/EBS.
8. Sticky session = gắn người dùng với một instance.
9. SSL termination: giải mã tại load balancer.
10. Read replica tăng khả năng đọc.
11. CloudWatch đo → Auto Scaling hành động → ELB phân phối.
12. Dùng S3 + SQS + worker để xử lý bất đồng bộ.
13. DynamoDB: không schema, tự scale, API web.
14. Size, complexity, số người, agility/speed.
15. Platform cho cái nhìn toàn cục, xử lý phụ thuộc, kiểm tra/sửa theo policy.
16. Stateless giúp thêm/bớt server tùy ý.

## B. Trả lời ngắn (gợi ý)
**B1.** Dùng open-source + commodity hardware để kiểm soát hoàn toàn; tách ứng dụng thành dịch vụ độc lập, resilient dùng web protocol; xóa silo dev/ops; workflow cho agility và speed.

**B2.** Speed: triển khai nhanh, cho phép A/B testing. Scale: scale up/down theo nhu cầu, dynamic provisioning, trên on-premises/public/hybrid. Consistency: mọi server tuân thủ policy, test được, version control, rollback, khôi phục từ bare metal.

**B3.** Scale up: thêm tài nguyên cho một máy; ưu: trong suốt với phần mềm, nhanh; nhược: rủi ro, đắt, có trần. Scale out: thêm nhiều máy; ưu: rẻ, ít ảnh hưởng, gần như vô hạn; nhược: phải thiết kế đúng, vận hành phức tạp. Ví dụ: quán ăn đông → thuê bếp giỏi hơn/bếp lớn hơn (up) vs mở thêm chi nhánh (out).

**B4.** Web/app server (EC2); database (RDS, DynamoDB); file storage (S3); computing nodes cho tác vụ nền (EC2); messaging (SQS); load balancer (Elastic Load Balancing); monitoring (CloudWatch).

**B5.** Giao tiếp bất đồng bộ nên web trả lời nhanh, không bị chậm bởi việc nặng; tách rời các thành phần, worker có thể scale độc lập; message không mất khi worker bận hoặc lỗi (tin cậy).

**B6.** 1.250 / 100 = 12,5 → tối thiểu **13** instance (làm tròn lên). Dự phòng chịu mất 1 instance: **14**. (Số hiện có 3 là chưa đủ, Auto Scaling cần thêm tối thiểu 10.)

**B7.** Thủ công: tốn thời gian, dễ sai/khác nhau giữa các máy (không nhất quán), khó biết máy nào cấu hình sai. Automation: mô tả bằng code chạy một lần cho mọi server, tự kiểm tra và sửa theo policy, lưu version control, rollback được.

**B8.** Ví dụ: "Nếu CPU trung bình của nhóm EC2 > 70% trong 5 phút thì thêm 2 instance; nếu < 30% trong 10 phút thì bớt 1." Chỉ số CPU lấy từ CloudWatch; Auto Scaling thực thi; instance mới tự được thêm vào ELB.

## C. Tổng hợp (gợi ý)
**C1.** ELB phân tải → nhóm EC2 web trong Auto Scaling group; CloudWatch theo dõi CPU/mạng làm điều kiện co giãn; ảnh và file tĩnh ở S3 (có thể thêm CloudFront); RDS cho nội dung với read replica để chịu tải đọc (hoặc DynamoDB); bản tin email đẩy vào SQS, EC2 worker gửi; instance mới tự thêm vào ELB; khi tin nóng qua, Auto Scaling thu bớt để tiết kiệm.

**C2.** Nguyên nhân: session lưu trong bộ nhớ cục bộ của từng server (người dùng bị chuyển sang server khác nên mất session); file upload lưu trên ổ cục bộ của một server nên server kia không thấy. Cách sửa: dùng sticky session như giải pháp tạm hoặc tốt hơn lưu session ở kho dùng chung (database/cache); lưu file ở S3; làm web server stateless.

**C3.** Rapid elasticity + resource pooling cho phép lấy thêm máy gần như tức thì; measured service cho phép trả theo mức dùng nên co giãn mới có ý nghĩa kinh tế; on-demand self-service cho phép tự động hóa bằng API. Rủi ro: tự co giãn không giới hạn có thể làm chi phí vượt dự tính (ví dụ bị tấn công DDoS làm số instance tăng vọt) → cần đặt giới hạn tối đa và cảnh báo chi phí.
