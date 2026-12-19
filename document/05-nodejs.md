# 05. Node.js — New Technology in Application Development

> Nguồn: slide "New Technology in Application Development – 05. Node.js" (41 trang).
> Cấu trúc mỗi mục: **EN** (nội dung slide) → **VI** (dịch) → **💡 Giải thích**.

## Mục lục

1. Node concepts (Node.js là gì, tại sao dùng, điểm độc đáo)
2. Blocking vs Non-Blocking, Threads vs Event-driven
3. JavaScript Engines
4. Working with Node.js & NPM
5. Callbacks Concept & Event Loop
6. Global Objects
7. Utility Modules
8. Web Module (http)
9. Express Framework
10. RESTful API
11. Scaling Application (child processes)
12. IDE for Node.js
13. 🎯 Tóm tắt ôn thi

---

## 0. Nội dung bài (Slide 1–2)

**EN:** Content: Node concepts · JavaScript Engines · Node.js – NPM · Node.js – Utility Modules · Node.js – Express Framework · RESTful API.

**VI:** Nội dung: Khái niệm Node · JavaScript Engine · Node.js – NPM · Node.js – Các module tiện ích · Node.js – Express Framework · RESTful API.

**💡 Giải thích:** Bài đi từ "Node chạy thế nào" (event loop, engine) → "dùng thế nào" (npm, module, Express) → "xây dịch vụ gì" (REST API) → "mở rộng ra sao" (child process).

---

## 1. Node concepts

### 1.1 Node.js (Slide 3)

**EN:**
- Code once, deploy anywhere: Desktop, Browser, IOT Smart Devices, Web Server.
- Vibrant Community:
  - More than 1,21,943 packages
  - Re-inventing the wheel every year
  - Open source obsessive

*Mô tả hình:* 4 vòng tròn cam, mỗi vòng chứa một icon chung chung, kèm nhãn Desktop, Browser, IOT Smart Devices, Web Server.

**VI:**
- Viết code một lần, triển khai ở mọi nơi: Desktop, Browser, thiết bị thông minh IoT, Web Server.
- Cộng đồng sôi động:
  - Hơn 1,21,943 package (tức 121.943 theo cách ghi số kiểu Ấn Độ)
  - Cứ mỗi năm lại "phát minh lại bánh xe"
  - Đam mê mã nguồn mở

**💡 Giải thích:**
- Con số 121.943 package là **số liệu tại thời điểm làm slide** (cũ). Hiện nay npm registry có hàng triệu package.
- "Code once, deploy anywhere" nghĩa là cùng ngôn ngữ JavaScript dùng được ở nhiều nền tảng; không có nghĩa mọi code chạy được ở mọi nơi (ví dụ code Node dùng `fs` thì không chạy trong browser).
- "Re-inventing the wheel" là câu đùa: cộng đồng liên tục tạo thư viện mới cho cùng một bài toán (ví dụ rất nhiều thư viện làm HTTP client).

### 1.2 The World of Node.js (Slide 4)

**EN:** Your Code + Community Code + Node Libraries + Service Architecture + Web Framework + Testing + Production Setup + Node Engine.

*Mô tả hình:* chuỗi các ô nối bằng dấu "+": hàng 1: Your Code, Community Code (ô đen), Node Libraries; hàng 2: Service Architecture, Web Framework; sau đó mỗi hàng một ô: Testing (đen), Production Setup, Node Engine (đen).

**VI:** Một ứng dụng Node = code của bạn + code cộng đồng + thư viện có sẵn của Node + kiến trúc dịch vụ + web framework + kiểm thử + cấu hình production + Node Engine.

**💡 Giải thích:** Ví dụ: ứng dụng của bạn dùng Express (web framework), thư viện `fs` (Node library), package `multer` (community code), chạy trên V8 (engine). Slide nhắc rằng viết code của mình chỉ là một phần nhỏ trong "thế giới Node".

### 1.3 Why Use Node.js? (Slide 5)

**EN:** Node's goal is to provide an easy way to build scalable network programs. Standard JavaScript with: Buffer, C/C++ Addons, Child Processes, Cluster, Console, Crypto, Debugger, DNS, Domain, Events, File System, Globals, HTTP, HTTPS, Modules, Net, OS, Path, Process, Punycode, Query Strings, Readline, REPL, Stream, String Decoder, Timers, TLS/SSL, TTY, UDP/Datagram, URL, Utilities, VM, ZLIB … but without DOM manipulation.

*Mô tả hình:* ba cột danh sách module; các mục được tô xanh: HTTP, Modules, Net, Events, File System, Stream.

**VI:** Mục tiêu của Node là cung cấp cách dễ dàng để xây dựng chương trình mạng có khả năng mở rộng. Đó là JavaScript chuẩn cộng thêm các module trên … nhưng **không có thao tác DOM**.

**💡 Giải thích:** Browser JavaScript có `document`, `window` (DOM). Node JavaScript có `fs`, `http`, `os`, `process`… (làm việc với hệ thống & mạng). Cùng ngôn ngữ, khác "bộ đồ nghề".

### 1.4 What is unique about Node.js? (Slide 6)

**EN:**
1. JavaScript on server-side, so communication between client and server happens in the same language.
2. Servers are normally thread based, but Node.js is "Event" based. Node.js serves each request in an evented loop that can handle simultaneous requests.

*Mô tả hình:* vòng EVENT LOOP (single thread) ở giữa. Bên trái: REQUESTS, ETC đi vào vòng lặp. Bên phải: INTENSIVE OPERATION gồm File System, Database, Computation. Mũi tên: Register Callback (loop → operation), Operation Complete, rồi Trigger Callback (quay lại loop → trả về requests).

