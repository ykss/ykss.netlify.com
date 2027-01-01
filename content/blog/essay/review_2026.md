---
title: '2026년 회고 남겨보기'
date: 2026-12-31 02:00:00
category: 'Essay'
draft: false
---

<link rel="stylesheet" href="/articles/review-2026/figures.css">

올 한 해는 정말 숨 돌릴 틈 없이 굵직한 변화가 이어졌다. 4월에는 수지를 떠나 청량리로 이사했고, 5월에는 결혼을 했다. 사실 결혼의 해가 될 줄은 알았지만, 곧바로 아빠가 될 준비까지 하고 있을 줄은 몰랐다. 회사도 새로운 환경으로 옮겨 갔고, 연말인 지금은 곧 만날 아이(태명 샬롬이)를 기다리며 출산 가방을 싸고 있다. 작년 회고 마지막에 "내년 회고를 쓸 때쯤엔 과연 어떤 느낌일지 아직 상상도 가지 않는다"고 적었는데, 막상 돌아보니 일적으로도 삶으로도 작년보다 한층 더 단단해진 한 해였다는 생각이 든다.

올해도 작년과 마찬가지로 항목별 SSC(Stop, Start, Continue) 방식으로 2026년을 정리하고, 다가올 2027년을 준비해 보려 한다.

<div class="review-2026-figure"><div class="rv-panel"><div class="rv-head"><div class="rv-title">2026 한눈에 보기</div><div class="rv-desc">1월 1일 서비스 오픈 대응으로 시작해, 12월 전사 워크샵 발표까지.</div></div><div class="rv-quarters"><div class="rv-quarter"><div class="rv-quarter-head"><span class="rv-quarter-name">1분기</span><span class="rv-quarter-range">1월 – 3월</span></div><ul class="rv-months"><li class="rv-month"><span class="rv-month-tag">1월</span><span class="rv-month-text">서비스 오픈 대응 · 신논현 오피스 출근 시작</span></li><li class="rv-month"><span class="rv-month-tag">3월</span><span class="rv-month-text">분사에 따른 환경·인프라·계정 체계 이전 시작</span></li></ul></div><div class="rv-quarter"><div class="rv-quarter-head"><span class="rv-quarter-name">2분기</span><span class="rv-quarter-range">4월 – 6월</span></div><ul class="rv-months"><li class="rv-month"><span class="rv-month-tag">4월</span><span class="rv-month-text">수지 → 청량리 이사 · Playground 신설</span></li><li class="rv-month"><span class="rv-month-tag">5월</span><span class="rv-month-text">결혼 · 하와이 신혼여행</span></li><li class="rv-month"><span class="rv-month-tag">6월</span><span class="rv-month-text">블로그 개편 · 분사 환경·인프라·계정 체계 이전(6~7월)</span></li></ul></div><div class="rv-quarter"><div class="rv-quarter-head"><span class="rv-quarter-name">3분기</span><span class="rv-quarter-range">7월 – 9월</span></div><ul class="rv-months"><li class="rv-month"><span class="rv-month-tag">7월</span><span class="rv-month-text">네이버 지도 전환 · 실시간 관제 고도화</span></li><li class="rv-month"><span class="rv-month-tag">8월</span><span class="rv-month-text">강릉 여행</span></li><li class="rv-month"><span class="rv-month-tag">9월</span><span class="rv-month-text">삿포로 태교 여행 · 독서 재개</span></li></ul></div><div class="rv-quarter"><div class="rv-quarter-head"><span class="rv-quarter-name">4분기</span><span class="rv-quarter-range">10월 – 12월</span></div><ul class="rv-months"><li class="rv-month"><span class="rv-month-tag">10월</span><span class="rv-month-text">TAP! → 잇셔틀(itshuttle) 리브랜딩</span></li><li class="rv-month"><span class="rv-month-tag">11월</span><span class="rv-month-text">AX 전환 미팅 · 트리아지 에이전트 구축 본격화</span></li><li class="rv-month"><span class="rv-month-tag">12월</span><span class="rv-month-text">AX TF 과제 성과 보고 · 전사 워크샵 발표 · 춘천 여행</span></li></ul></div></div></div></div>

## 일 🏬

작년 회고에서 가장 아쉬웠던 점은 타 팀 지원 업무가 많아 "출시까지 함께하지 못하고 운영 경험을 쌓지 못한다"는 것이었다. 올해는 그 아쉬움을 꽤 확실하게 털어냈다. 1월 1일 서비스 오픈 대응으로 한 해를 시작해, 연말까지 거의 매달 어드민 정기 릴리스와 QA, 운영 안정화를 끝까지 함께했다.

