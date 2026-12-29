# Travel Sphere: 웹과 Android가 함께 쓰는 여행 계획·채팅 서비스

> 지도에서 여행 코스를 짜고, 같은 서버로 연결된 웹과 앱에서 실시간으로 대화하는 여행 커뮤니티입니다. AWS EC2에 직접 배포했고, 지금은 Docker Compose로 다시 띄울 수 있습니다.

**포트폴리오 PDF:** [Travel Sphere 포트폴리오 보기](https://drive.google.com/file/d/1aZzBDxMfVpkDcgtCaGSQ6Lq-m5SLxGck/view?usp=sharing) (AWS 배포·문제 해결·Docker 구성·장애 시험, 16장)

| 여행 코스 (EC2에 배포한 화면) | Android 앱 |
|---|---|
| ![여행 코스 화면](docs/images/web-course.png) | ![Android 앱 화면](docs/images/app.png) |

- 기간: 2025년 2학기 (2025.9 ～ 12, 코드 작성은 11월부터), 2026.12 점검과 재배포 구성
- 형태: 데이터베이스·TCP/IP 과목 프로젝트, 1인 개발
- 배포: 2025년 12월 AWS EC2. 지금은 서버를 내렸고, GitHub Actions가 올릴 때마다 Docker로 띄워 확인합니다.

| 저장소 | 내용 | 기술 | 확인 |
|---|---|---|---|
| [travel-platform](https://github.com/hyeonu8745/travel-platform) | 웹, 서버, Android 앱 코드 | React 19, Node.js, Express 5, Socket.IO, MySQL, Java | ![CI](https://github.com/hyeonu8745/travel-platform/actions/workflows/ci.yml/badge.svg) |
| [travel-platform-aws](https://github.com/hyeonu8745/travel-platform-aws) | AWS 배포 기록과 Docker 배포 구성 | AWS EC2, Nginx, PM2, Docker Compose, GitHub Actions | ![CI](https://github.com/hyeonu8745/travel-platform-aws/actions/workflows/ci.yml/badge.svg) |

## 주요 기능

| 기능 | 내용 |
|---|---|
| 여행 코스 | Google 지도에서 장소를 골라 일차별로 정리하고 이동 순서를 선으로 표시 |
| 실시간 채팅 | Socket.IO 그룹 채팅, 닉네임으로 초대, 24시간 인기 채팅방 |
| 커뮤니티 | 게시판 4개, 사진 첨부, 댓글, 검색 |
| 회원과 관리자 | JWT 로그인, 관리자의 이용 정지와 글·채팅방 삭제 |

![두 사용자의 채팅 화면](docs/images/web-chat.png)

## 시스템 구성

![Docker Compose 구성](docs/images/architecture.png)

2025년에는 EC2 한 대에 Nginx, Node.js(PM2), MySQL을 직접 설치했습니다. 이때는 브라우저가 3000번 포트로 API에 바로 접속했습니다. 지금은 Nginx만 밖으로 열고 API와 DB는 내부망에 둡니다. 두 구성의 비교는 [travel-platform-aws](https://github.com/hyeonu8745/travel-platform-aws)에 있습니다.

## 다시 점검하며 찾은 문제

원래 코드에서 먼저 재현한 뒤 고쳤습니다.

| 문제 | 원인 | 해결 |
|---|---|---|
| 22번째 재시작부터 서버가 켜지지 않음 | 켤 때마다 테이블을 고치는 설정(`sync({ alter: true })`)이 같은 인덱스를 계속 추가해 테이블당 64개 제한에 도달 | 없는 테이블만 만들도록 변경. 70번 재시작해도 인덱스 수 그대로 |
| 빈 채팅 메시지 하나에 서버 전체가 꺼짐 | 예외 처리 바깥에서 받은 값을 꺼냄 | 값을 확인한 뒤 처리하고, 오류는 보낸 사람에게만 알림 |
| 프로세스를 2개로 늘리면 채팅이 40번 중 19번만 전달 | 채팅방 정보가 프로세스마다 따로 있음 | 프로세스 1개로 운영. 늘리려면 Redis 어댑터가 필요 |
| 3MB 사진이 413 오류로 막힘 | Nginx 기본 업로드 제한 1MB | 6MB로 조정 |
| 한글이 저장되지 않음 | DB 기본 문자셋이 latin1 | 테이블과 DB를 utf8mb4로 지정 |

## 자동 확인

| 대상 | 내용 |
|---|---|
| API | 실제 MySQL에 연결한 통합 테스트 17개. 로그인, 권한, 채팅, 여행 저장 취소, 업로드 |
| 배포 | Docker Compose로 띄운 뒤 회원가입, 채팅 연결, 사진 올리기 |
| 장애 | API와 MySQL을 꺼서 스스로 회복하는지 확인 (API 2초 안, MySQL 약 4초) |
| 데이터 | 컨테이너를 모두 지우고 다시 만들어도 계정과 사진이 남는지 확인 |

## 데이터베이스

![데이터베이스 구조](docs/images/erd.png)

## 실행 방법 (Windows cmd)

준비물: Docker Desktop

```
git clone https://github.com/hyeonu8745/travel-platform-aws.git
cd travel-platform-aws
copy .env.example .env
notepad .env
```

`.env`에 DB 비밀번호 2개와 `JWT_SECRET_KEY`를 채우고 실행한 뒤 http://localhost 로 접속합니다. Google 지도 키가 없으면 지도만 나오지 않습니다.

```
docker compose up -d --build
```

## 알려진 한계

- **HTTPS 없음:** 2025년 배포는 도메인 없이 IP와 HTTP로 열었습니다. 실제 서비스라면 도메인과 인증서가 필요합니다.
- **단일 장애 지점:** 서버, API, DB가 모두 하나씩입니다.
- **정지된 회원의 연결:** 이용을 정지해도 이미 연결된 채팅은 다시 접속할 때까지 유지됩니다.
- **사진 저장:** 서버 디스크에 저장하므로 서버를 여러 대로 늘리려면 S3 같은 공용 저장소가 필요합니다.
- **앱의 서버 주소:** 에뮬레이터용 주소가 코드에 적혀 있어, 실제 폰에서 쓰려면 바꿔서 빌드해야 합니다.

## 만든 방식

2025년에는 Gemini로 코드를 작성했고, 문제가 많아 직접 실행하고 고치면서 완성해 배포했습니다. 2026년 12월에는 Claude로 코드를 점검해 위의 문제를 찾아 고치고, 통합 테스트와 Docker 배포 구성을 추가했습니다.