**VI:**
1. JavaScript phía server → client và server nói cùng một ngôn ngữ.
2. Server thường dựa trên thread, còn Node.js dựa trên **sự kiện (event)**. Node xử lý mỗi request trong một vòng lặp sự kiện, có thể phục vụ nhiều request đồng thời.

**💡 Giải thích:**
- Ví dụ nhà hàng: *thread-based* = mỗi bàn một phục vụ riêng; *event-based* = một phục vụ duy nhất ghi order, đưa cho bếp rồi đi nhận order bàn khác; khi món xong bếp "gọi" (callback) thì mang ra.
- Dòng chảy trong hình: request vào → event loop đăng ký callback cho tác vụ nặng (đọc file, DB, tính toán) → tác vụ chạy nền → xong thì kích hoạt callback → trả kết quả.
- Lưu ý dễ nhầm: "single thread" chỉ nói về luồng chạy code JavaScript; bên dưới Node vẫn dùng thread pool (libuv) cho một số tác vụ I/O (kiến thức thêm).

### 1.5 Blocking vs Non-Blocking (Slide 7)

**EN:** Example: read data from a file and show data.
- Blocking: Read data from file → Show data → Do other tasks.
- Non-Blocking: Read data from file (when read completes, show data) → Do other tasks.

*Mô tả hình:* Synchronous I/O: thread chờ trong suốt thao tác File IO ("Thread waits during I/O operation"). Asynchronous I/O: thread không chờ ("Thread DON'T wait during I/O operation"), tiếp tục chạy trong khi File IO diễn ra.

**VI:**
- Blocking: đọc file → hiển thị → làm việc khác (phải chờ đọc xong mới làm tiếp).
- Non-blocking: yêu cầu đọc file, khi đọc xong thì hiển thị; trong lúc đó làm việc khác ngay.

**💡 Giải thích:** Blocking giống đứng chờ máy pha cà phê xong mới đi làm việc khác. Non-blocking giống nhận cái bíp báo: đặt món xong cứ đi làm việc, khi bíp kêu thì quay lại lấy. Trong Node: `fs.readFileSync` (blocking) vs `fs.readFile` (non-blocking, có callback).

| | Blocking (sync) | Non-blocking (async) |
|---|---|---|
| Thread khi I/O | Đứng chờ | Đi làm việc khác |
| Cách nhận kết quả | Dòng code kế tiếp | Callback khi xong |
| Ảnh hưởng đến server | Request khác phải chờ | Request khác vẫn được phục vụ |

### 1.6 What can / cannot you do with Node? (Slide 8)

**EN:**
- It lets you … layered on top of the TCP library is an HTTP and HTTPS client/server. *(câu gốc trên slide bị lỗi diễn đạt)*
- The JS is executed by the V8 JavaScript engine (the thing that makes Google Chrome so fast).
- Node provides a JavaScript API to access the network and file system.
- **Cannot do with Node?** Node is a platform for writing JavaScript applications outside web browsers. This is not the JavaScript we are familiar with in web browsers. There is no DOM built into Node, nor any other browser capability. Node can't run on GUI, but runs on terminal.

**VI:**
- Trên nền thư viện TCP có HTTP và HTTPS client/server.
- JS được thực thi bởi engine V8 (thứ làm Chrome chạy nhanh).
- Node cung cấp API JavaScript để truy cập mạng và hệ thống file.
- **Không làm được:** Node là nền tảng viết ứng dụng JavaScript ngoài trình duyệt; không có DOM hay các khả năng khác của browser; Node chạy trên terminal chứ không có giao diện đồ họa (GUI) sẵn.

**💡 Giải thích:** "Không chạy GUI" nghĩa là bản thân Node không cung cấp giao diện cửa sổ/trang; bạn vẫn có thể xây web (giao diện hiển thị ở browser) hoặc dùng framework khác (như Electron) để làm desktop app (kiến thức thêm).

### 1.7 Threads vs Event-driven (Slide 9)

**EN / VI:**

| Threads (EN) | Asynchronous Event-driven (EN) |
|---|---|
| Lock application / request with listener-workers threads | Only one thread, which repeatedly fetches an event |
| Using incoming-request model | Using queue and then processes it |
| Multithreaded server might block the request which might involve multiple events | Manually saves state and then goes on to process the next event |
| Using context switching | No contention and no context switches |
| Using multithreading environments where listener and workers threads are used frequently to take an incoming-request lock | Using asynchronous I/O facilities (callbacks, not poll/select or O_NONBLOCK) environments |

| Threads (VI) | Event-driven bất đồng bộ (VI) |
|---|---|
| Khóa ứng dụng/request bằng các thread listener–worker | Chỉ một thread, liên tục lấy sự kiện ra xử lý |
| Mô hình nhận request đến | Dùng hàng đợi rồi xử lý |
| Server đa luồng có thể chặn request gồm nhiều sự kiện | Tự lưu trạng thái rồi chuyển sang sự kiện kế tiếp |
| Dùng chuyển ngữ cảnh (context switching) | Không tranh chấp, không chuyển ngữ cảnh |
| Môi trường đa luồng, thread listener và worker thường xuyên lấy khóa request | Dùng I/O bất đồng bộ (callback, không phải poll/select hay O_NONBLOCK) |

**💡 Giải thích:** Context switching là việc CPU tạm dừng thread này để chạy thread khác – tốn tài nguyên. Event-driven tránh được chi phí đó, nhưng đổi lại **một tác vụ CPU nặng sẽ chặn tất cả** (vì chỉ có một thread chạy JS). Vì vậy Node mạnh ở việc nhiều I/O, yếu ở tính toán nặng.

