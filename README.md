# 🎬 LibPlayer — 내 라이브러리를 한 화면에서

Plex, Shyni, IPTV(M3U + XMLTV 편성표), 텔레그램, YouTube, 라디오·팟캐스트, BookOasis를
**한 화면에서** 보는 독립 실행형 웹 플레이어입니다. 재생 엔진은 hls.js / mpegts.js / 네이티브를
함께 쓰고, 서버는 파이썬 하나로 돕니다.

![LibPlayer 로그인 화면](images/02-login.png)

## 주요 기능

- **Plex · Shyni 통합 재생**: 같은 파일은 소스가 달라도 같은 재생 정책·설정으로 재생합니다.
  Shyni는 서버 판정(원본 / 소리 변환 / 영상 변환)을 그대로 따르고, 변환은 progressive fMP4로 받습니다.
- **재생할 곳 고르기**: 같은 영상이 텔레그램·클라우드(구글 드라이브 직접 재생)·Shyni·Plex에
  있으면 골라서 재생합니다. 마지막 선택을 기억하고, 상세 화면에서 미리 찾아 둬서 바로 뜹니다.
- **자막**: 서버 캐시와 미리 준비로 내장 자막 추출 대기를 줄이고, 탐색 뒤에도 자막을 다시 맞춥니다.
  자막 추출이 실패하면 이유를 화면에 보여 줍니다.
- **라이브 TV**: M3U·EPG 주소를 한 줄씩 넣고 주소마다 사용/미사용을 고릅니다.
  중복 채널은 하나로 합쳐 예비 주소로 붙고, 편성표 자동 다시 받기는 크론식으로 정합니다
  (예: `0 */3 * * *` = 3시간마다). KBS `1TV=KBS1` 같은 이름 별칭도 맞춥니다.
- **YouTube**: 채널·재생목록·검색을 라이브러리로 넣습니다. 한글 핸들과 인코딩된 주소도 됩니다.
  정렬(최근 추가순·오래된순·제목순·조회수순), 큰 배너, 서버 HLS 변환 재생을 지원합니다.
- **메뉴 구성**: 위쪽 메뉴에 소스·라이브러리를 직접 추가하고 이름·순서·숨김·삭제를 바꿉니다.
  장르 매핑은 소스별 접이식 그룹으로 정리되어 검색과 일괄 지정이 됩니다.
- **표지 보완**: 샤이니 중계 표지, 음악 앨범 내장 커버, 다른 라이브러리의 같은 곡 표지까지 찾아 채웁니다.
- **사용자별 권한**: 볼 수 있는 소스·라이브러리·채널을 사용자마다 제한합니다.
  고르지 않은 항목은 홈·검색·이어보기에서 빠지고 주소를 알아도 열리지 않습니다.
- 그 밖에 라디오·팟캐스트, BookOasis(도서·플러그인 뷰어), 정주행 채널, 캐스트, MCP(AI 앱 연결)를 지원합니다.

## Windows에서 쓰기 (도커 몰라도 됩니다)

