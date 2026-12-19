# 05. Node.js — Exercises

Course: New Technology in Application Development.
Unless a question says otherwise, answer according to the lecture slides. Where a question asks for the "conventional" behavior, it says so explicitly.

---

## A. Multiple Choice (16 questions)

Choose the single best answer.

**Q1.** Which workload is the best fit for Node.js according to the typical use cases in the slides?
- A. Video transcoding that keeps all CPU cores at 100% for minutes
- B. A real-time chat server holding thousands of WebSocket connections that mostly wait for I/O
- C. A desktop application that manipulates the DOM directly
- D. A numerical simulation that runs long loops on one thread

**Q2.** Which statement about Node.js is **FALSE**?
- A. JavaScript is executed by the V8 engine.
- B. Node.js has no built-in DOM.
- C. Node.js uses a single-threaded event loop with callbacks.
- D. Node.js dedicates one new thread to every incoming request to isolate requests.

**Q3.** What does this program print (assume `a.txt` exists)?

```js
const fs = require('fs');
console.log('1');
fs.readFile('a.txt', (err, data) => console.log('2'));
console.log('3');
```
- A. 1, 3, 2
- B. 1, 2, 3
- C. 3, 1, 2
- D. 2, 1, 3

**Q4.** A new teammate clones your repository. It contains `package.json` but no `node_modules` folder. Which command installs every dependency listed in `dependencies`?
- A. `npm update express`
- B. `node index.js`
- C. `npm install`
- D. `npm uninstall`

**Q5.** Which statement correctly describes the **asynchronous event-driven** model (as opposed to the thread-based model) in the comparison table?
- A. Requests are locked using listener and worker threads.
- B. It relies on context switching between threads.
- C. A blocked request may involve multiple events, so the whole server waits.
- D. Only one thread repeatedly fetches an event from a queue; there is no contention and no context switch.

**Q6.** Your Express route must accept a photo uploaded from an HTML form with `enctype="multipart/form-data"`. Which middleware is designed for this?
- A. multer
- B. body-parser
- C. cookie-parser
- D. express.static

**Q7.** In Express 4 (as used in the slides), which URLs are matched by `app.get('/ab*cd', ...)`?
- A. Only `/abcd`
- B. Only `/ab/cd`
- C. `/abcd`, `/abxcd`, and `/ab123cd`
- D. Only `/acd`

**Q8.** An HTML form submits with `method="GET"` and fields `first_name` and `last_name`. Where does an Express handler read the submitted values?
- A. `req.body`, without any extra middleware
- B. `req.query`
- C. `req.cookies`
- D. `req.files`

**Q9.** Which statement about REST is **FALSE**?
- A. Each resource is identified by a URI.
- B. JSON is the most popular representation of resources.
- C. REST is a protocol that requires XML as the only representation.
- D. A RESTful service uses HTTP methods to operate on resources.

**Q10.** A Node.js API runs as one process on an 8-core server. One core is at 100% while the other seven are idle. Which approach from the slides lets Node use the other cores?
- A. Create child processes with the `child_process` module (for example `fork`)
- B. Switch to a thread-per-request model inside the same JavaScript process
- C. Increase the delay of `setInterval`
- D. Install more packages with npm

**Q11.** Which statement about `setTimeout(cb, 100)` is accurate?
- A. `cb` is guaranteed to run exactly 100 ms later.
- B. `cb` runs after at least 100 ms; the real delay depends on timer granularity and system load.
- C. `cb` runs immediately and the timer only repeats it.
- D. The call blocks the event loop for 100 ms.

**Q12.** You need to run the shell command `ls -l` and receive its complete output in one callback once the command finishes. Which function fits best?
- A. `child_process.spawn`
- B. `child_process.fork`
- C. `setTimeout`
- D. `child_process.exec`