### 1.8 Node.js for … (Slide 11)

**EN:** Web application · Websocket server · Ad server · Proxy server · Streaming server · Fast file upload client · Any real-time data apps · Anything with high I/O.

**VI:** Ứng dụng web · Server WebSocket · Ad server (server quảng cáo) · Proxy server · Streaming server · Client upload file nhanh · Mọi ứng dụng dữ liệu thời gian thực · Bất cứ thứ gì có I/O cao.

**💡 Giải thích:** Điểm chung của danh sách: nhiều kết nối, nhiều chờ I/O, ít tính toán. Ví dụ điển hình: app chat (WebSocket), API gateway/proxy.

---

## 2. JavaScript Engines (Slide 10)

**EN:** A JavaScript engine is a computer program that executes JavaScript (JS) code. Every browser has its own VM: Firefox – Spidermonkey; Internet Explorer – Chakra; Chrome – V8; Safari – JavaScriptCore; Opera – Carakan.

**VI:** JavaScript engine là chương trình thực thi mã JavaScript. Mỗi trình duyệt có VM riêng: Firefox – SpiderMonkey; Internet Explorer – Chakra; Chrome – V8; Safari – JavaScriptCore; Opera – Carakan.

| Browser (slide) | Engine |
|---|---|
| Firefox | SpiderMonkey |
| Internet Explorer | Chakra |
| Chrome | V8 |
| Safari | JavaScriptCore |
| Opera | Carakan |

**💡 Giải thích:** Node.js = V8 (engine của Chrome) + các API hệ thống (file, mạng…). Thông tin trên slide là **của thời điểm làm slide**: Internet Explorer đã ngừng hỗ trợ; Edge và Opera hiện dùng nền Chromium (V8).

---

## 3. Working with Node.js & NPM (Slide 12–15)

### 3.1 Working with Node.js (Slide 12)

**EN:**
- http://nodejs.org/ and download tar.gz.
- File `package.json`: project information — Name, Version, Dependencies, Licence, Main file.
- Node.js modules: https://npmjs.org/
- npm is the package manager for JavaScript. Stats on slide: 1,21,943 total packages; 4,08,79,678 downloads in the last day; 22,86,36,931 downloads in the last week; 82,36,52,154 downloads in the last month.

Sample `package.json` on the slide:

```json
{
  "name": "node-js-getting-started",
  "version": "0.2.5",
  "description": "A sample Node.js app using Express 4",
  "engines": { "node": "5.9.1" },
  "main": "index.js",
  "scripts": { "start": "node index.js" },
  "dependencies": {
    "body-parser": "^1.16.1",
    "cookie-parser": "^1.4.3",
    "cool-ascii-faces": "1.3.4",
    "ejs": "2.4.1",
    "express": "^4.13.3",
    "express-session": "^1.15.1",
    "mongodb": "^2.2.24",
    "multer": "^1.3.0",
    "pg": "4.x",
    "pug": "^2.0.0-beta11"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/heroku/node-js-gettingstarted"
  },
  "keywords": ["node", "heroku", "express"],
  "license": "MIT"
}
```

**VI:**
- Vào nodejs.org tải bản cài đặt.
- File `package.json` chứa thông tin dự án: tên, phiên bản, các dependency, giấy phép, file chính.
- Module Node lấy từ npmjs.org. npm là trình quản lý package cho JavaScript.
- Số liệu trên slide (theo cách ghi Ấn Độ): 121.943 package; 40.879.678 lượt tải trong ngày; 228.636.931 lượt/tuần; 823.652.154 lượt/tháng.

**💡 Giải thích:**
- Các số liệu npm là **số liệu lúc làm slide**, nay đã lớn hơn rất nhiều.
- Trong `package.json`: `"^4.13.3"` nghĩa là chấp nhận bản cập nhật tương thích (từ 4.13.3 đến dưới 5.0.0); `"2.4.1"` là cố định đúng phiên bản; `"4.x"` là bất kỳ bản 4.*. `scripts.start` giúp chạy `npm start` thay vì gõ `node index.js`. `engines.node` là phiên bản Node (5.9.1 rất cũ, chỉ là ví dụ của slide).

### 3.2 Node.js – NPM (Slide 13–15)

**EN:**
- Node Package Manager (NPM) provides two main functionalities:
  - Online repositories for node.js packages/modules, searchable on search.nodejs.org.
  - Command line utility to install Node.js packages, do version management and dependency management.
- Install: `$ npm install <Module Name>`
- `package.json` is present in the root directory of any Node application/module and defines the properties of a package.
- Attribute `dependencies`: list of dependencies. NPM automatically installs all the dependencies mentioned here in the `node_module` folder of the package.
- Uninstall: `$ npm uninstall <Module Name>`
- Update: update `package.json` to change the version of the dependency, then run `$ npm update <Module Name>`.

**VI:**
- NPM có hai chức năng chính: kho online chứa package/module; và công cụ dòng lệnh để cài package, quản lý phiên bản và quản lý phụ thuộc.
- Cài: `npm install <tên module>`. Gỡ: `npm uninstall <tên module>`. Cập nhật: sửa phiên bản trong `package.json` rồi chạy `npm update <tên module>`.
- `package.json` nằm ở thư mục gốc dự án; thuộc tính `dependencies` liệt kê các thư viện và NPM tự cài vào thư mục `node_modules`.

**💡 Giải thích:**
- Giống Maven/Gradle trong Java hay pip trong Python: khai báo thư viện cần dùng, công cụ tự tải về.
- Slide viết `node_module`, thực tế thư mục tên là **`node_modules`**. Trang tìm kiếm hiện nay là **npmjs.com**.
- Chạy `npm install` (không kèm tên) trong thư mục có `package.json` sẽ cài toàn bộ dependency. Thường không commit `node_modules` lên Git.

