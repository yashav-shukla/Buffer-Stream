
<h1 align="center"><strong>Buffer-Stream</strong></h1>



A minimal Node.js HTTP server that demonstrates **request body buffering** and form handling. Submit a name via the form; it’s written to a file and can be read back. No framework — plain `http` and `fs`.

---

## Table of contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API / Routes](#api--routes)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Scripts](#scripts)
- [Tech stack](#tech-stack)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Features

- **Form submission** — POST form data is buffered with `Buffer.concat()` and parsed
- **File persistence** — Submitted value is stored in `formValues.txt`
- **Redirect after submit** — POST to `/message` returns 302 and redirects to `/`
- **Read endpoint** — GET `/read` returns the last saved value from file
- **No external framework** — Uses only Node.js built-in `http` and `fs`

---

## Prerequisites

- [Node.js](https://nodejs.org/) (v14+ recommended)
- npm (included with Node.js)

---

## Installation

```bash
# Clone the repo (or download and extract)
git clone <repository-url>
cd buffer-stream

# Install dependencies
npm install
```

> **Note:** The app uses Node’s built-in `http` and `fs`. The `fs` and `http` entries in `package.json` are optional security placeholders; the app runs without them.

---

## Configuration

| Item        | Default        | Description                    |
|------------|----------------|--------------------------------|
| Server port| `3000`         | Set in `app.js` (`server.listen(3000)`) |
| Data file  | `formValues.txt` | File where the form value is stored   |

To change the port, edit the last line in `app.js`:

```js
server.listen(3000, () => { ... });  // Change 3000 to your port
```

---

## Usage

1. **Start the server**

   ```bash
   npm start
   ```

   You should see: `Server is running`

2. **Open in browser**

   - **http://localhost:3000** — Form to enter a name and submit  
   - **http://localhost:3000/read** — View the last saved name

3. **Flow**

   - Enter a name → click **Add** → value is saved and you’re redirected to `/`
   - Visit `/read` to see the saved value

---

## API / Routes

| Method | Path       | Description |
|--------|------------|-------------|
| **GET**  | `/`        | Serves HTML form with one field: `username`, submit button **Add**, `action="/message"` method POST. |
| **POST** | `/message` | Accepts `application/x-www-form-urlencoded` body (e.g. `username=value`). Buffers body, parses value, writes to `formValues.txt`, then responds with **302** redirect to `/`. |
| **GET**  | `/read`    | Reads `formValues.txt` and responds with HTML containing the stored value. |

**Other paths:** Not handled; no response body (connection may hang or show empty). Consider adding a 404 handler.

---

## How it works

1. **GET /**  
   Server sends HTML with a form that POSTs to `/message`.

2. **POST /message**  
   - Incoming body is read in chunks with `req.on('data')` and pushed into an array.  
   - On `req.on('end')`, chunks are combined with `Buffer.concat(body)`.  
   - Buffer is converted to string and the value after `=` is taken (simple parsing for `username=...`).  
   - Value is written to `formValues.txt` with `fs.writeFile`.  
   - Response: status **302**, header `Location: /`, then `res.end()` so the browser redirects to `/`.

3. **GET /read**  
   - `fs.readFile('formValues.txt', ...)` reads the file.  
   - Response is HTML with the file content (e.g. `<h1>saved_value</h1>`).

---

## Project structure

```
buffer-stream/
├── app.js           # HTTP server, routes, buffer + file logic
├── formValues.txt   # Persisted form value (created on first POST /message)
├── package.json     # Name, scripts, license
├── package-lock.json
└── README.md
```

---

## Scripts

| Command     | Description                          |
|------------|--------------------------------------|
| `npm start`| Runs `node app.js` — starts server on port 3000 |
| `npm test` | Placeholder; exits with error (no tests yet)   |

---

## Tech stack

- **Runtime:** Node.js  
- **Server:** `http` (no Express or other framework)  
- **Storage:** `fs` — single file `formValues.txt`  
- **Body parsing:** Manual — stream chunks → `Buffer.concat` → string → split by `=`

---

## Troubleshooting

| Issue | What to do |
|-------|------------|
| **Port already in use** | Change port in `app.js` or stop the process using port 3000 (e.g. another `node app.js` or different app). |
| **`formValues.txt` missing on GET /read** | Submit the form at least once (POST `/message`) so the file is created. Add error handling in `/read` for missing file. |
| **Nothing happens on other URLs** | Only `/`, `/message`, and `/read` are implemented. Other paths get no response; add a 404 handler if needed. |
| **Special characters in name** | Current parsing is minimal (`split('=')[1]`). URL-encoded characters (e.g. `+`, `%20`) are not decoded; consider using `decodeURIComponent` for production. |

---

## License

ISC
