---
title: "[테크 인사이드] 2026-12-09 — 이번 주 엔지니어링 블로그"
date: 2026-12-09 09:00:00 +0900
categories: [테크 인사이드, 엔지니어링]
tags: [engineering, tech-blog, netflix, airbnb, stripe, cloudflare, kakao, toss]
---
## 이번 주 엔지니어링 블로그 하이라이트

> 수집 기간: 최근 7일 | 9개 글 요약

### [Cloudflare] Making sites using Cloudflare easier to find

Cloudflare는 자사 서비스를 사용하는 사이트를 더 쉽게 찾을 수 있도록 개선한 사례를 다룹니다. 제공된 본문에는 메뉴와 태그 목록만 있어, 사이트를 찾기 어려웠던 원인과 해결 방법, 개선 결과는 확인할 수 없습니다.

> 📎 원문: [Making sites using Cloudflare easier to find](https://blog.cloudflare.com/ai-discovery/)

### [Cloudflare] Project Quantum Leap: Cloudflare will be fully post-quantum in 2027

양자 컴퓨터가 충분히 강력해지면 현재 쓰이는 공개키 암호가 깨질 수 있습니다. Cloudflare는 이에 대비해 Project Quantum Leap을 추진하며, 2027년에 Post-Quantum Cryptography로의 전환을 완료할 계획입니다.

> 📎 원문: [Project Quantum Leap: Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/)

### [GitHub] Secure your repository in two minutes with gh secure

GitHub은 저장소 보안 설정에 드는 시간을 줄이기 위해 `gh secure` 명령을 소개했습니다. 개발자는 이 명령으로 약 2분 만에 저장소 보안을 설정할 수 있습니다.

> 📎 원문: [Secure your repository in two minutes with gh secure](https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/)

### [GitHub] Copilot Fusion: #1 among coding agents, at one-third the cost

GitHub는 코드 작성 작업의 비용을 줄이면서도 높은 성능을 내는 coding agent로 Copilot Fusion을 소개했습니다. GitHub에 따르면 Copilot Fusion은 coding agent 평가에서 1위를 기록했고, 비용은 비교 대상의 3분의 1이었습니다. 제공된 발췌문에는 비용을 줄인 방법과 구체적인 평가 기준이 나오지 않습니다.

> 📎 원문: [Copilot Fusion: #1 among coding agents, at one-third the cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)

### [Netflix] To Catch an Uplift: Measuring the Impact of Ads on Netflix

광고를 본 뒤 나타난 변화만으로는 광고가 실제로 얼마나 기여했는지 알기 어렵다. Netflix는 광고가 없었을 때 예상되는 결과를 기준으로 광고의 추가 효과(uplift)를 측정하는 문제를 다룬다. 구체적인 측정 방법과 결과는 제목만으로 확인하기 어렵다.

> 📎 원문: [To Catch an Uplift: Measuring the Impact of Ads on Netflix](https://netflixtechblog.com/to-catch-an-uplift-measuring-the-impact-of-ads-on-netflix-b5f3e838b56d?source=rss----2615bd06b42e---4)

### [우아한형제들] 멈추지 않는 도시를 만드는 기술, WOOWACON 2026

배민은 음식 준비와 라이더 배정 과정에서 생기는 기다림을 줄이기 위해 조리 시간과 배달 시간을 예측했다. 조리 시간 예측의 평균 오차를 50% 줄였고, 58개 데이터를 활용해 배달 시간 예측 정확도를 2배 이상 높였다. 비가 오기 전에 필요한 라이더 수를 예측해 우천 대응 시간도 약 80% 줄였다.

> 📎 원문: [멈추지 않는 도시를 만드는 기술, WOOWACON 2026](https://techblog.woowahan.com/29098/)

### [우아한형제들] 날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며

주문접수채널팀의 당직 개발자는 하루 평균 20건의 에러 알람을 받고 로그와 지표를 직접 확인해 원인을 추적했습니다. 팀은 코드로 분석에 필요한 데이터를 수집하고, 여러 LLM 에이전트가 서비스 간 호출 관계를 담은 YAML 지도를 참고해 가설을 독립적으로 조사한 뒤 별도의 평가자와 검증자가 결과를 비교하고 근거를 확인하도록 했습니다. 원인이 확인된 과거 알람 11건으로 테스트한 결과, 단일 에이전트가 여섯 번 연속 풀지 못한 3건의 원인을 찾아냈습니다.

> 📎 원문: [날 부르지 마세요, 제가 먼저 봤어요: 에러 분석 AI 에이전트를 개발하며](https://techblog.woowahan.com/28592/)

### [카카오] 실시간 대화부터 긴 녹음 처리까지 지원하는 Kanana-2-audio-encoder 개발기

Kakao는 실시간 대화와 긴 녹음을 하나의 모델로 처리할 수 있도록 Kanana-2-audio-encoder를 개발했다. 제공된 발췌문에는 구체적인 구현 방식과 성능 측정 결과가 담겨 있지 않다.

> 📎 원문: [실시간 대화부터 긴 녹음 처리까지 지원하는 Kanana-2-audio-encoder 개발기](https://tech.kakao.com/posts/851)

### [토스] 그냥 넘기던 약관, 제대로 이해하게 만들 수 있을까?

토스뱅크 대출 약관 화면의 전환율은 약 90%였지만, 사용성 테스트에서 대부분의 사용자는 설명을 건너뛰고 동의 버튼을 눌렀다. 토스뱅크는 약관 전체를 한 장으로 유지하고, 화면이 문서 위를 이동하며 핵심 문장을 형광펜으로 짚어 주도록 설계했다. 약관 확인을 마치는 데 필요한 탭은 4회에서 8회로 늘었지만 전환율은 4.6%p 올랐다.

> 📎 원문: [그냥 넘기던 약관, 제대로 이해하게 만들 수 있을까?](https://toss.tech/article/terms)