---

## 4. Callbacks Concept & Event Loop (Slide 16–18)

### 4.1 Callbacks Concept (Slide 16)

**EN:**
- Callback is an asynchronous equivalent for a function. A callback function is called at the completion of a given task. Node makes heavy use of callbacks. All the APIs of Node are written in such a way that they support callbacks.
- Example: a function to read a file may start reading and return control to the execution environment immediately, so the next instruction can be executed. Once file I/O is complete, it will call the callback function, passing the file content as a parameter. So there is no blocking or waiting for file I/O.
- This makes Node.js highly scalable, as it can process a high number of requests without waiting for any function to return results.

**VI:**
- Callback là phiên bản bất đồng bộ của một hàm: được gọi khi một tác vụ hoàn tất. Node dùng callback rất nhiều; các API của Node đều hỗ trợ callback.
- Ví dụ: hàm đọc file bắt đầu đọc rồi trả quyền điều khiển ngay để chạy lệnh kế tiếp; khi I/O xong, nó gọi callback và truyền nội dung file làm tham số. Không có chặn hay chờ.
- Nhờ vậy Node mở rộng tốt: xử lý nhiều request mà không phải chờ hàm nào trả kết quả.

**💡 Giải thích:** Callback giống để lại số điện thoại: "xong thì gọi tôi". Quy ước phổ biến của Node: callback có tham số đầu là `err` (error-first), ví dụ `(err, data) => {...}`. Lạm dụng callback lồng nhau gây "callback hell"; cách hiện đại hơn là Promise và `async/await` (kiến thức thêm, slide chưa nhắc).

### 4.2 Event Loop (Slide 17–18)

**EN:**
- Node.js is a single-threaded application, but it can support concurrency via the concept of events and callbacks.
- Every API of Node.js is asynchronous and, being single-threaded, uses async function calls to maintain concurrency. Node uses the observer pattern.
- The Node thread keeps an event loop; whenever a task gets completed, it fires the corresponding event, which signals the event-listener function to execute.
- Event-Driven Programming: Node.js uses events heavily, which is one of the reasons why it is pretty fast compared to similar technologies. As soon as Node starts its server, it initiates its variables, declares functions and then simply waits for the event to occur.
- In an event-driven application there is generally a main loop that listens for events, and then triggers a callback function when one of those events is detected.

*Mô tả hình (slide 18):* EventEmitters → Events (hàng đợi) → Event Loop (vòng mũi tên) → Event Handlers `{ }`.

**VI:**
- Node.js chạy đơn luồng nhưng vẫn đạt đồng thời nhờ khái niệm event và callback. Mọi API đều bất đồng bộ; Node dùng mẫu thiết kế **observer**.
- Thread của Node duy trì một event loop; khi tác vụ xong, nó phát sự kiện tương ứng để kích hoạt hàm lắng nghe.
- Khi khởi động server, Node khai báo biến, hàm rồi chỉ việc chờ sự kiện xảy ra. Có một vòng lặp chính lắng nghe sự kiện và gọi callback khi phát hiện sự kiện.

**💡 Giải thích:** Observer pattern = có "người phát" (EventEmitter) và "người nghe" (handler); phát sự kiện → người nghe được gọi. Ví dụ: `response.on('data', ...)` ở slide 24 chính là đăng ký người nghe cho sự kiện `data`.

---

## 5. Global Objects (Slide 19–21)

**EN:**
- `__filename`: the filename of the code being executed (resolved absolute path). For a main program this is not necessarily the same filename used on the command line; inside a module it is the path to that module file.
- `__dirname`: the name of the directory in which the currently executing script resides.
- `setTimeout(cb, ms)`: runs callback `cb` after at least `ms` milliseconds. The actual delay depends on external factors like OS timer granularity and system load. Returns an opaque value representing the timer, which can be used to clear it.
- `clearTimeout(t)`: stops a timer previously created with `setTimeout()`; `t` is the timer returned by `setTimeout()`.
- `setInterval(cb, ms)`: runs `cb` repeatedly after at least `ms` milliseconds. A timer cannot span more than 24.8 days. Returns an opaque value that can be used with `clearInterval(t)`.
- Console: used to print information on stdout and stderr.
- Process: used to get information on the current process; provides multiple events related to process activities.

**VI:**
- `__filename`: đường dẫn tuyệt đối của file code đang chạy. `__dirname`: thư mục chứa script đang chạy.
- `setTimeout(cb, ms)`: chạy `cb` sau **ít nhất** `ms` mili-giây (độ trễ thực tế phụ thuộc bộ đếm giờ OS và tải hệ thống). `clearTimeout(t)` hủy timer.
- `setInterval(cb, ms)`: chạy `cb` lặp lại mỗi ít nhất `ms` ms; một timer không dài quá 24,8 ngày; hủy bằng `clearInterval(t)`.
- `console` in ra stdout/stderr. `process` cung cấp thông tin tiến trình hiện tại và nhiều sự kiện liên quan.

**💡 Giải thích:**
- "At least" rất quan trọng: `setTimeout(f, 100)` **không hứa** chạy đúng 100 ms; nếu event loop đang bận, nó chạy muộn hơn.
- Con số 24,8 ngày đến từ giới hạn số nguyên 32-bit có dấu: 2.147.483.647 ms ≈ 24,855 ngày (kiến thức thêm).
- `__dirname` hay dùng để ghép đường dẫn file tĩnh, ví dụ `res.sendFile(__dirname + "/index.htm")` (slide 29).

