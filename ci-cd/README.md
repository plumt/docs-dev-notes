# ci-cd

[저장소 홈](../README.md)

Jenkins 파이프라인 구성과 빌드 실패 원인 분석 자동화를 정리합니다. 로컬에서 실행할 수 없는 파이프라인을 푸시 전에 검증하는 구조, 실패 분석과 lint 자동 수정, 운영 중 겪은 문제를 다룹니다.

## 목차

- [Jenkins 파이프라인을 로컬에서 못 돌리는 전제로 설계하기](pipeline-design.md): 층 구조와 규칙의 이유, 알림 설계, 푸시 전 검증 세트
- [빌드 실패 원인 분석과 lint 자동 수정](failure-analysis-automation.md): 단서 추리와 모델 분석 분리, 릴리즈 노트 실행기, 자동 수정의 안전장치
- [Jenkins 운영 중 겪은 문제와 해결](jenkins-troubleshooting.md): 증상, 원인, 해결 표와 교훈