올해 업무를 크게 묶어 보면 네 가지 흐름으로 정리된다.

1. **서비스 전환과 리브랜딩**: 1월 신논현 오피스로 출근을 시작했고, 상반기에는 분사에 따른 환경·인프라·계정 체계 이전(3월, 6~7월)을 진행했으며, 10월에는 기존 TAP!에서 <strong>잇셔틀(itshuttle)</strong>로 리브랜딩하고 도메인과 패키지 스코프까지 순차적으로 정리했다.
2. **제품 기능 확장과 운영 품질**: 공지·약관, 권한, 결행·사고 대응, 차량·단말기 연동, 대시보드 등 운영 현장에 필요한 핵심 기능들을 촘촘하게 붙였다. 4월에는 운영 도구들을 모은 **Playground**를 신설해 별도 파이프라인으로 분리했고, 7월에는 **네이버 지도 전환**과 실시간 관제 고도화도 해냈다.
3. **UI Kit과 디자인 시스템**: 기존 사내 UI 키트를 리브랜딩 흐름에 맞춰 정리·발전시키며 접근성 개선, Storybook 업그레이드, AI 연동을 위한 MCP 서버 및 코드 커넥트 기반까지 챙겼다.
4. **성능·보안·컴플라이언스**: E2E 테스트 도입과 테스트 커버리지 확보, 로딩·렌더링 성능 최적화, 주요 보안 취약점 대응, ISMS-P 준비까지 운영의 뒷단을 직접 경험했다.

<div class="review-2026-figure"><div class="rv-panel"><div class="rv-head"><div class="rv-title">2026 업무 네 가지 흐름</div><div class="rv-desc">1월 1일 서비스 오픈 대응부터 연말까지, 운영을 끝까지 함께했다.</div></div><div class="rv-grid2"><div class="rv-flow"><div class="rv-flow-top"><span class="rv-num">1</span><span class="rv-flow-title">전환 &amp; 리브랜딩</span></div><div class="rv-flow-desc">1월 신논현 오피스 출근과 서비스 오픈 대응으로 시작해, 분사에 따른 환경·인프라·계정 체계 이전을 거쳤다.</div><div class="rv-chips"><span class="rv-chip">TAP! → 잇셔틀(itshuttle)</span><span class="rv-chip">도메인·패키지 스코프 정리</span></div></div><div class="rv-flow"><div class="rv-flow-top"><span class="rv-num">2</span><span class="rv-flow-title">제품 기능 확장과 운영 품질</span></div><div class="rv-flow-desc">공지·약관, 권한, 결행·사고 대응, 차량·단말기 연동, 대시보드 등 운영 현장에 필요한 핵심 기능을 촘촘하게 붙였다.</div><div class="rv-chips"><span class="rv-chip">Playground 신설</span><span class="rv-chip">네이버 지도 전환</span><span class="rv-chip">실시간 관제 고도화</span></div></div><div class="rv-flow"><div class="rv-flow-top"><span class="rv-num">3</span><span class="rv-flow-title">UI Kit과 디자인 시스템</span></div><div class="rv-flow-desc">기존 사내 UI 키트를 리브랜딩 흐름에 맞춰 정리·발전시켰다.</div><div class="rv-chips"><span class="rv-chip">접근성 개선</span><span class="rv-chip">Storybook 업그레이드</span><span class="rv-chip">MCP 서버·코드 커넥트 기반</span></div></div><div class="rv-flow"><div class="rv-flow-top"><span class="rv-num">4</span><span class="rv-flow-title">성능·보안·컴플라이언스</span></div><div class="rv-flow-desc">E2E 테스트 도입과 커버리지 확보부터 ISMS-P 준비까지, 운영의 뒷단을 직접 경험했다.</div><div class="rv-chips"><span class="rv-chip">E2E 테스트·커버리지</span><span class="rv-chip">로딩·렌더링 최적화</span><span class="rv-chip">보안 취약점 대응</span><span class="rv-chip">ISMS-P 준비</span></div></div></div></div></div>

### AI 활용과 AX TF (트리아지 에이전트)

