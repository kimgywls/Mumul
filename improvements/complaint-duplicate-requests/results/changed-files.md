# 변경 파일 목록 (기능 수정과 테스트 수정 구분)

## 1. 서비스 기능 수정 (개선 대상 앱)

- **위치**: `C:\Mumul-measure\measurement\_fe_targets\js-fix`
  - `FAQ_Lean-AI_frontend`의 git worktree로, 기준은 `571dfeb6`(detached)입니다.
  - **커밋하지 않았습니다.**
- **원본 저장소**: GitHub 원격과 `C:\Mumul`, `C:\Mumul-measure`는 변경하지 않았습니다.
- **diff 출처**: `git diff` 기준이며, 경로는 `lean_ai_front/src/` 아래입니다.

| 파일 | FE-01 | FE-02 | FE-03 | 주요 내용 |
|---|---|---|---|---|
| `pages/complaintStatusLookup.js` | ✓ | ✓ | | 인증번호 요청 잠금과 처리 중 표시 / 오류 분류, 모달 유지, 타이머 key, 조회 회차, 결과 초기화, 인증 확인 잠금, 만료 안내 |
| `components/modal/verificationModal.js` | | ✓ | | `onExpire`, `isVerifying` 처리, 확인 버튼 처리 중 표시 |
| `fetch/fetchPublicComplaintCustomer.js` | | ✓ | | 네트워크·5xx·404·기타 오류 문구 구분 |
| `components/modal/complaintDetailModal.js` | ✓ | | ✓ | 작업·민원별 요청 잠금 / 성공 시 1회 갱신, 불확실한 오류 시 재조회, 빈 답변 차단, 탭·오류 초기화, ID 기준 입력 초기화(v2) |
| `components/component/complaints/complaintDetailContent.js` | ✓ | | ✓ | 버튼 disabled와 처리 중 문구 / 답변 탭 오류 표시, KST 날짜 |
| `pages/complaintsDashboard.js` | | | ✓ | 닫을 때 재조회 제거, 목록 갱신 시 선택 민원 동기화, KST 날짜 |
| `utils/dateUtils.js` | | | ✓ | `formatDateTimeKST` 추가 (기존 함수는 변경 없음) |

- **변경 규모** (`git diff --numstat`): 7개 파일, 235줄 추가 / 38줄 삭제
- **항목별 증분**

| 항목 | 추가 | 삭제 | 파일 수 |
|---|---|---|---|
| FE-01 | 56 | 8 | 3 |
| FE-02 | 90 | 17 | 3 |
| FE-03 | 75 | 13 | 4 |

  세 증분을 합치면 최종 diff와 같다는 것을 확인했습니다. FE-03은 v1에서 회귀를 고친 v2 기준입니다.

- **patch 파일** (`patches/`)
  - `FE-01.incremental.patch`, `FE-02.incremental.patch`, `FE-03.incremental.patch`: 항목별 증분
  - `final-all.patch`: 최종 누적
  - `FE-01.patch`: FE-01 직후의 누적
  - `cumulative-after-FE-02.patch`, `cumulative-after-FE-03-v1.patch`, `cumulative-after-FE-03-v2.patch`: 단계별 누적
  - `snapshots/after-FE-02/`, `after-FE-03-v1/`, `after-FE-03-v2/`: 단계별 파일 사본
- **파일 해시**: 원본과 개선본의 SHA-256은 `file-hashes.csv`에 있습니다.
- **기타 사항**
  - 줄바꿈은 원본과 같은 CRLF를 유지했습니다(파일별로 확인).
  - 의존성, `package.json`, lockfile, 설정 파일은 변경하지 않았습니다.
  - `npm ci`는 lockfile 기준으로 설치했습니다.

## 2. 측정 도구 수정 (`measurement/frontend-e2e`, 앱과 무관)

| 파일 | 변경 | 기대값 변경 여부 |
|---|---|---|
| `playwright.config.js` | `fix` 프로젝트(포트 3103, worktree js-fix) 추가, `PW_TARGETS`로 필요한 서버만 띄움 | 없음 |
| `lib/harness.js` | `fix`가 2025-02 세션 키(`isPublicOn`, `publicID`)를 쓰도록 함, `EVIDENCE_ALL=1`이면 모든 시나리오 화면 저장 | 없음 |
| `tests/regression.spec.js` (신규) | 3단계 추가 회귀 시나리오 21개 (FE-01 5, FE-02 8, FE-03 8) | 신규 |
| `tests/regression.spec.js` R-02b | 비활성 버튼은 클릭하지 않음. 2025-02 원본에서 결함 때문에 시간 초과로 실행이 실패했던 부분 | 판정 조건은 그대로 |
| `tests/regression.spec.js` R-03a | 성공 모달이 화면을 덮으면 기록 후 중단. 원본에서 시간 초과하던 부분. 판정 조건에 "3건 모두 실행" 추가 | 더 엄격해짐 |
| `compare.py` (신규) | Before/After 집계 | — |

- **기존 Baseline 시나리오 파일은 수정하지 않았습니다.** `tests/citizen.spec.js`, `tests/staff.spec.js`, `tests/dup.spec.js`, `lib/net.js`, `lib/mockApi.js`, `lib/fixtures.js`가 해당합니다. 2단계 증빙 사본(`2026-12-02-frontend-baseline/harness/`)과 같은지는 `report.md` 10절에서 확인했습니다.
- **Baseline 결과 폴더**: `results/2026-12-02-frontend-baseline/`은 변경하지 않았습니다.
