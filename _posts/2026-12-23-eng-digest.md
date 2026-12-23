---
title: "[테크 인사이드] 2026-12-23 — 이번 주 엔지니어링 블로그"
date: 2026-12-23 09:00:00 +0900
categories: [테크 인사이드, 엔지니어링]
tags: [engineering, tech-blog, netflix, airbnb, stripe, cloudflare, kakao, toss]
---
## 이번 주 엔지니어링 블로그 하이라이트

> 수집 기간: 최근 7일 | 10개 글 요약

### [Cloudflare] Introducing Autonomous WAF: The attack is in the pattern

Cloudflare는 웹 트래픽의 패턴에서 공격 징후를 찾는 Autonomous WAF를 소개한다. 제공된 발췌문에는 어떤 패턴을 분석하는지, 기존 WAF보다 탐지 성능이 얼마나 개선됐는지 설명돼 있지 않다.

> 📎 원문: [Introducing Autonomous WAF: The attack is in the pattern](https://blog.cloudflare.com/autonomous-waf/)

### [Cloudflare] How we built UDP flood protection for Cloudflare Realtime

Cloudflare Realtime에서는 대량의 UDP 패킷이 TURN 서버에 몰리면 정상적인 음성·영상 통신까지 지연될 수 있었습니다. Cloudflare는 eBPF로 공격 패킷을 조기에 걸러 TURN 서버의 부하를 줄이고 정상 트래픽을 보호했습니다.

> 📎 원문: [How we built UDP flood protection for Cloudflare Realtime](https://blog.cloudflare.com/dos-protection-stun-turn/)

### [GitHub] What if your data analytics agent can learn in between requests?

GitHub은 데이터 분석 AI agent가 요청 사이의 시간에도 학습할 수 있을지 묻는다. 제공된 본문은 블로그 메뉴에서 끊겨, 어떤 문제를 해결하려 했고 어떤 방법과 결과를 얻었는지는 확인할 수 없다.

> 📎 원문: [What if your data analytics agent can learn in between requests?](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)

### [GitHub] Highlights from Git 2.98

제공된 발췌문에는 GitHub Blog의 메뉴와 카테고리 소개만 있습니다. Git 2.98이 어떤 문제를 해결했고 무엇이 달라졌는지 요약하려면 변경 사항을 설명하는 본문이 필요합니다.

> 📎 원문: [Highlights from Git 2.98](https://blog.github.com/open-source/git/highlights-from-git-2-98/)

### [Netflix] Building a Real-Time Ads Entity Graph

광고 데이터가 바뀌면 데이터 사이의 관계도 최신 상태로 파악할 수 있어야 합니다. 제목에 따르면 Netflix는 이를 위해 Ads Entity Graph를 구축해 광고 데이터를 노드로, 데이터 사이의 관계를 연결선으로 표현하고 실시간으로 갱신합니다.

> 📎 원문: [Building a Real-Time Ads Entity Graph](https://netflixtechblog.com/building-a-real-time-ads-entity-graph-68e747e53371?source=rss----2615bd06b42e---4)

### [Netflix] Generative Recommendation at Netflix with Semantic IDs

작품마다 고유 번호만 붙이면 추천 모델이 번호만 보고 작품 간 유사성을 알기 어렵습니다. Netflix는 작품의 특징을 담은 Semantic ID를 생성형 추천에 활용합니다. 이를 통해 모델은 비슷한 작품들이 공유하는 특징을 바탕으로 다음에 추천할 작품의 ID를 예측할 수 있습니다.

> 📎 원문: [Generative Recommendation at Netflix with Semantic IDs](https://netflixtechblog.com/generative-recommendation-at-netflix-with-semantic-ids-8626c8d802f4?source=rss----2615bd06b42e---4)

### [우아한형제들] 지우지 않고 버리기: DocumentDB 롤링 컬렉션 적용기

Amazon DocumentDB에서 TTL이 만료된 주문 문서를 한 건씩 삭제하자, 오래된 데이터를 정리하는 GC 부하로 쓰기가 지연되고 요청 시간이 초과됐습니다. TTL을 조정해 만료 시각을 새벽으로 옮기자 알림은 줄었지만, GC가 실행되는 시간까지 조절할 수는 없었습니다. 매출 데이터를 주문 시각에 따라 월별 컬렉션에 나눠 저장하고 보존 기간이 지난 컬렉션을 통째로 삭제해, 만료 문서를 한 건씩 지우는 작업을 없앴습니다.

> 📎 원문: [지우지 않고 버리기: DocumentDB 롤링 컬렉션 적용기](https://techblog.woowahan.com/29127/)

### [카카오] 지갑 속에 남는 행사, AI 에이전트와 만든 if(kakao)26 디지털카드

Kakao는 행사가 끝난 뒤에도 지갑에 간직할 수 있는 if(kakao)26 디지털 카드를 AI agent와 함께 만들었습니다. 제공된 본문에는 개발 중 어떤 문제를 겪었고 AI agent가 해결에 어떻게 기여했는지 설명이 없습니다.

> 📎 원문: [지갑 속에 남는 행사, AI 에이전트와 만든 if(kakao)26 디지털카드](https://tech.kakao.com/posts/856)

### [토스] 페이퍼 제로 #4: 스캐너에 올리면 끝, 버튼 한 번으로 OCR까지

토스뱅크 담당자는 종이 서류를 건별로 나눠 스캔하고, 파일을 하나씩 업무 시스템에 올린 뒤 서류에 적힌 값도 직접 입력해야 했습니다. 토스뱅크는 스캐너 제조사의 SDK를 직접 호출해 스캔 장수와 종료 상태를 확인하고 파일 업로드와 접수를 자동화하는 Windows 프로그램을 만들었습니다. 이제 담당자가 서류 뭉치를 한꺼번에 올리고 버튼을 한 번 누르면 자체 OCR이 서류를 건별로 나누고 필요한 값을 읽습니다.

> 📎 원문: [페이퍼 제로 #4: 스캐너에 올리면 끝, 버튼 한 번으로 OCR까지](https://toss.tech/article/paper-zero-4)

### [토스] 페이퍼 제로 #3: 팩스로 온 서류도 종이 없이, 받는 순간부터 화면에서 처리까지

토스뱅크는 외부 팩스 시스템에서 서류가 도착한 시점을 바로 알 수 없어 담당자가 팩스함을 확인하고 내용을 업무 시스템에 옮겨 적어야 했습니다. 상담센터 전화 교환기에 팩스 모듈을 추가해 수신 즉시 웹팩스 서버에 알리도록 했고, OCR로 서류의 값을 읽어 업무 시스템에 자동 등록하도록 했습니다. 팩스번호를 하나씩 새 시스템으로 옮긴 덕분에 업무 중단 없이 전환했고, 송수신 성공률도 기존과 같은 약 99%를 유지했습니다.

> 📎 원문: [페이퍼 제로 #3: 팩스로 온 서류도 종이 없이, 받는 순간부터 화면에서 처리까지](https://toss.tech/article/paper-zero-3)
