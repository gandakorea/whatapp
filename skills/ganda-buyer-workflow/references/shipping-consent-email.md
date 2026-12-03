# 배송 예약금 주문의 추가 배송비·진행 동의 이메일

2026-12-03 사용자가 검토하고 실제 발송을 승인한 메일의 재사용 형식이다. Shopify 등에서 제품값과 배송 예약금을 이미 받은 뒤, 예상 운송비를 먼저 제시하고 준비 진행 여부를 물을 때 적용한다. 배송 포함 고정가 주문에 추가 운송비를 임의 청구하는 용도가 아니다.

## 확인 및 계산

- 실제 고객 이름·수신자·제품 구성·품번·서비스·목적지·기납 제품값과 배송 예약금을 확인한다. 서로 다른 바이어나 주문을 합치지 않는다.
- 두 제품을 각각 계산하라는 지시는 개별 박스별 요금으로 처리한다. 합포장 견적과 혼용하지 않는다. 제품 크기와 박스 외경, 실중량과 부피중량을 구분하고 추정 박스를 실측으로 기록하지 않는다.
- 현재 공식 요금 또는 검증된 계약 요율로 각 배송비를 확인한다. 미확인 할인·유류·필수 할증은 만들어내지 않고 실제 납부액 확정 여부를 구분한다.
- 사용자가 지정한 환율로 `품목별 배송비(원) ÷ 원/달러`를 계산한다. 달러는 소수 둘째 자리로 반올림하고 품목별 합계와 전체 금액을 대조한다. `추가 예상 배송비 = 예상 배송비 합계 − 이미 받은 배송 예약금`이다. 제품값이나 최초 총 결제액을 배송 예약금으로 잘못 차감하지 않는다.
- 사용자가 환율 적용 표기를 요청하면 아래 문장을 본문에 넣는다. 실제 PayPal 환전율을 확인하지 않았다면 단순 지정 환율에 PayPal 이름을 붙이지 않는다.
- 주문번호는 내부 MD·메모에 유지하고 고객용 제목·본문에는 고객 이름을 사용한다. 품번은 하이픈/무하이픈 병기한다.

## 동의 및 환불 조건의 범위

이번 승인 사례의 조건은 다음과 같다: 추가 배송비 지급에 동의한 뒤 제품 준비 시작, 준비 시작 전 미동의 시 최초 결제 전액환불 가능, 동의 및 준비 시작 이후 최종 운송비 미지급 시 최초 결제액 환불불가 안내. 다른 주문에서도 사용자가 이 조건을 적용하라고 지시했거나 해당 주문의 조건으로 확인된 경우에만 사용한다. 단순 견적 안내만 요청받았다고 환불불가 조건을 새로 추가하지 않는다. 사용자 정책 문안과 실제 바이어 동의, 법적 유효성 판단은 구분한다.

초안·사용자 발송 승인·실제 발송은 각각 기록한다. 이메일 발송 승인으로 제품 발주·배송 접수·환불 실행이나 바이어 진행 동의를 받은 것으로 처리하지 않는다.

## 영문 템플릿

각 대괄호는 현재 주문에서 확인한 값으로 채운다. 확정되지 않은 서비스·납기·정책을 덧붙이지 않는다.

```text
Subject: Estimated shipping costs and confirmation to proceed

Hello [Customer first name],

Thank you for your order. Before we begin preparing the parts, please review the estimated [shipping service] shipping costs to [destination].

The amounts below have been calculated by applying an exchange rate of KRW [rate] per USD 1.

[Part name] — [Hyphenated part number] / [Search part number]
Estimated shipping cost: USD [amount]

[Part name] — [Hyphenated part number] / [Search part number]
Estimated shipping cost: USD [amount]

Total estimated shipping: USD [total]

After deducting your USD [deposit] shipping deposit, the estimated additional shipping payment is USD [balance].

These shipping costs are approximate. We will confirm the exact charges once the parts are packed and the actual package weights and dimensions are measured. The final amount may be higher or lower than this estimate.

We will begin preparing the parts only after you confirm that you agree to pay the additional shipping charges. If you do not agree to proceed, we can issue a full refund of your initial payment.

Please note that, once you confirm your agreement and we begin preparing the parts, your initial payment of USD [initial payment] will be non-refundable if you subsequently do not pay the final shipping charges.

Please review these details carefully and reply to confirm whether you agree to proceed.

Best regards,
KOEM PARTS
```

환율 문장은 사용자 요청 시 포함한다. 환불·환불불가 두 문장은 위 적용 범위에 맞는지 확인한다. 서명은 해당 사용자가 검토한 최종 서명을 우선한다. 영문과 한글 뜻을 사용자에게 제시하고 명시 승인 후 Aside 메일에서 발송하며, 기존 전문 스킬의 사전 검토·중복 방지·보낸메일 검증을 따른다.

## 이번 발송 사례의 계산 검산

이 값은 현재 모든 주문에 쓰는 요금이 아닌 2026-12-03 사례다. 하단218,800원÷1,280=170.94달러, 상단484,300원÷1,280=378.36달러, 합계549.30달러, 기납 예약금50달러 차감 후 추가예상499.30달러. 최초 결제201.98달러에는 제품값151.98달러와 예약금50달러가 포함되어 있었다. 두 박스는 가정치이며 실제 포장 후 금액을 확정한다.

개인 수신자·주소·주문 내역·Gmail 링크 등 개별 발송 증거는 프로젝트의 바이어별 비공개 기록에 저장한다. 공유용 스킬에는 개인정보·인증값을 복사하지 않는다.
