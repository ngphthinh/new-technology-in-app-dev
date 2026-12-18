# Bài tập 03 – Big Data

**Cấu trúc**: A. Trắc nghiệm (16 câu) · B. Trả lời ngắn (8 câu) · C. Tổng hợp / tình huống (4 câu, có liên kết bài 01 và 02) · Đáp án ở cuối file.

---

## A. TRẮC NGHIỆM

**Câu 1.** Ba chữ V đầu tiên của Big Data là:
- A. Value, Veracity, Visibility
- B. Volume, Velocity, Variety
- C. Volume, Variability, Virality
- D. Velocity, Viscosity, Volatility

**Câu 2.** Đặc điểm của streaming data theo slide:
- A. Luôn lưu hết trong data warehouse để quét nhiều lần
- B. Chỉ gồm dữ liệu quan hệ
- C. Không bao giờ thay đổi
- D. Chỉ có thể quét dữ liệu một lần

**Câu 3.** Một báo cáo doanh thu sai vì dữ liệu trùng lặp và thiếu giá trị. Đây là vấn đề của chữ V nào?
- A. Veracity
- B. Velocity
- C. Volume
- D. Visibility

**Câu 4.** "Dữ liệu còn hiệu lực bao lâu và nên lưu bao lâu" là nội dung của:
- A. Variability
- B. Virality
- C. Volatility
- D. Viscosity

**Câu 5.** Tính chất ACID nào bảo đảm thay đổi của một giao dịch chưa hiện ra cho người dùng khác cho tới khi giao dịch hoàn tất?
- A. Atomic
- B. Isolated
- C. Consistent
- D. Durable

**Câu 6.** Vấn đề nào sau đây **KHÔNG** nằm trong danh sách hạn chế của CSDL quan hệ với Big Data theo slide?
- A. Overhead cao để duy trì nhất quán
- B. Tìm kiếm dữ liệu phi cấu trúc kém
- C. Scale up đắt, truy vấn chậm
- D. Không hỗ trợ ngôn ngữ truy vấn nào

**Câu 7.** Hai thành phần lõi của Hadoop:
- A. HDFS và MapReduce
- B. MongoDB và Cassandra
- C. EC2 và S3
- D. OLAP và ETL

**Câu 8.** "Data locality" nghĩa là:
- A. Dữ liệu luôn nằm ở một quốc gia
- B. Mọi dữ liệu được copy về một server trung tâm để xử lý
- C. Tính toán chạy trên node đang chứa dữ liệu thay vì kéo dữ liệu về nơi tính toán
- D. Dữ liệu chỉ được lưu cục bộ trên máy người dùng

**Câu 9.** MongoDB và CouchDB thuộc loại NoSQL:
- A. Column-oriented
- B. Document-oriented, lưu dạng JSON
- C. Quan hệ
- D. Graph

**Câu 10.** Cassandra là ví dụ của:
- A. CSDL quan hệ
- B. Document-oriented
- C. Data warehouse
- D. Column-oriented

**Câu 11.** Điểm khác chính giữa classification và clustering:
- A. Classification có nhãn lớp trong tập huấn luyện; clustering tự tìm nhóm khi không có nhãn
- B. Clustering luôn chính xác hơn
- C. Classification không dùng dữ liệu
- D. Hai kỹ thuật giống hệt nhau

**Câu 12.** Với luật `{Bagels} → {Potato Chips}`, "Potato Chips" là:
- A. Antecedent, dùng để biết ngừng bán sản phẩm nào ảnh hưởng gì
- B. Một giao dịch
- C. Consequent, dùng để xác định cần làm gì để tăng doanh số của nó
- D. Một thuộc tính lớp

**Câu 13.** Ý tưởng của collaborative filtering:
- A. Dự đoán sở thích dựa trên giá sản phẩm
- B. Dự đoán dựa trên sở thích quá khứ của bạn và của những người có sở thích tương tự
- C. Chỉ dựa trên tuổi người dùng
- D. Chỉ dựa trên số lượt xem

**Câu 14.** Trong data stream, "sliding window" là:
- A. Xét toàn bộ dữ liệu từ đầu luồng
- B. Chỉ lưu dữ liệu cũ nhất
- C. Xóa toàn bộ dữ liệu sau một lần xem
- D. Chỉ xét N phần tử hoặc khoảng thời gian gần nhất, cửa sổ trượt theo thời gian

**Câu 15.** Trong sơ đồ "6V in summary", hai chữ V thuộc nhóm Open Data là:
- A. Visibility và Value
- B. Volume và Velocity
- C. Variety và Veracity
- D. Velocity và Value