**Q13.** Consider the sample `package.json` from the slides (`"express": "^4.13.3"`, `"ejs": "2.4.1"`, `"main": "index.js"`, `"scripts": {"start": "node index.js"}`, `"engines": {"node": "5.9.1"}`). Which statement is correct?
- A. `ejs` may be upgraded automatically to 2.9.0 because it is listed in `dependencies`.
- B. `express` may be installed as 4.21.x but not as 5.0.0.
- C. `engines.node` sets the npm version.
- D. `main` defines the command executed by `npm start`.

**Q14.** An Express handler contains a synchronous `while` loop that runs for 5 seconds on every call to `/report`. While one client waits for `/report`, other clients call `/ping`. What happens?
- A. `/ping` is served normally because Node handles requests in parallel threads.
- B. Only the client that called `/report` is affected.
- C. Node automatically moves the loop to a worker thread.
- D. `/ping` requests wait because the single thread running JavaScript is blocked.

**Q15.** A developer runs `document.getElementById('x')` inside a Node.js script. What is the result?
- A. An error, because Node.js has no DOM or other browser capabilities
- B. It works, because V8 provides the DOM
- C. It works only on Windows
- D. It works if the script is started with `npm start`

**Q16.** In Node's event-driven model, what happens when an asynchronous task (such as file I/O) completes?
- A. Node starts a new thread to run the handler.
- B. The main program restarts from the beginning.
- C. The corresponding event is fired, which signals the event-listener (callback) function to run on the event loop.
- D. The operating system terminates the process.

---

## B. Short Answer (8 questions)

**B1.** In two or three sentences, explain why Node.js is described as "event based" while many traditional servers are "thread based".

**B2.** Give two things you can do with Node.js and two things you cannot do (or that are not built in), based on the slides.

**B3.** The slides state that a timer cannot span more than 24.8 days. A 32-bit signed integer holds at most 2³¹ − 1 milliseconds. Compute that value in days and explain why the slide's figure is consistent with it.

**B4.** The slide shows npm statistics (written in Indian digit grouping): 22,86,36,931 downloads in the last week and 4,08,79,678 downloads in the last day. (a) Rewrite both numbers in standard grouping. (b) Compute the average downloads per day over the week. (c) By about what percentage was the last day above that average? (These are figures from when the slides were made.)

**B5.** A program must read 3 independent files, each taking 200 ms of I/O. Ignoring CPU time and overhead, estimate the total time (a) with blocking sequential reads and (b) with non-blocking reads started together. Explain the difference.

**B6.** Differentiate `exec`, `spawn`, and `fork` of the `child_process` module in one sentence each.

**B7.** List the three core features of the Express framework mentioned in the slides.

**B8.** For each of `body-parser`, `cookie-parser`, and `multer`, state what it parses and which request property you read the result from.

---

## C. Synthesis / Scenario (4 questions)

**C1. System design.** Design a small RESTful API for the *posts* of a social site using Node.js and Express. Specify: resource URIs, which HTTP method is used for list / read / create / update / delete, the JSON representation, status codes you would return, and which middleware you would install. Mention where the slides' definition of PUT/POST differs from the conventional one and which you choose.

**C2. Incident investigation.** After a release, the Node API's response time jumps from 50 ms to several seconds under load. Monitoring shows one CPU core at 100% while the other cores are almost idle. The release added a `/export` endpoint that builds a large report with a synchronous loop. (a) Explain the root cause using the event loop. (b) Propose at least two fixes using concepts from the slides. (c) Name one metric or check that confirms your fix.

**C3. Technology selection.** Choose between Node.js and a thread-per-request server for each workload, with a short justification: (a) a chat service with 50,000 mostly idle WebSocket connections; (b) a batch service that transcodes video; (c) an API gateway that proxies requests to databases and other services.

**C4. Linking to other lessons (scaling & data).** You deploy the in-memory `users` API from coding exercise D3 on three instances behind a load balancer. (a) Explain what goes wrong. (b) Redesign the data layer (the slide mentions DynamoDB Local; any NoSQL/SQL store is acceptable). (c) Contrast scaling up inside one machine (child processes) with scaling out across machines.

---

## D. Coding Exercises