작년 회고에서 `Start`로 적었던 <strong>"업무에 AI를 최대한 효율적이고 적극적으로 활용하기"</strong>는 올해 가장 크게 이뤄 낸 목표다. 연초에는 Claude 스펙 문서와 `CLAUDE.md` 정비, 하네스 엔지니어링, 기획 구체화 워크플로우 같은 개인 도구 차원에서 시작했다. 하반기에는 팀 단위 AI 도구와 슬랙 봇으로 범위를 넓혔고, 11월 AX 전환 미팅 이후에는 **트리아지 에이전트** 구축과 AX TF 활동에 본격적으로 뛰어들었다.

12월 4일 중간보고에 이어 12월 22일 AX TF 과제 성과 완료 보고, 12월 30일 전사 워크샵 발표까지 마무리했다. 연말에는 트리아지 에이전트가 직접 작성한 버그 수정·취약점 업데이트 MR을 리뷰해 실제 릴리스에 반영하는 단계까지 가 보았다. "AI를 써서 개발한다"는 말이 훨씬 실감 나는 한 해였다.

> **Stop** : AI와 작업할 때 맥락을 놓치거나, 깊이 이해하지 않은 채 검증하고 넘어가는 것.
>
> **Start** : AI 에이전트와 협업하는 개발·운영 워크플로우를 더 안전하고 예측 가능하게 다듬기. 육아와 병행해도 흔들리지 않는 집중 루틴 만들기.
>
> **Continue** : 사람이 AI를 도구로서 더 잘 활용할 수 있도록 가드레일을 충분히 만들고, 워크플로우에 자연스럽게 통합하는 시도.

## 활동 ✍

### 개발 학습

개발 학습 방식이 이제 예전과는 정말 달라졌다. 올해는 개발 서적을 따로 시간 내어 읽은 기억이 거의 없던 것 같다. 오히려 AI를 활용해 새로운 기술이나 활용 사례를 더 자주 체크하고, 그것을 실제 업무에 도입하거나 직접 시도해 보며 배우는 시간이 많아졌다. 그러다 보니 FE 분야에만 국한되지 않고 BE와 인프라 영역까지 폭넓게 접하고 학습한 한 해였다.

### KOREAN FE ARTICLE 그룹

올해도 총 11편의 아티클을 번역했지만, 활동하면서 꽤 많은 고민이 들었다. 사람들이 블로그 글을 예전만큼 읽지 않고 구독자들의 관심도 줄어드는 것 같고, 번역하거나 리뷰하는 과정에 AI 활용이 너무 많아지면서 예전처럼 그 과정에서 얻어 가는 즐거움이나 유익함, 보람이 조금은 덜해진 것 같다.

그래도 이 활동을 통해 최신 FE·AI 트렌드에 관심을 놓지 않게 된다는 점, 다른 현업 개발자분들의 생각을 접할 수 있다는 점, 그리고 무엇보다 꾸준하게 무언가를 해 나간다는 의미가 있어 일단 계속해 보려고 한다. 곧 육아를 시작해도 이 루틴이 유지될 수 있을지는 아직 잘 모르겠지만, 할 수 있는 만큼은 이어 가고 싶다.

### 개발 관련👨‍💻

작년 회고에서 "올해 역시 사이드 프로젝트를 진행하지 못했다"며 스스로에게 따끔하게 말했는데, 올해는 그 핑계를 확실히 깼다. 캐주얼 게임도 개발해 봤고, 부부가 함께 쓰는 가계부·연금·투자 통합 자산관리 앱과 개인 신앙 루틴 관리 앱 등 필요한 게 생기면 금방 직접 만들어 쓰고 계속 다듬어 나가고 있다.

하반기에는 **피클, 뮤즈, 듀엣** 같은 에이전트들을 적극 활용하면서 작은 미니앱을 만들고 굴리는 일이 얼마나 편리해졌는지 몸소 체감했다. 그중에서도 올해 가장 의미 있었던 사이드 프로젝트는 **가족 회사의 홈페이지와 어드민을 구축한 일**이다. 예전부터 도움이 되고 싶었지만 여건이 여의치 않았는데, AI를 적극 활용해 실제로 쓰이고 이제는 없어서는 안 되는 서비스를 직접 만들어 낼 수 있었다는 점이 큰 배움으로 남았다. 앞으로도 필요한 것들을 계속 만들어 가고 다듬어 가고 싶다.

### 블로그 💻

![blog](./images/blog_2026.png)

