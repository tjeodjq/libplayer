# LibPlayer 설치 가이드 ② 도커 (Docker Compose)

> 이 문서만 따라 하면 설치가 끝나도록 썼습니다. 리눅스 서버 + Docker Engine + Docker Compose(v2) 기준입니다.
> 설치한 뒤 화면 설정 → [setup-guide.md](setup-guide.md)

저장소는 비공개이지만 **Docker 패키지는 공개**입니다. 소스 없이
`ghcr.io/tjeodjq/libplayer` 이미지를 받아 설치·업데이트할 수 있습니다.
클라우드 직접 재생에서 rclone 드라이브를 쓰려면 **경로를 맞춰 마운트**해야 합니다.

---

## 0. 무엇이 설치되나

| 항목 | 위치 (이 문서 기준) |
|---|---|
| 프로그램(저장소) | `/opt/libplayer` |
| 설정·사용자·텔레그램 세션·색인·캐시 | `/opt/libplayer/data` → 컨테이너 안 `/data` |
| 컨테이너 이름 | `libplayer` |
| 접속 주소 | `http://서버IP:8899` |

이미지에 들어 있는 것: Python 3.12, ffmpeg(변환 재생·YouTube HLS), 한글 글꼴(자막 입히기),
rclone, 그리고 `requirements.txt`의 파이썬 패키지(yt-dlp 포함).
호스트에 ffmpeg·rclone·yt-dlp를 따로 깔 필요는 없습니다.

---

## 1. 도커 설치 (이미 있으면 건너뛰기)

```bash
docker --version && docker compose version     # 둘 다 버전이 나오면 설치돼 있음
```

없으면 (Ubuntu/Debian):

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER     # sudo 없이 docker를 쓰려면 - 한 번 로그아웃했다 다시 로그인
```

---

## 2. 내려받기 (공개 패키지)

```bash
sudo mkdir -p /opt/libplayer/data
cd /opt/libplayer
docker pull ghcr.io/tjeodjq/libplayer:latest
```

`docker-compose.yml`을 아래처럼 만듭니다 (전체 예시는 저장소의
`docker-compose.example.yml`과 같고, 핵심은 `image:` 줄입니다).

```yaml
services:
  libplayer:
    image: ghcr.io/tjeodjq/libplayer:latest
    container_name: libplayer
    restart: unless-stopped
    environment:
      TZ: Asia/Seoul
      MP_USER: admin
      MP_PASSWORD: "처음-비밀번호를-바꾸세요"
    volumes:
      - ./data:/data
    ports:
      - "8899:8899"
```

특정 버전으로 고정하려면 `ghcr.io/tjeodjq/libplayer:1.0.2`처럼 버전 태그를 씁니다.
소스에서 직접 빌드하는 경우(개발자)만 저장소를 clone해 `build: .`로 바꿉니다.

---

## 3. `docker-compose.yml` 고치기

```bash
nano docker-compose.yml
```

기본 내용에서 필요한 곳만 고치면 됩니다.

```yaml
services:
  libplayer:
    image: ghcr.io/tjeodjq/libplayer:latest
    container_name: libplayer
    restart: unless-stopped
    environment:
      TZ: Asia/Seoul
      MP_USER: admin          # 사용자가 없을 때만 첫 관리자 생성. 처음 띄운 뒤 비밀번호를 바꾸세요
      MP_PASSWORD: 바꿀비밀번호
    volumes:
      - ./data:/data          # 설정·사용자·세션·캐시. 지우면 처음부터. 백업 대상
    ports:
      - "8899:8899"
```

선택 항목(예제 파일에 주석으로 들어 있습니다):

| 항목 | 언제 |
|---|---|
| `MP_UPDATE_TOKEN` | 비공개 저장소의 새 버전 알림을 받을 때 (GitHub 읽기 전용 토큰) |
| `MP_STREAM_ALLOW` | 일반 사용자 중계에 더 허락할 집 안 주소 |
| `MP_TRUSTED_PROXIES` | 리버스 프록시 뒤에서 진짜 접속 IP를 볼 때. 도커 bridge 뒤 프록시면 예: `172.16.0.0/12` |
| `MP_RCLONE_CONFIG` | 자동 올리기·클라우드 직접 재생에서 rclone 원격을 쓸 때, rclone.conf 경로 |
| 미디어 폴더 마운트 | Plex 원본 파일을 직접 읽거나 rclone mount 폴더를 쓸 때. Plex가 보는 경로와 **같은 경로**로 마운트 |
| `/dev/dri` 장치 | Intel Quick Sync / VAAPI 하드웨어 인코딩을 쓸 때 |

rclone 원격을 쓰려면 호스트의 rclone 설정 폴더를 읽기 전용으로 마운트하세요.

```yaml
    volumes:
      - ./data:/data
      - /root/.config/rclone:/config/rclone:ro
    environment:
      MP_RCLONE_CONFIG: /config/rclone/rclone.conf