1. [릴리스](https://github.com/tjeodjq/libplayer/releases)에서 `LibPlayer-windows-x64.zip`을 받습니다.
2. 압축을 풉니다.
3. **`LibPlayer.exe`를 더블클릭**합니다. 브라우저가 자동으로 열립니다.

설치 프로그램·도커·파이썬이 필요 없습니다. 자세한 내용은 [Windows 무설치판 설치](docs/install-windows.md)를 보세요.

## Linux에서 쓰기 (도커 몰라도 됩니다)

1. [릴리스](https://github.com/tjeodjq/libplayer/releases)에서 `LibPlayer-linux-x64.tar.gz`를 받습니다.
2. 압축을 풉니다: `tar -xzf LibPlayer-linux-x64.tar.gz`
3. 실행합니다: `cd LibPlayer && ./LibPlayer` — 브라우저가 자동으로 열립니다.

설치 프로그램·도커·파이썬이 필요 없습니다. 자세한 내용은 [Linux 무설치판 설치](docs/install-linux.md)를 보세요.

## 문서

| 문서 | 내용 |
|---|---|
| 🪟 [Windows 무설치판](docs/install-windows.md) | zip 풀고 `LibPlayer.exe` 더블클릭 (ffmpeg·yt-dlp 포함) |
| 🐧 [Linux 무설치판](docs/install-linux.md) | tar.gz 풀고 `./LibPlayer` 실행 (ffmpeg·yt-dlp 포함) |
| 🐳 [도커 설치](docs/install-docker.md) | Docker Compose 설치 → 볼륨·포트 → 업데이트·백업 |
| ⚙️ [설정 가이드](docs/setup-guide.md) | 소스 넣기(Plex·Shyni·텔레그램·IPTV·YouTube·BookOasis), 공통 재생, 메뉴·장르, 권한, 문제 해결 |

## 빠른 실행

필요한 것: Python 3.10 이상. 변환 재생과 YouTube HLS에는 **ffmpeg**가 필요하고,
클라우드 직접 재생의 재생 계정 확인에는 **rclone**이 쓰입니다(없어도 나머지는 돕니다).
YouTube 목록·스트림 추출용 `yt-dlp`는 `requirements.txt`로 함께 설치됩니다.

```bash
docker pull ghcr.io/tjeodjq/libplayer:latest
python3 -m venv .venv                 # Ubuntu/Debian은 시스템 pip 설치를 막아서 venv를 쓴다
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m libplayer         # http://127.0.0.1:8899
```

`python3 -m venv`가 안 되면 먼저 `sudo apt install python3-venv ffmpeg`.
집 안 TV·폰에서 보려면 `MP_HOST=0.0.0.0`으로 실행하세요.
처음 접속하면 관리자 계정 만들기 화면이 나옵니다.

상시 실행(systemd)과 도커 설치는 위 문서 링크를 보세요.

## 환경변수

| 환경변수 | 기본값 | 설명 |
|---|---|---|
| `MP_HOST` / `MP_PORT` | `127.0.0.1` / `8899` | 집 안 TV·폰에서 보려면 `MP_HOST=0.0.0.0` |
| `MP_USER` / `MP_PASSWORD` | (없음) | 사용자가 아직 없을 때 이 아이디/비밀번호로 **첫 관리자**를 만듭니다 |
| `MP_DATA_DIR` | `libplayer/data` | 설정·사용자·캐시 위치. git에 안 올라감 |
| `MP_STREAM_ALLOW` | (없음) | 일반 사용자 스트림 중계에 더 허락할 집 안 주소 (쉼표로 `호스트` 또는 `호스트:포트`) |
| `MP_TRUSTED_PROXIES` | `127.0.0.1,::1` | 리버스 프록시 주소. 이 주소에서 온 요청만 `X-Forwarded-For`를 믿습니다 |
| `MP_UPDATE_TOKEN` | (없음) | 비공개 저장소 소스 기준 새 버전 확인용 토큰. 없으면 공개 Docker 패키지 태그로 확인합니다 |
| `MP_UPDATE_CHECK` | `1` | `0`이면 새 버전 자동 확인을 끕니다 |

## 업데이트

- **venv/systemd**: 설정 > 상태 > 업데이트 > [지금 업데이트]로 화면에서 됩니다
  (git pull → requirements 변경 시 pip → 점검 실패 시 되돌림 → 스스로 다시 시작).
  직접 하려면 `git pull && sudo systemctl restart libplayer`.
- **도커 (공개 패키지)**: `docker compose pull && docker compose up -d`.
  이미지는 `ghcr.io/tjeodjq/libplayer:latest` (버전 태그도 있음). 저장소는 비공개로 유지됩니다.

버전은 `libplayer/__init__.py`의 `__version__` 한 곳에서 정하고, 변경 이력은
`web/js/credits.js`의 CHANGELOG에 적습니다. 버전·변경 이력은 관리자에게만 보입니다.

## 보안 메모

- 설정 파일은 권한 0600으로 저장되고, 로그에서는 토큰·비밀번호가 가려집니다.
- 쿠키 인증 요청은 같은 출처에서 온 것만 받습니다(CSRF 방지). 보안 헤더를 모든 응답에 붙입니다.
- BookOasis 플러그인은 격리된 프레임에서 돌고, 클라우드 직접 재생 키는 추측할 수 없게 만들어
  재생할 때마다 권한을 다시 확인합니다.
- 백업 파일에는 소스 토큰과 비밀번호 해시가 들어 있으니 안전하게 보관하세요.

## 개발·테스트

```bash
.venv/bin/pip install pytest && .venv/bin/python -m pytest -q
```

화면 테스트(`tests/e2e`)는 헤드리스 Chromium으로 실제 서버를 띄워 돌립니다.

```bash
.venv/bin/pip install pytest playwright && .venv/bin/python -m playwright install chromium
LIBPLAYER_E2E=1 .venv/bin/python -m pytest -v tests/e2e
```

## 출처

LibPlayer는 [yume-script/ym_player](https://github.com/yume-script/ym_player)에서 출발해
자체 저장소에서 이어서 개발하고 있습니다. 원본 프로젝트에 감사드립니다.

## 라이선스

독점 라이선스입니다. 설치·사용·업데이트만 허용하고 수정·재배포는 금지합니다. [LICENSE](LICENSE) 참고.