---

## 6. Utility Modules (Slide 22)

**EN / VI:**

| # | Module | EN | VI |
|---|---|---|---|
| 1 | OS | Provides basic operating-system related utility functions. | Các hàm tiện ích cơ bản liên quan hệ điều hành. |
| 2 | Path | Provides utilities for handling and transforming file paths. | Tiện ích xử lý và biến đổi đường dẫn file. |
| 3 | Net | Provides both servers and clients as streams. Acts as a network wrapper. | Cung cấp server và client dưới dạng stream; là lớp bọc mạng. |
| 4 | DNS | Provides functions to do actual DNS lookup as well as to use underlying OS name resolution. | Hàm tra cứu DNS thực sự và dùng cơ chế phân giải tên của hệ điều hành. |
| 5 | Domain | Provides ways to handle multiple different I/O operations as a single group. | Cách xử lý nhiều thao tác I/O khác nhau như một nhóm. |

**💡 Giải thích:** Ví dụ `os.cpus().length` cho biết số lõi CPU (hữu ích khi tạo child process); `path.join(__dirname, 'public')` ghép đường dẫn đúng chuẩn mọi hệ điều hành. Module `domain` hiện đã bị đánh dấu **deprecated** (kiến thức thêm).

---

## 7. Web Module – http (Slide 23–24)

**EN:**
- Node.js provides an `http` module that can be used to create an HTTP client of a server.
- Below is the bare minimum structure of the HTTP server, which listens at port 8081.

```js
var http = require('http');
var fs = require('fs');
var url = require('url');

// Create a server
http.createServer( function (request, response) {
   // Parse the request containing file name
   var pathname = url.parse(request.url).pathname;

   // Print the name of the file for which request is made.
   console.log("Request for " + pathname + " received.");

   // Read the requested file content from file system
   fs.readFile(pathname.substr(1), function (err, data) {
      if (err) {
         console.log(err);
         // HTTP Status: 404 : NOT FOUND
         // Content Type: text/plain
         response.writeHead(404, {'Content-Type': 'text/html'});
      } else {
         //Page found
         // HTTP Status: 200 : OK
         // Content Type: text/plain
         response.writeHead(200, {'Content-Type': 'text/html'});

         // Write the content of the file to response body
         response.write(data.toString());
      }

      // Send the response body
      response.end();
   });
}).listen(8081);

// Console will print the message
console.log('Server running at http://127.0.0.1:8081/');
```

- A web client can be created using the `http` module:

```js
var http = require('http');

// Options to be used by request
var options = {
   host: 'localhost',
   port: '8081',
   path: '/index.htm'
};

// Callback function is used to deal with response
var callback = function(response) {
   // Continuously update stream with data
   var body = '';
   response.on('data', function(data) {
      body += data;
   });

   response.on('end', function() {
      // Data received completely.
      console.log(body);
   });
}
// Make a request to the server
var req = http.request(options, callback);
req.end();
```

**VI:**
- Module `http` dùng để tạo HTTP server (và client). Đoạn code đầu là server tối thiểu lắng nghe cổng 8081: nhận request → lấy tên file từ URL → đọc file bằng `fs.readFile` → nếu lỗi trả 404, nếu được trả 200 kèm nội dung file → `response.end()`.
- Đoạn thứ hai là client: cấu hình `options` (host, port, path), gửi request bằng `http.request`, gom dữ liệu qua sự kiện `data`, và khi sự kiện `end` xảy ra thì in toàn bộ nội dung.

**💡 Giải thích:**
- Server này minh họa trọn vẹn tư duy Node: `createServer` nhận một callback chạy cho **mỗi request**; `fs.readFile` là bất đồng bộ nên server không bị chặn khi đọc file.
- Chú thích trong slide ghi `text/plain` nhưng code đặt `text/html` – chỉ là chú thích sót.
- Cảnh báo thực tế (kiến thức thêm): server này đọc file theo đường dẫn người dùng gửi nên có nguy cơ truy cập file ngoài ý muốn (path traversal); `url.parse` cũng đã cũ, hiện dùng `new URL(...)`.
- Dữ liệu response đến theo từng mảnh (chunk) nên phải nối `body += data` rồi chờ `end`.

---

## 8. Express Framework (Slide 25–32)

### 8.1 Giới thiệu & cài đặt (Slide 25–26)

**EN:**
- Express is a minimal and flexible Node.js web application framework that provides a robust set of features to develop web and mobile applications. It facilitates rapid development of Node-based web applications.
- Core features: allows setting up **middlewares** to respond to HTTP requests; defines a **routing table** used to perform different actions based on HTTP method and URL; allows **dynamically rendering HTML pages** by passing arguments to templates.
- Install: `$ npm install express –save`
- Should install along with express:
  - `body-parser` – middleware for handling JSON, Raw, Text and URL-encoded form data.
  - `cookie-parser` – parses the Cookie header and populates `req.cookies` with an object keyed by cookie names.
  - `multer` – middleware for handling `multipart/form-data`.

**VI:**
- Express là web framework tối giản, linh hoạt cho Node, giúp phát triển ứng dụng web/mobile nhanh. Ba tính năng cốt lõi: middleware, bảng định tuyến (routing table) theo phương thức HTTP + URL, và render HTML động qua template.
- Cài bằng `npm install express --save`; nên cài kèm `body-parser` (JSON/raw/text/form URL-encoded), `cookie-parser` (đọc cookie vào `req.cookies`), `multer` (multipart/form-data, dùng cho upload file).

