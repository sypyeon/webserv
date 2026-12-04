[한국어](README.ko.md)

# webserv

An event-driven HTTP/1.1 server built from scratch in C++98.  
Single-threaded I/O multiplexing via Linux epoll (edge-triggered). 42 Gyeongsan team project.

## Performance

| Requests | Throughput | Success rate |
|---|---|---|
| 10,000 | 9,400+ req/sec | 100% |

Benchmarked with [oha](https://github.com/hatoo/oha).

## Features

- HTTP/1.1 — GET, POST, DELETE, HEAD · chunked transfer-encoding
- CGI/1.1 — PHP and Python · configurable timeouts
- Cookie-based session management
- Multipart file uploads
- Static file serving — MIME negotiation · autoindex
- Virtual hosts · custom error pages · security headers

## Build & Run

```bash
make
./webserv default.wbsrv
```

Requires Linux with epoll (Ubuntu 20.04+). Config syntax: [CONFIG_SYNTAX.md](CONFIG_SYNTAX.md)

## Team

| | GitHub | Role |
|---|---|---|
| **sypyeon** | [@sypyeon](https://github.com/sypyeon) | epoll event loop · socket I/O · HTTP framing · cookie/session |
| **jaehylee** | [@jaehylee](https://github.com/jaehylee) | config format design · CGI · core abstractions (`Result<T>`, `FileDescriptor`) |
| **jaejo** | [@jaejo](https://github.com/jaejo) | config parsing · location block assembly |
