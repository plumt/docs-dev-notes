# docs-dev-notes

비공개로 운영하는 개인 프로젝트를 공개용으로 정리한 노트 모음. 소스 코드는 담지 않고 구조, 설계 결정, 겪은 문제와 해결 과정만 쓴다. 공개 저장소다.

## 기술 스택·명령

Markdown 문서만 있다. 빌드·테스트·실행 명령은 없다. 이미지는 `yunseong-apps/screenshots/` 의 webp 다.

## 지킬 것

- 공개 저장소다. 도메인, IP, 계정명, 토큰, 비밀번호, 키스토어, 내부 경로, 비공개 저장소 주소를 쓰지 않는다. 예시는 `example.com`, `<TOKEN>` 같은 가짜 값을 쓴다
- 앱 대외 연락처는 `support@plumt.net`, 브랜드는 plumt 다. 개인 메일·전화번호를 쓰지 않는다
- 앱 수, 모듈 수, 버전, 출시 상태는 실제와 맞춘다. 앱 소개를 바꾸면 `yunseong-apps/README.md` 의 앱 현황 표와 포트폴리오 사이트의 앱 목록이 어긋나지 않는지 본다
- 새 디렉터리나 문서를 만들면 해당 README 의 목차와 아래 인덱스에 올린다
- 노트는 한국어로 쓴다. 이모지를 쓰지 않는다

## 문서

| 문서 | 언제 읽나 |
|------|-----------|
| [README.md](README.md) | 저장소 전체 소개와 프로젝트 목록 |
| [yunseong-apps/README.md](yunseong-apps/README.md) | Android 앱 모노레포의 앱 현황, 모듈 구성, 설계 요약 |
| [yunseong-apps/ARCHITECTURE.md](yunseong-apps/ARCHITECTURE.md) | 계층 구조, 의존성 규칙, 아키텍처 패턴 |
| [yunseong-apps/docs/build-and-tooling.md](yunseong-apps/docs/build-and-tooling.md) | Convention Plugin, Guard, 빌드·테스트 인프라 |
| [yunseong-apps/docs/backend-and-web.md](yunseong-apps/docs/backend-and-web.md) | 서버·웹과 앱의 계약 |
| [yunseong-apps/shared/core.md](yunseong-apps/shared/core.md) | shared core 모듈 개요(하위 `shared/core/*.md`) |
| [yunseong-apps/shared/feature.md](yunseong-apps/shared/feature.md) | shared feature 모듈 개요(하위 `shared/feature/*.md`) |
| [yunseong-apps/apps/](yunseong-apps/apps/) | 앱별 README·architecture·features·release-notes 노트(앱마다 폴더) |
| [yunseong-apps/templates/app-template.md](yunseong-apps/templates/app-template.md) | 새 앱 문서를 쓸 때 양식(파일 구성, 배지·Mermaid·알림 규칙) |
| [mattermost/README.md](mattermost/README.md) | 셀프호스팅 메신저 스택 복원 글 목록 |
| [homeserver/README.md](homeserver/README.md) | 홈서버 노트 목차(자동 기동, nginx, 인증서 갱신, 점검·백업) |
| [homeserver/boot-and-process-recovery.md](homeserver/boot-and-process-recovery.md) | 재부팅 후 풀스택 기동 순서, pm2 데몬 복구 |
| [homeserver/nginx-reverse-proxy.md](homeserver/nginx-reverse-proxy.md) | 한 도메인 리버스 프록시 설정과 함정 |
| [homeserver/letsencrypt-auto-renew.md](homeserver/letsencrypt-auto-renew.md) | 인증서 자동 갱신 루프 |
| [homeserver/status-check-and-backup.md](homeserver/status-check-and-backup.md) | 상태 점검 CLI, 일일 백업, launchd 로컬 네트워크 권한 문제 |
| [dev-tools/README.md](dev-tools/README.md) | 개발 보조 도구 노트 목차 |
| [dev-tools/local-llm-entrypoint.md](dev-tools/local-llm-entrypoint.md) | 로컬 LLM 단일 진입점과 백엔드 전환 |
| [dev-tools/delegation-and-secret-scan.md](dev-tools/delegation-and-secret-scan.md) | 모델 위임 원칙과 비밀값 검사 |
| [dev-tools/tool-repo-layout.md](dev-tools/tool-repo-layout.md) | 도구 저장소 구성, 복원, 뼈대 생성기 |
| [ci-cd/README.md](ci-cd/README.md) | CI/CD 노트 목차 |
| [ci-cd/pipeline-design.md](ci-cd/pipeline-design.md) | Jenkins 파이프라인 층 구조, 규칙, 알림 설계 |
| [ci-cd/failure-analysis-automation.md](ci-cd/failure-analysis-automation.md) | 실패 원인 분석, lint 자동 수정 |
| [ci-cd/jenkins-troubleshooting.md](ci-cd/jenkins-troubleshooting.md) | 운영 중 문제 증상별 해결 |
