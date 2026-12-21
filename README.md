# STBY·RESV LIMIT

STBY/RESV 근무 중 편조팀 콜을 받을 수 있는 **마지막 시각(LAST CALL TIME)**을 계산하는 웹앱입니다.
아이폰·아이패드 사파리와 크롬에서 쓰도록 만들었습니다. 설치 없이 `index.html` 하나로 동작합니다.

## 계산 방법
- 출두시각 = STD − AIRPORT SHOW UP TIME (기본 1:35)
- LAST CALL TIME = 출두시각 − TRAVEL TIME − MAKEUP TIME
- MINIMUM REST: REST PERIOD는 PREV FLT RAMP-IN + 30분부터 시작, 출두까지 10시간 이상이면 충족
- STBY/RESV를 포함한 모든 다음 근무·대기는 최소 휴식 충족 이후에만 시작 가능 (아니면 배정 불가)
- STBY 0700-1900 / STBY 1100-2300: 출두시각이 대기 시간대 안에 있는지 확인
- RESV 0000-2400: 콜이 출두 12시간 전 이전이면 수행 의무, 이후면 동의 필요

자세한 규칙은 [RULES.md](RULES.md)를 보세요.

## 주의
- 출발편 STD는 2026년 12월 대한항공 통합 스케줄(기장님 제공) 기준 A380·A380 혼용편입니다. 도착편 STA는 2026년 12월 항공편 추적 사이트 교차 확인 값입니다. 회사 공식 시간표가 아닙니다.
- 참고용 도구입니다. 최종 판단은 회사 규정 원문을 따릅니다.