> Setup for all exercises: install Node.js, then run `npm init -y` in an empty folder. Install packages with `npm install express cookie-parser multer` as needed. Run a file with `node file.js`. Modern syntax (`const`/`let`, arrow functions) is used instead of `var`.

**D1. Blocking vs non-blocking.** Create `input.txt` with any text. Write `blocking-vs-async.js` that (1) reads the file with `fs.readFileSync`, prints it, then prints `Do other tasks (blocking)`; (2) reads the same file with `fs.readFile` and a callback, prints the content inside the callback, and prints `Do other tasks (non-blocking)` right after calling `readFile`. Predict the order of the four outputs before running.

**D2. Plain `http` server.** Write `server.js` using only core modules. It listens on port 8081 and serves files from a `public` folder: `/` returns `public/index.htm`; a missing file returns status 404 with an HTML message; any path that would escape the `public` folder returns 403. Log every request path.

**D3. REST API with Express.** Build `users-api.js` with an in-memory array `users`. Implement: `GET /users`, `GET /users/:id`, `POST /users` (body `{ "name": "..." }`, returns 201), `PUT /users/:id` (replace the name), `DELETE /users/:id` (returns 204). Return 404 for unknown ids and 400 for a missing `name`. Use the conventional meaning of POST and PUT. Test with `curl`.

**D4. Middleware and cookies.** Write `visits.js`: a logging middleware that prints `METHOD URL STATUS duration` when each response finishes, and a route `GET /` that uses `cookie-parser` to count visits per browser (cookie `visits`) and replies `Visit #N`.

**D5. File upload.** Write `upload.js` with an HTML form (`public/index.htm`) and a route `POST /file_upload` that stores the uploaded file in `uploads/` using multer and replies with JSON containing `message`, the original file name, the stored name, and the size.

**D6. Keep the server responsive with `fork`.** Write `server-fib.js` and `fib-worker.js`. `GET /fib/:n` computes the n-th Fibonacci number (naive recursion) in a forked child process and returns `{ n, result }`. `GET /ping` must stay fast while a slow `/fib/42` request is running. Reject `n` that is not an integer between 0 and 45.

**D7. Timers.** Write `timers.js`: print `tick 1` … `tick 5` once per second with `setInterval`, then stop the interval and print `stopped`. Also schedule a `setTimeout` that would print `never printed` after 10 seconds, but cancel it with `clearTimeout`.

---

# Answer Key

## A. Multiple Choice — answers and explanations

| Q | Answer | Explanation |
|---|---|---|
| 1 | **B** | Node targets high-I/O, real-time workloads (WebSocket server, streaming). A and D are CPU-bound and would block the single JS thread; C is impossible because Node has no DOM. |
| 2 | **D** | This is FALSE: Node does not create a thread per request; it handles requests on one event loop. A, B, C are stated in the slides. |
| 3 | **A** | `readFile` is non-blocking: it starts the read and returns immediately, so `3` prints before the callback prints `2`. Output: 1, 3, 2. |
| 4 | **C** | `npm install` reads `package.json` and installs all `dependencies` into `node_modules`. `npm update express` only updates one module; `node index.js` runs the app; `npm uninstall` removes modules. |
| 5 | **D** | The event-driven column: one thread fetching events from a queue, no contention, no context switches. A, B, C describe the thread-based model. |
| 6 | **A** | multer handles `multipart/form-data`. body-parser handles JSON/raw/text/URL-encoded, cookie-parser handles cookies, express.static serves static files. |
| 7 | **C** | `*` is a wildcard in Express 4, so `abcd`, `abxcd`, `ab123cd` all match. |
| 8 | **B** | GET puts the data in the query string, read through `req.query`. `req.body` is for POST bodies and needs a parser. |
| 9 | **C** | FALSE: REST is an architectural style (not a protocol) and supports text, JSON, XML; it does not require XML. |
| 10 | **A** | The slides propose `child_process` (`exec`, `spawn`, `fork`) to use multi-core CPUs. The other options do not add parallel processes. |
| 11 | **B** | The slide says `setTimeout` runs the callback after *at least* `ms` milliseconds; the actual delay depends on OS timer granularity and load. |
| 12 | **D** | `exec` runs a command in a shell and buffers the output, delivering it when finished. `spawn` streams output; `fork` launches a Node module as a child. |
| 13 | **B** | `^4.13.3` allows ≥ 4.13.3 and < 5.0.0. A is wrong: `2.4.1` is pinned exactly. C is wrong: `engines.node` is the Node.js version. D is wrong: `scripts.start` defines what `npm start` runs; `main` is the entry file of the package. |
| 14 | **D** | JavaScript runs on one thread; a synchronous loop blocks the event loop, so every other request waits. |
| 15 | **A** | The slides state that Node has no DOM nor other browser capabilities, so the call fails. |
| 16 | **C** | The Node thread keeps an event loop; when a task completes it fires the corresponding event, which triggers the listener/callback. |

