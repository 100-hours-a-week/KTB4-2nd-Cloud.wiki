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

**설계**

- [EC2 + Docker Compose 초기 배포 설계](https://github.com/100-hours-a-week/KTB4-2nd-wiki/wiki/EC2---Docker-Compose-초기-배포-설계)
- [CI 파이프라인 설계](https://github.com/100-hours-a-week/KTB4-2nd-wiki/wiki/CI-파이프라인-설계)
- [CD 파이프라인 설계](https://github.com/100-hours-a-week/KTB4-2nd-wiki/wiki/CD-파이프라인-설계)
- [컨테이너 기반 서비스 확장 및 운영 자동화 설계](https://github.com/100-hours-a-week/KTB4-2nd-wiki/wiki/컨테이너-기반-서비스-확장-및-운영-자동화-설계)

**개발 / 운영**

- [SLI/SLO 기준](Dev-SLI-SLO-기준)
- [부하 테스트](Dev-부하-테스트)

**장애 기록**

- [2026-09-29 Nginx 동시 연결 고갈](Incident-2026-09-29-Nginx-연결-고갈)
