# vps-status-page

[English](README.md) | [简体中文](README_zh.md) | [繁體中文](README_zh-TW.md) | [日本語](README_ja.md) | 한국어

아주 단순한 다중 VPS 상태 페이지: 정적 웹페이지 하나 + 1분마다 도는 수집 스크립트로, 가진 서버 전부의 온라인 상태, CPU 부하, 메모리, 디스크, 이번 달 트래픽, 핵심 서비스 생존 여부를 한눈에 봅니다. 원격 켜기/끄기/재부팅 버튼도 선택적으로 켤 수 있습니다.

> 이 저장소는 개인용 프로젝트를 민감 정보를 제거해 범용 템플릿으로 공개한 것입니다: 예시 IP는 전부 문서용 예약 대역(203.0.113.0/24)이고, 설정·키·토큰은 사용자가 직접 채웁니다. 저장소 안에 실제 정보는 없습니다.

## 효과

- 카드 레이아웃(데스크톱 4열, 모바일 2열), 다크 테마, PWA로 휴대폰 홈 화면에 추가 가능
- 기계마다 카드 한 장: 상태 점(온라인/연결 끊김), IP와 지역, 용도 설명, CPU 부하, 메모리와 디스크 막대(70% 노랑, 90% 빨강), 이번 달 트래픽과 한도 막대, 가동 시간
- 선택적 TCP 서비스 확인(해당 포트가 리슨 중인지), 결과가 카드에 바로 표시
- 페이지는 60초마다 자동 새로고침, 전면으로 돌아올 때도 즉시 새로고침
- 선택적 제어 버튼: 지정한 기계에 켜기/끄기/재부팅을 렌더링하고, 로컬의 작은 API를 통해 미리 설정한 명령을 실행

## 구조

```
.
├── config.example.json     # 설정 예시: config.json으로 복사해 내 서버를 채우기
├── collector/
│   └── check_status.py     # 수집 스크립트: 로컬은 직접 읽고, 원격은 SSH 한 번으로 전 지표를 가져와 status.json 작성
├── web/
│   ├── index.html          # 단일 파일 상태 페이지(스타일과 스크립트 전부 인라인, 배포 즉시 사용)
│   ├── manifest.json       # PWA 매니페스트(아이콘 icon-192/512.png은 같은 폴더에 직접 배치, 선택)
│   └── status.example.json # status.json 샘플, 페이지 렌더링 효과를 바로 미리보기 가능
├── control/
│   └── control_api.py      # 선택: 원격 제어 API(기본 비활성, 토큰은 환경변수에서 읽음)
└── deploy/
    ├── nginx-status.conf.example       # nginx 사이트 예시(Basic Auth + 제어 API 리버스 프록시)
    ├── crontab.example                 # 1분 수집 cron 예시
    └── server-control.service.example  # 제어 API systemd 유닛 예시
```

데이터 흐름: `cron 1분마다 → check_status.py → status.json → nginx 정적 호스팅 → 브라우저 fetch 렌더링`. 모든 구성 요소가 Python 3 표준 라이브러리 + 시스템 기본 명령(free/df/vnstat)만 쓰고, 서드파티 의존성이 없습니다.

## 빠른 시작

1. **설정 준비**

   ```bash
   cp config.example.json config.json   # .gitignore로 제외되어 있으니 실제 값을 채워도 됨
   ```

   아래 "설정 설명"에 따라 `servers`를 내 기계로 바꾸고, `output_path`를 사이트 루트로 지정합니다.

2. **페이지 배포**: `web/` 안의 파일을 사이트 루트(예: `/var/www/status/`)에 둡니다. `index.html`과 수집이 생성하는 `status.json`이 같은 폴더에 있으면 됩니다.

3. **수집 cron 걸기**(`deploy/crontab.example` 참조):

   ```
   * * * * * VPS_STATUS_CONFIG=/opt/vps-status/config.json /usr/bin/python3 /opt/vps-status/collector/check_status.py >> /var/log/vps-status.log 2>&1
   ```

   원격 기계는 SSH 키 로그인: 수집을 실행하는 사용자가 config에서 참조하는 개인키를 갖고 있어야 하고, 각 기계에 한 번씩 수동 접속해 지문을 known_hosts에 넣어 두어야 합니다.