Distribution of correct answers: A = Q3, Q6, Q10, Q15 (4); B = Q1, Q8, Q11, Q13 (4); C = Q4, Q7, Q9, Q16 (4); D = Q2, Q5, Q12, Q14 (4).

## B. Short Answer — suggested answers

**B1.** Node serves requests on one thread that runs an event loop. When a request needs slow work (file, database), Node registers a callback and continues; when the work completes an event fires and the callback runs. Thread-based servers dedicate or lock threads per request/listener and pay for context switches.

**B2.** Can do: build HTTP/HTTPS servers and clients on top of TCP; access the network and file system via the JavaScript API (also: execute JS with V8, run outside browsers). Cannot: manipulate the DOM or use other browser capabilities; run as a GUI application (it runs in a terminal).

**B3.** 2³¹ − 1 = 2,147,483,647 ms. Divide by 1000 → 2,147,483.647 s; divide by 86,400 → ≈ 24.855 days. The slide's "24.8 days" is that value truncated, so it matches the 32-bit signed millisecond limit.

**B4.** (a) 22,86,36,931 = 228,636,931 per week; 4,08,79,678 = 40,879,678 per day. (b) 228,636,931 / 7 ≈ 32,662,419 downloads per day. (c) 40,879,678 / 32,662,419 ≈ 1.2516, so the last day was about 25% above the weekly average.

**B5.** (a) Blocking sequential: 3 × 200 ms = 600 ms. (b) Non-blocking, started together: ≈ 200 ms because the three I/O waits overlap (ideal case, ignoring overhead and the I/O pool limit). The thread is not idle while waiting, so other work or requests can proceed.

**B6.** `exec` runs a command in a shell and buffers its output; `spawn` launches a new process with a given command; `fork` is a special case of `spawn` used to create child processes (Node modules) that can communicate with the parent.

**B7.** (1) Set up middlewares to respond to HTTP requests; (2) a routing table to perform different actions based on HTTP method and URL; (3) dynamically render HTML pages by passing arguments to templates.

**B8.** `body-parser`: JSON, raw, text, URL-encoded form data → `req.body`. `cookie-parser`: the `Cookie` header → `req.cookies`. `multer`: `multipart/form-data` (file uploads) → `req.files` in the slide's old API (`req.file` / `req.files` with modern multer; text fields in `req.body`).

## C. Synthesis — suggested answers

**C1.** Resource: `posts`. Example design: `GET /posts` (list, 200), `GET /posts/:id` (read, 200 / 404), `POST /posts` (create, 201 with the new post), `PUT /posts/:id` (update, 200 / 404), `DELETE /posts/:id` (204 / 404). Representation: JSON such as `{ "id": 1, "author": "an", "text": "hello", "createdAt": "..." }`. Errors: 400 for invalid body, 404 for unknown id. Middleware: `express.json()` or `body-parser` for the body, `cookie-parser` if cookies are used, `multer` if posts carry image uploads, a logging middleware. The slides define PUT as "create" and POST as "update or create"; the conventional REST usage is POST = create and PUT = replace/update (idempotent). Choose one convention, document it, and apply it consistently (the answer above uses the conventional one).

