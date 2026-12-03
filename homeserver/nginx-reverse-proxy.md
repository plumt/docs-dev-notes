# nginx 리버스 프록시로 여러 서비스를 한 도메인에 올리기

홈서버에는 여러 서비스가 함께 돈다. 외부에는 하나의 도메인(예: `example.com`)만 열고, nginx 가 경로 접두사로 각 서비스에 나눠 준다. 서비스들은 모두 루프백(`127.0.0.1`)에만 바인드해서 nginx 를 거치지 않으면 접근할 수 없다.

## 구조

```
인터넷 → nginx(80/443) ─┬─ /              정적 파일(SPA)
                        ├─ /svc-a/        정적 파일(SPA)
                        ├─ /svc-a-api/    API 서버        127.0.0.1:<포트>
                        ├─ /svc-b/        API 서버        127.0.0.1:<포트>
                        └─ /svc-c         컨테이너 서비스 127.0.0.1:<포트>
```

nginx 는 Homebrew 로 설치해서 macOS 에서 직접 실행하고, 자동 시작은 `brew services` 에 맡긴다. 인증서 갱신은 [letsencrypt-auto-renew.md](letsencrypt-auto-renew.md) 에서 다룬다.

## 설정에서 잘못 쓰기 쉬운 지점

### SPA 는 `try_files` 로 폴백한다

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

클라이언트 라우터가 처리하는 경로는 서버에 파일이 없다. 파일, 디렉터리 순으로 찾고 없으면 `index.html` 을 돌려주어 라우팅을 프런트엔드에 넘긴다.

### `root` 와 `alias`

하위 경로로 정적 파일을 서빙할 때 `root` 는 접두사를 유지하고 `alias` 는 접두사를 제거한다. 빌드 산출물이 `/svc-a/` 아래에 있지 않으면 `alias` 가 맞다.

```nginx
location /svc-a/ {
    alias /path/to/svc-a-frontend/dist/;
    try_files $uri $uri/ /svc-a/index.html;
}
```

### `proxy_pass` 끝의 슬래시

`proxy_pass` 의 URL 끝에 `/` 가 있으면 nginx 가 `location` 접두사를 떼고 나머지 경로만 전달한다. 없으면 경로를 그대로 전달한다.

| 설정 | 요청 | 백엔드가 받는 경로 |
|---|---|---|
| `location /svc-a-api/` + `proxy_pass http://127.0.0.1:<포트>/;` | `/svc-a-api/health` | `/health` |
| `location /svc-b/` + `proxy_pass http://127.0.0.1:<포트>/svc-b/;` | `/svc-b/users` | `/svc-b/users` |

백엔드가 접두사를 알고 있는지(서비스 자체에 하위 경로 설정이 있는지)에 맞춰 고른다.

### 공통 헤더

```nginx
proxy_http_version 1.1;
proxy_set_header Host              $host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

`X-Forwarded-Proto` 는 백엔드가 리다이렉트 URL 을 만들 때 원래 프로토콜(http 또는 https)을 알려 준다. 빠뜨리면 HTTPS 로 들어온 요청이 HTTP 주소로 되돌려진다.

### WebSocket

실시간 연결이 필요한 서비스는 WebSocket 을 쓴다. `Upgrade` 헤더가 있을 때만 `upgrade` 를 보내도록 `map` 을 하나 두고 모든 위치에서 재사용한다.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

location /svc-c {
    proxy_pass         http://127.0.0.1:<포트>;
    proxy_set_header   Upgrade    $http_upgrade;
    proxy_set_header   Connection $connection_upgrade;
    proxy_read_timeout 86400s;
    client_max_body_size 50M;
}
```

- `proxy_read_timeout` 의 기본값(60초)이면 장시간 유지되는 WebSocket 이 끊겨 클라이언트가 계속 "연결 중" 상태가 된다. 하루 단위로 늘렸다.
- 파일 업로드가 있는 서비스는 `client_max_body_size` 도 올린다.

### 하위 경로로 서비스하는 앱은 앱 쪽 설정도 맞춘다

하위 경로 아래에서 돌리는 서비스는 앱이 자기 외부 주소(사이트 URL, context path)를 알아야 올바른 링크를 만든다. nginx 설정만 바꾸고 앱 설정을 놓치면 리다이렉트가 어긋난다.

## 서비스를 루프백에만 연다

컨테이너의 포트 매핑을 `127.0.0.1:<포트>:<포트>` 로 쓰면 호스트 밖에서 직접 접근할 수 없다. `0.0.0.0` 으로 열린 DB 포트가 외부에 노출된 적이 있어서, 컨테이너 포트는 항상 루프백으로 제한한다. 외부에서 보이는 것은 nginx 뿐이어야 한다.

## 컨테이너 볼륨은 named volume 으로

macOS 에서 호스트 디렉터리를 컨테이너에 bind mount 하면 파일이 보이지 않는 경우가 있었다. 가상화 계층의 마운트 설정에 따라 호스트 경로가 컨테이너로 전달되지 않는다. 데이터는 Docker 의 named volume 에 두고, 호스트 파일을 넣어야 하면 표준입력으로 흘려 넣는다.

## 변경 절차

- 설정을 바꾼 뒤에는 `nginx -t` 로 문법을 먼저 확인하고 통과했을 때만 `nginx -s reload` 한다.
- 설정 원본은 별도 저장소에 두고 서버에는 배포한다. 서버의 파일을 직접 고치면 이력이 사라진다.
