# 파동 (Padong)

**서울에서 내 생활에 맞는 동네를 찾고, 이웃과 함께 동네 가게에서 주문하는 서비스**

매일 명동으로 출근한다면 어느 동네에 사는 게 편할까요? 파동은 서울시 생활이동 데이터와 생활 습관 설문을 활용하는 AI 기반 동네 추천 서비스입니다. 출퇴근 시간, 주거비, 안전 등급을 비교한 뒤 동네 소식을 읽고, 가까운 가게의 소분 모임에 참여할 수 있습니다.

**Team WAVE** · 2026년 서울시 빅데이터 활용 경진대회 · 서비스 개발 부문

**저장소**　[웹 프론트엔드](https://github.com/2026-Padong/padong_web) · [백엔드](https://github.com/2026-Padong/padong_server) · [AI 추천](https://github.com/2026-Padong/padong_AI)

[공동구매 참여](#동네-공동구매) · [사장님 운영](#사장님-모임-관리) · [취향 추천](#맞춤-동네-찾기) · [직장 추천](#출퇴근-동네-찾기) · [실시간 정보](#실시간-이-동네) · [동네 뉴스](#동네-뉴스) · [마이페이지](#마이페이지) · [기술 구성](#기술-구성)

![파동 홈에서 직장과 취향으로 동네를 찾고 용산구 날씨와 소분 모임을 확인하는 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/intro.png)

> **화면 안내** · 파동 웹을 로컬에서 실행해 캡처했습니다. 가게와 주문, 추천 순위, 지역 수치와 뉴스는 시연용 예시이며 실제 결제는 발생하지 않았습니다. 추천과 가게 화면은 목록과 상세 패널을 중심으로 담았습니다.

## 동네 공동구매

파동에서는 공동구매를 **소분 모임**이라고 부릅니다. 가게가 모집할 메뉴와 인원을 정하면, 이웃들은 한 모임 안에서 **각자 원하는 메뉴만 선택하고 자기 몫만 결제**합니다. 사장님은 참여자별 주문을 한 화면에서 보고 함께 준비합니다.

### 1. 동네에서 모임 찾기

홈의 **소분 모임**에서 가게를 검색하거나 **우리 동네 가게**에서 행정동을 선택합니다. `모집중`, `카페, 디저트`, `찜` 필터를 조합해 목록을 좁힐 수 있습니다. 가게 카드는 현재 인원과 정원, 모집 상태를 보여줍니다.

예시에서는 후암동 가게 네 곳 중 **후암 오븐**을 선택했습니다. 정원 5명 중 4명이 참여해 한 자리가 남았습니다. 마감은 오후 2시이고, 한 사람당 8,000원 이상 주문해야 합니다.

![후암동 가게 네 곳과 후암 오븐의 메뉴, 현재 인원 4명과 정원 5명, 마감 시각과 참여 버튼](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-stores.png)

<details>
<summary><strong>가게 네 곳의 사진과 영업 정보 보기</strong></summary>

**가게 정보** 탭에서는 사진과 함께 영업 요일, 시간, 주소, 전화번호와 가게 소개를 확인합니다. 같은 동네에서도 모집 중인 가게와 이미 모집을 마친 가게를 구분할 수 있습니다.

| 후암 오븐 | 온기 순두부 |
| :---: | :---: |
| ![후암 오븐의 빵 진열대와 영업 정보](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-info.png) | ![온기 순두부의 나물밥과 순두부 한 상](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-tofu.png) |
| **소담 한상** | **용산 낙지집** |
| ![소담 한상의 불고기와 제철 반찬](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-bulgogi.png) | ![용산 낙지집의 낙지볶음과 모집 마감 상태](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-octopus.png) |

</details>

### 2. 메뉴를 담고 참여 조건 확인하기

메뉴 옆의 `−`와 `+` 버튼으로 수량을 바꾸면 합계와 참여 버튼이 함께 바뀝니다. 품절된 크림빵은 선택할 수 없습니다. 모집이 끝났거나 정원이 찬 경우에도 새로 참여할 수 없습니다.

| 소금빵 2개 · 6,000원 | 치즈 식빵 1개 추가 · 11,500원 |
| :---: | :---: |
| ![최소 주문 금액 8,000원에 미달해 참여할 수 없는 상태](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-limited.png) | ![치즈 식빵을 추가해 참여하기가 활성화된 상태](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-eligible.png) |
| 최소 금액까지 2,000원이 부족합니다. | **참여하기**를 눌러 결제로 이동합니다. |

### 3. 내 주문만 결제하기

로그인 후 **참여하기**를 누르면 메뉴별 수량과 금액, 픽업 장소, 영업시간, 전화번호를 확인할 수 있습니다. 결제 수단은 카드와 계좌이체 중에서 선택합니다.

| 주문 확인과 결제 | 주문 접수 |
| :---: | :---: |
| ![소금빵 두 개와 치즈 식빵 한 개를 카드로 결제하는 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-checkout.png) | ![주문 접수 후 메뉴와 픽업 장소 및 총 결제 금액을 확인하는 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-confirm.png) |

**결제와 모임 승인은 별개입니다.** 결제 후에는 내 주문이 접수됩니다. 이 예시에서는 마지막 한 명이 결제하면서 정원이 채워지고, 모임은 사장님의 승인을 기다립니다. [사장님 화면에서 같은 주문 보기](#사장님-모임-관리)

### 4. 주문 상태를 보고 픽업하기

**마이페이지 → 주문 내역**에서 가게 이름으로 주문을 찾습니다. **픽업 가능**으로 바뀌면 주문 상세에서 장소와 영업시간을 확인하고 가게를 방문합니다. 주문번호, 결제 시각, 결제 수단과 메뉴별 금액도 이곳에서 다시 볼 수 있습니다.

| 내 주문 내역 | 픽업 가능한 주문 상세 |
| :---: | :---: |
| ![가게별 주문 내역에서 픽업 가능과 완료 상태를 구분하는 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-orders.png) | ![후암 오븐에서 받을 메뉴와 픽업 주소, 영업시간, 주문번호](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/group-pickup.png) |

<details>
<summary><strong>주문 상세의 상태별 안내 보기</strong> · 모집 중부터 픽업 완료와 거절까지</summary>

| ① 모집 중 | ② 승인 대기 |
| :---: | :---: |
| ![함께 주문할 사람을 모집하는 중](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/status-pending.png) | ![사장님의 모임 승인을 기다리는 중](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/status-waiting.png) |
| **③ 준비 중** | **④ 픽업 가능** |
| ![가게가 메뉴를 준비하는 중](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/status-preparing.png) | ![가게에 방문해 주문을 받을 수 있는 상태](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/status-ready.png) |
| **⑤ 완료** | **사장님이 거절한 경우** |
| ![픽업이 완료된 상태](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/status-after.png) | ![사장님이 모임을 거절한 상태](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/status-rejected.png) |

결제에 실패하거나 결제가 취소되면 주문 내역에 각각 **결제 실패**, **취소됨**으로 표시됩니다.

</details>

## 사장님 모임 관리

### 1. 가게와 메뉴 준비하기

사장님 계정으로 승인을 받으면 **매장 관리**에서 가게 정보와 판매 메뉴를 관리할 수 있습니다. 진행 중인 모임이 있으면 마감 시간과 참여 인원을 확인하고 **상세 보기**로 참여자별 주문을 엽니다.

![후암 오븐의 메뉴와 현재 4명이 참여한 모임, 모임 생성 및 매장 관리 메뉴](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-dashboard.png)

<details>
<summary><strong>사장님 전환, 가게 정보와 메뉴 관리 화면 보기</strong></summary>

일반 회원은 **마이페이지 → 사장님으로 전환 신청**에서 사업자등록증을 제출합니다. 승인 후 처음 매장 관리에 들어가면 **가게 등록**으로 시작합니다.

| 사장님 전환 신청 | 가게 정보 |
| :---: | :---: |
| ![사업자등록증 업로드와 영업 행정동 선택](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-application.png) | ![후암 오븐의 썸네일, 상세 사진과 가게 정보](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/shop-settings.png) |

가게 정보에서 대표 사진과 상세 사진, 주소, 연락처, 영업 요일과 시간을 관리합니다. **메뉴 관리**에서는 메뉴를 등록·수정·삭제하고, 재고가 떨어지면 품절로 바꿉니다. 재판매할 때는 **품절 해제**를 누릅니다.

![메뉴별 이름과 가격, 품절과 품절 해제, 수정 및 삭제 버튼](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-menus.png)

</details>

### 2. 모집 조건 설정하기

**매장 관리 → 모임 생성**에서 주문받을 메뉴를 하나 이상 고르고 마감 시간, 인당 최소 주문 금액, 모집 인원을 입력합니다. 모임을 만들면 바로 모집을 시작합니다. 입력한 마감 시각이 이미 지났으면 다음 날 같은 시각으로 설정됩니다.

![오후 2시 마감, 인당 8천 원, 정원 5명으로 품절 메뉴를 제외한 네 가지 빵을 선택한 모임 생성 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-create.png)

### 3. 참여자별 주문 확인과 접수

모집 중에는 참여 내역을 살펴보고 필요하면 **모임 취소**를 선택할 수 있습니다. 모임 상태가 **대기중**으로 바뀌면 각 참여자의 결제 상태, 메뉴, 수량과 합계를 보고 **접수** 또는 **거절**을 선택합니다.

아래 다섯 번째 참여자 **윤슬**의 주문은 앞에서 담은 소금빵 2개와 치즈 식빵 1개입니다. 이 주문의 결제액은 **11,500원**, 다섯 명의 주문 총액은 **47,500원**입니다.

![5명 모두 결제한 모임에서 참여자마다 다른 메뉴와 금액을 확인하고 사장님이 접수 또는 거절을 선택하는 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-approve.png)

### 4. 픽업 처리와 지난 모임 조회

| 접수 후 음식을 준비할 때 | 음식을 건넨 뒤 |
| :---: | :---: |
| ![접수됨 상태에서 픽업 준비 완료를 선택하는 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-prep-action.png) | ![픽업 준비 완료 상태에서 픽업 완료를 선택하는 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-ready-action.png) |
| 준비가 끝나면 **픽업 준비 완료**를 누릅니다. | 수령을 확인하고 **픽업 완료**로 모임을 마칩니다. |

**모임 내역**에서 시작일과 종료일을 지정해 완료·거절된 모임을 찾습니다. 모임 하나를 열면 모집·마감·완료 시각, 참여 인원, 총액과 참여자별 주문을 다시 확인할 수 있습니다.

![기간별 모임 내역과 후암 오븐의 5인 모임 총액 47,500원](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-history.png)

<details>
<summary><strong>모집 중과 픽업 완료 후의 참여자 명단 비교</strong></summary>

| 모집 중 · 4명 | 픽업 완료 · 5명 |
| :---: | :---: |
| ![모집 중인 모임의 참여자 4명과 취소 버튼](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-recruit.png) | ![완료 일시와 최종 참여자 5명의 결제 내역 및 총액](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/owner-complete.png) |

</details>

## 맞춤 동네 찾기

주말에 집에서 쉬는 편인지, 혼잡한 지하철을 피하는지, 어떤 분위기의 동네를 선호하는지 등 **생활 습관 10문항**에 답합니다. 두 선택지 사이에서 내 성향에 가까운 지점을 1~5점으로 표시합니다.

![주말을 보내는 방식과 연락 습관을 묻는 5점 척도 설문](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/finder-survey.png)

모든 문항에 답하면 생활 유형과 추천 동네를 보여줍니다. 아래 예시의 **골목 탐험가형**은 혼자 골목을 누비며 새로운 장소를 발견하는 일을 즐기는 유형입니다. 첫 번째 추천인 연남동을 열면 월세와 안전 등급, 인구밀도, 동네 사진을 볼 수 있습니다. 생활 패턴이 바뀌었다면 **다시 설문하기**를 눌러 답을 바꿀 수 있습니다.

![골목 탐험가형의 추천 동네 목록과 연남동의 안전지수, 주택 유형별 임대료 및 동네 사진](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/finder-preference.png)

## 출퇴근 동네 찾기

직장이 있는 행정동을 검색하고 자동완성 목록에서 선택합니다. 서울시 생활이동 데이터를 바탕으로 해당 지역으로 출근하는 사람들이 어디에서 이동하는지 살펴보고, 거주 후보지를 추천하는 방식입니다.

| 단일 직장 · 명동 | 다중 직장 · 명동과 여의동 |
| :---: | :---: |
| ![명동을 직장으로 선택한 경우 후암동의 예상 이동 시간과 주거비를 확인하는 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/finder-job.png) | ![명동과 여의동을 함께 선택한 경우 합정동이 첫 후보로 표시된 화면](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/finder-job-multi.png) |
| 한 곳으로 출근할 때의 후보를 찾습니다. | 직장 **2~5곳**을 함께 고려할 수 있습니다. |

후보를 선택하면 목록 옆에 상세 정보가 열립니다. 예시에서 명동으로 출근할 때 후암동의 예상 소요 시간은 대중교통 16분, 자가용 12분, 도보 38분입니다.

- **이동** · 통근 시간과 이동 인구를 비교하고, 교통수단별 예상 시간을 확인합니다.
- **안전과 인구** · 생활·교통·화재·범죄 등급과 인구밀도, 총인구를 봅니다.
- **주거비** · 단독·다가구, 연립·다세대, 아파트, 오피스텔의 보증금과 월세, 전세가, 매매가를 확인합니다.
- **위치** · 카카오 지도를 연결하면 추천 행정동의 경계를 지도에서 확인할 수 있습니다.

## 실시간 이 동네

홈의 서울 지도에서 자치구를 선택하면 날씨, 기온과 체감온도, 미세먼지, 강수확률이 바뀝니다. 아래 예시는 **용산구**를 선택한 화면입니다.

지역 정보에서 **측정 시각**과 장소별 **혼잡도**를 함께 확인합니다. 방문할 곳을 정할 때 유동인구, 주 연령층, 성비, 도로 소통 상태와 인근 지하철역·버스 정류장·따릉이 대여소를 비교할 수 있습니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/realtime.png" alt="같은 시각 용산구 해방촌, 후암동 거리, 이태원 관광특구의 인구와 혼잡도, 교통 상황 비교" width="650">
</p>

## 동네 뉴스

마이페이지에 설정한 동네의 소식을 사진, 제목과 요약으로 읽습니다. 다른 동네가 궁금하면 오른쪽에서 자치구와 행정동을 선택합니다. 기사 카드를 누르면 원문이 새 탭에서 열립니다.

![후암동을 선택한 동네 뉴스 화면에서 사진과 제목 및 요약을 확인하는 모습](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/news.png)

## 마이페이지

카카오로 로그인하면 관심 있는 동네와 가게를 하트로 저장할 수 있습니다. **좋아요 동네**에서는 이사 후보를 다시 비교하고 **좋아요 가게**에서는 다음 소분 모임의 모집 상태를 확인합니다.

| 좋아요 동네 | 좋아요 가게 |
| :---: | :---: |
| ![저장한 연남동, 합정동, 문래동의 주요 지표](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/liked-dongs.png) | ![저장한 가게의 모집 상태와 참여 인원](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/likes.png) |

<details>
<summary><strong>계정 및 동네 설정 보기</strong></summary>

프로필과 거주 동네를 수정하고 주문 내역을 확인합니다. 일반 회원은 사장님 전환을 신청할 수 있고, 승인된 사장님은 매장 관리로 이동합니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/profile.png" alt="현재 설정한 동네와 주문 내역, 좋아요, 정보 수정, 동네 설정 및 사장님 전환 신청 메뉴" width="480">
</p>

</details>

## 기술 구성

### 웹 프론트엔드

| 영역 | 사용 기술과 역할 |
| --- | --- |
| 화면과 라우팅 | React 19, TypeScript, Vite 8, React Router 7 |
| 스타일 | Tailwind CSS 4, Pretendard, SVG 컴포넌트 |
| 데이터 조회 | TanStack Query 5로 추천 결과·주문 상태 캐시 관리, Fetch API로 서버 통신 |
| 지도와 로그인 | Kakao Maps, 카카오 OAuth 2.0 |
| 결제 | PortOne 브라우저 SDK v2, 결제 준비와 확인 API |
| 개발 도구 | MSW, ESLint, Prettier |

### 추천 데이터와 시스템 구조

발표자료에서 제안한 추천 방식은 유사한 생활 패턴을 가진 사람들의 거주지와 동네별 교통·안전·상권 특성을 함께 고려합니다. LightGBM 모델로 사용자와 지역 간 적합도를 예측하는 설계입니다. 웹은 설문 답변을 API에 보내고, 서버에서 받은 생활 유형과 추천 순서를 표시합니다. 로그인한 사용자의 추천 카드 클릭, 상세 화면 체류 시간, 좋아요도 기록합니다.

<details>
<summary><strong>발표자료의 시스템 구성도와 주요 API 보기</strong></summary>

![Team WAVE 발표자료에 수록된 React, Spring Boot, FastAPI 및 AWS 구성도](https://raw.githubusercontent.com/2026-Padong/.github/main/profile/screenshots/architecture.jpg)

| 화면 | 주요 요청 |
| --- | --- |
| 취향 설문과 추천 | `GET /dongne/recommendations`, `GET /dongne/detail` |
| 직장 기준 추천 | `GET /mobility/arrival/{adminDongCode}`, `GET /mobility/arrival/multi` |
| 가게 목록과 상세 | `GET /stores`, `GET /stores/{id}` |
| 결제와 주문 조회 | `POST /payments/prepare`, `POST /payments/confirm`, `GET /orders/me`, `GET /orders/{orderId}` |
| 모임 생성과 참여자 | `POST /order-flows`, `GET /order-flows/{id}/participants` |
| 접수와 픽업 | `PUT /order-flows/approve`, `PUT /order-flows/ready`, `PUT /order-flows/pickup-complete` |
| 지역 정보와 뉴스 | `GET /realtime/districts/{guName}/summary`, `GET /realtime/districts/{guName}/hotplaces`, `GET /news/search` |

</details>

<details>
<summary><strong>웹 프론트엔드 로컬 실행 방법</strong></summary>

Node.js 22.12 이상과 npm을 준비하고 웹 저장소를 내려받아 실행합니다.

```sh
git clone https://github.com/2026-Padong/padong_web.git
cd padong_web
npm ci
cp -n .env.example .env.local
```

`.env.local`에서 사용할 서버와 외부 서비스 설정을 입력합니다. 로컬 Spring 서버를 연결하는 예시는 다음과 같습니다.

```dotenv
VITE_API_BASE_URL=http://localhost:8080
VITE_USE_MOCKS=false
```

| 환경 변수 | 용도 |
| --- | --- |
| `VITE_API_BASE_URL` | API 요청과 카카오 로그인에 사용할 백엔드 주소 |
| `VITE_USE_MOCKS` | 개발 중 일부 요청을 MSW로 처리하려면 `true`, 백엔드로 보내려면 `false` |
| `VITE_KAKAO_MAP_KEY` | 동네·가게 위치를 표시할 카카오 지도 JavaScript 키 |
| `VITE_PORTONE_STORE_ID`, `VITE_PORTONE_CHANNEL_KEY` | 두 값을 모두 설정하면 결제 과정에서 PortOne 위젯 호출 |

```sh
npm run dev
```

개발 서버의 기본 주소는 [http://localhost:5173](http://localhost:5173)입니다. `npm run build`는 타입 검사와 배포용 빌드를, `npm run preview`는 빌드 결과의 로컬 미리보기를 실행합니다.

> **개발 데이터 범위** · 기본 MSW는 가게·메뉴·주문·뉴스 등 일부 요청만 처리합니다. 로그인, 추천, 실시간 정보와 결제 준비·확인에는 별도 백엔드가 필요합니다. 위 캡처에 사용한 예시 응답은 기본 MSW 데이터와 다릅니다.

</details>