**💡 Giải thích:**
- Middleware = "trạm kiểm soát" trên đường request đi qua trước khi tới handler (ghi log, giải mã body, kiểm tra đăng nhập…).
- Bảng so sánh nhanh:

| Package | Giải quyết vấn đề | Kết quả đọc ở |
|---|---|---|
| body-parser | Body dạng JSON / text / form | `req.body` |
| cookie-parser | Header `Cookie` | `req.cookies` |
| multer | Upload file (`multipart/form-data`) | `req.file(s)` (bản mới) |

- Kiến thức thêm: Express 4.16+ có sẵn `express.json()` và `express.urlencoded()` thay `body-parser`; npm mới tự lưu dependency nên không cần `--save`.

### 8.2 Request & Response (Slide 27)

**EN:** An Express application uses a callback function whose parameters are the request and response objects. Request object: represents the HTTP request, with properties for query string, parameters, body, HTTP headers, etc. Response object: represents the HTTP response that an Express app sends when it gets an HTTP request.

**VI:** Handler của Express là một callback nhận `req` (request: query string, params, body, header…) và `res` (response gửi về client).

**💡 Giải thích:** `req.query` = phần sau dấu `?` trên URL; `req.params` = phần biến trong đường dẫn (`/users/:id`); `req.body` = dữ liệu trong thân request.

### 8.3 Basic Routing (Slide 28)

**EN:** Routing refers to determining how an application responds to a client request to a particular endpoint, which is a URI (or path) and a specific HTTP request method (GET, POST, and so on). Example URL: http://127.0.0.1:8081/list_user

```js
var express = require('express');
var app = express();

// This responds with "Hello World" on the homepage
app.get('/', function (req, res) {
   console.log("Got a GET request for the homepage");
   res.send('Hello GET');
})

// This responds a POST request for the homepage
app.post('/', function (req, res) {
   console.log("Got a POST request for the homepage");
   res.send('Hello POST');
})

// This responds a DELETE request for the /del_user page.
app.delete('/del_user', function (req, res) {
   console.log("Got a DELETE request for /del_user");
   res.send('Hello DELETE');
})

// This responds a GET request for the /list_user page.
app.get('/list_user', function (req, res) {
   console.log("Got a GET request for /list_user");
   res.send('Page Listing');
})

// This responds a GET request for abcd, abxcd, ab123cd, and so on
app.get('/ab*cd', function(req, res) {
   console.log("Got a GET request for /ab*cd");
   res.send('Page Pattern Match');
})

var server = app.listen(8081, function () {
   var host = server.address().address
   var port = server.address().port

   console.log("Example app listening at http://%s:%s", host, port)
})
```

**VI:** Định tuyến = quyết định ứng dụng phản hồi thế nào với request tới một endpoint (đường dẫn + phương thức HTTP). Code ví dụ khai báo các route `GET /`, `POST /`, `DELETE /del_user`, `GET /list_user`, và route mẫu `GET /ab*cd` khớp `abcd`, `abxcd`, `ab123cd`…

**💡 Giải thích:** Cùng đường dẫn `/` nhưng GET và POST là hai route khác nhau → đó là ý nghĩa "bảng định tuyến theo method + URL". Ký tự `*` là wildcard (theo cú pháp Express 4 trong slide).

### 8.4 GET Method (Slide 29)

**EN:** An HTML form (First Name, Last Name, Submit) submits with GET to `http://127.0.0.1:8081/process_get` *(thuộc tính method trên slide bị cắt, hiểu là GET)*; the server code:

```js
var express = require('express');
var app = express();

app.use(express.static('public'));
app.get('/index.htm', function (req, res) {
   res.sendFile( __dirname + "/" + "index.htm" );
})

app.get('/process_get', function (req, res) {
   // Prepare output in JSON format
   response = {
      first_name:req.query.first_name,
      last_name:req.query.last_name
   };
   console.log(response);
   res.end(JSON.stringify(response));
})

var server = app.listen(8081, function () {
   var host = server.address().address
   var port = server.address().port
   console.log("Example app listening at http://%s:%s", host, port)
})
```

**VI:** Form gửi bằng GET; server đọc dữ liệu từ `req.query`, đóng gói JSON bằng `JSON.stringify` và trả về. `express.static('public')` phục vụ file tĩnh trong thư mục `public`.

**💡 Giải thích:** GET đưa dữ liệu lên **URL** (`...?first_name=A&last_name=B`) nên đọc bằng `req.query`; không dùng cho dữ liệu nhạy cảm như mật khẩu.

### 8.5 POST Method (Slide 30)

**EN:** Same form with `method = "POST"` to `/process_post`; server code:

```js
var express = require('express');
var app = express();
var bodyParser = require('body-parser');

// Create application/x-www-form-urlencoded parser
var urlencodedParser = bodyParser.urlencoded({ extended: false })

app.use(express.static('public'));
app.get('/index.htm', function (req, res) {
   res.sendFile( __dirname + "/" + "index.htm" );
})

app.post('/process_post', urlencodedParser, function (req, res) {
   // Prepare output in JSON format
   response = {
      first_name:req.body.first_name,
      last_name:req.body.last_name
   };
   console.log(response);
   res.end(JSON.stringify(response));
})

var server = app.listen(8081, function () {
   var host = server.address().address
   var port = server.address().port
   console.log("Example app listening at http://%s:%s", host, port)
})
```

**VI:** Với POST, dữ liệu nằm trong **body**; phải gắn middleware `urlencodedParser` (của body-parser) vào route thì mới có `req.body`.

**💡 Giải thích:** Nếu quên middleware, `req.body` sẽ là `undefined`. Đây là lỗi rất hay gặp.

### 8.6 File Upload (Slide 31)

