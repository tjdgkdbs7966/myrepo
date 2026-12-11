# AWS CI/CD 파이프라인 실습 (GitHub → CodeBuild → ECR → CodePipeline → ECS/Fargate)

GitHub에 코드를 push하면 CodeBuild가 Docker 이미지를 빌드해 ECR에 올리고, CodePipeline이 그 이미지로 ECS(Fargate) 서비스를 자동 갱신하는 CI/CD 실습 기록입니다.

- 실습 일자: 2026-12-11
- 리전: ap-northeast-2 (서울)

## 아키텍처

```mermaid
flowchart LR
    A[GitHub<br/>myrepo] -->|push 감지<br/>CodeConnections| B[Source]
    subgraph P[CodePipeline · myPipeline]
        B --> C[Build<br/>CodeBuild mybuild]
        C --> D[Deploy<br/>Amazon ECS]
    end
    C -->|이미지 push| E[(ECR<br/>cicd/myecr)]
    D -->|서비스 갱신| F[ECS 서비스<br/>myweb-svc · Fargate x3]
    E -->|pull| F
    U[사용자] --> G[ALB<br/>myALB] -->|HTTP 80| F
```

## 사용 서비스

| 서비스 | 역할 |
| --- | --- |
| EC2 (Amazon Linux 2023) | Dockerfile 작성·검증용 테스트 호스트 |
| ECR | Docker 이미지 저장소 (`cicd/myecr`) |
| ECS / Fargate | 컨테이너 실행 환경 (`mycluster`, `myweb-svc`) |
| ALB | 서비스 앞단 로드 밸런서 (`myALB`, `myALB-TG`) |
| GitHub + AWS CodeConnections | 소스 저장소와 AWS 연결 (GitHub 앱 방식) |
| CodeBuild | 이미지 빌드·push, `imagedefinitions.json` 생성 (`mybuild`) |
| CodePipeline | Source → Build → Deploy 관리 (`myPipeline`, V2) |

## 리포지토리 구성

| 파일 | 설명 |
| --- | --- |
| `Dockerfile` | CentOS Stream 9 + httpd 웹 서버 이미지 |
| `index.html` | 기본 페이지 (`WEB`) |
| `buildspec.yml` | CodeBuild 빌드 사양 |
| `update.html` | CI/CD 동작 확인용 페이지 |

## 작업 절차

1. **Docker 이미지 빌드 (EC2)**: 컨테이너에서 httpd를 수동으로 구성해 본 뒤 같은 결과를 내는 Dockerfile을 작성하고 빌드·실행해서 확인
2. **ECR**: `cicd/myecr` 리포지토리 생성, EC2에 IAM 역할을 연결한 뒤 이미지 push
3. **ECS**: 클러스터 `mycluster`, 태스크 정의 `mytask` 생성 (컨테이너 이름 `myweb`, 포트 80)
4. **서비스 + ALB**: `myweb-svc` 생성(태스크 3개), ALB를 새로 만들어 연결한 뒤 DNS 이름으로 접속 확인
5. **GitHub**: `myrepo` 생성, Dockerfile·index.html push (비밀번호 대신 개인 액세스 토큰 사용)
6. **CodeBuild**: `buildspec.yml` 추가, GitHub 앱 연결(`myGitHub`), 빌드 프로젝트 `mybuild` 생성, 서비스 역할에 ECR 권한 추가
7. **CodePipeline**: Source(GitHub) → Build(mybuild) → Deploy(ECS myweb-svc) 구성, `update.html` push로 자동 배포 확인
8. **정리**: 파이프라인, 빌드, ECS, ALB, ECR, EC2, S3, 보안 그룹, IAM 순으로 삭제

## buildspec.yml 핵심

- ECR 로그인 → 커밋 해시 7자리를 태그로 이미지 빌드·push
- `post_build`에서 `imagedefinitions.json` 생성 → Deploy 단계가 이 파일로 새 태스크 정의를 만듦
- `imagedefinitions.json`의 `name`(`myweb`)은 태스크 정의의 컨테이너 이름과 반드시 같아야 함

## 트러블슈팅 (실제로 겪은 문제)

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 컨테이너 안에 httpd가 설치되지 않음 | 여러 줄을 한 번에 붙여넣어 `docker run` 전에 다음 명령이 입력됨 | 컨테이너에 들어간 뒤 명령을 한 줄씩 실행 |
| `ACCOUNT_ID: No such file or directory` | 문서의 `<ACCOUNT_ID>`를 그대로 입력해서 bash가 `<`를 리다이렉션으로 해석 | `ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)`로 변수 사용 |
| `yum`에서 superuser 오류, 파일이 안 보임 | 재접속 후 `ec2-user` 상태 (작업 파일은 `/root/docker`에 있음) | `sudo su -` 후 진행 |
| ALB DNS로 접속 시 시간 초과 (대상 그룹은 healthy) | 서비스 생성 때 default 보안 그룹만 선택해서 ALB에 HTTP 80 인바운드가 없음 | HTTP 80 보안 그룹을 만들어 ALB에 **추가** (default는 유지: ALB→태스크 통신에 필요) |
| CodeBuild 런타임에 Base만 나옴 | 실행 모드가 '인스턴스'로 선택됨 | 실행 모드를 '컨테이너'로 바꾸면 Standard 이미지가 나옴 |
| docker build 실패 가능 | CodeBuild 권한 있음(Privileged) 미체크 | 환경 > 추가 구성 > 권한 있음 체크 |
| `git push` 시 `Invalid username or token` | 비밀번호 칸에 토큰이 아닌 값이 입력됨 | 개인 액세스 토큰을 정확히 붙여넣기 |

## 참고: 교재(2025.09) 이후 변경 사항

- **CodeCommit**: 2024년 7월 신규 가입이 막혔다가 2025년 11월 GA로 복귀해 신규 계정도 사용 가능
- **CodeStar Connections → AWS CodeConnections**: 연결 ARN이 `arn:aws:codeconnections:...`이므로 IAM 정책 Action도 `codeconnections:` 접두사 사용
- **CodeBuild 이미지**: `aws/codebuild/amazonlinux-x86_64-standard:5.0` (AL2023) 이상
- **CodePipeline**: V2 유형이 기본값
- **ECS**: 자체 블루/그린·카나리·선형 배포 지원, Express Mode 출시
- **태스크 역할 vs 태스크 실행 역할**: 이 실습은 실행 역할(이미지 pull, 로그 전송)만 필요하고 태스크 역할은 비워 둬도 됨
