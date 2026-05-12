# Node.js File Server

This project is a simple File Server built using Node.js with the built-in `http` and `fs` modules.

## Features

- Loads an HTML file on the home route (`/`)
- Uses `fs.readFile()` to read files
- Shows `500 Internal Server Error` if file loading fails
- Shows `404 Page not found` for invalid routes

---

# Project Structure

```bash
project-folder/
│
├── app.js
├── 3.FileServer.html
├── package.json
└── README.md
```

---

# Installation

## Step 1

Open the project folder.

## Step 2

Initialize npm:

```bash
npm init -y
```

---

# package.json

```json
{
  "type": "module"
}
```

---

# Run the Project

```bash
node app.js
```

---

# Server URL

```bash
http://localhost:5050
```

---

# Code Explanation

## Import Modules

```js
import http from "http";
import fs from "fs";
```

- `http` → Used to create the server
- `fs` → Used to read files

---

## Create Server

```js
http.createServer()
```

Creates the HTTP server.

---

## Read HTML File

```js
fs.readFile("3.FileServer.html")
```

Reads the HTML file from the project folder.

---

## Success Response

```js
res.writeHead(200, { "Content-Type": "text/html" });
```

Sends a successful HTML response.

---

## Error Response

```js
res.writeHead(500)
```

Shows an error if the file is not loaded.

---

## 404 Error

```js
res.writeHead(404)
```

Displays "Page not found" for invalid routes.

---

# HTML File

File Name:

```bash
3.FileServer.html
```

This file is displayed in the browser.

---

# Output

## Home Route

```bash
http://localhost:5050/
```

The HTML page will open in the browser.

---

## Invalid Route

```bash
http://localhost:5050/abc
```

Output:

```bash
Page not found
```

---

# Important Note

There is an extra `S` in your code:

```js
const port = 5050;
S
server.listen(port)
```

Remove it to avoid errors.

Correct Code:

```js
const port = 5050;

server.listen(port, () => {
    console.log(`Server running at http://localhost:${port}`);
});
```

---

# Author

Dharmik Ahir
