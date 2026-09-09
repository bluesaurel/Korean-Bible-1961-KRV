# 📖 Korean-Bible-1961-KRV (1961년 개역한글 성경)

[![Language](https://img.shields.io/badge/Language-Korean-blue.svg)](https://en.wikipedia.org/wiki/Bible_translations_into_Korean)
[![License](https://img.shields.io/badge/License-See_Source_Notice-green.svg)](https://www.bskorea.or.kr/bbs/board.php?bo_table=copyright_faq&wr_id=5)

This repository provides the **1961 Korean Revised Version (KRV) Bible** in digital format (JSON). The data has been reviewed against publicly accessible Bible Society of Korea (BSK) reference pages and other comparison sources for cross-verification.

---

## 🇰🇷 데이터 개요 (Korean Overview)

본 데이터셋은 1961년 판 개역한글 성경의 디지털 자료입니다. 2026년 3월 기준, 대한성서공회 공식 웹 화면에서 공개적으로 확인 가능한 개역한글 기준 자료와 장·절 및 본문을 비교·대조하여 주요 누락 여부를 검증했습니다. 또한 외부 자료(HolyBible)와의 차이 후보를 분류한 과거 검수 기록이 있습니다. 계산 기준이 명확하지 않은 과거 백분율은 정확도 지표로 사용하지 않습니다. (범위와 한계는 [교차 검증 리포트](docs/validation_report.md)를 참조하십시오.)

본 데이터셋은 AI의 도움을 받아 기존에 정리한 데이터를 검토하는 과정에서, 정확성 확인을 위해 대한성서공회의 공개적으로 확인 가능한 개역한글 1961 기준 자료를 비교·대조 및 검수 기준으로만 참조하였습니다.

위 비교 결과는 당시 공개 웹 화면과 비교 자료의 표시·좌표·정규화 정책에
한정된 검수 기록입니다. 대한성서공회 공식 원문과의 동일성, 무오류 또는
공식 정본 지위를 보증하는 문서가 아니며, 외부 사이트의 원문·HTML·JSON
캐시는 이 저장소에 포함하지 않습니다.

### ✨ 주요 특징 (Key Features)

- **구조 정합성 (Structural Integrity)**: 66권, 1,189장, 31,102절 구조를 유지합니다.
- **고어 표기 보존 (Archaic Language Preservation)**: '쁄라', '맟도록', '하살마웻' 등 인코딩 문제로 깨지기 쉬운 고어 표기가 유니코드(UTF-8)로 보존되어 있습니다.
- **검증 이력 (Verification Record)**: 공개 기준 자료와의 비교·대조를 통해 구조 및 본문 차이 후보를 검토했습니다.

---

## 📂 파일 구조 (File Structure)

- `data/*.json`: 권별 개별 JSON 파일 (English book titles used for filename compatibility).
- `bible_1961_krv.json`: 성경 전체 통합 JSON 파일.
- `docs/bsk_bible_statistics.md`: 권별 장/절 통계 참조표.
- `docs/bible_abbreviations.md`: 대한성서공회 표준 성경 약어표.

---

## 📊 성경 통계 요약 (Bible Statistics Summary)

- **Total**: 66 Books / 1,189 Chapters / 31,102 Verses
- **Old Testament**: 39 Books / 929 Chapters / 23,145 Verses
- **New Testament**: 27 Books / 260 Chapters / 7,957 Verses

---

## ⚖️ 저작권 및 이용 안내 (Copyright & License)

대한성서공회는 『성경전서 개역한글판』의 이용 가능 범위와 저작권 관련
사항을 공지하고 있습니다. 실제 이용·배포 전에는 [대한성서공회 공지](https://www.bskorea.or.kr/bbs/board.php?bo_table=copyright_faq&wr_id=5)의
최신 안내와 적용 범위를 직접 확인해야 합니다.

단, 사용 시 아래의 인격저작권을 준수해주시기 바랍니다:

1. **성명표시권**: 저작자(대한성서공회)의 성명을 올바르게 표시해야 합니다.
2. **동일성유지권**: 저작물의 내용과 형식을 무단으로 개작하지 않고 본연의 가치를 유지해야 합니다.

---

## 🤝 기여 및 문의 (Contribution)

본 데이터는 디지털 환경에서의 성경 보급을 위해 제작되었습니다. 데이터 결함 발견 시 이슈(Issue)를 통해 제보해주시면 감사하겠습니다.

*Released on March 25, 2026 / Verified by SoftPinkCat, assisted by AI tools*
