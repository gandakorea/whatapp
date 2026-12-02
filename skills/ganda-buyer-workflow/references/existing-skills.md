# 기존 전문 스킬과 우선순위

이 통합 스킬은 기존 전문 스킬을 삭제하거나 모든 과거 지시를 현재 작업으로 재실행하지 않는다. 최신 사용자 지시 → 적용 프로젝트 AGENTS.md → 관련 전문 스킬과 이 통합 문서 순으로 현재 범위를 판단한다. 날짜가 붙은 상충 지시는 최신이 우선이다.

기본 스킬 루트는 `~/.codex/skills/`이며, 다음은 그 루트 기준 상대 위치다. 다른 맥에서는 실제 루트로 해석한다.

| 업무 | 전문 SKILL.md |
|---|---|
| 바이어 공통 맥락·가격·승인 | `buyer-reply-assistant/SKILL.md` |
| eBay 실제 대화·Developer API 답장 | `ebay-buyer-reply-assistant/SKILL.md` |
| 모든 이메일 초안·서명·승인 | `email-preview-before-send/SKILL.md` |
| VIN·도면·대체품번 | `vinalfa-buyer-parts-lookup/SKILL.md` (이름과 달리 현재 사이트는7zap) |
| 품번 병기 | `parts-number-dual-format/SKILL.md` |
| 메일 순차 검토 | `aside-mail-review/SKILL.md` |
| Apple 메모 | `aside-icloud-notes/SKILL.md` |
| Keep 기록 | `google-keep-buyer-records/SKILL.md` |
| Shopify 주문·배송 | `shopify-post-tracking/SKILL.md` |
| 과거 발송 중량·박스 | `ebay-parts-shipping-history/SKILL.md` |
| 실납부 운임 | `shipping-payable-total/SKILL.md` |
| 계약 FedEx 요율 | `ganda-fedex-rates/SKILL.md` |
| 합의가격 Shopify 상품 | `shopify-buyer-agreed-price-listing/SKILL.md` |

## 별도 요청이 있을 때만 적용하는 기존 업무

| 업무 | 스킬 |
|---|---|
| 사진 제작·실물 표기·워터마크 | `ebay-product-photos` |
| 당일 품목별 미국·호주 완료 추적 | `ebay-batch-completion` |
| Item specifics·품번 표기 | `ebay-item-specifics-completion` |
| 스토어 분류 | `ebay-store-category-selection` |
| 광고 정책 | `ebay-new-listing-ad-five` (이름의5%보다 최신 AGENTS13% 유지 지시 우선) |
| Shopify 일반 이관 | `shopify-ebay-product-import` |
| 우체국 접수 도우미 | `ebaypost-shipping` |
| FedEx 송장 | `fedex-commercial-invoice` |
| 유니패스 수출신고 | `ganda-unipass-export` |
| 후보 추출 | `cns-daily-shortlist` |

사진·상품 등록은 바이어 답장/부품 조사와 별도 작업이다. 스킬 저장만으로 재개하지 않는다. 관련 작업을 실제 요청받았을 때 AGENTS.md의 다음 최신 기준을 확인한다:

- 사진 대상은 지정108개 미등록후보 엑셀, 새 완성본 폴더 `~/Desktop/이베이_미등록제품_사진_20261201/`. 원본·중간본과 완성본 분리, 실제 라벨·제품 픽셀 보존, 가짜 라벨 생성 금지. 지정 목록은 사진 작업 전 서울·경기 서로 다른 보유 대리점 합계10곳 이상 확인이 선행하며 보류목록을 기록한다.
- 웹 사진 원본 탐색은 Aside. eBay 사진 탐색은 비로그인. 실제 사진이 있는 만큼 전장 작업, 박스 사진 메인 우선. 사진 등록 요청에서 육안 검수는 사용자가 담당하며 에이전트가 안 한 검수를 완료로 쓰지 않는다.
- 요청 대상 등록은 Developer API로 미국 → 호주 → 결과기록 → 다음 품목. 신규등록 요청에서 기존 동일품이 있어도 최신 사용자 지시에 따라 처리하되 같은 요청의 재실행 중복은 방지한다.
- 미국 normal=Hope `173907327016`, fast=fedex `236312073016`; 실행 때 실제 정책을 재확인한다. 호주 정책은 별도. 미국 신규 광고는 최신 지시에 따라 기존13% 자동 캠페인 유지, 과거5% 이동 규칙을 자동 실행하지 않는다.
- 세부 등록·사진 작업 규칙은 이 표만으로 실행하지 말고 최신 AGENTS.md와 전문 스킬을 읽는다. 기존 인증·대상·실행 결과를 대조하고 무관한 게시물·사진·광고를 변경하지 않는다.
