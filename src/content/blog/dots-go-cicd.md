---
title: 닷츠고로 정리한 CI/CD
description: 강의는 Cloud Run으로 자동 배포를 실습했습니다. 저는 같은 주제를 팀 프로젝트 닷츠고 기준으로 정리했습니다.
pubDate: 2026-12-02T09:00:00+09:00
category: 프로젝트
tags: [CI/CD, GitHub Actions, Supabase, Cloudflare, 닷츠고]
draft: false
heroImage: /images/posts/dots-go-cicd-hero.jpg
---

이번 강의 주제는 GitHub Actions로 자동 배포하기였습니다.
강의 실습은 FastAPI 서비스를 Google Cloud의 Cloud Run에 올리는데, 저는 지금 팀에서 만들고 있는 닷츠고 기준으로 정리했습니다.

닷츠고는 지금 위치 근처에서 식당 한 곳을 골라 주는 토스 미니앱입니다. 11월 15일에 첫 커밋을 올렸고, 오늘까지 PR이 162번까지 왔습니다.
강의 실습과 닷츠고가 다른 점은 아래와 같습니다.

| 강의 실습 | 닷츠고 |
| --- | --- |
| 머지하면 Cloud Run에 자동 배포 | 관리자 페이지는 머지하면 Actions가 자동 배포. 서버는 머지한 코딩 에이전트가 바로 이어서 배포 워크플로를 실행 |
| 키 파일 없이 배포 권한 받기(WIF) | 관리자 페이지는 Cloudflare 토큰을 저장소에 넣어 둠. 서버는 배포 프로그램이 서버 안에서 돌아서 키가 필요 없음 |
| 배포 뒤 `/version` 응답으로 확인 | 배포 뒤 주소에 요청을 보내 응답 코드로 확인 |
| Revert PR로 되돌리기 | 서버 함수는 응답 확인이 실패하면 스크립트가 자동으로 되돌림 |

## 먼저 알아 둘 말

CI(지속적 통합)는 코드를 올릴 때마다 자동으로 빌드하고 검사하는 일입니다.
CD(지속적 배포)는 검사를 통과한 코드를 사람이 명령을 치지 않아도 서비스에 올리는 일입니다.
GitHub Actions는 이 두 가지를 저장소 안의 워크플로 파일 하나로 적어 두고 돌리는 도구입니다. 파일에는 언제 돌지(트리거), 어디서 돌지(러너), 무엇을 할지(단계)가 들어갑니다.

## 닷츠고 구조

닷츠고는 아래처럼 되어 있습니다.

```mermaid
flowchart TB
    subgraph USER["사용자가 보는 화면"]
        APP["토스 미니앱<br/>React + Vite"]
        ADM["관리자 페이지<br/>Cloudflare Worker"]
    end
    subgraph HOME["집 서버 (셀프호스팅 Supabase)"]
        FN["서버 함수<br/>추천, 방문 기록, 여기 가봐, 게시판, 관리자"]
        DB[("Postgres<br/>앱은 표를 직접 못 읽음")]
        ST[("Storage<br/>가게 자료 JSON")]
    end
    GH["GitHub 저장소<br/>main 브랜치"]
    JMT["JMTguri<br/>공개 가게 자료"]

    APP -- "모든 요청" --> FN
    ADM -- "요청을 그대로 전달" --> FN
    FN --> DB
    FN --> ST
    FN -- "매일 새벽 받아 옴" --> JMT
    GH -- "머지되면 자동" --> ADM
    GH -- "머지 뒤 에이전트가 실행" --> FN
    GH -. "PC에서 빌드해 콘솔에 올림" .-> APP

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef srv fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef ext fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    class APP,ADM app
    class FN srv
    class DB,ST data
    class GH,JMT ext
    linkStyle 0,1,2,3,4 stroke:#7c3aed,stroke-width:2px
    linkStyle 5,6 stroke:#2563eb,stroke-width:2px
    linkStyle 7 stroke:#ea580c,stroke-width:2px
```

<small>보라색 선은 요청이 오가는 길, 파란 선과 주황 점선은 배포하는 길입니다.</small>

서버는 Supabase 클라우드에서 시작했지만 11월 26일에 팀원 집에 있는 서버로 옮겼습니다.
앱에 들어가는 공개 키로는 DB의 표를 하나도 읽을 수 없게 막아 두었습니다. 앱은 서버 함수만 부르고, 서버 함수가 대신 DB를 읽고 씁니다.
배포하는 것은 앱 화면, 관리자 페이지, 서버 함수와 DB 세 가지입니다.

## 배포하는 길 세 가지

| 무엇 | 어디로 | 언제 올라가나 |
| --- | --- | --- |
| 앱 화면 | 앱인토스 콘솔 | PC에서 빌드하고 `npm run deploy`. 콘솔의 QR 코드로 토스 앱에서 시험 |
| 관리자 페이지 | Cloudflare Workers | 관리자 페이지에 쓰이는 파일이 main에 머지되면 자동 |
| 서버 함수와 DB | 집 서버 | PR을 머지한 코딩 에이전트가 `gh workflow run`으로 배포 워크플로를 preview, apply 순서로 바로 실행 |