```

rclone mount 폴더를 마운트할 때는 마운트가 나중에 떠도 보이게 `rslave`를 붙입니다.

```yaml
      - /mnt/gdrive:/mnt/gdrive:ro,rslave
```

---

## 4. 빌드하고 실행

```bash
cd /opt/libplayer
docker compose up -d
docker compose ps
docker compose logs -f libplayer     # LibPlayer 버전과 주소가 찍히면 정상. Ctrl+C로 로그만 빠져나옴
```

브라우저에서 `http://서버IP:8899`를 엽니다.
`MP_USER`/`MP_PASSWORD`를 넣었으면 그 계정으로 로그인하고, 바로 비밀번호를 바꾸세요.
넣지 않았으면 **관리자 계정 만들기** 화면이 나옵니다.

방화벽을 쓴다면 8899 포트를 집 안 네트워크에만 열어 두세요.
인터넷에 직접 여는 것은 권장하지 않습니다. 밖에서 보려면 아래 리버스 프록시(https)를 쓰세요.

---

## 5. 첫 설정

로그인한 뒤 왼쪽 아래 ⚙️ **설정**에서 소스를 넣습니다. 순서는 [설정 가이드](setup-guide.md)를 따르세요.

1. 설정 > 소스에서 Plex 또는 Shyni 추가
2. 필요하면 텔레그램, IPTV, YouTube, BookOasis 추가
3. 설정 > 공통 > 재생 (Plex · Shyni 공통)에서 재생 방식·재생할 곳 고르기 확인
4. 설정 > 바로가기에서 위쪽 메뉴와 장르 구성
5. 설정 > 사용자에서 가족 계정과 볼 수 있는 범위 지정

소스 주소는 **컨테이너 안에서 닿는 주소**로 적어야 합니다.
같은 서버의 Plex·Shyni라도 `localhost`는 컨테이너 자신을 가리키므로,
서버의 LAN IP(예: `http://192.168.0.10:32400`)를 쓰세요.

---

## 6. 업데이트

공개 패키지를 받으면 됩니다. 앱의 업데이트 확인은 토큰 없이 패키지 버전 태그를 봅니다.

```bash
cd /opt/libplayer
docker compose pull
docker compose up -d
docker compose logs --tail 20 libplayer
```

데이터는 `./data` 볼륨에 그대로 남습니다.
새 버전 알림은 `MP_UPDATE_TOKEN`을 넣었을 때만 확인합니다.

---

## 7. 백업과 복원

- 화면에서: 설정 > 백업에서 설정 전체를 JSON 파일로 받고, 같은 화면에서 복원합니다.
- 폴더째: 컨테이너를 멈추고 `data` 폴더를 복사하면 사용자·텔레그램 세션·색인까지 옮겨집니다.

```bash
cd /opt/libplayer
docker compose stop libplayer
cp -a data ~/libplayer-data-backup
docker compose start libplayer
```

백업 파일에는 소스 토큰과 비밀번호 해시가 들어 있으니 안전하게 보관하세요.

---

## 8. https 리버스 프록시 (선택)

휴대폰 앱 설치와 MCP(AI 앱) 연결은 https에서만 됩니다. 같은 서버의 Caddy라면:

```text
libplayer.내도메인.com {
    reverse_proxy 127.0.0.1:8899
}
```

프록시가 도커 bridge를 거쳐 들어오면 `docker-compose.yml`에
`MP_TRUSTED_PROXIES: 172.16.0.0/12`를 넣어 로그인 실패 제한이 접속자 IP마다 걸리게 하세요.

---

## 9. 문제 해결

| 증상 | 확인할 것 |
|---|---|
| 접속이 안 됨 | `docker compose ps`, `docker compose logs libplayer`, 방화벽 8899 |
| Plex·Shyni 연결 실패 | 소스 주소가 컨테이너에서 닿는지. `localhost` 대신 LAN IP 사용 |
| 변환 재생이 안 됨 | 이미지 안 ffmpeg 문제인지 로그 확인. 오래된 이미지면 다시 빌드 |
| YouTube 목록이 안 나옴 | yt-dlp가 막힌 경우일 수 있음. `git pull` 후 다시 빌드하면 최신 yt-dlp 포함 |
| 클라우드 직접 재생이 안 됨 | rclone.conf 마운트와 `MP_RCLONE_CONFIG`, Shyni 쪽 직접 재생 설정 확인 |
| 권한 오류 | `data` 폴더 소유자. 컨테이너가 쓸 수 있어야 함 |