4. **(선택) nginx 올리기**: `deploy/nginx-status.conf.example`를 참고해 비밀번호 파일을 만들고(`sudo htpasswd -c /etc/nginx/.status_htpasswd 사용자이름`) 사이트를 활성화합니다. 순수 내부망용이라면 어떤 정적 파일 서버든 됩니다.

5. **(선택) 제어 버튼 켜기**:
   - `openssl rand -hex 24`로 토큰 생성;
   - config.json에서 `control.enabled`를 true로 바꾸고, `control.commands`에 서버 id별로 각 동작의 셸 명령을 설정(공개해도 되는 것만. 예: 로컬 기계는 reboot만);
   - `deploy/server-control.service.example`로 systemd에서 `control/control_api.py`를 실행하고, 토큰은 환경변수 `STATUS_CONTROL_TOKEN`으로 주입;
   - `web/index.html` 상단 `PAGE_CONFIG`에서 `controlEnabled`를 열고 같은 토큰을 채우고, config에서 서버에 `control_actions`(예: `["reboot"]`)를 더하면 버튼이 나타납니다.
   - ⚠️ 토큰이 정적 페이지 안에 적히므로 반쯤 공개된 셈입니다. 사이트에는 반드시 Basic Auth를 걸고, 제어 API는 127.0.0.1만 리슨하게 하며 공용망에 직접 노출하지 마세요.

## 설정 설명(config.json)

| 필드 | 설명 |
|---|---|
| `output_path` | status.json 출력 경로(사이트 루트 아래) |
| `display_timezone_offset_hours` | 선택. "업데이트 시각"을 이 시간대 오프셋으로 표시(예: 8). 비우면 수집 기계의 로컬 시간 사용 |
| `servers[].id` | 기계 고유 식별자, 페이지와 제어 API가 모두 사용 |
| `servers[].name` / `location` / `role` | 카드에 표시되는 이름, 지역, 용도 설명 |
| `servers[].host` | IP 또는 도메인 |
| `servers[].local` | true면 수집 스크립트가 그 기계 위에서 돌아 SSH 없이 지표를 직접 읽음 |
| `servers[].ssh` | 원격 기계의 `{user, key, port}`, key는 개인키 경로 |
| `servers[].traffic_quota_gb` | 이번 달 트래픽 한도(GB, 송신 기준). null이면 미입력으로 사용량만 표시 |
| `servers[].traffic_note` | 트래픽 막대 아래의 작은 설명 |
| `servers[].checks` | TCP 확인 목록: `{type:"tcp", port:443, label:"HTTPS"}` |
| `servers[].state_cmd` | 선택: 명령 하나, 출력 첫 줄을 클라우드 업체 상태로 사용(각 클라우드 CLI 조회 명령 등). 없으면 도달 가능성으로 RUNNING/UNKNOWN 표시 |
| `servers[].control_actions` | 선택: 페이지에 표시를 허용할 제어 동작 부분집합 `["start","stop","reset","reboot"]` |
| `control` | 선택적 제어 컴포넌트 설정: `enabled`, `listen`, `port`, `token_env`, `commands`(서버 id별 명령 템플릿, `{host}` `{id}` 자리표시자 지원) |

트래픽 통계는 각 기계에 `vnstat`이 필요합니다. 없는 기계는 트래픽 막대만 안 나올 뿐 다른 지표에는 영향이 없습니다.

## 보안 설명

- `config.json`, 개인키, 토큰은 저장소에 커밋하지 마세요(`.gitignore`에 제외 규칙이 미리 들어 있습니다).
- 수집용 SSH 개인키는 따로 만들어 모니터링 대상 기계 로그인에만 허용하는 것을 권장하고, 대상 기계의 `authorized_keys`에서 `command=`/읽기 전용 계정 등으로 권한을 좁히는 것도 고려하세요(고급, 자체 판단).
- 저장소의 예시 토큰 자리는 전부 비어 있고 예시 명령은 `echo` 자리표시자이며, 쓸 수 있는 실제 자격증명은 하나도 없습니다.

## 의존성

- 수집 기계: Python 3.8+, OpenSSH 클라이언트; 모니터링 대상: OpenSSH 서버, procps(free/df), 트래픽 통계는 선택적으로 vnstat
- 호스팅: 임의의 정적 파일 서버; 제어 컴포넌트 리버스 프록시 예시는 nginx

## License

MIT, [LICENSE](LICENSE) 참조.