**C2.** (a) The synchronous loop in `/export` runs on the only JavaScript thread, so while it runs the event loop cannot dispatch other events and every request queues; one core is saturated, the others stay idle because a single Node process uses one core for JS. (b) Fixes: run the report in a child process with `fork` and return the result by message; or run several Node processes (cluster / child processes) to use the other cores; or split the work into small asynchronous chunks, or move the export to a background job. (c) Confirm by checking that `/ping` latency stays low while `/export` is running, and that CPU load is spread across cores.

**C3.** (a) Node.js: many idle connections, I/O-bound, no per-connection thread cost. (b) Thread/process-based or native worker approach (or Node only as an orchestrator that spawns child processes): transcoding is CPU-bound and would block the event loop. (c) Node.js: mostly waiting on network/database I/O, which non-blocking I/O handles efficiently.

**C4.** (a) Each instance has its own memory, so each has its own `users` array: a user created on instance 1 is invisible on instances 2 and 3, and data is lost on restart. Cookies/sessions stored in memory have the same problem. (b) Make the API stateless and move data to a shared store, for example DynamoDB (or MongoDB / PostgreSQL), so every instance reads and writes the same data; keep sessions in the shared store or in signed tokens. (c) Scaling up inside one machine: child processes/cluster use more CPU cores of the same host (limited by that machine). Scaling out: more machines/instances behind a load balancer (needs stateless services and shared data), with better capacity and fault tolerance.

## D. Coding Exercises — suggested solutions

### D1

Expected output order: file content, `Do other tasks (blocking)`, then (non-blocking part) `Do other tasks (non-blocking)` first and the file content afterwards (printed by the callback).

```js
// blocking-vs-async.js
const fs = require('fs');
const path = require('path');

const file = path.join(__dirname, 'input.txt');

console.log('--- blocking ---');
const data = fs.readFileSync(file, 'utf8');
console.log(data);
console.log('Do other tasks (blocking)');

console.log('--- non-blocking ---');
fs.readFile(file, 'utf8', (err, content) => {
  if (err) return console.error(err.message);
  console.log(content);
});
console.log('Do other tasks (non-blocking)');
```

### D2

```js
// server.js
const http = require('http');
const fs = require('fs');
const path = require('path');

const PUBLIC_DIR = path.join(__dirname, 'public');

http
  .createServer((req, res) => {
    const { pathname } = new URL(req.url, `http://${req.headers.host}`);
    console.log(`Request for ${pathname} received.`);

    const relative = pathname === '/' ? '/index.htm' : decodeURIComponent(pathname);
    const filePath = path.join(PUBLIC_DIR, path.normalize(relative));

    // Block paths that escape the public folder
    if (!filePath.startsWith(PUBLIC_DIR + path.sep)) {
      res.writeHead(403, { 'Content-Type': 'text/html' });
      return res.end('<h1>403 Forbidden</h1>');
    }

    fs.readFile(filePath, (err, data) => {
      if (err) {
        res.writeHead(404, { 'Content-Type': 'text/html' });
        return res.end('<h1>404 Not Found</h1>');
      }
      res.writeHead(200, { 'Content-Type': 'text/html' });
      res.end(data);
    });
  })
  .listen(8081, () => console.log('Server running at http://127.0.0.1:8081/'));
```

### D3

```js
// users-api.js
const express = require('express');
const app = express();
app.use(express.json());

let users = [
  { id: 1, name: 'An' },
  { id: 2, name: 'Binh' },
];
let nextId = 3;

const findUser = (req) => users.find((u) => u.id === Number(req.params.id));

app.get('/users', (req, res) => res.json(users));

app.get('/users/:id', (req, res) => {
  const user = findUser(req);
  if (!user) return res.status(404).json({ error: 'User not found' });
  res.json(user);
});

app.post('/users', (req, res) => {
  const { name } = req.body || {};
  if (!name) return res.status(400).json({ error: 'name is required' });
  const user = { id: nextId++, name };
  users.push(user);
  res.status(201).json(user);
});

