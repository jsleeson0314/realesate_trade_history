# 인수인계: 아파트 실거래가 조회기 (ChatGPT용)

> 이 문서는 지금까지 Claude와 함께 만든 프로젝트를 **ChatGPT에서 이어서 작업**하기 위한 인수인계 자료입니다.
> ChatGPT에 이 파일과 `CODE_BUNDLE.md`(전체 코드) 또는 코드 압축 파일을 함께 올리고, 맨 아래 **"ChatGPT에 처음 붙여 넣을 말"**을 그대로 붙여 넣으면 됩니다.
>
> 기준 시점: 2026-12-20, GitHub `main` 브랜치 (마지막 병합: PR #4 전세가 조회)

---

## 1. 프로젝트 한 줄 요약

국토교통부 아파트 **매매·전월세 실거래가 API**(공공데이터포털)로 원하는 지역의 거래를 받아 SQLite에 저장하고,
**여러 아파트 단지를 골라 평형별로 동시에 비교**하는 Streamlit 웹 화면입니다. (호갱노노·네이버 부동산 비슷한 개인용 도구)

- 저장소: GitHub `jsleeson0314/realesate_trade_history` (비공개, 기본 브랜치 `main`)
- 내 PC 작업 폴더: `D:\AIworking\부동산실거래가조회기` (git 저장소가 아니라 파일 복사본. 실제로 실행하는 곳)
- 인터넷 버전: Streamlit Community Cloud에 `main` 브랜치 `app.py`로 올리는 방식 (순서는 `DEPLOY.md`)

## 2. 사용자(Patrick) 정보와 작업 방식 — 꼭 지켜 주세요

- **한국어**로 대화합니다. 개발자가 아니고 파이썬은 가끔 쓰는 정도입니다. 설명은 쉬운 말로, 명령어는 복사해서 바로 붙여 넣을 수 있게 주세요.
- 순수 파이썬 스택(Streamlit + pandas + plotly)을 유지합니다. React·별도 서버 같은 복잡한 구조로 바꾸지 않습니다.
- **PC 환경 (중요)**
  - Windows. 명령 프롬프트의 그냥 `python`은 MS Store 가짜 실행 파일입니다.
  - 기본 파이썬은 Anaconda 3.11.5: `D:\ananconda3\python.exe` (폴더 이름 오타 `ananconda3`가 실제 경로입니다).
  - **Anaconda 기본 환경에 절대 `pip install` 하지 않습니다.** (예전에 streamlit 설치가 numpy를 올려서 Anaconda의 pandas가 깨진 적이 있음)
  - 프로젝트 폴더 안의 전용 가상환경 `.venv`를 씁니다. `run.bat`이 처음 실행 때 만들어 줍니다.
  - `.venv`의 streamlit은 1.67입니다 → `use_container_width` 대신 **`width="stretch"`**를 씁니다.
  - `.bat` 파일은 **CP949 인코딩 + CRLF 줄바꿈**으로 저장해야 한글이 깨지지 않습니다.
- **작업 흐름**: 코드를 바꾸면 새 브랜치 → PR → Patrick이 **자기 PC에서 먼저 실행해 보고** "병합해 줘"라고 하면 `main`에 병합합니다.
  바뀐 파일은 PC 폴더(`D:\AIworking\부동산실거래가조회기`)에도 같은 위치로 복사해야 Patrick이 실행해 볼 수 있습니다.
- **인증키**: 공공데이터포털 **일반 인증키**. `.streamlit/secrets.toml`에만 넣고 GitHub에는 절대 올리지 않습니다(`.gitignore` 처리됨). 대화나 문서에 키 값을 적지 마세요.
- 새 지역 데이터를 미리 대량으로 받아 두지 말아 달라고 했습니다(파일 용량 때문). 필요한 지역만 화면에서 골라 받습니다.

## 3. 데이터 출처 (국토부 API)

| 구분 | 주소 | 비고 |
| --- | --- | --- |
| 매매 | `https://apis.data.go.kr/1613000/RTMSDataSvcAptTrade/getRTMSDataSvcAptTrade` | 승인됨 |
| 전월세 | `https://apis.data.go.kr/1613000/RTMSDataSvcAptRent/getRTMSDataSvcAptRent` | 2026-11-25 승인됨 |

- 요청 파라미터: `serviceKey`, `LAWD_CD`(시군구 5자리), `DEAL_YMD`(YYYYMM), `numOfRows`, `pageNo`. 응답은 XML.
- **호출 1번 = 시군구 1곳 × 1개월.** 개발계정 하루 한도는 보통 1만 번.
- 정상 응답 코드는 `000` 또는 `00`. 활용신청이 안 된 키는 `SERVICE_KEY_IS_NOT_REGISTERED`가 옵니다.
- 전월세 API는 가끔 연결이 끊겨서 재시도를 5번까지 합니다.
- 주요 필드: `aptNm`, `umdNm`, `jibun`, `excluUseAr`(전용㎡), `floor`, `dealYear/Month/Day`, `dealAmount`(만원, 쉼표 포함),
  `cdealType`(`O`면 해제된 거래), 전월세는 `deposit`, `monthlyRent`(0이면 전세), `contractType`(신규/갱신), `preDeposit` 등.

## 4. 파일 구성

| 파일 | 역할 |
| --- | --- |
| `app.py` (약 720줄) | Streamlit 화면 전체. 비밀번호 화면, seed 복원, 사이드바(데이터 받기·최신화·채우기·지우기), 단지·평형 고르기, 비교 그룹, 탭 5개 |
| `analysis.py` | 단지 검색, 평형 묶기, 시리즈 만들기, 월별 추이, 평형별 요약, 전세가율 계산 |
| `molit_api.py` | API 호출(페이지 넘김·재시도)과 XML → dict 변환, 인증키 읽기 |
| `db.py` | SQLite(`data/trades.db`) 스키마, 월 단위 저장, 받은 달 기록, 데이터 지우기 + VACUUM |
| `fetch.py` | 명령어로 지역 데이터 받기 (`python fetch.py 안양시 --months 36 --rent`) |
| `groups.py` | 비교 그룹 저장·불러오기 (`data/groups.json`) |
| `regions.py` | 전국 시군구 260곳 이름 → 5자리 코드 (`REGIONS` 딕셔너리) |
| `run.bat` | Windows 실행기: `.venv` 생성 → 서버를 최소화 창으로 실행(:8501) → 브라우저 열기 |
| `seed/` | 인터넷 버전 첫 실행용 데이터 (`trades.db.gz` 약 3.6MB, `groups.json`) |
| `.streamlit/secrets.toml.example` | 인증키 파일 견본 (`MOLIT_API_KEY`, 선택 `APP_PASSWORD`) |
| `README.md` | 사용자용 설명서 (한국어) |
| `DEPLOY.md` | Streamlit Cloud에 올리는 순서 (한국어) |
| `.vscode/launch.json` | VS Code 실행 설정 |

`data/` 폴더(실제 DB와 그룹 파일)는 `.gitignore`라서 GitHub에 없고 Patrick의 PC에만 있습니다.

## 5. 데이터 구조

### SQLite 표 (`db.py`)
- `trades` (매매): `sgg_cd, umd_nm, jibun, apt_nm, apt_dong, build_year, area_m2, floor, deal_date(YYYY-MM-DD), price_manwon, dealing_type, cancel_type, cancel_day, deal_ym`
- `rents` (전월세): `sgg_cd, umd_nm, jibun, apt_nm, build_year, area_m2, floor, deal_date, deposit_manwon, monthly_rent_manwon, contract_term, contract_type, use_rr_right, pre_deposit_manwon, pre_monthly_rent_manwon, deal_ym`
- `fetched_months`, `fetched_rent_months`: `(sgg_cd, deal_ym)`별 받은 건수와 시각 → 이미 받은 달은 건너뜀
- 저장 방식: 한 지역·한 달치를 **통째로 지우고 새로 넣기**(같은 조건의 실제 중복 거래가 있을 수 있고, 해제 신고도 반영하려고).
- 최신화 규칙: 다시 받을 때 **최근 3개월은 항상 새로** 받습니다(신고 기한 30일 + 늦은 해제 신고).

### 계산 규칙 (`analysis.py`)
- **단지 구분 키** `complex_id = sgg_cd|umd_nm|jibun|apt_nm` (같은 이름 단지가 다른 동네에 있어서 지번까지 사용)
- **평형** `area_type = int(전용면적)` → 84.97㎡, 84.43㎡ 모두 "전용 84㎡ (25평)"
- **평당가는 전용면적 기준** (1평 = 3.3058㎡). 호갱노노 등 공급면적 기준보다 높게 나옵니다.
- 해제 거래(`cancel_type == "O"`)는 기본으로 뺍니다.
- 월별 추이는 **중앙값** 사용(층·향 차이로 평균이 흔들려서).
- 전세 = `monthly_rent_manwon == 0`인 계약의 보증금. 전세가율 = 최근 N개월 전세 중앙값 ÷ 매매 중앙값.
  "신규 계약만" 옵션은 5% 상한이 걸리는 갱신 계약을 뺍니다.
- `build_series(df, picks)`: picks = `[{"complex_id": ..., "areas": [49, 59]}, ...]`, `areas`가 빈 목록이면 전체 평형.
  단지+평형 한 묶음이 그래프 선 하나(`series`)가 됩니다. 전월세 표에도 같은 열을 붙여서 같은 함수를 재사용합니다.

### 비교 그룹 (`data/groups.json`)
```json
{"last": "관심 단지",
 "groups": {"관심 단지": [{"complex_id": "41210|철산동|625|도덕파크타운2단지", "areas": [49]}]}}
```
마지막으로 쓴 그룹은 다음 실행 때 자동으로 불러옵니다. 화면에서 JSON으로 내보내기·가져오기가 됩니다.

## 6. 화면 기능 (현재 완성된 것)

- **사이드바 데이터 업데이트**: 지역 골라 받기, 받아 둔 지역 모두 최신화(최근 3개월), 받아 둔 지역 모두 N개월로 채우기, "전월세도 함께 받기" 체크, 받아 둔 데이터 현황, 🗑️ 데이터 지우기(최근 N개월만 남기기 / 지역 전체).
- **① 비교할 단지**: 단지 이름·동 이름 검색으로 여러 개 선택.
- **② 단지마다 평형 고르기**: 단지별로 전용면적을 따로 선택, "모든 단지를 같은 평형으로 맞추기" 버튼.
- **📁 비교 그룹**: 이름 붙여 저장·불러오기·삭제, 내보내기·가져오기.
- **요약 카드**: 단지+평형마다 최근 거래가, 평당가, 전세 중앙값·전세가율.
- **탭 5개**: 📈 시세 추이(월별 중앙값 선 + 개별 거래 점) / 🏠 전세(전세 추이, 매매 실선·전세 점선 함께, 월별 전세가율, 전세가율 표, 최근 전월세 목록) / 📐 평형별 표 / 💰 평형별 가격·평당가 / 📋 최근 거래.
- "평형별가격 (평당가)" 보기: `9.30억 (4,739만)`처럼 함께 표시. 그래프 마우스 설명 상자는 반투명·한글 항목.
- **비밀번호 화면**: `APP_PASSWORD`가 설정된 경우에만(인터넷 버전용). PC에서는 안 넣으면 바로 열림.
- **seed 복원**: `data/`가 비어 있으면 `seed/trades.db.gz`와 `seed/groups.json`을 풀어서 시작(Streamlit Cloud용).

## 7. 지역 코드 주의점 (`regions.py`)

- 전국 260곳. 구가 있는 시(수원·성남·고양 등)는 **구별 코드**로 받습니다.
- 행정구역 개편 반영: 화성시 → 2026.2 만세 41591 / 효행 41593 / 병점 41595 / 동탄 41597,
  인천 → 2026.7 제물포 28125 / 영종 28155 / 서해 28275 / 검단 28290. 예전 코드(28110, 28140, 28260, 41190, 41590)는 `(… 이전 거래)` 이름으로 남겨 둠.
  **새 화성·인천 코드는 아직 실제 API로 확인하지 못했습니다.**
- 예전 코드와 새 코드로 받은 같은 단지는 `complex_id`가 달라서 다른 단지로 보입니다(미해결).
- Patrick의 관심 지역: 안양 만안 41171·동안 41173, 광명 41210, 분당 41135, 수지 41465, 수원 41111/41113/41115/41117, 의왕 41430, 군포 41410, 서울 전체.

## 8. 실행 방법

PC (Windows):
```
cd /d D:\AIworking\부동산실거래가조회기
run.bat
```
또는 `.venv\Scripts\python.exe -m streamlit run app.py` → http://localhost:8501

명령어로 데이터 받기:
```
.venv\Scripts\python.exe fetch.py --list
.venv\Scripts\python.exe fetch.py 안양시 광명시 --months 36 --rent
```

## 9. 지금 상태와 남은 일 (다음에 할 만한 것)

완료: 1단계 API 수집 → 2단계 데이터 정리 → 3단계 비교 화면 → 비교 그룹·단지별 평형 → 전국 지역·용량 관리 → 전세가 조회 → 4단계 배포 준비(DEPLOY.md).

알려진 한계·후보 작업:
1. **인터넷 버전 데이터가 날아감**: Streamlit Cloud는 재시작하면 `data/`가 초기화되어 seed로 돌아갑니다. 계속 저장하려면 외부 DB(예: Supabase, Google Sheets 등)가 필요합니다.
2. **seed에 전월세 데이터가 없음**: 인터넷 버전의 전세 탭을 쓰려면 PC의 `data/trades.db`를 VACUUM → `gzip -9`로 `seed/trades.db.gz`를 새로 만들어 올려야 합니다.
3. 새 화성·인천 지역 코드 실제 API 확인.
4. 행정구역이 바뀐 지역에서 예전 코드·새 코드 단지 합쳐 보기.
5. 실제 Streamlit Cloud 배포를 Patrick이 끝냈는지는 기록이 없습니다. 먼저 물어보세요.
6. 이 API에는 호가(매물 가격)가 없고, 면적은 전용면적만 있습니다(공급면적 평형 아님).

## 10. ChatGPT에 처음 붙여 넣을 말

```
첨부한 HANDOFF.md는 내가 만들고 있는 "아파트 실거래가 조회기" 프로젝트의 인수인계 문서이고,
CODE_BUNDLE.md(또는 압축 파일)에 전체 코드가 들어 있어.
먼저 두 파일을 끝까지 읽고, 프로젝트 구조와 내 작업 방식(2장)을 짧게 요약해 줘.
그다음부터 이 프로젝트를 이어서 같이 작업하자.

규칙:
- 한국어로, 개발자가 아닌 사람도 알 수 있게 설명해 줘.
- 코드를 바꿀 때는 바뀐 파일 전체를 주고, 파일 이름과 위치를 꼭 알려 줘.
- Anaconda 기본 환경에 pip install 하라고 하지 말고, 프로젝트 폴더의 .venv를 써.
- 인증키는 .streamlit/secrets.toml에만 두고 절대 코드나 GitHub에 넣지 마.
- 지금 구조(Streamlit + pandas + plotly + SQLite)를 유지해 줘.
```