관리자 페이지 워크플로는 제가 만들었습니다. 처음에는 버튼으로만 돌게 만들었다가, 같은 날 머지하면 저절로 돌게 바꿨습니다.

서버 배포 워크플로는 버튼으로 실행하게 만들어져 있습니다. 이 버튼은 제가 아니라 Claude Code가 실행합니다.
저는 Claude Code에게 PR 머지를 맡기는데, 머지한 PR에 서버 함수나 마이그레이션이 들어 있으면 이어서 배포까지 하게 해 두었습니다.
12월 1일 기록을 보면 PR을 13시 51분 56초에 머지했고, preview가 14초 뒤, apply가 51초 뒤에 시작됐습니다.
지금까지 서버 배포 실행 44번 가운데 38번이 머지하고 3분 안에 시작됐습니다. 팀원들의 실행도 대부분 머지 직후입니다.

결국 서버도 머지하면 바로 배포됩니다. 배포 전에 문제를 거르는 건 에이전트가 읽는 preview 결과와, apply 안의 DB 백업과 함수 응답 확인입니다.

## 머지부터 반영까지

PR 하나를 머지하면 아래 순서로 돕니다.

```mermaid
%%{init: {"themeVariables": {"actorBkg": "#dbeafe", "actorBorder": "#2563eb", "actorTextColor": "#1e3a8a", "actorLineColor": "#94a3b8", "signalColor": "#7c3aed"}}}%%
sequenceDiagram
    participant AG as 코딩 에이전트
    participant GH as GitHub Actions
    participant CF as Cloudflare
    participant SV as 집 서버

    rect rgba(37, 99, 235, 0.12)
    AG->>GH: PR 머지
    GH->>CF: 관리자 페이지 빌드해서 올리기
    GH->>CF: 응답 코드 확인
    end
    rect rgba(124, 58, 237, 0.12)
    AG->>GH: 서버 배포 실행 (preview, apply)
    GH->>SV: DB 백업, 마이그레이션, 함수 반영
    SV->>SV: 함수 응답 확인
    end
    rect rgba(220, 38, 38, 0.14)
    SV->>SV: 실패하면 함수를 직전 상태로 되돌림
    end
```

<small>파란 영역은 머지하면 저절로 도는 관리자 페이지 배포, 보라 영역은 에이전트가 이어서 실행하는 서버 배포, 빨간 영역은 실패했을 때의 되돌리기입니다.</small>

관리자 페이지는 마지막에 401이 오는지 일부러 확인합니다.
토큰 없이 관리자 요청을 보냈을 때 401(인증 필요)이 오면, Worker가 요청을 집 서버까지 전달했고 집 서버가 거절했다는 뜻입니다. 200이나 404가 오면 중간 어딘가가 잘못 연결된 것입니다.

서버 쪽은 preview와 apply를 나눴습니다. preview는 서버를 하나도 바꾸지 않고, 이번에 들어갈 마이그레이션 파일과 내용이 바뀌는 함수 파일만 보여 줍니다.
여러 사람의 에이전트가 동시에 실행해도 한 번에 하나씩 돌고, main이 아닌 브랜치로 실행하면 돌지 않습니다.

## 배포 권한

GitHub Actions의 워크플로는 보통 GitHub가 빌려주는 컴퓨터에서 돕니다. 이 컴퓨터를 러너라고 부릅니다.
러너가 Google Cloud나 Cloudflare에 파일을 올리려면, 올려도 되는 쪽이라는 것을 증명할 값이 있어야 합니다. 강의 4강은 이 값을 어떻게 건네느냐를 다뤘습니다.

| 방법 | 어떻게 하나 | 쓰는 곳 |
| --- | --- | --- |
| 키를 저장해 두기 | 비밀번호 같은 키를 저장소 설정(Secrets)에 넣어 두고, 워크플로가 꺼내 씀 | 닷츠고 관리자 페이지 |
| WIF | 키를 저장하지 않음. 실행할 때마다 GitHub가 어느 저장소의 어느 브랜치에서 온 실행인지 적힌 증명을 새로 발급하고, Google Cloud는 미리 허락한 저장소일 때만 잠깐 쓸 권한을 줌 | 강의 실습 |
| 러너를 서버 안에 두기 | 러너를 GitHub 컴퓨터가 아니라 배포할 서버 안에 설치. 러너가 GitHub에서 할 일을 받아 와 자기 서버에서 실행 | 닷츠고 서버 |

키를 저장해 두는 방법이 가장 쉽습니다. 대신 그 키는 누가 지우기 전까지 계속 쓸 수 있어서, 한 번 새어 나가면 다른 사람도 그 키로 배포할 수 있습니다.
WIF는 저장해 두는 키가 없습니다.

강의 실습에서는 이 일이 워크플로의 auth 단계(`google-github-actions/auth`) 안에서 일어납니다. 워크플로 파일에는 GitHub에서 토큰을 받아도 된다는 허락(`id-token: write`)과 auth 단계만 적고, 받아 주는 규칙은 Google Cloud에 미리 만들어 둡니다.