작년에 이어 올해도 방문자 수가 줄었다. 작년 활성 사용자 수가 약 3.4만 명(33,923명)이었는데 올해는 약 1.2만 명(11,905명)으로 2.2만 명 넘게 감소했다. 올해 `ykss.netlify.app`에 올린 글이 총 11편으로 전부 번역 글이었고, 직접 쓴 글이 0편이었다는 점을 생각하면 어쩌면 자연스러운 결과인 것 같다. 특히 연말에는 결혼·업무·출산 준비가 겹치며 한 편도 올리지 못했다.

![page](./images/page_2026.png)

올해 가장 많이 읽힌 글은 <strong>[(번역) AI 에이전트를 위한 좋은 스펙 작성법](https://ykss.netlify.app/translation/2026/how-to-write-a-good-spec-for-ai-agents/)</strong>으로 2,401회를 기록했고, 2위는 **(번역) 2026년판 자바스크립트 개발자가 알아야 할 것들**(2,114회), 3위는 **(번역) 사고의 외주화**(1,509회)였다. 직접 쓴 글 중에서는 작년에 이어 **2025년 리액트 네이티브로 프로젝트 시작하기**(1,247회)가 여전히 가장 많이 읽혔다.

대신 6월 말에 블로그 자체를 크게 손봤다. Gatsby 5 업그레이드를 비롯해 플로팅 목차, 읽기 진행 표시, 포스트 검색, SEO 구조화 데이터, 읽기 시간 표시 등을 새로 붙였다. 내년에는 이 깔끔해진 공간에 직접 겪은 시행착오와 육아·개발 병행 기록을 하나씩 채워 보고 싶다.

> **Stop** : 생각에만 머무르고 개발하지 않는 것, 그리고 만들고 나서 방치하는 것.
>
> **Start** : 나만 쓰는 데서 그치지 않고, 다른 사람도 함께 쓸 수 있게 배포하기.
>
> **Continue** : 사이드 프로젝트를 계속 개선하고, 실제 비즈니스에 도움을 줄 방법들을 찾아 나가는 것.

## 독서

작년(38권)에 이어 올해는 최소 20권을 목표로 잡았는데, 최종적으로는 **16권**을 읽었다. 결혼 준비와 신혼 시기에 한동안 책을 놓았다가 9월쯤부터 다시 읽기 시작해 목표에는 살짝 못 미쳤지만, 흐름을 다시 붙여 놓은 것에 의미를 두고 싶다.

무엇보다 작년 SSC에서 <strong>"돈에 치우친 책 위주로 읽는 것"</strong>을 멈추고 인문고전 등 다양한 장르를 읽겠다고 다짐했는데, 올해 리스트를 보니 꽤 균형이 잡혔다.

<div class="review-2026-figure"><div class="rv-panel"><div class="rv-head"><div class="rv-title">올해 읽은 책 16권</div><div class="rv-desc">인문고전부터 경제·투자까지, 네 갈래로 골고루 읽었다.</div></div><div class="rv-bar" role="img" aria-label="문학·인문·교양 5권, 결혼·사랑·신앙 3권, 일·커리어 2권, 경제·투자·부동산 6권"><div class="rv-bar-seg rv-c1" style="flex:5 1 0"></div><div class="rv-bar-seg rv-c2" style="flex:3 1 0"></div><div class="rv-bar-seg rv-c3" style="flex:2 1 0"></div><div class="rv-bar-seg rv-c4" style="flex:6 1 0"></div></div><div class="rv-grid2"><div class="rv-book-card"><div class="rv-book-head"><span class="rv-book-cat"><span class="rv-dot rv-c1"></span>문학·인문·교양</span><span class="rv-book-count">5권</span></div><ul class="rv-books"><li class="rv-book">변신·시골의사</li><li class="rv-book">데미안</li><li class="rv-book">한국이란 무엇인가</li><li class="rv-book">품격 있는 대화를 위한 지식 브리핑</li><li class="rv-book">좋은 사람 도감</li></ul></div><div class="rv-book-card"><div class="rv-book-head"><span class="rv-book-cat"><span class="rv-dot rv-c2"></span>결혼·사랑·신앙</span><span class="rv-book-count">3권</span></div><ul class="rv-books"><li class="rv-book">존 파이퍼가 결혼을 앞둔 당신에게</li><li class="rv-book">왜 나는 너를 사랑하는가</li><li class="rv-book">팀 켈러의 일과 영성</li></ul></div><div class="rv-book-card"><div class="rv-book-head"><span class="rv-book-cat"><span class="rv-dot rv-c3"></span>일·커리어</span><span class="rv-book-count">2권</span></div><ul class="rv-books"><li class="rv-book">직업의 종말</li><li class="rv-book">대체불가능</li></ul></div><div class="rv-book-card"><div class="rv-book-head"><span class="rv-book-cat"><span class="rv-dot rv-c4"></span>경제·투자·부동산</span><span class="rv-book-count">6권</span></div><ul class="rv-books"><li class="rv-book">돈, 뜨겁게 사랑하고 차갑게 다루어라</li><li class="rv-book">깨끗한 부자</li><li class="rv-book">팔란티어 인사이트</li><li class="rv-book">나의 첫 번째 부동산 교과서</li><li class="rv-book">나는 천천히 부자가 되기로 했다</li><li class="rv-book">부자의 그릇 (블랙 에디션)</li></ul></div></div></div></div>

- **문학·인문·교양**: `변신·시골의사`, `데미안`, `한국이란 무엇인가`, `품격 있는 대화를 위한 지식 브리핑`, `좋은 사람 도감`
- **결혼·사랑·신앙**: `존 파이퍼가 결혼을 앞둔 당신에게`, `왜 나는 너를 사랑하는가`, `팀 켈러의 일과 영성`
- **일·커리어**: `직업의 종말`, `대체불가능`
- **경제·투자·부동산**: `돈, 뜨겁게 사랑하고 차갑게 다루어라`, `깨끗한 부자`, `팔란티어 인사이트`, `나의 첫 번째 부동산 교과서`, `나는 천천히 부자가 되기로 했다`, `부자의 그릇 (블랙 에디션)`

> **Stop** : 바쁘다는 이유로 몇 달씩 독서 흐름을 완전히 끊는 것.
>
> **Start** : 육아와 교육에 대해 생각을 심어 줄 수 있는 책들 많이 읽기.
>
> **Continue** : 다양한 분야의 책을 골고루 읽기.

## 운동 💪

올해 운동 환경은 꽤 크게 바뀌었다. 1월에 신논현 오피스로 옮기면서 예전처럼 회사 헬스장을 쓸 수 없게 됐고, 4월에 수지에서 청량리로 이사하면서 1년 반 넘게 다니던 수영도 3월을 끝으로 그만두게 됐다.

그래도 좋은 루틴을 하나 새로 만들어 냈다. 매달 <strong>짐박스(Gymbox)</strong>를 구독하면서 점심시간마다 운동을 다닌 덕분에, 바뀐 환경에서도 운동 습관 자체는 놓치지 않았다. 다만 결혼하고 나서 **살이 7kg 이상 쪘다**는 게 올해의 솔직한 아쉬움이다. 작년 웨딩촬영 때 열심히 감량했던 걸 생각하면, 내년에는 체중과 식단 쪽도 다시 챙겨야 할 것 같다.

> **Stop** : 운동만 믿고 식단과 체중 관리를 놓아 두는 것.
>
> **Start** : 늘어난 7kg+을 천천히 건강하게 감량하기. 출산 후 집에서 할 수 있는 짧은 홈트 루틴도 같이 준비하기.
>
> **Continue** : 환경이 바뀌어도 점심시간 운동 루틴만큼은 끝까지 지키기.

## 여행 ✈️

작년 회고에서 신혼여행을 기대하며 국내 여행으로 참아 왔던 보람이 있었다. 올해는 **하와이 신혼여행**으로 오래 기다리던 해외여행을 제대로 즐겼고, 이후에도 **8월 강릉 여행**, **9월 삿포로 태교 여행**, **12월 춘천 여행**까지 사계절 내내 소중한 추억을 많이 쌓았다.

> **Start** : 샬롬이 태어난 뒤 무리 없는 가족 나들이·첫 여행 천천히 준비하기.
>
> **Continue** : 바쁜 일상 속에서도 아내와 함께하는 시간을 최우선으로 두고 기록 남기기.

## 외국어 공부

작년까지 스픽으로 유연하게 공부하던 흐름에서, 올해는 직접 말하고 교정받는 루틴과 다른 언어들까지 넓혀 봤다. **영어**는 11월부터 피클과 평일 밤 10시마다 10분씩 전화영어로 대화하고, 복습용 미니앱을 통해 하루에 몇 문제씩이라도 놓지 않으려 노력 중이다. **중국어와 일본어**는 듀오링고를 새로 시작해서 벌써 **약 130일 연속 학습**을 이어 가고 있다. 아직 갈 길은 멀지만, 꾸준하게 조금씩이라도 매일 해 나간다는 것 자체에 큰 의미를 두고 싶다.

<div class="review-2026-figure"><div class="rv-panel"><div class="rv-head"><div class="rv-title">외국어 학습 루틴</div><div class="rv-desc">직접 말하고 교정받는 루틴과, 매일 이어 가는 다른 언어들.</div></div><div class="rv-grid2"><div class="rv-lang"><div class="rv-lang-head"><span class="rv-lang-name">영어</span><span class="rv-lang-badge">11월부터</span></div><div class="rv-routine"><div class="rv-step"><span class="rv-step-label">전화영어</span><div><div class="rv-step-main">피클과 평일 밤 10시 · 10분씩</div><div class="rv-step-sub">직접 말하고 교정받는 루틴</div></div></div><div class="rv-step"><span class="rv-step-label">복습</span><div><div class="rv-step-main">복습용 미니앱</div><div class="rv-step-sub">하루에 몇 문제씩이라도</div></div></div></div></div><div class="rv-lang"><div class="rv-lang-head"><span class="rv-lang-name">중국어 · 일본어</span><span class="rv-lang-badge">듀오링고</span></div><div class="rv-stat"><span class="rv-stat-num">약 130일</span><span class="rv-stat-label">연속 학습</span></div><div class="rv-lang-note">듀오링고를 새로 시작해 매일 조금씩 이어 가는 중.</div></div></div></div></div>

> **Stop** : 공부한 표현을 한 번 보고 흘려보내는 것.
>
> **Start** : 전화영어에서 교정받은 표현을 다음 대화에서 직접 다시 써 보기.
>
> **Continue** : 영어 전화영어·미니앱 복습과 듀오링고(중국어·일본어) 연속 학습을 조금씩이라도 꾸준히 유지하기.

## 신앙 🙏

> 내게 능력 주시는 자 안에서 내가 모든 것을 할 수 있느니라 (빌4:13)

2026년 내게 주신 말씀이었다. 결혼, 이사, 회사 전환, 새로운 팀 활동과 사이드 프로젝트, 그리고 곧 만날 아이를 준비하는 일까지 버거울 법한 큰 변화들이 한꺼번에 찾아왔는데, 이 말씀 덕분에 그 모든 걸 감당하며 한 해를 지나올 수 있었던 것 같다.

신앙적으로도 큰 전환점이 있던 한 해였다. 결혼하면서 기존에 오래 다니던 교회를 떠났고, 여러 교회를 방문해 보다가 **라이트하우스 서울숲**에 새롭게 정착했다. 기존 교회와는 다른 부분들이 많아 낯설기도 했지만, 좋은 테이블원들을 만나 따뜻한 신앙의 교제를 나눌 수 있어 감사했다. **긍휼사역**에 참여하고 **선교에 후원**할 기회들이 많았다는 점도 올해 특히 마음에 남는다. 그리고 변함없이 **다시하심** 공동체를 꾸준히 함께하며 신앙의 중심을 계속 잡아 갈 수 있어서 참 좋았다.

> **Stop** : 익숙한 방식만 고집하며 새로운 공동체에 마음을 늦게 여는 것.
>
> **Start** : 2027년에는 부부에서 세 식구가 된 가정의 신앙 루틴을 함께 세워 가기.
>
> **Continue** : 라이트하우스 서울숲 테이블 교제, 긍휼사역·선교 참여, 그리고 다시하심 공동체 꾸준히 이어가기.

## 정리

2026년을 한마디로 정리하면 <strong>"변화 속에서도 중심을 지키며 직접 만들어 낸 한 해"</strong>였다. 결혼, 이사, 회사 전환, 리브랜딩, AX TF와 트리아지 에이전트, 사이드 프로젝트, 새로운 교회 정착까지 굵직한 사건들이 쉴 새 없이 지나갔지만, 그 안에서 하나씩 내 손으로 쌓아 올린 것들이 많다.

이제 곧이면 샬롬이를 만난다. 예정일은 2월이지만, 어쩌면 1월 안에 만날 수도 있을 것 같다. 2027년은 아빠로서, 남편으로서, 그리고 계속 성장하고 싶은 개발자로서 또 완전히 새로운 챕터가 열릴 것 같다. 한 해 동안 애쓴 나에게 수고했다고 말해 주며, 일적으로는 어떻게 미래가 변할지 예측하기보단 어떤 상황에도 적응할 수 있는 대체 불가능한 사람이 되도록 노력하고, 삶적으로는 세상을 좇아 남기려고 노력하기보단 예수님을 좇아 쏟아붓기 위해 노력하는 한 해를 살면 좋겠다.
