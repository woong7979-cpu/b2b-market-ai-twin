# B2B Market AI Twin

**바로 보기: https://b2b-market-ai-twin.vercel.app** · **English: https://b2b-market-ai-twin.vercel.app/en**

경기, 금리, 환율, AI 대체 압력 등 외부 변수 10개가 B2B 회사의 수주, 매출, 이익에 주는 영향을 계산하는 시뮬레이션입니다. 설치 없이 `index.html` 하나로 작동하고 휴대폰에서도 볼 수 있습니다.

A B2B sales what-if simulator in Korean and English: macro drivers to orders, revenue and profit. One self-contained HTML file, no build step, no tracking. The company shown is fictional, and effect sizes are assumptions.

## 할 수 있는 일

- 경기 하강, AI 기업 진입, 비용 상승, 투자 회복 시나리오별 수주 비교
- 회사 규모, 목표, 수주에서 매출까지의 리드타임 설정
- 영업사원, 매니저, CEO 화면에서 각자 필요한 숫자 확인
- 화면 오른쪽 위 버튼으로 한국어와 영어 전환
- 분기 실적을 넣어 환경 변화와 실행 차이 구분

## 계산 방식

민감도 분석, 시나리오 분석, 400회 몬테카를로 시뮬레이션을 사용합니다. 회귀분석으로 추정한 모델이 아니며, 영향의 크기를 정하는 계수는 가정값입니다.

## 자료와 유의사항

- (샘플) 산업용 SaaS 업종의 가상 회사 사례입니다.
- 고객사 매출, 임직원, 공시는 DART 등 공개 자료입니다. 계약, 수주, 해지, 클레임, 점수, 담당자는 모두 가상이며 해당 기업과 관계가 없습니다.
- 실제 실적으로 검증하지 않았으므로 투자나 경영 판단에 그대로 사용할 수 없습니다.
- 입력값은 사용자의 브라우저에만 저장됩니다.

글꼴: Pretendard, Archivo (SIL Open Font License, `OFL.md`). 3D: three.js (MIT).

작성 · 문의 woong7979@gmail.com

같은 시리즈: [KAM 관리 시스템](https://saas-kam-pilot.vercel.app), [B2B QUEST 게임](https://b2b-quest-game.vercel.app)
