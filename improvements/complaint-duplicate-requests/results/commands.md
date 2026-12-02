# 실행 명령어 (3단계)

모든 경로는 `C:\Mumul-measure\measurement` 기준입니다. 운영 API나 실제 SMS는 호출하지 않습니다. API 주소는 존재하지 않는 도메인 `api.mock.test`입니다.

## 1. 개선용 worktree (커밋하지 않음)

```bash
git -C _fe_targets/repos/fe-js worktree add --detach ../../js-fix 571dfeb6
cd _fe_targets/js-fix/lean_ai_front
npm ci --no-audit --no-fund --ignore-scripts          # 원본 lockfile 그대로
# (소스 수정: patches/FE-0x.incremental.patch 순서로 적용하면 재현 가능)
NEXT_TELEMETRY_DISABLED=1 NEXT_PUBLIC_API_DOMAIN=http://api.mock.test \
NEXT_PUBLIC_RECAPTCHA_V3_SITE_KEY=dummy-v3 NEXT_PUBLIC_RECAPTCHA_V2_SITE_KEY=dummy-v2 \
NEXT_PUBLIC_AGENT_ID=dummy-agent npx next build
```

- 다른 곳에서 재현할 때: `571dfeb6`을 체크아웃한 뒤 `git apply patches/final-all.patch`를 실행합니다(CRLF 파일).

## 2. 항목별 독립 검증 (중간 실행, 정식 통계 제외)

```bash
cd frontend-e2e
# FE-01
PW_TARGETS=fix RUN_ID=2026-12-02-fe01-pilot DUP_MODE=pilot DUP_TARGET=send-code,status,answer npx playwright test tests/dup.spec.js --project=fix
PW_TARGETS=fix RUN_ID=2026-12-02-fe01-det  npx playwright test tests/citizen.spec.js tests/staff.spec.js --project=fix
PW_TARGETS=fix,feb RUN_ID=2026-12-02-fe01-reg npx playwright test tests/regression.spec.js --project=fix --project=feb --grep "FE-01"
# FE-02 (재빌드 후)
PW_TARGETS=fix,feb RUN_ID=2026-12-02-fe02-reg npx playwright test tests/regression.spec.js --project=fix --project=feb --grep "FE-0[12]"
PW_TARGETS=fix RUN_ID=2026-12-02-fe02-det npx playwright test tests/citizen.spec.js tests/staff.spec.js --project=fix
# FE-03 v1 (회귀 발견) → v2 (수정 후)
PW_TARGETS=fix,feb RUN_ID=2026-12-02-fe03-reg   npx playwright test tests/regression.spec.js --project=fix --project=feb
PW_TARGETS=fix     RUN_ID=2026-12-02-fe03v2-reg npx playwright test tests/regression.spec.js --project=fix
PW_TARGETS=fix     RUN_ID=2026-12-02-fe03v2-det npx playwright test tests/citizen.spec.js tests/staff.spec.js --project=fix
```

## 3. 정식 측정 (Phase E, `logs/after-run.log`)

```bash
PW_TARGETS=feb,fix RUN_ID=2026-12-02-after-deterministic npx playwright test tests/citizen.spec.js tests/staff.spec.js --project=feb --project=fix --repeat-each=3
PW_TARGETS=feb,fix RUN_ID=2026-12-02-after-regression    npx playwright test tests/regression.spec.js --project=feb --project=fix --repeat-each=3
PW_TARGETS=fix     RUN_ID=2026-12-02-after-pilot DUP_MODE=pilot DUP_TARGET=send-code,status,answer npx playwright test tests/dup.spec.js --project=fix
PW_TARGETS=fix     RUN_ID=2026-12-02-after-main  DUP_MODE=main  DUP_TARGET=send-code,status,answer npx playwright test tests/dup.spec.js --project=fix
EVIDENCE_ALL=1 PW_TARGETS=feb,fix RUN_ID=2026-12-02-after-evidence npx playwright test tests/citizen.spec.js tests/staff.spec.js tests/regression.spec.js --project=feb --project=fix --trace=on
# 집계
python -I compare.py ../results/2026-12-02-frontend-baseline out ../results/2026-12-02-frontend-improvement
```

## 4. Baseline과 같게 유지한 조건

| 조건 | 값 |
|---|---|
| Playwright / 브라우저 | 1.65.0 / chromium-1254 (158.0.8127.18, headless shell) |
| 화면 설정 | viewport 1280×800, ko-KR, Asia/Seoul, workers 1, retries 0 |
| 데이터 | fixture seed 20261202, 모킹 응답 형식 (`lib/mockApi.js` 변경 없음) |
| 연속 클릭 | 지연 300/1000/3000ms × 간격 50/100/200ms × 클릭 3회 × 20회 |
| 앱 실행 | 프로덕션 빌드, 같은 빌드 환경변수, `next start` |
