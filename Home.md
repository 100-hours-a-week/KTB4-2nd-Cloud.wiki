# 여담 Cloud Wiki

## 서비스 소개

### 여담(旅談)

여담은 휴대폰과 디지털카메라 등의 여러 기기로 찍은 여행 사진을 한곳에 모아 자동으로 정리해 주는 서비스입니다.

사진의 촬영 시간과 위치 정보를 분석해 GPS가 없는 디지털카메라 사진의 촬영 장소를 추정하고, 사진을 장소별 앨범으로 정리합니다. 정리된 사진은 지도 위에서도 확인할 수 있습니다.

- 서비스: [https://yeodam-2gether.com](https://yeodam-2gether.com)
- 주요 기능: 사진 일괄 업로드, 촬영 위치 복원, 장소별 앨범 및 지도 기반 사진 확인


이 위키에는 V1 인프라를 만들고 운영하면서 구현한 내용과 겪은 문제를 기록합니다. 구조를 정한 과정은 팀 위키의 설계 문서에 있습니다.

<br>

## V1 구성

```mermaid
flowchart LR
  U["사용자"] --> N["App EC2<br/>Nginx, FE, BE, MySQL"]
  N --> S3[("S3<br/>원본 사진")]
  N --> W["Worker EC2<br/>AI (작업 시에만 실행)"]
  W --> S3
  G["GitHub Actions<br/>OIDC + SSM 배포"] --> N
  G --> W
```

| 항목 | 구성 |
| --- | --- |
| 리전 | 서울 (`ap-northeast-2`) |
| 서버 | App `t3.medium`, Worker `c7i.xlarge` |
| 배포 | Docker Compose, GHCR 이미지, GitHub Actions 수동 승인 배포 |
| 인프라 코드 | Terraform (S3 Remote State) |
| 관측 | CloudWatch Logs, Metrics, Dashboard, Discord 알림 |

<br>

## 문서

**개발 / 운영**

| 문서 | 내용 |
| --- | --- |
| [V1 인프라 구성](Dev-V1-인프라-구성) | 서버 구성, 데이터 저장 위치, 요청 경로 |
| [Terraform 구성](Dev-Terraform-구성) | 버전 고정, Remote State, Plan 확인 기준 |
| [네트워크와 접근 제어](Dev-네트워크와-접근-제어) | VPC, Security Group, IAM Role 분리 |
| [서버와 Docker Compose 구성](Dev-서버와-Docker-Compose-구성) | Host 초기 설정, Compose 네트워크와 설정 |
| [비밀값과 설정 관리](Dev-비밀값과-설정-관리) | Parameter Store 경로 설계와 배포 시 주입 |
| [배포 파이프라인](Dev-배포-파이프라인) | 이미지 발행부터 운영 배포, 복구까지 |
| [AI Worker 온디맨드 운영](Dev-AI-Worker-온디맨드-운영) | 필요할 때 켜고 유휴 시 자동 종료 |
| [모니터링과 알림](Dev-모니터링과-알림) | 로그 수집, Dashboard, Alarm |
| [SLI/SLO 기준](Dev-SLI-SLO-기준) | 서비스 판단 기준과 목표 |
| [부하 테스트](Dev-부하-테스트) | 150장 여행 기준 측정 결과 |

**트러블슈팅, 장애 기록**은 오른쪽 사이드바에 있습니다.
