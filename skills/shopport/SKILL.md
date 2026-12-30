---
name: shopport
description: |
  Legacy /shopport alias for Sppurt CLI help and skill discovery. /sppt remains canonical.
  Use when asked about "shopport", "Sppurt help", or available skills.
---

# Sppurt (legacy /shopport alias)

> `/sppt` 스킬과 동일합니다. Sppurt CLI 도움말 + 스킬 목록을 보려면 아래를 실행하세요.

먼저 CLI 도움말을 확인합니다:

```bash
sppt --help
```

## 에이전트 인증

브라우저를 열 수 없는 에이전트는 발급받은 원문 토큰을 표준 입력으로 등록한다.

```bash
printf %s "$SHOPPORT_AGENT_TOKEN" | sppt auth token set --stdin
sppt auth whoami
```

`sppt auth token remove`는 이 기기의 등록값만 지우며 서버 토큰을 폐기하지 않는다.

## 사용 가능한 스킬

| 스킬 | 설명 |
|---|---|
| `/sppt` | Sppurt 전체 도움말 + 스킬 목록 |
| `/sppt-daily-report` | 매일 아침 매출/주문 브리핑 |
| `/sppt-order-collect` | 멀티채널 주문 한번에 모아보기 |
| `/sppt-order-fulfill` | 주문 확인 → 소싱 발주 → 송장 등록 |
| `/sppt-source-to-register` | 소싱 검색 → 마진 계산 → 판매 채널 등록 |
| `/sppt-waterfall-source` | 3개 소싱채널 워터폴 가격 비교 |
| `/sppt-product-sync` | 소싱→판매 배치 상품 동기화 |
| `/sppt-product-parse` | 상품명 → SKU/카테고리/제품라인 해체 |
| `/sppt-inventory-sync` | 멀티채널 재고 분배 + 동기화 |
| `/sppt-price-monitor` | 소싱가 변동 감지 → 마진 체크 → 판매가 조정 |
| `/sppt-weekly-analysis` | 전주 대비 매출 변화 원인 분석 + 채널 수수료 최적화 |
| `/sppt-settlement-report` | 정산 현황 조회 + 수익 요약 |
| `/sppt-settlement-deposit` | 통장 입금 CSV 임포트 → 정산 대사 |
| `/sppt-policy-ask` | PG사·판매채널 수수료·정산 정책 Q&A |
| `/sppt-cost-calc` | 원가/마진/수수료 계산 |
| `/sppt-cost-register` | SKU 원가 등록·관리 |
| `/sppt-trend-research` | 트렌드 키워드 리서치 |
| `/sppt-dashboard` | 운영 대시보드 띄우기 |
| `/sppt-status-check` | 전채널 연결 + 건강 체크 |
| `/sppt-update` | CLI 버전 업데이트 + 릴리즈 노트 확인 |

## Quick Start

```bash
sppt init              # 채널 온보딩
sppt status            # 연결 상태 확인
sppt context           # AI용 스토어 브리핑
sppt order list cafe24 # 주문 조회
sppt order exclude <id> --reason "테스트"  # 매출 집계에서 제외
sppt order exclude --ids id1,id2 --inventory-deduction  # 집계 제외 + 재고 차감 유지
sppt order excluded    # 제외된 주문 목록
sppt report --by category --explain  # 수량 기여 분해
sppt analytics cafe24 visitors --period 7d # 카페24 방문자수 조회
sppt analytics cafe24 visitpaths --type domains --period 7d # 카페24 유입경로 조회
sppt product mapping unmapped        # durable 미매핑 검토 큐 조회
sppt crm cafe24 groups                # cafe24 회원등급 조회
sppt crm cafe24 customers --limit 30  # cafe24 회원목록 조회
sppt coupon list cafe24 --name "재구매" # 카페24 쿠폰 목록 + 다운로드 URL
sppt coupon issues cafe24 <coupon_no> # 쿠폰 발급내역 조회
sppt coupon revoke cafe24 <member_id> <coupon_no> --confirm # 회원 쿠폰 회수
sppt coupon link cafe24 <coupon_no> --domain birthtii.com # 쿠폰 다운로드 URL 조립
sppt settlement deposit <file.csv>   # 은행 입금 내역 CSV 임포트 (KB·신한·우리·하나)
sppt settlement deposit delete --date YYYY-MM-DD --provider <입금처>  # 입금 내역 삭제
```

