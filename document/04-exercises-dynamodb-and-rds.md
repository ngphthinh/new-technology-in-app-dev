# Exercises 04 – DynamoDB and RDS

**Structure:** A. Multiple choice (16) · B. Short answer (8) · C. Synthesis / scenarios (4) · Answer key at the end.
Try everything first, then check the answers.

---

## A. MULTIPLE CHOICE (choose the single best answer)

**Q1.** When you create a DynamoDB table, which definition is required?
- A. The data type of every attribute
- B. The primary key attribute(s) and their data types
- C. A foreign key to another table
- D. A full schema including all indexes

**Q2.** In a table of employee records, one specific employee's complete record is best described as a(n):
- A. attribute
- B. table
- C. partition
- D. item

**Q3.** Which statement about DynamoDB primary keys is **FALSE**?
- A. Two items may share the same primary key as long as their other attributes differ.
- B. The primary key attribute cannot be null.
- C. A simple primary key consists of a partition key only.
- D. A composite primary key consists of a partition key and a sort key.

**Q4.** An application stores orders and must efficiently retrieve all orders of one customer within a date range, sorted by date. Which primary key design fits best?
- A. Partition key `OrderDate` only
- B. Simple key `OrderId` only
- C. Composite key: partition key `CustomerId` + sort key `OrderDate`
- D. No key, because DynamoDB is schemaless

**Q5.** What is the key difference between an LSI and a GSI?
- A. An LSI can use any partition key; a GSI must reuse the table's partition key.
- B. An LSI has the same partition key as the table but a different sort key; a GSI can have a different partition key and sort key.
- C. An LSI is global across partitions; a GSI is local to one partition.
- D. An LSI uses separate provisioned throughput; a GSI shares the table's.

**Q6.** Which scenario favors a **GSI** over an LSI?
- A. You need the index to share the table's partition key and support strongly consistent reads.
- B. Each partition key will only ever hold a few kilobytes of data.
- C. You want to avoid provisioning any extra write capacity.
- D. A single item collection may grow beyond 10 GB, and eventual consistency is acceptable.

**Q7.** A table has a GSI whose provisioned write capacity is far lower than the table's write traffic. What is the likely effect?
- A. Writes to the table will be throttled.
- B. Reads from the table will be throttled but writes continue normally.
- C. The GSI is silently dropped.
- D. Nothing; GSI capacity does not affect the table.

**Q8.** A forum application needs all replies of one thread. The `Reply` table is very large. Which approach is best?
- A. Scan the whole table and filter by thread id, because filters reduce read cost.
- B. Copy the table into S3 and search it there.
- C. Query using the thread id as partition key.
- D. Create a second, identical table per request.

**Q9.** You scan a 5 GB table with a filter that matches only a few items. Which statement is true?
- A. Only the matching items consume read capacity, so the cost is small.
- B. The 1 MB limit and the throughput consumption apply to the data read before filtering, so cost stays high.
- C. A filter expression may use the partition key to skip most of the table.
- D. The scan returns every match in a single response of any size.

**Q10.** Which of the following is a valid DynamoDB **set** value?
- A. `{1, "a", true}` (mixed types)
- B. `{1, 1, 2}` (duplicate elements)
- C. `[1, 2, 3]` (square brackets)
- D. `{"Java", "React", "Node"}` (string set with unique values)

**Q11.** You want to store a user's address with the fields street, city and zip inside one attribute. Which data type fits?
- A. Map
- B. Number set
- C. Binary
- D. Boolean

**Q12.** What does DynamoDB Streams provide?
- A. A faster read path for hot items
- B. Automatic export of tables to S3
- C. A record of every item creation, update and deletion in a table
- D. A way to define a schema

**Q13.** In Amazon RDS, which security group controls a DB instance that is **not** inside a VPC?
- A. VPC Security Group
- B. EC2 Security Group
- C. DB Parameter Group
- D. DB Security Group

**Q14.** An e-commerce site on RDS has heavy read traffic on the primary instance, and wants to survive the failure of one Availability Zone. Which design is most appropriate?
- A. Add read replicas to offload reads, and use a Multi-AZ standby for availability.
- B. Replace RDS with an S3 bucket.
- C. Run several primary instances that all accept writes for the same database independently.
- D. Put CloudFront in place of the database.

