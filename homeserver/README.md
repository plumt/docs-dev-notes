# homeserver

[저장소 홈](../README.md)

집에서 운영하는 서버의 구성과 자동화를 정리합니다. 재부팅 후 자동 기동과 프로세스 복구, nginx 리버스 프록시, Let's Encrypt 인증서 자동 갱신, 상태 점검과 일일 백업을 다룹니다. 설정은 `example.com`, `<포트>` 같은 자리표시자로 일반화했습니다.

## 목차

- [재부팅 후 풀스택 자동 기동과 프로세스 복구](boot-and-process-recovery.md): 기동 순서와 준비 완료 판단, launchd 의 PATH 문제, pm2 데몬을 launchd 로 감시한 이유, 오래 켠 프로세스의 주기 재기동
- [nginx 리버스 프록시로 여러 서비스를 한 도메인에 올리기](nginx-reverse-proxy.md): 경로 접두사 분배, `proxy_pass` 슬래시, WebSocket, 루프백 바인드
- [Let's Encrypt 인증서 자동 갱신 루프](letsencrypt-auto-renew.md): 만료일 기준 상시 루프, 재시도 간격, launchd 설정
- [상태 점검 CLI 와 일일 백업](status-check-and-backup.md): 서비스 상태 확인과 자동 복구, 스테일 락, 백업 대상과 복구, launchd 의 로컬 네트워크 권한 문제