**Câu 16.** "Độ trễ của dữ liệu so với sự kiện mà nó mô tả" gọi là:
- A. Variability
- B. Volatility
- C. Viscosity
- D. Virality

---

## B. TRẢ LỜI NGẮN

**B1.** Nêu ba nguồn sinh Big Data và các loại dữ liệu (ít nhất 4 loại) mà slide liệt kê.

**B2.** Phân biệt 6V, mỗi V một ý ngắn.

**B3.** Vì sao các công ty như Google, Facebook, Amazon rời bỏ CSDL quan hệ cho dữ liệu của họ? Nêu 3 lý do.

**B4.** Ba nhu cầu của "cách tiếp cận mới" cho Big Data và Hadoop đáp ứng từng nhu cầu thế nào.

**B5.** Giải thích MapReduce bằng ví dụ đếm số lần xuất hiện của từng từ trong một kho văn bản rất lớn.

**B6.** Cho bảng giao dịch (6 dòng): tran1 {p2,p5,p8}, tran2 {p5,p8,p11}, tran3 {p1,p9}, tran4 {p5,p8,p11}, tran5 {p2,p9}, tran6 {p9}. Tính support của {p5,p8} và confidence của luật p5 → p8.

**B7.** Cho tập huấn luyện của slide 33: c1 (taurus, 27, sf, yes), c2 (van, 35, la, yes), c3 (van, 40, sf, yes), c4 (taurus, 22, sf, yes), c5 (merc, 50, la, no), c6 (taurus, 25, la, no). Chỉ dùng thuộc tính city, hãy cho nhận xét về khả năng "newCar = yes" ở sf và la.

**B8.** So sánh landscape, sliding và damped window.

---

## C. TỔNG HỢP / TÌNH HUỐNG

**C1. Chuỗi siêu thị.** Một chuỗi siêu thị có dữ liệu bán hàng (bảng quan hệ), bình luận khách hàng (text), log truy cập app (streaming), và quan hệ bạn bè trong chương trình giới thiệu (graph). Đề xuất: (a) mỗi loại dữ liệu nên lưu ở đâu (quan hệ hay NoSQL; loại NoSQL nào), (b) kỹ thuật data mining cho từng mục tiêu: gợi ý sản phẩm mua kèm, phân nhóm khách hàng, phát hiện giao dịch gian lận, dự đoán khách có bỏ đi không.

**C2. Liên kết với bài 01 và 02.** Dựng pipeline Big Data trên AWS cho bài toán C1: nguồn dữ liệu, nơi lưu trữ (S3, DynamoDB, RDS, Redshift), xử lý (EMR/Hadoop, Kinesis cho stream), trực quan (QuickSight), co giãn (Auto Scaling, CloudWatch). Giải thích vì sao cloud phù hợp với Big Data theo các đặc tính NIST (elasticity, measured service).

**C3. Chọn công nghệ.** Với mỗi hệ thống sau, chọn CSDL quan hệ hay NoSQL (loại nào) và giải thích: (a) số dư tài khoản ngân hàng, (b) hồ sơ sản phẩm có thuộc tính khác nhau mỗi loại, (c) nhật ký sự kiện cảm biến hàng tỷ dòng mỗi ngày.

**C4. Veracity và Value.** Công ty thu thập hàng petabyte dữ liệu nhưng báo cáo hay sai và không ai dùng. Phân tích nguyên nhân theo 6V và đề xuất 3 hành động.

---
---

# ĐÁP ÁN

## A. Trắc nghiệm
| Câu | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Đáp án | B | D | A | C | B | D | A | C | B | D | A | C | B | D | A | C |

**Giải thích**
1. 3V: Volume, Velocity, Variety.
2. Streaming data chỉ quét một lần.
3. Chất lượng/độ tin cậy là Veracity.
4. Volatility: hiệu lực và thời gian lưu.
5. Isolated.
6. CSDL quan hệ có ngôn ngữ truy vấn linh hoạt (là ưu điểm) nên D sai.
7. HDFS (lưu trữ) và MapReduce (tính toán).
8. Data locality: tính toán tới nơi có dữ liệu.
9. Document-oriented, JSON.
10. Cassandra là column-oriented.
11. Classification có nhãn; clustering không.
12. Consequent là vế sau.
13. Collaborative filtering dựa trên sở thích của mình và người tương tự.
14. Sliding window: N phần tử/khoảng thời gian gần nhất.
15. Visibility và Value thuộc Open Data.
16. Viscosity: độ trễ.

