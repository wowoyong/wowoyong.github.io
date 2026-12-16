---
title: "[테크 인사이드] 2026-12-16 — 이번 주 엔지니어링 블로그"
date: 2026-12-16 09:00:00 +0900
categories: [테크 인사이드, 엔지니어링]
tags: [engineering, tech-blog, netflix, airbnb, stripe, cloudflare, kakao, toss]
---
## 이번 주 엔지니어링 블로그 하이라이트

> 수집 기간: 최근 7일 | 10개 글 요약

### [Cloudflare] Building for the next era: Updates to Cloudflare’s Privacy Policy and Subscription Agreements

Cloudflare는 개인정보 처리방침과 구독 계약을 개정했다고 밝혔다. 제공된 본문에는 메뉴와 태그만 있어 개정 배경과 구체적인 변경 사항, 개발자에게 미치는 영향은 확인할 수 없다.

> 📎 원문: [Building for the next era: Updates to Cloudflare’s Privacy Policy and Subscription Agreements](https://blog.cloudflare.com/terms-and-privacy-policy-update/)

### [Cloudflare] Programmable Flow Protection is now generally available

UDP를 쓰는 서비스는 통신 방식이 제각각이라 공통 규칙만으로는 정상 트래픽과 DDoS 공격을 구분하기 어렵습니다. Cloudflare는 Magic Transit에서 Programmable Flow Protection을 정식 출시해 개발자가 서비스의 통신 방식에 맞춰 방어 규칙을 작성할 수 있게 했습니다.

> 📎 원문: [Programmable Flow Protection is now generally available](https://blog.cloudflare.com/programmable-flow-protection-ga/)

### [GitHub] How GitHub Copilot Fusion can save energy on coding agent tasks

GitHub는 coding agent가 작업에 사용하는 에너지를 줄이는 방법으로 GitHub Copilot Fusion을 소개합니다. 제공된 발췌문에는 에너지를 어떻게 절감하는지, 실제로 얼마나 줄였는지에 대한 설명이 없습니다.

> 📎 원문: [How GitHub Copilot Fusion can save energy on coding agent tasks](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)

### [GitHub] Update on the May 2026 GitHub security incident

GitHub는 2026년 5월에 발생한 보안 사고에 대한 후속 글을 공개했다. 제공된 발췌문에는 사고 원인, 대응 조치, 피해 범위가 나오지 않아 구체적인 경과와 결과는 확인할 수 없다.

> 📎 원문: [Update on the May 2026 GitHub security incident](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)

### [Netflix] Isolating, observing and controlling AI agents

AI agent를 운영할 때는 어떤 작업을 수행했는지 파악하고, 예상 밖의 행동이 다른 시스템에 미치는 영향을 줄여야 한다. 제목에 따르면 이 글은 AI agent의 실행 환경을 격리하고 동작을 관찰·제어하는 방법을 다룬다. 본문이 없어 Netflix의 구체적인 구현 방식과 적용 결과는 확인할 수 없다.

> 📎 원문: [Isolating, observing and controlling AI agents](https://netflixtechblog.com/isolating-observing-and-controlling-ai-agents-c8f6e4c505e7?source=rss----2615bd06b42e---4)

### [Netflix] How Netflix Sees Inside GenAI Requests

GenAI 요청의 최종 응답만 보면 요청이 어떤 단계를 거쳤는지 알기 어렵다. Netflix는 요청 처리 과정을 들여다보는 방법을 소개하지만, 제목만으로는 구체적인 구현 방식과 효과를 확인할 수 없다.

> 📎 원문: [How Netflix Sees Inside GenAI Requests](https://netflixtechblog.com/how-netflix-sees-inside-genai-requests-09a835d6335a?source=rss----2615bd06b42e---4)

### [카카오] AI Native 조직으로 가는 길 ― 오늘의 문서가 내일 AI의 지식이 되기까지

카카오는 조직에서 작성한 문서를 AI가 활용할 수 있는 지식으로 만드는 과정을 다룹니다. 제공된 텍스트에는 글 본문이 빠져 있어 구체적으로 어떤 문제가 있었고, 어떻게 해결했으며, 어떤 결과를 얻었는지는 확인할 수 없습니다.

> 📎 원문: [AI Native 조직으로 가는 길 ― 오늘의 문서가 내일 AI의 지식이 되기까지](https://tech.kakao.com/posts/855)

### [카카오] AI Native 조직으로 가는 길 ― 변화하기 위한 준비과정

Kakao가 AI Native 조직으로 전환하기 위해 어떤 준비를 했는지 다루는 글입니다. 제공된 텍스트에는 본문이 없어 구체적인 문제와 해결 방법, 결과는 확인할 수 없습니다.

> 📎 원문: [AI Native 조직으로 가는 길 ― 변화하기 위한 준비과정](https://tech.kakao.com/posts/854)

### [토스] 폭발하는 수요를 감당하는 토스증권 LLM 게이트웨이 구축기

토스증권은 연초보다 클라우드 모델 요청이 10배 넘게 늘었고, 내부 모델과 클라우드 모델의 호출 경로를 따로 관리해야 했습니다. 두 경로를 하나의 LLM Gateway로 통합하고, 호출 기록으로 오류와 지연을 찾아내고 모델 호출이 실패하면 다른 배포에서 재시도하도록 했습니다. 그 결과 10월 이후 클라우드 모델에 보낸 정상 요청의 최종 성공률은 99.99%를 넘었습니다.

> 📎 원문: [폭발하는 수요를 감당하는 토스증권 LLM 게이트웨이 구축기](https://toss.tech/article/securities-llm-gateway)

### [토스] 같은 파일을 몇 ms 차이로 열고 닫았을 뿐인데: 2년 묵은 NFS 타임아웃 추적기

토스뱅크 파일 서버에서는 NAS 지표가 정상인데도 다운로드 요청이 간헐적으로 9초를 넘겨 실패했습니다. 로그와 호출 스택을 추적한 결과, 같은 Pod에서 같은 파일을 몇 ms 간격으로 열고 닫을 때 NFS 클라이언트와 NAS의 열림 상태가 어긋나 `open()`이 수십 초까지 지연될 수 있었습니다. 토스뱅크는 자주 다운로드되는 고정 문서를 Pod 메모리에 캐시해 이후 요청은 NAS에서 파일을 다시 열지 않고 처리하도록 했습니다.

> 📎 원문: [같은 파일을 몇 ms 차이로 열고 닫았을 뿐인데: 2년 묵은 NFS 타임아웃 추적기](https://toss.tech/article/nfs-open-close-timeout)
