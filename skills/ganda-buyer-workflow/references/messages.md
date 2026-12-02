# 답장 작성과 발송

관련 전문 스킬: `buyer-reply-assistant`, `ebay-buyer-reply-assistant`, `email-preview-before-send`.

## 초안 작성

- 현재 바이어·해당 메시지의 질문에만 답한다. 사용자가 제외한 VIN 요청, 내부 주문번호, 배송비 입금 조건, 추가 센서 문의 등을 다시 넣지 않는다.
- 확인 사실과 바이어 주장·판매자 설명·추정을 구분한다. 이미 기록·조회로 알 수 있는 내용을 바이어나 사용자에게 반복 질문하지 않는다.
- 최종 외국어 원문과 자연스러운 한글 뜻을 함께 보여준다. 이메일은 발신 계정·실제 수신자·제목·최종 서명·첨부도 제시한다. 작성 요청은 발송 승인이 아니다.
- 고객은 실제 이름으로 부른다. 고객용 제목·본문에 `#1005` 같은 내부 주문번호를 넣지 않는다. 이름을 모르면 `Hello,`로 쓴다. 내부 MD/메모에는 주문번호를 유지한다.
- KOEM PARTS 바이어 기본 서명은 `Best regards,` 다음 `KOEM PARTS`. `autoparts7425@gmail.com` 이메일에는 `https://koemparts.com`도 포함한다. 특정 초안의 사용자 지정 서명을 우선한다.
- 부품번호 공개를 원치 않는 개별 지시가 없으면 공식 하이픈/붙여쓰기를 병기한다. 원가·환율·목표이익·수수료는 내부용이며 바이어 본문에 넣지 않는다. 불필요한 설명·근거 없는 납기·도착 보장을 덧붙이지 않는다.

## 견적 기본 문안

실제 요청한 품목·수량·가격으로 채운다. 배송 포함이면 포함 국가·서비스를 명시하고 나중에 배송비를 또 청구하는 문구를 넣지 않는다.

```text
Hello [Name],

The total price for the following genuine Hyundai/Kia Mobis parts is USD [amount], [excluding shipping / including EMS shipping to [country]]:
[Exact requested parts and quantities]

Please review the quotation and let us know if you would like to proceed.

Best regards,
KOEM PARTS
```

배송비 별도 합의인 경우에만: 제품을 구입·포장한 뒤 실제 중량과 부피중량으로 배송비를 계산해 안내하고, PayPal 배송비 입금 확인 후 즉시 발송한다. 이미 배송비를 받은 주문은 중복 청구하지 않는다. “배송비에서는 이윤을 남기지 않습니다”는 넣지 않는다.

## 출고·통관·구매 불가

- 발송 안내는 실제 주문처리·운송장·발송일을 대조한다. 사진·우체국 접수일과 사용자 설명의 날짜가 다르면 정정 근거를 확인한다. 조회 화면이 EMS 사이트라는 이유만으로 다른 우편 서비스를 EMS라고 쓰지 않는다.
- 영업일 준비기간·운송기간은 해당 주문에서 합의한 최신값만 사용한다. 과거 이스라엘 FedEx 3–7일, 준비2–4영업일 같은 사례를 모든 나라·주문의 고정 약속으로 복사하지 않는다.
- 통관 지연과 분실 확정은 다르다. 우체국·세관에서 실제 받은 정보만 전달하고 새 소식을 얻으면 연락한다는 문구는 해당 안내 범위에서 쓴다. 재발송·보상·환불을 임의 약속하지 않는다.
- 국내 구입처를 확보하지 못한 경우 “현재 한국에서 해당 제품을 구할 수 없습니다” 범위로 작성한다. 검색 실패를 전국 재고 없음·단종으로 바꾸지 않는다.
- 카탈로그 제공 불가·실제 구매할 부품만 문의 가능하다는 답장은 해당 요청 상황에서만 사용한다.

## 색상·오배송·반품 문의 문안

품번 호환이 확인되어도 색상 불만을 부정하지 않는다. 받은 부품과 기존 몰딩을 같은 조명에서 나란히 찍은 사진, 포장 품번 라벨, 뒷면 각인을 요청한다. 이미 첨부된 자료는 먼저 읽고 없는 사진만 요청한다. 보지 않은 보호필름·오배송·불량을 원인으로 단정하지 않는다. 사용자의 정책 결정 없이 환불 거부·전액 환불 승인·반품 배송비 부담을 확정하지 않는다.

```text
Hello,

Thank you for letting us know. We understand your concern about the color difference.

To help us check this, could you please send us a photo of the received part beside your original trim under the same lighting, a photo of the part-number label on the packaging, and a photo of any part number marked on the back of the received part?

We will review the photos and get back to you regarding your return request.

Best regards,
KOEM PARTS
```

## 승인과 검증

- 최종 초안을 보여준 뒤 사용자가 “보내”라고 하면 해당 상대·본문·첨부에 한해 발송한다. 직전 초안의 명확한 수정+발송 지시는 적용하고 같은 승인을 반복 요청하지 않는다. 사용자 “잠시만/대기”는 미발송 작업을 멈춘다.
- “두 군데 다 보내”는 확인된 동일 상대의 이메일·WhatsApp에 한한다. 첨부별 수취인·주소·운송장을 대조하고 다른 바이어 사진을 붙이지 않는다.
- 실제 발송 결과·수신자·본문·첨부·시각을 보낸메일/대화에서 검증한다. 접수 응답만 있거나 결과가 불분명하면 재발송 전에 이력을 확인한다. 읽음 확인이 없으면 읽었다고 쓰지 않는다.
- **2026-12-01 한정 사전 승인:** 국내 모비스 가격·보유점과 확인된 모든 대체 이력 번호를 정상 조회한 뒤 국내 공급처/사용 가능한 대체품을 확보하지 못한 부품 문의 **이메일**은, 실제 수신자와 기존 발송을 확인하고 통상적인 sourcing-unavailable 답장을 작성·발송한 후 다음 메일로 진행할 수 있다. 단순 오류/세션 만료는 해당하지 않는다. 새 견적·환불·구매·공급자 연락·WhatsApp으로 확대하지 않는다. 현재 사용자 지시가 더 좁으면 현재 지시를 따른다.
