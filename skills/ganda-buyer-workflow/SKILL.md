---
name: ganda-buyer-workflow
description: Ganda Korea의 바이어 문의를 이어받아 부품 조사, 견적, 답장 초안과 기록을 처리할 때 적용하는 통합 업무 기준. VIN·현대모비스 조회, 문의 범위 구분, 승인 후 발송, 주문 메모 저장을 기존 전문 스킬과 연결한다.
---

# Ganda Korea 바이어 업무 통합 기준

사용자 대화와 기존 업무 스킬을 2026-12-03에 정리했다. 현재 사용자의 명시 지시와 프로젝트 AGENTS.md의 최신 지시가 우선한다. 이 스킬의 저장은 발송·구매·환불·상품 변경·자동 감시 승인이 아니다.

## 시작할 때

- 프로젝트 기본 위치는 `/Users/gandakorea/Documents/ebay`다. 다른 맥에서는 실제 프로젝트 위치를 찾아 상대 경로를 사용한다. 경로가 다르다고 빈 프로젝트를 새로 만들어 기존 기록을 무시하지 않는다.
- `docs/buyer-conversations/`에서 바이어 ID·국제전화번호·주문번호·VIN을 검색해 기존 문의와 발송 이력을 복원한다. 현재 메시지·실제 주문과 대조한다.
- 같은 차종, 연속해서 붙여넣은 메시지, 비슷한 품번만으로 같은 바이어·주문으로 합치지 않는다. 사용자가 “이 메시지만”이라고 하면 그 메시지에 적힌 부품과 수량만 처리한다. 별도 문의·후보·대체품을 확정 구매 목록에 더하지 않는다.
- 확인 가능한 것은 먼저 조사한다. 조사 대신 번역만 하고 멈추거나 같은 내용을 사용자에게 반복 설명하도록 요구하지 않는다. 목적지처럼 계산에 꼭 필요하고 기록에 없는 정보만 묻는다.

## 접속 경로

| 업무 | 경로 |
|---|---|
| VIN·순정 도면·호환 | Aside의 **7zap.com** |
| 현대모비스 가격·보유점 | Aside의 공식 **mobis-as.com** |
| WhatsApp·이메일 확인 | Aside |
| eBay 로그인·웹 메시지·주문 | 사용자 컴퓨터의 **Chrome** |
| eBay 등록·변경·승인 답장 발송 | 해당 전문 스킬의 검증된 Developer API 경로 |
| Apple 메모 | Aside의 **icloud.com/notes/** |
| Google Keep | 사용자가 Keep를 지정하면 Aside의 Keep 웹사이트 |
| Shopify 주문 읽기 | 연결 Shopify 도구 우선, 필요 시 Aside 관리자 |

도구가 막히면 실제 제한을 알린다. 다른 경로로 조회해 놓고 지정 경로에서 확인한 것처럼 보고하지 않는다. 로그인·유료 한도·결제·CAPTCHA 우회를 하지 않는다.

## 업무별 참고

- 부품·VIN·모비스 조사: [parts-lookup.md](references/parts-lookup.md)
- 영문 답장·번역·발송·반품 문의: [messages.md](references/messages.md)
- 배송 예약금이 있는 주문의 추가 예상 배송비·환율 적용·준비 전 동의 안내: [shipping-consent-email.md](references/shipping-consent-email.md)
- 원가·수수료·목표이익·포장·EMS/FedEx: [pricing-shipping.md](references/pricing-shipping.md)
- 메일·WhatsApp 검토, Shopify 주문, 메모·MD·인수인계: [records-orders.md](references/records-orders.md)
- 기존 전문 스킬 위치와 사진·등록 등 별도 업무: [existing-skills.md](references/existing-skills.md)

관련 참고 문서만 읽는다. 품번은 **86569-N9010 / 86569N9010**처럼 공식 하이픈 형식과 검색용 붙여쓰기를 병기한다. 제조사 산업용 번호에 임의로 현대식 하이픈을 만들지 않는다.

## 완료 기준

조회 결과와 후보·미확인을 구분하고 근거 링크·조회시각을 저장한다. 견적은 실제 요청 구성·수량과 사용자가 지정한 환율·수수료·이익으로 검산한다. 외국어 답장은 최종 원문과 한글 뜻을 먼저 보여준다. 발송 승인·실제 성공 근거가 없으면 “발송 완료”라고 쓰지 않는다. 저장한 파일·메모의 실제 경로와 완료 범위를 보고한다.
