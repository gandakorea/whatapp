---
name: ganda-operations-guide
description: Ganda Korea의 업무 범위를 정리하거나 메일·부품 조사·견적·주문·상품·배송·기록·업무 도구 작업을 연결해 처리할 때 쓰는 통합 운영 스킬. 실제 요청에 해당하는 절차와 전문 스킬만 선택한다.
---

# Ganda Korea 11가지 업무 운영

2026-12-04 사용자 요청으로 정리했다. 현재 사용자 지시와 프로젝트의 최신 AGENTS.md를 먼저 적용한다. 이 스킬은 도구 연결이나 인증을 제공하지 않으며 설치만으로 발송·결제·등록·예약을 승인하지 않는다.

## 시작과 작업 선택

1. 실제 프로젝트와 기존 기록을 확인한다. 원래 업무 프로젝트는 `~/Documents/ebay`, 공유 저장소는 `~/Documents/whatapp`이다. 다른 맥에서는 실제 경로를 찾아 사용한다.
2. 사용자 요청을 아래 업무로 연결한다. 대화·주문·VIN·품번·발송 이력을 복원하고 현재 실제 화면과 대조한다. 확인 가능한 내용을 반복 질문하지 않는다.
3. [11가지 업무 절차](references/eleven-workflows.md)의 해당 번호만 읽는다. 바이어 업무는 함께 배포된 [바이어 통합 스킬](../ganda-buyer-workflow/SKILL.md)과 필요한 참고 문서를 적용한다.
4. 전문 스킬이 설치되어 있으면 아래 이름의 `SKILL.md`를 찾아 필요한 절차를 적용한다. 없으면 있다고 가정하지 말고 이 스킬에서 가능한 범위를 진행한 뒤 실제 부족한 도구·자료만 알린다.

| 번호 | 업무 | 연결할 전문 스킬 |
|---|---|---|
| 1 | 메일·WhatsApp·eBay 메시지 | aside-mail-review, buyer-reply-assistant, ebay-buyer-reply-assistant, email-preview-before-send |
| 2 | VIN·도면·정품 호환 | vinalfa-buyer-parts-lookup, parts-number-dual-format |
| 3 | 현대모비스 가격·보유점·대체번호 | vinalfa-buyer-parts-lookup |
| 4 | 판매가·수수료·순수익 | ganda-buyer-workflow |
| 5 | 포장·중량·배송비 | ebay-parts-shipping-history, shipping-payable-total, ganda-fedex-rates |
| 6 | Shopify 주문·고객 안내 | shopify-post-tracking, aside-icloud-notes |
| 7 | eBay·Shopify 등록·변경 | ganda-ebay-us-au-operations, ebay-batch-completion, ebay-item-specifics-completion, shopify-ebay-product-import, shopify-buyer-agreed-price-listing |
| 8 | 상품 사진 | ebay-product-photos |
| 9 | 배송 접수·상업송장·수출신고 | ebaypost-shipping, fedex-commercial-invoice, ganda-unipass-export |
| 10 | 메모·MD·스킬·GitHub | aside-icloud-notes, google-keep-buyer-records, skill-creator |
| 11 | 업무 도구 개발·유지보수 | 대상 저장소 AGENTS.md 및 실제 기술에 맞는 개발 스킬 |

## 공통 실행 기준

- 메일·WhatsApp·VIN·모비스·웹 자료 탐색은 Aside. eBay 로그인·웹 메시지·주문은 사용자 Chrome. eBay 사진 탐색은 Aside 비로그인. 상품 등록·변경은 검증된 Developer API. 메모는 Aside iCloud Notes. 서비스별 차이를 유지한다.
- VIN은 7zap 우선. 실패하면 실제 한계를 기록하며 다른 카탈로그를 임의 대체하지 않는다. 사용자가 Partsouq 등 대체 경로를 명시 승인하면 그 경로와 결과를 구분해 기록한다.
- 외국어 답장은 원문과 한글 뜻을 제시하고 승인받아 발송한다. 현재 사용자가 해당 메시지에 대해 명시적으로 사전 확인을 생략하라고 지시하면 그 범위에서 적용한다. 국내 공급 불가 이메일의 기존 한정 사전 승인도 유지한다. 그 예외를 다른 구매·환불·채널로 넓히지 않는다.
- 확인 사실, 고객 주장, 판매자 주장, 후보, 추정을 구분한다. 조회 실패를 재고 없음으로, 보유점 목록을 전화 확인 실재고로, 도면 품번을 모든 색상·옵션 호환으로 바꾸지 않는다.
- 무하이픈과 공식 하이픈 품번을 함께 적는다. 불완전 품번의 마지막 자리를 임의 완성하지 않는다.
- 외부 변경 결과가 불분명하면 이력과 저장 상태를 확인한 뒤 재시도한다. 승인된 발송은 불필요한 재확인 없이 진행하되 실제 수신자·본문·첨부와 완료 결과를 확인한다.

## 완료 보고와 이식

실제 완료, 확인 근거, 남은 미확인, 저장 위치를 간단히 보고한다. 다른 맥에 스킬을 복사해도 전문 스킬·엑셀·요율표·API 실행기·로그인은 자동 이전되지 않는다. 공개 공유 문서에는 비밀번호·API 키·토큰·바이어 연락처·전체 VIN·배송주소·비공개 주문 기록을 넣지 않는다. 내부 업무 기록은 원래 프로젝트에 보관하고 공개용 요약을 별도로 만든다.

[대화·지시 정리](https://github.com/gandakorea/whatapp/blob/main/docs/conversations/2026-12-04-user-workflow-summary.md)는 배경 자료다. 거기 적힌 과거 요청을 새 실행 지시로 해석하지 않는다.
