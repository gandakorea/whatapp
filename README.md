# Ganda Korea 업무 스킬과 대화 기록

바이어 문의, VIN·순정 품번 조사, 현대모비스 가격·보유점 확인, 견적·배송비 계산, 답장 작성과 기록 절차를 정리한 Codex 스킬입니다.

시작 문서: [11가지 업무 통합 스킬](skills/ganda-operations-guide/SKILL.md)

- [11가지 업무 상세 실행 절차](skills/ganda-operations-guide/references/eleven-workflows.md)
- [사용자 대화·최신 업무 지시 정리](docs/conversations/2026-12-04-user-workflow-summary.md) — 제공된 대화와 확인된 처리 기록의 개인정보 제외 요약
- [바이어 업무 전문 통합 스킬](skills/ganda-buyer-workflow/SKILL.md)

## 문서 구성

- [부품·VIN·현대모비스](skills/ganda-buyer-workflow/references/parts-lookup.md)
- [메시지 작성·승인·발송](skills/ganda-buyer-workflow/references/messages.md)
- [배송비·환율 적용·진행 동의 이메일](skills/ganda-buyer-workflow/references/shipping-consent-email.md)
- [가격·수수료·포장·배송](skills/ganda-buyer-workflow/references/pricing-shipping.md)
- [기록·주문·메모·인수인계](skills/ganda-buyer-workflow/references/records-orders.md)
- [기존 전문 스킬 안내](skills/ganda-buyer-workflow/references/existing-skills.md)

## 다른 맥에서 사용

저장소를 받은 뒤 `skills/ganda-operations-guide`와 `skills/ganda-buyer-workflow` 폴더를 해당 맥의 Codex 스킬 폴더(기본 `~/.codex/skills/`)에 복사합니다. 기존 같은 이름의 스킬이 있으면 내용을 비교한 뒤 갱신합니다.

이 저장소에는 통합 스킬과 참고 문서를 담았습니다. 참고 문서에 나오는 별도 전문 스킬, 바이어별 업무 기록, 엑셀·요율표, API 실행기, 브라우저 로그인 세션은 포함하지 않습니다. 실제 작업 때 필요한 연결과 해당 자료를 확인해야 합니다. 문서 속 로컬 경로는 원래 맥 기준이므로 실제 환경에 맞게 해석합니다.

개별 견적의 가격·환율·수수료·배송요금은 계산 사례이며 현재 모든 주문에 적용할 고정값이 아닙니다. 스킬 설치만으로 메시지 발송·구매·환불·상품 변경이나 예약 작업이 승인되지는 않습니다.
