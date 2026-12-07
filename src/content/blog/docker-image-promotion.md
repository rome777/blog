---
title: Dockerfile로 실행 환경 정하고 한 번 만든 이미지로 배포하기
description: 내 PC에서만 되던 사진 글자 읽기를 Dockerfile로 고치고, staging에서 확인한 이미지를 다시 빌드하지 않고 production에 보내 본 기록입니다.
pubDate: 2026-12-07T09:00:00+09:00
category: AI/에이전트
tags: [Docker, Dockerfile, 컨테이너 이미지, 다이제스트, 배포]
draft: false
heroImage: /images/posts/docker-image-promotion-hero.jpg
---

AI 친구 에이전트 서비스의 사진 글자 읽기(OCR)는 내 PC에서는 되고 서버에서는 안 됐습니다. 이걸 Dockerfile로 고친 뒤 그렇게 만든 이미지를 staging과 production에 똑같이 내보내는 데까지 해 봤습니다. 강의는 Google Cloud를 쓰지만 저는 내 PC의 Docker로 흉내 냈습니다.

| 강의 실습                              | 제가 한 것                        |
| -------------------------------------- | --------------------------------- |
| Artifact Registry (이미지 저장소)      | 내 PC에 띄운 이미지 저장소        |
| Cloud Run의 staging, production 서비스 | 같은 이미지로 띄운 컨테이너 두 개 |

## 먼저 알아 둘 말

| 말         | 뜻                                                                            |
| ---------- | ----------------------------------------------------------------------------- |
| 이미지     | 코드, 라이브러리, 운영체제 프로그램까지 실행에 필요한 것을 묶은 파일. 만든 뒤에는 바뀌지 않음 |
| 컨테이너   | 이미지를 실행한 것                                                            |
| 태그       | 이미지에 사람이 붙이는 이름표. 다른 이미지로 옮겨 붙일 수 있음                |
| 다이제스트 | 이미지 내용으로 계산한 값(`sha256:…`). 내용이 조금만 달라도 값이 달라짐       |

## 내 PC에서만 되던 사진 글자 읽기

OCR에 쓰는 pytesseract는 운영체제에 깔린 tesseract 프로그램을 불러다 씁니다. 저는 내 PC에 tesseract를 직접 설치해 두었는데 저장소 어디에도 그 얘기는 없었습니다. 이전 배포 방식은 코드만 보고 이미지를 만들기 때문에 tesseract가 빠지고 화면에는 "사진에서 글자를 읽는 프로그램이 서버에 없습니다."만 뜹니다. 원인은 로그의 ERROR 줄에 있었습니다.

```mermaid
flowchart LR
    PC["내 PC<br/>tesseract 직접 설치"]
    G["GitHub<br/>코드만 올라감"]
    BP["코드만 보고 만든 이미지<br/>tesseract 없음"]
    DF["Dockerfile로 만든 이미지<br/>tesseract 설치 줄 있음"]
    F["사진 글자 읽기 실패"]
    OK["사진 글자 읽기 성공"]

    PC -- "커밋" --> G
    G -- "이전 방식" --> BP
    G -- "Dockerfile" --> DF
    BP --> F
    DF --> OK

    classDef base fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef bad fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef good fill:#dcfce7,stroke:#16a34a,color:#14532d
    class PC,G base
    class BP,F bad
    class DF,OK good
    linkStyle 0 stroke:#2563eb,stroke-width:2px
    linkStyle 1,3 stroke:#dc2626,stroke-width:2px
    linkStyle 2,4 stroke:#16a34a,stroke-width:2px
```

## Dockerfile 쓰기

```dockerfile
FROM python:3.13-slim-bookworm
RUN apt-get update \
    && apt-get install -y --no-install-recommends tesseract-ocr tesseract-ocr-kor \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --create-home appuser
USER appuser
CMD ["sh", "-c", "exec uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8080}"]
```

`.env`는 `.dockerignore`로 이미지에서 빼고 API 키는 실행할 때 건넸습니다. 관리자(root)가 아닌 사용자로 실행하고 포트는 `PORT` 환경변수를 따릅니다. 줄 순서와 마지막 줄의 `exec`는 재 보니 차이가 컸습니다.

| 해 본 것                                       | 결과                                   |
| ---------------------------------------------- | -------------------------------------- |
| 설치를 위에, 코드 복사를 아래에 두고 코드만 수정 | 다시 빌드 2.8초 (처음부터는 54.8초)    |
| `exec` 없이 `docker stop`                      | 신호가 앱에 안 가서 강제 종료 (코드 137) |

## 한 번 만든 이미지로 배포하기

이전 배포 방식은 staging에 머지할 때 한 번, main에 머지할 때 또 한 번 이미지를 만듭니다. 같은 커밋 f037f99로 두 번 만들어 보니 라이브러리 버전까지 같았는데 다이제스트는 달랐습니다. 두 빌드 사이에 라이브러리 새 버전이 나오면 production에만 들어가니까 staging에서 확인한 결과로 production을 보장하지 못합니다.

