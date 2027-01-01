# metromark-validator

Fast-OCR(MetroMark AI)가 내보낸 **치수 결과 `results.json` · `results.csv`** 를 받아, 공차 논리·누락·형식 오류만 검사하는 **단독 CLI 검증기**입니다.
[Blood](https://github.com/anomalyco/blood) 언어(**v0.0.29**, pre-alpha)로 작성된 작은 프로토타입입니다.

- OCR 엔진·GUI·기존 Fast-OCR 저장소는 건드리지 않습니다(읽기 전용으로 스키마만 확인).
- 파일 접근은 `pipeline.blood`의 `needs { std.sys.Fs }` 한 곳에만 있고, 검증 규칙(`rules.blood`, `measurements.blood`, `tolerance.blood`, `numeric.blood`)은 **I/O 없는 순수 함수**입니다. 그래서 테스트에서는 `provide { std.sys.MemFs }` 로 가짜 파일시스템을 끼워 끝까지 검증합니다.

## 기반 스키마 (실제 Fast-OCR v1.0.1, 커밋 `a99e35e`)

| 항목 | 근거 파일 (`bryangemini2026-ai/Fast-OCR` @ main, v1.0.1) |
|---|---|
| `results.json` 전체 구조 | `crates/fastocr-render/src/lib.rs` — `DocumentAnnotation { schema_version, notice, source_file, rules_file, pages }`, `PageAnnotation { page, width_px, height_px, dpi, image_file, items }`, `AnnotationItem` |
| `results.csv` 9개 열·BOM·공차/신뢰도 표기 | `crates/fastocr-render/src/export.rs` — `CSV_HEADERS = [페이지, 좌표, 원문, 유형, 공칭값, 공차, 계측기, 신뢰도, 검토상태]`, `format_tolerance`, `format_confidence` |
| `kind`·`tolerance`·`MIN_CONFIDENCE=0.80` | `crates/fastocr-parse/src/lib.rs` — `Kind`, `Tolerance { lower, upper }`, `MIN_CONFIDENCE` |
| `status`·`matched_by`·`review_reasons` | `crates/fastocr-rules/src/lib.rs` — `ReviewStatus`, `MatchedBy`, `DecisionReason`(Parse 래퍼는 `{"Parse":"..."}`) |
| 두 파일을 쓰는 지점 | `crates/fastocr-cli/src/lib.rs` (`results.csv`, `results.json` 기록) |

요약하면 실제 출력은 이렇습니다.

- **JSON**: `schema_version`은 `1` 하나뿐이며, `notice`(참고용 문구)·`source_file`·`rules_file`이 붙고, 페이지마다 `items`가 있습니다. 항목은 `id`(페이지마다 1부터), `page`, `polygon:[{x,y}]`, `raw_text`(null 가능), `kind`, `nominal`(null 가능), `tolerance:{lower,upper}`(null 가능), `thread_pitch`, `chamfer_angle_deg`, `detection_confidence`, `recognition_confidence`, `auto_gauge`, `gauge`, `matched_by`, `applied_tolerance_plus_minus`, `status`(Auto/NeedsReview/Confirmed), `review_reasons`, `manual_override`, `inspector_note`를 가집니다. 모르는 필드는 무시합니다(앞으로 늘어날 필드와 호환).
- **CSV**: UTF-8 BOM이 붙고, `공차` 열은 `±0.03`, `+0.05/0`, `-0.02/-0.05`(상한/하한 순), `±0.2 (일반공차)` 중 하나이거나 빈 값입니다. `신뢰도`는 detection/recognition 중 **작은 값**을 소수 넷째 자리까지 적습니다. CSV에는 항목 `id`·`matched_by`·`review_reasons`가 없습니다.
- **측정값은 Fast-OCR 출력에 없습니다.** 그래서 측정값 대조는 `--measurements`로 붙이는 **별도 보조 CSV(이 프로젝트의 형식)** 로만 합니다: `페이지,번호,측정값` (`번호` = `results.json`의 페이지별 `id`). 이 보조 파일은 Fast-OCR이 만든 것이 아닙니다.

## 검증 규칙

코드마다 등급이 있고, **ERROR가 하나라도 있으면 종료 코드 1**입니다. WARN은 사람이 볼 참고 사항이며 `--strict`에서만 종료 코드 1로 바뀝니다.

### 공통 치수 규칙 (`rules.blood`)

| 코드 | 등급 | 내용 |
|---|---|---|
| `missing-kind` / `unknown-kind` | ERROR | `kind`가 비었거나 `Length·Diameter·Radius·Chamfer·Angle·Thread·GdtFrame·GeneralTolerance·Unknown` 밖 |
| `missing-status` / `unknown-status` | ERROR | `status`가 비었거나 `Auto·NeedsReview·Confirmed` 밖 |
| `missing-matched-by` / `unknown-matched-by` | ERROR | (JSON) `matched_by`가 비었거나 알려진 값 밖 |
| `unknown-review-reason` | WARN | (JSON) `review_reasons`에 모르는 표기 |
| `missing-raw-text` | ERROR | 치수 종류(Length…Thread)인데 `raw_text`가 공백뿐 |
| `no-polygon` | WARN | 치수 종류인데 `polygon` 점이 0개 |
| `missing-nominal` | ERROR | 치수 종류인데 `nominal`이 null |
| `nominal-range` | ERROR | Length·Diameter·Radius·Chamfer·Thread는 0 이하, Angle은 (0, 360] 밖 |
| `tolerance-incomplete` | ERROR | 공차 하한/상한 중 한쪽만 존재 |
| `tol-reversed` | ERROR | `lower > upper` (하한이 상한보다 큼) |
| `tol-zero` | WARN | 공차 폭 0 (±0) |
| `tol-unexpected` | WARN | `Unknown` 항목에 공차가 붙음 (GdtFrame·GeneralTolerance 공차는 정상 출력이라 허용) |
| `limit-nonpositive` | WARN | 공차 적용 하한/상한(공칭±공차)이 0 이하 |
| `applied-tolerance-negative` / `applied-tolerance-zero` | ERROR / WARN | `applied_tolerance_plus_minus`가 음수 / 0 |
| `confidence-range` | ERROR | detection·recognition 신뢰도가 [0, 1] 밖 |
| `confidence-incomplete` | WARN | 신뢰도 두 값 중 하나만 있음 |
| `low-confidence` | WARN | 작은 신뢰도 < `MIN_CONFIDENCE`(0.80) |
| `missing-confidence` | WARN | `Auto`인데 신뢰도가 없음 |
| `auto-with-reasons` | WARN | `Auto`인데 `review_reasons`가 있음 |
| `thread-pitch-range` | ERROR | `thread_pitch ≤ 0` |
| `chamfer-angle-range` | WARN | `chamfer_angle_deg`가 (0, 90) 밖 |

### JSON 구조 (`json_input.blood`)

| 코드 | 등급 | 내용 |
|---|---|---|
| `json-syntax` | ERROR | JSON 구문 오류 또는 타입/필수 필드 불일치 (`std.json.Bad`의 위치·필드 경로를 그대로 실음) |
| `schema-version` | ERROR | `schema_version ≠ 1` |
| `no-pages` | ERROR | `pages`가 비어 있음 |
| `page-number` / `dup-page` | ERROR | `page = 0` / 같은 페이지 번호가 두 번 |
| `page-size` | ERROR | `width_px` 또는 `height_px`가 0 |
| `dpi-format` / `dpi-range` | WARN | `dpi`가 `[x, y]` 두 값이 아니거나 0 이하 |
| `empty-page` | WARN | 페이지에 항목이 없음 |
| `page-mismatch` | ERROR | 항목의 `page` 필드가 속한 페이지와 다름 |
| `id-range` / `dup-id` | ERROR | `id = 0` / 같은 페이지에 같은 `id`가 두 번 |

### CSV 구조 (`csv_input.blood`, `tolerance.blood`)

| 코드 | 등급 | 내용 |
|---|---|---|
| `csv-syntax` | ERROR | 따옴표 닫힘 등 CSV 구문 오류 |
| `csv-empty` / `csv-header` | ERROR | 파일이 비었거나 머리글이 Fast-OCR의 9개 열과 다름 (BOM은 허용) |
| `csv-columns` / `csv-utf8` | ERROR | 행의 열이 9개가 아니거나 필드를 UTF-8로 읽을 수 없음 |
| `bad-number` | ERROR | 공칭값·신뢰도가 유한한 숫자가 아님 (`NaN`, `inf`, `12mm` 등) |
| `bad-tolerance` | ERROR | `공차` 표기를 `±값` / `상한/하한` / `±값 (일반공차)`로 해석할 수 없음 |
| `page-number` | ERROR | 페이지가 1 이상의 정수가 아님 |
| `dup-coordinate` | ERROR | 같은 페이지에 같은 좌표 영역이 두 번 |
| `polygon-format` | WARN | 좌표가 `x,y;x,y;…` 형식이 아님 |
| `empty-file` | WARN | 머리글만 있고 치수 행이 없음 |

### 선택: 측정값 대조 (`measurements.blood`, `--measurements`)

| 코드 | 등급 | 내용 |
|---|---|---|
| `measure-syntax` / `measure-empty` / `measure-header` / `measure-columns` / `measure-row` | ERROR | 측정값 CSV의 구문·머리글·열·값 형식 오류 |
| `measure-requires-json` | ERROR | CSV 입력에 측정값을 붙임 (`id`가 없어 연결 불가) |
| `unknown-item` | ERROR | 측정값이 가리키는 (page, id) 항목이 없음 |
| `dup-measurement` | ERROR | 같은 항목의 측정값이 두 번 이상 |
| `measured-ng` | ERROR | 측정값이 공차 범위 `[공칭+lower, 공칭+upper]` 밖 (명시 공차가 없으면 `공칭±applied_tolerance_plus_minus` 사용) |
| `measured-near-limit` | WARN | 범위 안이지만 공차 폭의 10% 안으로 경계에 근접 |
| `measure-no-nominal` / `measure-no-tolerance` | WARN | 공칭값/공차 정보가 없어 판정할 수 없음 |

## 사용법

```sh
metromark_validator <FILE> [--measurements <CSV>] [--strict]
metromark_validator --help
metromark_validator --version
```

| 종료 코드 | 뜻 |
|---|---|
| `0` | 통과 (ERROR 0건, `--strict`면 WARN도 0건) |
| `1` | 검증 실패 (ERROR 1건 이상, 또는 `--strict`에서 WARN 존재) |
| `2` | 사용법 오류 또는 입력 파일을 읽을 수 없음 |

```text
$ metromark_validator examples/valid_results.json
MetroMark validator — Fast-OCR(MetroMark AI) 결과 검증
파일: examples/valid_results.json (JSON)
규칙 파일: config/gauge_rules.yaml
검사 대상: 페이지 2개, 치수 항목 8건
결과: 통과 — ERROR 0건, WARN 0건

$ metromark_validator examples/invalid_results.json
MetroMark validator — Fast-OCR(MetroMark AI) 결과 검증
파일: examples/invalid_results.json (JSON)
규칙 파일: config/gauge_rules.yaml
검사 대상: 페이지 3개, 치수 항목 14건
결과: 검증 실패 — ERROR 14건, WARN 12건

  ERROR [dup-id] page 1 / id 3: 같은 페이지에 id 3가 두 번 나옴
  ERROR [tol-reversed] page 1 / id 1: 공차 하한 0.05 > 상한 -0.02 — lower=0.05, upper=-0.02
  ...
  WARN [low-confidence] page 2 / id 2: 신뢰도 0.71 — 기준 0.8 미만, 사람 검토 필요

$ metromark_validator examples/valid_results.json -m examples/measurements_ng.csv
  ERROR [measured-ng] measure line 2 (page 1 / id 1): 측정값 50.05 — 공차 범위 [49.97, 50.03] 밖 (NG)
  ERROR [unknown-item] measure line 3 (page 1 / id 9): 측정값이 가리키는 항목(page 1 / id 9) — 결과에 없음
  ERROR [dup-measurement] measure line 4 (page 1 / id 1): 같은 항목(page 1 / id 1)의 측정값이 두 번 이상 있음
  WARN [measure-no-tolerance] measure line 5 (page 2 / id 3): 공차 정보가 없어 측정값 12.2 판정 불가
```

예제 파일 (`examples/`):

| 파일 | 용도 |
|---|---|
| `valid_results.json` / `valid_results.csv` | 정상 샘플 (ERROR 0, WARN 0). JSON 8건·2페이지, CSV 8행·2페이지(BOM 포함) |
| `invalid_results.json` / `invalid_results.csv` | 오류 샘플 (JSON ERROR 14·WARN 12, CSV ERROR 11) |
| `measurements.csv` | 정상 JSON용 측정값 (경계 근접 WARN 1, 판정 불가 WARN 1 → 통과) |
| `measurements_ng.csv` | 이탈·없는 항목·중복 측정 (ERROR 3, WARN 1) |
| `measurements_bad.csv` | 측정값 CSV 형식 오류 (ERROR 2) |
| `bad_schema.json`, `wrong_type.json`, `malformed.json` | `schema_version` 불일치 / 타입 불일치 / 깨진 JSON |

## 빌드·테스트

Blood v0.0.29 기준이며 **Clang 16+** 가 링커 드라이버로 필요합니다(`$BLOOD_CC`로 경로 지정 가능).

```sh
export PATH="$HOME/.blood/bin:$PATH"   # Blood 설치 후 (https://github.com/anomalyco/blood)
blood check                       # 타입·소유권 검사
blood lint                        # 사전 점검 (현재 0 findings)
blood test                        # 테스트 47개 (단위 + MemFs + 속성 기반 + verify.property)
blood build                       # ./metromark_validator 생성
./metromark_validator examples/valid_results.json
```

- `blood test`의 `(seed: u64, mut t: std.Tape)` 테스트 2개는 시드 0~7로 생성한 입력을 시험합니다(정상 공칭값·대칭 공차에는 ERROR가 없음 / `tol-reversed`는 하한>상한일 때만).
- `verify.property(seed: 494, trials: 200)` 테스트 1개는 `pkg/verify`(테스트 전용 의존성)로 측정값 판정의 경계 논리를 200회 무작위로 시험합니다.
- `pipeline_tests.blood`는 `provide { std.sys.MemFs }` 로 가짜 파일시스템에 `results.json`·측정값 CSV를 올려 `run()`을 끝까지 실행합니다.
- `.github/workflows/ci.yml`은 Ubuntu에서 Blood v0.0.29를 설치해 `check`·`lint`·`test`·`build`와 예제 종료 코드 스모크 테스트를 돌립니다. (이 저장소를 만든 환경에서는 CI 실행 결과를 확인하지 못했을 수 있습니다 — 실행 기록은 Actions 탭 참고.)

## 소스 구성

| 파일 | 역할 |
|---|---|
| `model.blood` | `Severity`, `Issue`, `Dimension`, `Parsed` 와 열거값 판별 헬퍼 (순수) |
| `tolerance.blood` | CSV `공차` 표기 → 하한/상한/일반공차 해석 (순수) |
| `numeric.blood` | 유한한 숫자·양의 정수 파싱, 표시용 반올림 (순수) |
| `json_input.blood` | `results.json`을 `@derive(std.Json)` 구조체로 디코드해 `Parsed`로 정규화 (순수) |
| `csv_input.blood` | `pkg/csv`로 `results.csv`를 읽어 `Parsed`로 정규화 (순수) |
| `rules.blood` | 정규화된 치수에 대한 공통 검증 규칙 (순수) |
| `measurements.blood` | 측정값 CSV 파싱과 공차 대조 (순수) |
| `report.blood` | `analyze()` 와 사람이 읽는 한국어 리포트 렌더링 |
| `pipeline.blood` | `needs { std.sys.Fs }` 파일 읽기·형식 판별·`run()`·종료 코드 |
| `main.blood` | CLI 인수 해석, `--help`/`--version`, 출력과 종료 코드 |
| `*_tests.blood` | 테스트(단위·MemFs·속성 기반), `test_support_tests.blood`는 테스트 헬퍼 |

## 알려진 한계

- Blood는 **pre-alpha(v0.0.29)** 이고 1.0 전에는 하위 호환이 없습니다. 문법·표준 라이브러리가 바뀌면 `blood rewrite --to X.Y.Z` 같은 마이그레이션이 필요할 수 있습니다.
- 검증 대상은 **결과 파일의 정합성**입니다. 도면 이미지·OCR 자체의 정확도, YAML 규칙 엔진의 판정 내용, 노트 영역 제외 같은 상류 처리는 다시 계산하지 않습니다.
- 측정값 CSV(`페이지,번호,측정값`)는 Fast-OCR 산출물이 아닌 이 도구의 보조 입력이며 `results.json`에만 연결됩니다.
- 모델 체킹(`pkg/verify`의 `Model`)은 포함하지 않았고, 속성 기반 테스트까지만 넣었습니다.
- 공차 적용값이 0인지·저신뢰인지 같은 항목은 정책에 따라 WARN으로 두었습니다(예: GdtFrame 공차는 정상 출력이라 ERROR/WARN 없음).