## 금융 거래 및 홈택스

활성 워크스페이스 구성원의 full 토큰으로 실행한다. 조회 명령은 저장된 자료를 읽는다. 기간은 한국 날짜 양 끝을 포함하며 기본 최근 30일이다. 공통으로 `--from YYYY-MM-DD --to YYYY-MM-DD`, `--search 검색어`, `--page N --limit N` 또는 `--all`, `--json`을 지원한다.

- `sppt finance list [--kind deposit|withdrawal|approval|cancel] [--instrument ID]` — 계좌·카드 거래. JSON 금액 단위는 KRW 원, USD 센트.
- `sppt finance exports [--currency USD]` — 수출실적
- `sppt finance invoices [--direction sales|purchases] [--purpose 영수|청구]` — 전자세금계산서
- `sppt finance sync bank|exports|invoices --from YYYY-MM-DD --to YYYY-MM-DD --dry-run [--json]` — 범위와 예상 요청 수·토큰 확인. 실제 수집 요청에만 `--dry-run`을 빼고 실행한다. 공급사 토큰이 사용될 수 있다. bank는 등록 계좌와 카드 전체, exports는 지정일을 포함한 월 전체, invoices는 매출·매입 모두 수집한다.
- `sppt finance sync --id 작업ID [--json]` — 기존 작업 확인. 진행 중에는 5초마다 최대 5분간 확인한다. 결과가 불확실하면 새로 제출하지 않는다.

## 쿠폰

```bash
sppt coupon list cafe24 [--name <검색어>] [--json]
sppt coupon get cafe24 <coupon_no> [--json]
sppt coupon issues cafe24 <coupon_no> [--member <member_id>] [--order-status <status>] [--json]
sppt coupon revoke cafe24 <member_id> <coupon_no> [--confirm]
sppt coupon link cafe24 <coupon_no[,coupon_no...]> [--domain <domain>] [--copy]
sppt coupon create <channel> --name <name> --type <type> --value <N>
sppt coupon issue <channel> <couponId> --members <id1,id2,...>
sppt coupon support
```

## CRM

```bash
sppt crm cafe24 groups [--json]
sppt crm cafe24 customers [--limit N] [--group-no <no>] [--json]
sppt crm cafe24 customer <member_id> [--json]
sppt crm cafe24 group assign <member_id> --group-no <no> [--fixed] [--dry-run]
sppt crm balance
sppt crm sms send --content "본문" --to <phone>
```

## 분석/리포트

```bash
sppt analytics cafe24 visitors [--period 7d] [--device total] [--format day] [--json]
sppt analytics cafe24 visitpaths [--type domains|ads|keywords] [--period 7d] [--json]
```

판매 채널: cafe24, coupang, smartstore, shopify, toss-shopping, 29cm, musinsa
소싱 채널: domemae, domeggook, specialoffer, cjdropshipping, 1688
물류 채널: dada-erp, ezadmin, onewms, sabangnet, boxhero, ecount-erp, douzone-wehago, playauto, argo, poomgo

### 광고·프로모션 운영

`sppt ads meta --help`로 계정·성과·손익·규칙·판단·승인·실행·감사 기록을 조회/조정한다.
전체 기록은 `--all --json`, 특정 계정은 `--account <id>`를 사용한다. 기록 날짜는 UTC다.
규칙 변경은 조회 revision으로 저장→미리보기→게시→버전 적용 순서이며 자동 승인과 별개다.
승인·실행에는 검토한 `--plan-hash`를 명시한다. 관리자/실행 scope/서버 grant/한도를
우회하지 않으며 timeout 후에는 실행 기록 조회와 reconcile을 사용하고 실행을 재전송하지 않는다.
수동 Meta sync는 수집·판단만 수행하며 광고 변경 실행은 별도 명령이다.
`sppt promotions --help`는 행사 조회·생성·수정·미리보기·게시·취소·보관·투영작업 조회를 제공한다.
변경은 멱등키, 수정은 revision, 게시는 previewToken을 사용한다. `sppt ads competitors --help`는
경쟁사 광고/추적 설정이다. 최소권한 scope는 `ads:read/write/execute`, `promotions:read/write`다.
