# 여담 Cloud Wiki

여담은 휴대폰과 디지털카메라의 여행 사진을 모아 앨범과 지도에 정리하는 서비스입니다. 이 Wiki에는 인프라를 구축하고 운영하면서 확인한 문제와 개선 과정을 기록합니다.

[서비스](https://yeodam-2gether.com) | [Cloud 코드](https://github.com/100-hours-a-week/KTB4-2nd-Cloud) | [팀 설계 문서](https://github.com/100-hours-a-week/KTB4-2nd-wiki/wiki)

## 현재 구성

V2는 FE와 BE, AI API를 ECS에 배포하고 ALB로 연결합니다. 서비스 데이터는 MySQL, 인증 상태는 App Redis에 저장합니다. AI 작업은 GPU EC2와 외부 RunPod에서 처리하고, 작업 상태를 위한 AI Redis를 별도로 둡니다. Kafka/Connect와 Debezium으로 Outbox 이벤트를 전달합니다.

초기 V1은 App EC2의 Nginx, FE, BE, MySQL과 별도 AI Worker로 구성했습니다. 현재 해당 V1 자원은 폐기했으며 아래 문서는 당시 운영 이력입니다. V3 Kubernetes 전환은 진행 중이므로 구현과 검증이 끝난 상태와 구분합니다.

## 주요 기록

- [DB 이전과 요청 보존](Dev-DB-무중단-마이그레이션) — 인증 Snapshot의 한계에서 CDC, 요청 수락으로 확장하고, 조회와 커밋 지연을 개선한 과정
- [Nginx 연결 고갈](Incident-2026-09-29-Nginx-연결-고갈) — 오류가 BE에 도달하기 전 발생한 상황과 연결 자원 분석
- [V1 부하 테스트](Dev-부하-테스트) — 당시 실행 구조의 측정 조건과 결과
- [V1 병목 분석과 비용](Dev-V1-병목-분석과-비용) — 확장 검토의 출발점

V2 이미지 조합 검증과 단일 및 다중 Task 시험은 [Cloud README](https://github.com/100-hours-a-week/KTB4-2nd-Cloud)에서 관련 코드와 PR로 연결합니다.

## 운영과 구현 문서

- [Terraform](Dev-Terraform-구성)
- [배포 파이프라인](Dev-배포-파이프라인)
- [비밀값과 설정 관리](Dev-비밀값과-설정-관리)
- [모니터링과 알림](Dev-모니터링과-알림)
- [SLI/SLO 기준](Dev-SLI-SLO-기준)

각 문서의 대상 버전과 작성 시점을 먼저 확인합니다. 특히 V1 운영 명령을 현재 V2 자원에 그대로 실행하지 않습니다.
