<div align="center">

# docs-dev-notes

**비공개로 운영하는 개인 프로젝트를 공개용으로 정리한 노트 모음**

![Docs](https://img.shields.io/badge/docs-Markdown-555)
![Language](https://img.shields.io/badge/language-한국어-7c8cff)
![Source](https://img.shields.io/badge/source%20code-not%20included-lightgrey)
![Android](https://img.shields.io/badge/Android-Kotlin%20%2B%20Compose-3ddc84?logo=android&logoColor=white)

[프로젝트](#프로젝트) · [읽는 순서](#읽는-순서) · [저장소 구조](#저장소-구조) · [공개 원칙](#공개-원칙)

</div>

---

소스 코드는 공개하지 않습니다. 구조, 설계 결정, 겪은 문제와 해결 과정만 다룹니다.

## 프로젝트

| 디렉터리 | 내용 | 시작점 |
|----------|------|--------|
| [yunseong-apps](yunseong-apps/README.md) | Android 앱 9개(출시 대상 8 + 견본 1)와 공용 모듈 모노레포의 구조와 설계 | [앱 현황](yunseong-apps/README.md#앱-현황) |
| [homeserver](homeserver/README.md) | 집에서 운영하는 서버: 부팅 자동화, 리버스 프록시, 인증서 자동 갱신, 점검과 백업 | [목차](homeserver/README.md#목차) |
| [mattermost](mattermost/README.md) | 셀프호스팅 Mattermost 스택을 git 하나로 묶고 스크립트로 복원하기 | [목차](mattermost/README.md#목차) |
| [dev-tools](dev-tools/README.md) | 개발 보조 도구: 로컬 LLM 전환, 작업 위임, 비밀값 검사 | [목차](dev-tools/README.md#목차) |
| [ci-cd](ci-cd/README.md) | Jenkins 파이프라인 설계와 빌드 실패 분석 자동화 | [목차](ci-cd/README.md#목차) |

## 읽는 순서

```mermaid
flowchart LR
    A["yunseong-apps<br/>앱과 공용 모듈"] --> B["ci-cd<br/>빌드·배포 파이프라인"]
    B --> C["dev-tools<br/>개발 보조 도구"]
    D["homeserver<br/>서버 운영"] --> E["mattermost<br/>메신저 스택"]
    D --> B
```

- 앱 구조가 궁금하면 [yunseong-apps](yunseong-apps/README.md) 에서 시작해 [아키텍처](yunseong-apps/ARCHITECTURE.md)로 내려갑니다.
- 빌드·배포 자동화가 궁금하면 [ci-cd](ci-cd/README.md) 를 먼저 읽습니다.
- 서버 운영 노트는 [homeserver](homeserver/README.md) 가 입구이고, 그 위에서 도는 [mattermost](mattermost/README.md) 가 이어집니다.

## 저장소 구조

```
docs-dev-notes/
├── yunseong-apps/     Android 앱 모노레포: README, ARCHITECTURE, docs/, shared/, apps/<앱>/, screenshots/
├── homeserver/        부팅·프로세스 복구, nginx, 인증서 갱신, 점검·백업
├── mattermost/        스택 복원
├── dev-tools/         로컬 LLM, 위임·비밀값 검사, 도구 저장소 구성
└── ci-cd/             파이프라인 설계, 실패 분석, 운영 트러블슈팅
```

## 공개 원칙

도메인, IP, 계정명, 토큰, 비밀번호, 키스토어, 내부 경로, 비공개 저장소 주소는 쓰지 않습니다.
예시가 필요하면 `example.com`, `<TOKEN>` 같은 가짜 값을 씁니다.
