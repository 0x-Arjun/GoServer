# GoServer

A basic HTTP web server written in Go using the `net/http` standard library.

## Routes
- `GET /` — Serves static HTML files from `./static`
- `GET /hello` — Returns a plain-text greeting
- `POST /form` — Parses and displays submitted form fields

## Run Locally
```bash
go run main.go