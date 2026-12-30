---
title: "[테크 인사이드] 2026-12-30 — 이번 주 엔지니어링 블로그"
date: 2026-12-30 09:00:00 +0900
categories: [테크 인사이드, 엔지니어링]
tags: [engineering, tech-blog, netflix, airbnb, stripe, cloudflare, kakao, toss]
---
## 이번 주 엔지니어링 블로그 하이라이트

> 수집 기간: 최근 7일 | 6개 글 요약

### [Cloudflare] Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation

Cloudflare는 open-weight multimodal LLM을 확장하기 위해 기존의 prefill·decode 분리 방식을 TEPD로 확장하는 접근을 소개합니다. 제공된 본문은 블로그 메뉴와 태그에서 끝나 구체적인 병목과 성능 개선 결과는 확인할 수 없습니다.

> 📎 원문: [Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation](https://blog.cloudflare.com/tepd-disaggregation/)

### [GitHub] Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong

Niels Provos는 bcrypt, honeypot, AI agent를 사례로 시스템에서 무엇이 잘못될 수 있는지 미리 생각하는 보안 관점을 다룹니다. 제공된 본문은 GitHub Blog 메뉴에서 끝나므로 각 사례의 구체적인 문제와 해결 방식, 결과는 확인할 수 없습니다.

> 📎 원문: [Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/)

### [GitHub] Re-architecting GitHub’s DNS: Building a simpler, more resilient stack

GitHub는 DNS 구조를 단순화하고 장애가 발생해도 안정적으로 동작하도록 재설계했습니다. 제공된 본문에는 기존 구조의 구체적인 문제와 변경 방식, 재설계 후의 결과가 나오지 않습니다.

> 📎 원문: [Re-architecting GitHub’s DNS: Building a simpler, more resilient stack](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)

### [Netflix] From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog

Netflix에서는 콘텐츠 목록 전체에 머신러닝 작업을 실행하는 데 9시간이 걸렸습니다. Netflix는 작업 실행 방식을 바꿔 소요 시간을 1시간으로 줄였습니다.

> 📎 원문: [From Nine Hours to One: Rethinking How Netflix Runs Machine Learning on its Catalog](https://netflixtechblog.com/from-nine-hours-to-one-rethinking-how-netflix-runs-machine-learning-on-its-catalog-3c697eeed4e4?source=rss----2615bd06b42e---4)

### [토스] 페이퍼 제로 #6: 서류를 읽고 옮겨 적는 OCR

토스뱅크에서는 서류를 파일로 받아도 담당자가 필요한 값을 찾아 업무 시스템에 직접 입력해야 했다. 이를 자동화하기 위해 읽을 페이지와 항목의 위치를 찾고, 각 항목을 어절 단위로 나눠 인식하는 OCR을 개발했다. 규칙이나 LLM으로 보정한 값은 업무 화면에 미리 채워져 담당자는 원본과 대조하고, 인식이 불확실해 비워 둔 항목만 직접 입력한다.

> 📎 원문: [페이퍼 제로 #6: 서류를 읽고 옮겨 적는 OCR](https://toss.tech/article/paper-zero-6)

### [토스] 토스증권 데이터 플랫폼 쿠버네티스의 Capacity Engineering

개장 직후 로그가 몰리면 트래픽이 줄어든 뒤에도 밀린 로그를 처리하느라 다른 작업과 CPU 사용 시간이 겹칠 수 있었습니다. 토스증권은 로그 처리량과 유입량의 차이로 밀린 로그가 모두 처리되는 시간을 계산하고, 그동안 다른 작업도 같은 Kubernetes 노드에서 CPU를 필요로 하는지 확인했습니다. 이를 바탕으로 CPU 수요가 겹치는 시간대를 Pod 배치와 노드 풀 구성에 반영했습니다.

> 📎 원문: [토스증권 데이터 플랫폼 쿠버네티스의 Capacity Engineering](https://toss.tech/article/data-platform-kubernetes)