app.put('/users/:id', (req, res) => {
  const user = findUser(req);
  if (!user) return res.status(404).json({ error: 'User not found' });
  const { name } = req.body || {};
  if (!name) return res.status(400).json({ error: 'name is required' });
  user.name = name;
  res.json(user);
});

app.delete('/users/:id', (req, res) => {
  const user = findUser(req);
  if (!user) return res.status(404).json({ error: 'User not found' });
  users = users.filter((u) => u.id !== user.id);
  res.status(204).end();
});

app.listen(8081, () => console.log('Listening on http://127.0.0.1:8081'));
```

Test:

```bash
curl http://127.0.0.1:8081/users
curl -X POST -H "Content-Type: application/json" -d '{"name":"Chi"}' http://127.0.0.1:8081/users
curl -X PUT  -H "Content-Type: application/json" -d '{"name":"Chi2"}' http://127.0.0.1:8081/users/3
curl -X DELETE http://127.0.0.1:8081/users/3 -i
```

### D4

```js
// visits.js
const express = require('express');
const cookieParser = require('cookie-parser');

const app = express();
app.use(cookieParser());

// Logging middleware
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${Date.now() - start}ms`);
  });
  next();
});

app.get('/', (req, res) => {
  const visits = Number(req.cookies.visits || 0) + 1;
  res.cookie('visits', visits, { httpOnly: true });
  res.send(`Visit #${visits}`);
});

app.listen(8081, () => console.log('Listening on http://127.0.0.1:8081'));
```

### D5

```html
<!-- public/index.htm -->
<html>
  <body>
    <h3>File Upload:</h3>
    <form action="/file_upload" method="POST" enctype="multipart/form-data">
      <input type="file" name="file" />
      <input type="submit" value="Upload File" />
    </form>
  </body>
</html>
```

```js
// upload.js
const express = require('express');
const multer = require('multer');

const app = express();
const upload = multer({ dest: 'uploads/' });

app.use(express.static('public'));

app.post('/file_upload', upload.single('file'), (req, res) => {
  if (!req.file) return res.status(400).json({ error: 'No file uploaded' });
  res.json({
    message: 'File uploaded successfully',
    filename: req.file.originalname,
    storedAs: req.file.filename,
    size: req.file.size,
  });
});

app.listen(8081, () => console.log('Listening on http://127.0.0.1:8081'));
```

Note: the field name in `upload.single('file')` must match `name="file"` in the form. This replaces the old `app.use(multer({...}))` / `req.files.file` style shown in the slide.

### D6

```js
// fib-worker.js
function fib(n) {
  return n < 2 ? n : fib(n - 1) + fib(n - 2);
}

process.on('message', ({ n }) => {
  process.send(fib(n));
});
```

```js
// server-fib.js
const express = require('express');
const { fork } = require('child_process');
const path = require('path');

const app = express();

app.get('/fib/:n', (req, res) => {
  const n = Number(req.params.n);
  if (!Number.isInteger(n) || n < 0 || n > 45) {
    return res.status(400).json({ error: 'n must be an integer between 0 and 45' });
  }

  const child = fork(path.join(__dirname, 'fib-worker.js'));
  child.once('message', (result) => {
    res.json({ n, result });
    child.kill();
  });
  child.once('error', (err) => {
    if (!res.headersSent) res.status(500).json({ error: err.message });
  });
  child.send({ n });
});

app.get('/ping', (req, res) => res.send('pong'));

app.listen(8081, () => console.log('Listening on http://127.0.0.1:8081'));
```

Why it works: the heavy recursion runs in another process, so the parent's event loop stays free and `/ping` answers immediately even while `/fib/42` is computing.

### D7

```js
// timers.js
let ticks = 0;
const interval = setInterval(() => {
  ticks += 1;
  console.log(`tick ${ticks}`);
  if (ticks === 5) {
    clearInterval(interval);
    console.log('stopped');
  }
}, 1000);

const timeout = setTimeout(() => console.log('never printed'), 10000);
clearTimeout(timeout);
```

Output: `tick 1` … `tick 5`, then `stopped`; the program exits because no timers remain.