**Q15.** Which statement about Amazon RDS is **FALSE**?
- A. You can often scale compute and storage with a few clicks or an API call, with little or no downtime.
- B. DB instances can run inside Amazon VPC to isolate them from other networks.
- C. RDS leaves all common database administration tasks, such as setup and operation, entirely to the customer.
- D. Many RDS engines offer encryption at rest and in transit.

**Q16.** System X needs multi-table JOINs and ACID transactions for orders. System Y stores shopping-cart sessions as key-value items at huge scale with single-digit millisecond latency. Which assignment is best?
- A. Both on DynamoDB
- B. X on RDS, Y on DynamoDB
- C. X on DynamoDB, Y on RDS
- D. Both on RDS

---

## B. SHORT ANSWER (2–4 sentences each)

**B1.** Define table, item and attribute. Use an employee-records example.

**B2.** Compare a simple and a composite primary key. Give one example table design that needs the composite form.

**B3.** Compare LSI and GSI in a table (partition key, sort key, scope, size limit, throughput, update behavior).

**B4.** Why is Query preferred over Scan? Include what the 1 MB limit means for a 5 GB table: how many scan requests are needed at minimum to read the whole table (use 1 GB = 1,024 MB)?

**B5.** Name the three categories of DynamoDB data types and give two examples in each. Explain why a "String set" differs from a "List".

**B6.** A table `Orders` has an LSI and partition key `CustomerId`. One very active customer's items together reach 12 GB. What problem occurs, and what is the fix?

**B7.** List the three kinds of security groups mentioned for RDS and state what each one controls.

**B8.** Give four advantages of Amazon RDS and explain how a read replica helps a read-heavy application.

---

## C. SYNTHESIS / SCENARIOS

**C1. Music streaming service (data modeling).** The service stores songs in a `Music` table. Users look up all songs of an artist, sorted by title, and also want to list songs by genre across all artists.
1. Propose the table's primary key and attribute types that must be declared.
2. Propose a secondary index for the genre query and say whether it is an LSI or GSI, with a reason.
3. Say whether you would use Query or Scan for each use case.

**C2. Production incident.** After adding a GSI to a busy table, application writes start failing intermittently with throttling errors, although the table's own write capacity looks sufficient. A nightly report also scans the whole table and slows down the app. Diagnose both problems and propose fixes.

**C3. Technology selection (links to Lesson 03: Big Data and Lesson 01: Cloud).** A company runs (a) order processing with payments, (b) a product catalog whose items have different attributes per category, and (c) clickstream logs for analytics. For each workload, choose RDS or DynamoDB (and the NoSQL type or related AWS service where relevant), and justify using ACID, schema flexibility and scale. Explain how DynamoDB data can be analyzed with EMR and Hive.

**C4. Scaling a web application (links to Lesson 02: Scaling web applications).** In a web application with Elastic Load Balancing, EC2 Auto Scaling and a database tier, explain where RDS and DynamoDB fit, how read replicas and Multi-AZ are used, why the web servers should be stateless, and how backups of DynamoDB data can be exported to S3.

---
---

# ANSWER KEY

## A. Multiple choice
| Q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Answer | B | D | A | C | B | D | A | C | B | D | A | C | D | A | C | B |

**Explanations**
1. DynamoDB is schemaless; only the primary key attributes and their types are required.
2. An item is a set of attributes that uniquely defines one entry, here one employee.
3. False statement is A: no two items can have the same primary key.
4. The partition key groups a customer's orders, and the sort key allows range conditions and ordering by date.
5. LSI: same partition key, different sort key. GSI: alternate partition (+ sort) key across all partitions.
6. GSIs have no 10 GB per-hash-key limit and are updated asynchronously (eventual consistency); LSIs limit each hash key to 10 GB.
7. GSI updates are asynchronous but if GSIs lack write capacity, table writes are throttled.
8. Query locates items through the partition key; Scan reads the whole table and is slow and expensive.
9. The 1 MB limit applies before filtering, and consumption depends on item size read, not returned data.
10. Sets contain elements of one type, each unique. Square brackets denote a List.
11. A Map holds nested name-value pairs (document type).
12. Streams record item creation, update and deletion events.
13. DB Security Group is for instances outside a VPC; a VPC Security Group is for instances inside a VPC.
14. Read replicas offload reads; a Multi-AZ standby provides availability.
15. False statement is C: RDS manages common database administration tasks.
16. RDS for JOINs and ACID; DynamoDB for key-value at scale with low latency.