**EN:** Form: `<form action="http://127.0.0.1:8081/file_upload" method="POST" enctype="multipart/form-data">` with `<input type="file" name="file" size="50" />` and a submit button "Upload File". Server:

```js
var express = require('express');
var app = express();
var fs = require("fs");

var bodyParser = require('body-parser');
var multer  = require('multer');

app.use(express.static('public'));
app.use(bodyParser.urlencoded({ extended: false }));
app.use(multer({ dest: '/tmp/'}));

app.get('/index.htm', function (req, res) {
   res.sendFile( __dirname + "/" + "index.htm" );
})

app.post('/file_upload', function (req, res) {
   console.log(req.files.file.name);
   console.log(req.files.file.path);
   console.log(req.files.file.type);
   var file = __dirname + "/" + req.files.file.name;

   fs.readFile( req.files.file.path, function (err, data) {
      fs.writeFile(file, data, function (err) {
         if( err ) {
            console.log( err );
         } else {
            response = {
               message:'File uploaded successfully',
               filename:req.files.file.name
            };
         }

         console.log( response );
         res.end( JSON.stringify( response ) );
      });
   });
})

var server = app.listen(8081, function () {
   var host = server.address().address
   var port = server.address().port
   console.log("Example app listening at http://%s:%s", host, port)
})
```

**VI:** Form phải có `enctype="multipart/form-data"`. `multer` lưu file tạm vào `/tmp/`; handler đọc file tạm (`fs.readFile`) rồi ghi (`fs.writeFile`) sang thư mục của ứng dụng và trả JSON thông báo thành công.

**💡 Giải thích:** Cú pháp `req.files.file` và `app.use(multer({...}))` là **API cũ** của multer. Multer 1.x trở lên dùng `upload.single('file')` và đọc `req.file` (xem bài tập code ở file bài tập). Ngoài ra, nếu có lỗi, biến `response` trong slide không được gán → đây là điểm cần cẩn thận.

### 8.7 Cookies Management (Slide 32)

**EN:** Cookies can be sent to a Node.js server, which can handle them using the following middleware option.

```js
var express      = require('express')
var cookieParser = require('cookie-parser')

var app = express()
app.use(cookieParser())

app.get('/', function(req, res) {
   console.log("Cookies: ", req.cookies)
})
app.listen(8081)
```

**VI:** Dùng middleware `cookie-parser` để server đọc cookie client gửi lên qua `req.cookies`.

**💡 Giải thích:** Cookie là mẩu dữ liệu nhỏ browser lưu và tự gửi kèm mỗi request (ví dụ lưu phiên đăng nhập). Lưu ý: handler trong slide chỉ `console.log` mà chưa gọi `res.send`, nên browser sẽ treo chờ phản hồi.

---

## 9. RESTful API (Slide 33–36)

**EN:**
- REST stands for REpresentational State Transfer. REST is a web-standards-based architecture and uses the HTTP protocol. It revolves around resources: every component is a resource, accessed by a common interface using HTTP standard methods.
- A REST server simply provides access to resources, and a REST client accesses and modifies the resources using HTTP. Each resource is identified by URIs / global IDs.
- REST uses various representations for a resource, such as text, JSON, XML — JSON is the most popular.
- **RESTful Web Services:** A web service is a collection of open protocols and standards used for exchanging data between applications or systems. Applications written in various languages and running on various platforms can use web services to exchange data over networks like the Internet, similar to inter-process communication on a single computer; this interoperability is due to open standards. Web services based on REST architecture are known as RESTful web services; they use HTTP methods to implement REST. A RESTful web service usually defines a URI, provides a resource representation such as JSON, and a set of HTTP methods.
- Example (slide 35, chỉ có tiêu đề): Node.js RESTful API with DynamoDB Local.
- **HTTP methods** (slide 36): GET – read-only access to a resource; PUT – create a new resource; DELETE – remove a resource; POST – update an existing resource or create a new resource.

**VI:**
- REST = REpresentational State Transfer, kiến trúc dựa trên chuẩn web, dùng giao thức HTTP, xoay quanh **tài nguyên (resource)**; mỗi tài nguyên có URI/ID toàn cục và được truy cập qua giao diện chung bằng các phương thức HTTP chuẩn.
- Tài nguyên có thể biểu diễn bằng text, JSON, XML; JSON phổ biến nhất.
- Web service = tập giao thức/chuẩn mở để trao đổi dữ liệu giữa ứng dụng/hệ thống; nhờ chuẩn mở nên ứng dụng viết bằng ngôn ngữ khác nhau, chạy nền tảng khác nhau vẫn trao đổi được. Web service theo kiến trúc REST gọi là RESTful web service.
- Slide 35 chỉ nêu ví dụ "Node.js RESTful API với DynamoDB Local" (không có nội dung chi tiết).
- Bốn phương thức theo slide: GET (đọc); PUT (tạo mới); DELETE (xóa); POST (cập nhật hoặc tạo mới).

| Method | Mô tả theo slide | Quy ước thông dụng (kiến thức thêm) |
|---|---|---|
| GET | Truy cập chỉ đọc | Đọc, không thay đổi dữ liệu |
| PUT | Tạo resource mới | Thay thế/cập nhật toàn bộ resource, idempotent |
| DELETE | Xóa resource | Xóa resource |
| POST | Cập nhật hoặc tạo mới | Tạo resource mới (và các hành động không idempotent) |

