[English](README.md)

# webserv

C++98로 처음부터 구현한 이벤트 기반 HTTP/1.1 웹서버입니다.  
Linux epoll(엣지 트리거)을 활용한 단일 스레드 I/O 멀티플렉싱. 42 Seoul 팀 프로젝트.

## 성능

| 요청 수 | 처리량 | 성공률 |
|---|---|---|
| 10,000 | 9,400+ req/sec | 100% |

[oha](https://github.com/hatoo/oha)로 측정.

## 기능

- HTTP/1.1 — GET, POST, DELETE, HEAD · 청크 전송 인코딩
- CGI/1.1 — PHP 및 Python · 라우트별 타임아웃 설정
- 쿠키 기반 세션 관리
- 멀티파트 파일 업로드
- 정적 파일 서빙 — MIME 타입 협상 · autoindex
- 가상 호스트 · 커스텀 에러 페이지 · 보안 헤더

## 빌드 및 실행

```bash
make
./webserv default.wbsrv
```

Linux + epoll 필요 (Ubuntu 20.04+). 설정 문법: [CONFIG_SYNTAX.md](CONFIG_SYNTAX.md)

## 팀

| | GitHub | 담당 |
|---|---|---|
| **sypyeon** | [@sypyeon](https://github.com/sypyeon) | epoll 이벤트 루프 · 소켓 I/O · HTTP 프레이밍 · 쿠키/세션 |
| **jaehylee** | [@jaehylee](https://github.com/jaehylee) | 설정 파일 형식 설계 · CGI · 핵심 추상화 (`Result<T>`, `FileDescriptor`) |
| **jaejo** | [@jaejo](https://github.com/jaejo) | 설정 파싱 · location 블록 조립 |
