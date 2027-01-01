# metromark-validator — 작업 메모

- Blood v0.0.29 (pre-alpha) 패키지. `package.blood`의 이름은 `metromark_validator`, 진입점은 `metromark_validator.main`.
- 검증 규칙(`rules.blood`·`measurements.blood`·`tolerance.blood`·`numeric.blood`)은 I/O 없는 순수 함수로 유지한다.
  파일 접근은 `pipeline.blood`의 `run()`/`read_source()` (`needs { std.sys.Fs }`)에만 둔다.
- 테스트는 `*_tests.blood` 파일에 둔다. `test_support_tests.blood`는 테스트 전용 헬퍼 모음이다.
- 편집 후 `blood check`, `blood lint`, `blood test`, `blood build`를 모두 돌린다(Clang 16+ 필요, `$BLOOD_CC`로 지정 가능).
- `examples/`의 샘플은 `bryangemini2026-ai/Fast-OCR` v1.0.1의 `results.json`·`results.csv` 스키마를 따른다.
  `examples/measurements*.csv`만 이 도구가 정의한 보조 형식이다.