## B. Trả lời ngắn (gợi ý)
**B1.** Nguồn: mạng xã hội, thương mại điện tử, dịch vụ tài chính (còn user tracking, homeland security, real-time search). Loại dữ liệu: relational, text, semi-structured (XML), graph (social network, RDF), streaming.

**B2.** Volume: khối lượng lớn; Velocity: sinh và cần xử lý nhanh; Variety: nhiều dạng/nguồn; Veracity: chất lượng, độ tin cậy; Visibility: trình bày dễ đọc/dữ liệu mở; Value: phải đem lại giá trị cho mục tiêu.

**B3.** Overhead nhất quán cao; kém với dữ liệu phi cấu trúc/định dạng bất ngờ; scale up đắt, truy vấn chậm, dữ liệu phải chuyển tới server, một server hỏng ảnh hưởng lớn.

**B4.** Xử lý dữ liệu cực lớn → cụm máy giá rẻ, scale out; lỗi phần cứng là chắc chắn → chấp nhận lỗi một phần, file phân tán và nhân bản; compute phải đến với data → data locality (tính toán trên node chứa dữ liệu).

**B5.** Map: mỗi máy đếm từ trong phần dữ liệu cục bộ của nó, tạo cặp (từ, số lần). Reduce: gom các cặp cùng từ từ mọi máy và cộng dồn thành tổng. Việc đếm chạy song song trên nhiều máy nên nhanh.

**B6.** {p5,p8} xuất hiện ở tran1, tran2, tran4 → 3/6 = **50%**. p5 xuất hiện 3 lần (tran1, 2, 4), cả 3 lần đều có p8 → confidence(p5 → p8) = 3/3 = **100%**.

**B7.** sf: c1, c3, c4 đều yes → 3/3 = 100% quan tâm. la: c2 yes, c5 no, c6 no → 1/3 ≈ 33%. Vậy city = sf là chỉ báo mạnh cho yes; ở la cần xét thêm thuộc tính khác (car, age) để tách tiếp, đó chính là cách một cây quyết định phân nhánh. Lưu ý chỉ 6 dòng nên kết luận chỉ mang tính minh họa.

**B8.** Landscape: xét toàn bộ luồng từ đầu. Sliding: chỉ N phần tử/khoảng thời gian gần nhất, trượt theo thời gian. Damped: xét tất cả nhưng dữ liệu cũ có trọng số giảm dần, dữ liệu mới quan trọng hơn.

## C. Tổng hợp (gợi ý)
**C1.** (a) Dữ liệu bán hàng giao dịch: CSDL quan hệ (ACID). Bình luận text: document-oriented (MongoDB) hoặc kho văn bản/Hadoop. Log app streaming: xử lý stream, lưu cột/document (Cassandra). Quan hệ bạn bè: lưu đồ thị (graph DB, hoặc graph mining). (b) Mua kèm: association rule mining. Phân nhóm khách: clustering (K-Means). Gian lận: deviation detection (phát hiện bất thường) kèm xử lý real-time. Dự đoán bỏ đi: classification (khách có bỏ hay không dựa trên thuộc tính). Gợi ý theo sở thích: collaborative filtering.

**C2.** Dữ liệu thô vào S3; log app vào Kinesis (stream) rồi S3/DynamoDB; dữ liệu giao dịch ở RDS; xử lý/khai phá dữ liệu lớn bằng EMR (Hadoop); tổng hợp vào Redshift (warehouse); trực quan bằng QuickSight; CloudWatch + Auto Scaling cho cụm xử lý. Cloud phù hợp: rapid elasticity (thuê cụm lớn chỉ khi chạy job), measured service (trả theo giờ dùng), resource pooling và on-demand self-service (không phải mua cụm máy), broad network access.

**C3.** (a) Quan hệ: cần ACID, nhất quán tuyệt đối. (b) Document-oriented (MongoDB/DynamoDB): thuộc tính khác nhau, không cần schema cố định. (c) Column-oriented (Cassandra) hoặc NoSQL scale ngang/stream: ghi khối lượng rất lớn, scale out dễ.

**C4.** Veracity: dữ liệu bẩn/không đồng nhất gây báo cáo sai; Visibility: không trình bày được để người dùng hiểu; Value: chưa gắn với mục tiêu kinh doanh cụ thể; có thể thêm Variety (không liên kết được các nguồn). Hành động: làm sạch và kiểm soát chất lượng dữ liệu; xác định câu hỏi/mục tiêu kinh doanh trước rồi mới khai phá; dựng dashboard trực quan (Tableau/QuickSight) cho người dùng cuối; liên kết các nguồn dữ liệu và đặt chính sách vòng đời dữ liệu (volatility).