그래서 이미지는 한 번만 만들고 staging에서 확인한 이미지를 다이제스트로 지정해 production에 그대로 보냅니다. 이걸 이미지 승격이라고 합니다.

```mermaid
flowchart LR
    O["전: 커밋 f037f99"]
    OS["staging용 빌드<br/>c11f5e"]
    OP["production용 빌드<br/>e1babc"]
    N["후: 커밋 f037f99"]
    NB["빌드 한 번<br/>태그 f037f99"]
    NS["staging<br/>c11f5e"]
    NP["production<br/>c11f5e"]

    O -- "staging 머지" --> OS
    O -- "main 머지" --> OP
    N --> NB
    NB -- "다이제스트" --> NS
    NS -- "같은 다이제스트로 승격" --> NP

    classDef base fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef mid fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef bad fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef good fill:#dcfce7,stroke:#16a34a,color:#14532d
    class O,N base
    class OS,NB,NS mid
    class OP bad
    class NP good
    linkStyle 0 stroke:#d97706,stroke-width:2px
    linkStyle 1 stroke:#dc2626,stroke-width:2px
    linkStyle 2,3 stroke:#2563eb,stroke-width:2px
    linkStyle 4 stroke:#16a34a,stroke-width:2px
```

| 시점                | staging 다이제스트 | production 다이제스트 |
| ------------------- | ------------------ | --------------------- |
| 승격 전 (따로 빌드) | c11f5ecde38c       | e1babccc9fc3          |
| 승격 뒤             | c11f5ecde38c       | c11f5ecde38c          |

태그에는 `latest` 대신 커밋 SHA를 붙여서 태그만 보고도 GitHub에서 그 커밋을 찾게 했습니다. 다만 같은 태그로 다른 이미지를 다시 올리면 태그는 새 이미지로 옮겨 가고, 다이제스트 주소는 원래 이미지를 그대로 가리켰습니다. 그래서 찾아갈 때는 태그를, 배포할 때는 다이제스트를 씁니다. Cloud Run에서는 아래 명령이 승격입니다.

```bash
gcloud run deploy friend-agent --region us-central1 \
  --image <staging 리비전의 ...@sha256:...> \
  --update-env-vars COMMIT_SHA=<staging 커밋 SHA>
```

`COMMIT_SHA`를 같이 바꾸지 않으면 서비스가 알려 주는 커밋(`/version`)이 실제 이미지와 어긋납니다. 배포용 이미지는 GitHub Actions에서만 만든다는 규칙도 넣었습니다. 내 PC에서 만든 이미지는 CPU 종류가 다를 수 있고(Apple Silicon Mac은 arm64, Cloud Run은 amd64) 무슨 코드로 만들었는지 기록이 남지 않습니다.

## 쌓이는 이미지 정리

제 이미지는 저장소에 압축해서 올려도 109MB였고 Artifact Registry 무료 공간은 0.5GB라서 다섯 번쯤 배포하면 넘습니다. 정리 정책은 두 규칙을 함께 걸고 둘 다 걸리면 보관이 이깁니다.

| 규칙 | 내용                  | 이미지 15개 중 6개가 7일 넘었을 때 |
| ---- | --------------------- | ---------------------------------- |
| 삭제 | 7일보다 오래된 이미지 | 6개가 대상                         |
| 보관 | 최근 10개             | 그중 1개는 남고 5개만 지워짐       |

보관 규칙 없이 삭제만 걸면 롤백에 쓸 이미지까지 지워질 수 있어서 처음에는 드라이런(지울 대상만 기록)으로 겁니다.

## 고장 난 Dockerfile 네 개

강의가 준 고장 파일 네 개를 하나씩 덮어쓰고 증상부터 봤습니다.

| 문제 | 바뀐 곳                            | 제가 본 증상                                |
| ---- | ---------------------------------- | ------------------------------------------- |
| A    | tesseract 설치 줄 삭제             | 대화는 되고 사진 글자 읽기만 실패           |
| B    | `.dockerignore`에서 `.env` 줄 삭제 | 겉으로는 정상, 이미지 안에 `.env`가 들어감  |
| C    | `USER` 줄 삭제                     | 겉으로는 정상, 실행 사용자가 root           |
| D    | 포트를 8000으로 고정               | 접속 안 됨, 로그에 8000번에서 대기 중       |

B와 C는 서비스가 멀쩡해서 그냥 지나치기 쉬웠습니다. B는 GitHub Actions에서 빌드했다면 드러나지 않았을 문제입니다. `.env`는 커밋하지 않는 파일이라 Actions가 받아 온 코드에는 아예 없습니다.
