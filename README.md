# AI 스타펠로우십 과제 탐색

[사이트 열기](https://gisbi-kim.github.io/ai-star-fellowship/)

AI최고급신진연구자지원 사업을 살펴보는 연구자용 비공식 분석 도구입니다. 대학과 책임자를 검색하거나 전국 지도에서 시도를 선택해 과제와 2026년 정부연구비를 비교할 수 있습니다. 검색 결과는 CSV로 내려받을 수 있습니다.

## 자료와 해석

2026년 12월 26일 기준 [NTIS](https://www.ntis.go.kr/) 연계 과제 정보에서 2025년 착수 7건과 2026년 착수 20건의 공개 사실을 정리했습니다. 주관대학 21곳, 2026년 정부연구비 340억 원입니다. 공동 참여기관과 세부 프로젝트 리더는 집계하지 않았습니다. 연구 원문과 내부 데이터베이스는 포함하지 않습니다.

- 연구 주제는 과제당 한 가지로 직접 분류했습니다. 지역은 연구비 집행지역을 따릅니다. 선정 대학 비율의 분모는 그룹 전체 대학 수입니다.
- 책임자 성명은 2026년 등록 기준입니다. UNIST의 2025년 착수 과제는 심재영으로 등록돼 있고 [대학원 소개](https://www.unist.ac.kr/aigs/research/research-field/group.do)에는 윤성환으로 표기됩니다.
- [2025년 공고](https://www.iris.go.kr/contents/retrieveBsnsAncmView.do?ancmId=008195&ancmPrg=)와 [2026년 공고](https://www.iris.go.kr/contents/retrieveBsnsAncmView.do?ancmId=021943&ancmPrg=ancmIng)의 모집 범위가 다릅니다. [2027년 예산](https://ai-news-time.netlify.app/news/969) 화면의 잔액은 가정에 따른 계산이며 신규 선정 계획은 실시간 갱신되지 않습니다.
- 경계는 [geoBoundaries gbOpen](https://www.geoboundaries.org/) KOR ADM1 및 [Natural Earth](https://www.naturalearthdata.com/)를 가공했습니다. Pretendard Variable과 Plus Jakarta Sans의 [글꼴 라이선스](licenses.txt)를 포함합니다.

## 실행 및 갱신

저장소에서 `python -m http.server 8000 --bind 127.0.0.1`을 실행한 뒤 http://127.0.0.1:8000/ 에 접속합니다. 별도 빌드는 없습니다. [index.html](index.html)에 화면, 분석 코드, 지도와 과제 배열이 들어 있습니다. 자료 변경 시 기준일과 집계 수치도 함께 수정합니다.

공개 전 27건과 21개교, 340억 원을 확인하고 17개 시도 선택, 책임자 검색, CSV 저장과 모바일 표시를 검사합니다. GitHub Pages가 main 브랜치 루트를 배포합니다.

지도 회귀 검사에서는 첫 화면과 지역 지도 탭의 SVG 내부에 시도 경계 17개, 선택 그룹 17개, 텍스트 34개가 표시되는지 확인합니다. 문서 설명 메타 태그는 HTML 머리말에만 둡니다.
