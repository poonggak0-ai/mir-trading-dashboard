# 주식·코인 모의투자 대시보드 (정적 · GitHub Pages)

- 라이브 주소: https://poonggak0-ai.github.io/mir-trading-dashboard/
- 비용 $0 · Render 무료 서버 슬립 없음 (정적 파일 즉시 로딩)
- 가상 2,000만 원 모의투자(주식 1,000만 + 코인 1,000만) — 실계좌·실주문·API 키 없음

## 전략
- 주식: ① 현행 보수형 (MA60·MA200 + 6개월 모멘텀 + 강화방어③ + 급락가드)
- 코인: ② 절충형 (MA20 30% 선진입 → MA60 100% · MA20 이탈 청산, 2026-12-24 전환)

## 갱신
- 이 페이지는 `work/trading-sim/build_dashboard_static.py --push` 로 자동 생성됩니다. (마지막 생성: 2026-12-26 09:15 KST)
- 데이터 원본: `work/trading-sim/paper_status.md`, `portfolio.json`, `trades.csv`, `strategy_compare_5types.json`
- 보유 종목 섹션: 종목을 누르면 `symbols/<종목>.json`(일봉 종가·MA20/MA60·매매내역)을 불러와 차트·지표·일별 종가 표를 보여줍니다.
- 보유 손익 요약: 종목을 누르면 모달 최상단에 매수평균가·현재가·투자원금·평가금액·평가손익/수익률을 표시합니다. 코인 현재가는 브라우저에서 Upbit 공개 ticker(`api.upbit.com/v1/ticker`)를 조회해 실시간 반영하며(Origin 요청 10초당 1회 제한 → 그 사이 갱신·실패 시 Bithumb 공개 ticker 대체), 모두 실패하면 마지막 일봉 종가 기준으로 자동 표시됩니다. 차트·MA20/60·괴리율은 항상 일봉 종가 기준입니다.