**💡 Giải thích:**
- ⚠️ **Dễ nhầm:** theo quy ước REST thông dụng, **POST = tạo mới, PUT = cập nhật/thay thế**; slide viết gần như ngược lại. Khi làm bài theo slide, hãy nêu rõ bạn đang theo slide hay theo quy ước (đề thi thường theo giáo trình của bạn).
- Ví dụ resource: `/users/5` là user số 5. `GET /users/5` lấy, `DELETE /users/5` xóa.
- Idempotent: gọi nhiều lần cho cùng kết quả (PUT, DELETE, GET); POST tạo mới thì mỗi lần gọi có thể tạo thêm một bản ghi.
- DynamoDB là cơ sở dữ liệu NoSQL của AWS; "Local" là bản chạy trên máy để thử nghiệm. Liên hệ các bài khác (nếu khóa học có): NoSQL, cloud/PaaS, microservices – REST API là cách các dịch vụ này giao tiếp.

---

## 10. Node.js – Scaling Application (Slide 37)

**EN:**
- Node.js runs in a single-thread mode, but it uses an event-driven paradigm to handle concurrency. It also facilitates creation of child processes to leverage parallel processing on multi-core CPU systems.
- Child processes always have three streams: `child.stdin`, `child.stdout`, `child.stderr`, which may be shared with the stdio streams of the parent process.
- Node provides the `child_process` module with three major ways to create a child process:
  - `exec` – runs a command in a shell/console and buffers the output.
  - `spawn` – launches a new process with a given command.
  - `fork` – a special case of `spawn()` to create child processes.

**VI:**
- Node chạy đơn luồng nhưng xử lý đồng thời bằng event-driven; để tận dụng CPU nhiều lõi, có thể tạo **tiến trình con**.
- Tiến trình con luôn có 3 luồng: `stdin`, `stdout`, `stderr` (có thể dùng chung stdio với tiến trình cha).
- Module `child_process` có 3 cách: `exec` (chạy lệnh trong shell và gom/đệm output), `spawn` (chạy tiến trình mới với lệnh cho trước), `fork` (trường hợp đặc biệt của `spawn` để tạo tiến trình con).

| Hàm | Dùng khi |
|---|---|
| `exec` | Chạy một lệnh shell, nhận toàn bộ output một lần (callback) |
| `spawn` | Chạy lệnh/chương trình, nhận output dạng stream (dữ liệu lớn) |
| `fork` | Chạy một file Node khác như tiến trình con, giao tiếp bằng message |

**💡 Giải thích:** Một tiến trình Node chỉ dùng được 1 lõi CPU cho code JS. Máy 8 lõi → có thể chạy nhiều tiến trình (hoặc dùng module `cluster`, có trong danh sách ở slide 5). Đây chính là cách "scale up trong một máy" của Node; "scale out" là chạy nhiều máy/instance sau load balancer (liên hệ bài về cloud/scaling nếu có). Cột "Dùng khi" trong bảng trên (stream, message) là phần giải thích thêm, không có trên slide.

---

## 11. IDE for Node.js (Slide 38–40)

**EN:** Visual Studio Code · WebStorm ("The smartest JavaScript IDE", free 30-day trial) · Vim – JavaScript IDE · Sublime Text · Atom · NetBeans · Notepad++ · Gitpod · IntelliJ IDEA · Komodo IDE · Brackets · CodeLite IDE · Eclipse with JSDT · Visual Studio Community Edition · …

*Mô tả hình:* slide 38 có logo Visual Studio (Microsoft IDE) và banner WebStorm; slide 39 có ảnh chụp Vim (cây thư mục `learnyounode/node_modules`, code dùng `fs`) và logo + ảnh màn hình Sublime Text. Slide 40 chỉ là danh sách chữ (Komodo IDE và CodeLite IDE bị lặp).

**VI:** Các công cụ lập trình Node.js: VS Code, WebStorm (30 ngày dùng thử), Vim, Sublime Text, Atom, NetBeans, Notepad++, Gitpod, IntelliJ IDEA, Komodo IDE, Brackets, CodeLite, Eclipse (JSDT), Visual Studio Community…

**💡 Giải thích:** Node chạy ở terminal nên **bất kỳ trình soạn thảo nào** cũng viết được; IDE chỉ giúp gợi ý code, debug. Atom đã ngừng phát triển (kiến thức thêm).

**Slide 41:** "Have a Question?" – slide kết thúc, không có nội dung kiến thức.

---

## 🎯 Tóm tắt ôn thi

1. **Node.js = V8 + API hệ thống**, chạy JavaScript ngoài browser; không có DOM, chạy ở terminal; mạnh ở ứng dụng I/O cao (web, WebSocket, proxy, streaming, real-time).
2. **Single thread + event loop + callback (observer pattern)** → non-blocking I/O, không context switch; điểm yếu: tác vụ CPU nặng chặn tất cả → dùng `child_process` (`exec`, `spawn`, `fork`).
3. **NPM + package.json**: `npm install/uninstall/update`; `dependencies` tự cài vào `node_modules`; nắm ý nghĩa `^`, `scripts.start`, `main`.
4. **Express**: middleware, routing table (method + URL), template; kèm `body-parser`, `cookie-parser`, `multer`; GET dùng `req.query`, POST dùng `req.body` (cần parser), upload dùng multipart.
5. **REST**: kiến trúc xoay quanh resource/URI, dùng HTTP methods, JSON phổ biến nhất; nhớ định nghĩa PUT/POST **theo slide** và khác biệt với quy ước thông dụng.
6. **Global objects & timer**: `__filename`, `__dirname`, `setTimeout` (ít nhất ms), `setInterval` (tối đa 24,8 ngày), `clearTimeout/clearInterval`, `console`, `process`.

📝 Bài tập: xem file `05-exercises-nodejs.md` (trắc nghiệm, tự luận ngắn, tình huống tổng hợp và bài tập code).