```mermaid
%%{init: {"themeVariables": {"actorBkg": "#dbeafe", "actorBorder": "#2563eb", "actorTextColor": "#1e3a8a", "actorLineColor": "#94a3b8", "signalColor": "#7c3aed"}}}%%
sequenceDiagram
    participant R as GitHub 러너
    participant G as GitHub
    participant P as 공급자<br/>friend-agent-repo
    participant S as 배포 계정<br/>github-deployer
    participant C as Cloud Run

    rect rgba(37, 99, 235, 0.12)
    G->>R: 워크플로 시작 (건네주는 키 없음)
    R->>G: OIDC 토큰 요청
    G-->>R: 저장소와 브랜치가 적힌 토큰
    end
    rect rgba(22, 163, 74, 0.12)
    R->>P: 토큰 제출
    P-->>R: 검사 ① 내 저장소 토큰이면 연동 토큰
    end
    rect rgba(124, 58, 237, 0.12)
    R->>S: 이 계정으로 행동하겠다고 요청
    S-->>R: 검사 ② 권한 연결이 있으면 1시간짜리 액세스 토큰
    end
    rect rgba(234, 88, 12, 0.14)
    R->>C: 액세스 토큰으로 배포
    end
```

<small>파란 영역은 워크플로가 시작된 뒤 GitHub에서 토큰을 받는 일, 초록 영역은 공급자 검사, 보라 영역은 배포 계정 검사입니다. 여기까지가 auth 단계입니다. 주황 영역은 다음 deploy 단계입니다.</small>

공급자는 이 토큰을 Google Cloud 안으로 들여도 되는지를 보고, 배포 계정의 권한 연결은 들어온 쪽이 이 계정을 써도 되는지를 봅니다.
두 곳 모두에 내 저장소 이름이 들어가 있어서, 다른 저장소에서 같은 워크플로를 돌리면 검사 ①에서 막힙니다.

닷츠고 관리자 페이지와 서버는 아래처럼 권한을 받습니다.

```mermaid
%%{init: {"themeVariables": {"actorBkg": "#dbeafe", "actorBorder": "#2563eb", "actorTextColor": "#1e3a8a", "actorLineColor": "#94a3b8", "signalColor": "#7c3aed"}}}%%
sequenceDiagram
    participant CF as Cloudflare
    participant R as GitHub 러너
    participant G as GitHub
    participant HR as 집 서버 러너
    participant SV as 집 서버

    rect rgba(234, 88, 12, 0.14)
    G->>R: 워크플로 시작, Secrets의 Cloudflare 토큰 전달
    R->>CF: 토큰을 붙여 관리자 페이지 올리기
    CF-->>R: 토큰이 맞으면 받아 줌
    end
    rect rgba(124, 58, 237, 0.12)
    HR->>G: 할 일이 있는지 물음
    G-->>HR: 서버 배포 일감
    HR->>SV: 배포 스크립트 실행 (이 스크립트만 허락됨)
    SV->>G: main 직접 받아 오기
    end
```

<small>주황 영역은 관리자 페이지 배포, 보라 영역은 서버 배포입니다.</small>

관리자 페이지는 Secrets에 넣어 둔 토큰을 씁니다. 이 토큰은 워크플로가 시작될 때 GitHub가 일감과 함께 러너에게 넘겨줍니다.
강의의 OIDC 토큰은 미리 만들어 둔 값이 없어서, 러너가 실행 중에 GitHub에 요청해야 새로 발급됩니다. 워크플로에 `id-token: write`를 적는 것도 이 요청을 허락하기 위해서입니다.
관리자 페이지는 강의처럼 두 번 검사하지 않고 토큰만 맞으면 올라갑니다. 그래서 토큰으로 할 수 있는 일을 Cloudflare 계정 하나의 Workers 수정으로만 좁혀 두었습니다.

서버는 GitHub에서 서버로 들어가는 연결이 없습니다. 서버 안의 러너가 GitHub에 일감이 있는지 물어보고 받아 옵니다. 그래서 GitHub에 서버 접속 키를 넣어 둘 필요가 없습니다.
러너는 배포 스크립트 하나만 실행할 수 있고, 코드는 그 스크립트가 GitHub에서 main을 직접 받아 옵니다.

## 아직 없는 것

| 없는 것 | 지금은 |
| --- | --- |
| PR에서 테스트와 린트가 자동으로 도는 CI | 에이전트가 머지하기 전에 테스트, 린트, 빌드를 돌림 |
| 지금 서버에 어느 커밋이 올라가 있는지 알려 주는 `/version` | 서버 배포 실행 기록의 마지막 줄 "배포 완료: 커밋"을 봄 |
| 관리자 페이지 배포의 키 없는 권한 | Cloudflare API 토큰을 저장해 둠 |

닷츠고에는 CD는 있고 CI는 없습니다. 머지 전 검사는 에이전트가 돌리는 테스트와 서버 배포의 preview가 하고 있습니다.