## B. Short answer (suggested)
**B1.** A table is a group of items. An item is a set of attributes that uniquely identifies one entry, e.g., one employee. An attribute is a single field of an item, e.g., Employee Name.

**B2.** A simple key is only a partition key, a single attribute whose value distinguishes items. A composite key is a partition key plus a sort key, and the pair must be unique, so many items can share a partition key. Example: `CustomerId` (partition) + `OrderDate` (sort) for orders per customer.

**B3.**
| | LSI | GSI |
|---|---|---|
| Partition key | Same as the table | Can differ |
| Sort key | Different from the table | Can differ (optional) |
| Scope | Local to one partition (hash key) | Across all partitions |
| Size limit | 10 GB per hash key | None of this kind |
| Throughput | Table's | Provisioned separately |
| Updates | Part of table writes | Asynchronous (eventually consistent) |

**B4.** Query finds items through the key, while Scan reads the whole table or index, so it is slower and uses a lot of throughput; filters are applied after the data is read. A scan returns at most 1 MB per call, so 5 GB = 5 × 1,024 MB = 5,120 MB needs at least **5,120** scan requests.

**B5.** Scalar (number, string, binary, Boolean, null), Document (list, map), Set (string set, number set, binary set). A set holds unique elements of one type and is unordered; a list is ordered and can hold different types, and may contain duplicates.

**B6.** An LSI limits an item collection to 10 GB per partition key, so 12 GB exceeds the limit. Fix: model the index as a GSI (no such limit), accepting eventual consistency.

**B7.** VPC Security Group: controls a DB instance inside a VPC. DB Security Group: controls a DB instance not in a VPC. EC2 Security Group: controls access to an EC2 instance and can be used with a DB instance.

**B8.** Any four of: easy to administer, highly scalable, available and durable, fast (SSD storage options), secure (VPC, encryption), inexpensive. A read replica serves copies of the data for read queries, offloading read traffic from the primary instance.

## C. Synthesis (suggested)
**C1.** 1) Partition key `Artist` (String) + sort key `SongTitle` (String); only these key types must be declared. 2) A GSI with partition key `Genre` (and optionally sort key `SongTitle`), because the genre query needs a different partition key than the table, which an LSI cannot provide. 3) Query for both (table query by Artist; Query on the GSI by Genre); avoid Scan because it reads the full table.

**C2.** Problem 1: the GSI has too little write capacity; GSI updates run asynchronously but insufficient GSI write capacity throttles table writes. Fix: raise the GSI's write capacity (provision it separately) and monitor it. Problem 2: a full Scan is slow and consumes heavy throughput based on item size read. Fix: use Query with suitable keys or a GSI; if a scan is unavoidable, run it off-peak, limit page size, avoid sudden bursts, use parallel scans carefully, or export to S3 and analyze with EMR.

**C3.** (a) RDS: transactions and payments need ACID and relational integrity. (b) DynamoDB (document-oriented/key-value) or another document store: attributes differ per item and no fixed schema is needed. (c) Clickstream: high-volume streaming data; NoSQL such as column-oriented (Cassandra) or DynamoDB for ingestion, then analyze at scale on Hadoop/EMR (or Kinesis for streams). With EMR you need a populated table in the same account and a Hive version with DynamoDB connectivity; Hive queries it with HiveQL, a SQL-like language, running as MapReduce jobs.

**C4.** ELB distributes requests over EC2 instances managed by Auto Scaling (driven by CloudWatch metrics). The web servers are stateless so any instance can handle any request; state and data live in shared services. RDS holds relational data: read replicas offload reads and a Multi-AZ standby protects against AZ failure. DynamoDB holds high-scale key-value data such as sessions or catalogs. DynamoDB tables can be exported to S3 through a Data Pipeline "Export DynamoDB table to S3" template (an S3 bucket must exist first). Note that imports handle one table per operation.
