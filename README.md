# apick-venture-firm-finder

지역별 벤처·스타트업 사업자를 찾는 도구

[![license: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE) ![node](https://img.shields.io/badge/node-18%2B-339933) [![APICK](https://img.shields.io/badge/API-apick.app-0a7cff)](https://apick.app)

자동화 툴 · [에이픽(APICK)](https://apick.app) REST API 를 API 키로 호출하는 Node.js 명령줄 도구입니다.

## 하는 일

- 벤처 사업자 전용 검색
- 설립월·직원수 포함
- 상태별 건수 요약

## 설치

```bash
git clone https://github.com/lead788/apick-venture-firm-finder.git
cd apick-venture-firm-finder
cp .env.example .env   # APICK_API_KEY 를 채웁니다
node bin/venture-firm-finder.mjs --help
```

Node.js 18 이상이면 됩니다. 별도 패키지 설치(`npm install`)가 필요 없습니다.

API 키는 [apick.app](https://apick.app) 가입 후 마이페이지에서 발급합니다. 키는 환경변수 `APICK_API_KEY`(또는 현재 폴더의 `.env`)로만 받으며, 명령줄 인자로는 받지 않습니다.

## 사용법

```bash
node bin/venture-firm-finder.mjs --sido 서울특별시
```

**입력** — 입력 파일이 없습니다. 옵션만으로 실행합니다.

**옵션**

| 옵션 | 설명 | 기본값 |
| --- | --- | --- |
| `--sido` | 시·도 (예: 서울특별시) | - |
| `--sigungu` | 시·군·구 | - |
| `--keyword` | 상호·업종 검색어 | - |
| `--page` | 쪽 번호 | `1` |
| `--out <파일>` | 결과 저장. 확장자(csv·json·md·html)로 형식 결정 | 표준 출력 |
| `--format <형식>` | csv · json · md · html | `md` |
| `--dry-run` | 호출하지 않고 요청 계획만 출력 | - |
| `--yes` | 10회 초과 호출 확인 | - |
| `--limit <N>` | 앞의 N건만 처리 | 전체 |
| `--delay <ms>` | 호출 사이 대기 | `0` |

## 결과 예시

아래는 모의 응답으로 만든 예시입니다(값은 가상입니다).

| 상호 | 사업자번호 | 대표 | 주소 | 업종 | 상태 | 설립 | 직원수 | 처리상태 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 에이픽테크 주식회사 | 1234567890 | 홍길동 | 서울특별시 강남구 | 소프트웨어 개발업 | 영업 | 2019-03 | 12 | 완료 |

결과 열: `상호`, `사업자번호`, `대표`, `주소`, `업종`, `상태`, `설립`, `직원수`, `처리상태`

## 호출하는 API

`POST /rest/biz_search_venture`

호출마다 에이픽 포인트가 차감될 수 있습니다. 실제 사용량은 응답의 사용 포인트(요약 줄에 표시)로 확인하세요. 10회를 넘는 호출은 `--yes` 없이는 실행되지 않으므로, 먼저 `--dry-run` 으로 호출 횟수를 확인하세요. 요청 제한(429)·일시 점검(503) 응답만 자동으로 다시 시도하며, 그 외 실패는 다시 시도하지 않습니다(중복 과금 방지).

## 테스트

```bash
node --test
```

시험은 모의 응답만 사용하므로 API 키·네트워크·포인트가 필요 없습니다.

## 보안

- API 키를 코드·명령줄·로그에 남기지 마세요. `.env` 는 `.gitignore` 에 포함되어 있습니다.
- CSV 로 저장할 때 `=`, `+`, `-`, `@` 로 시작하는 값은 스프레드시트 수식 주입을 막기 위해 앞에 작은따옴표를 붙입니다.
- 개인정보가 담긴 입력·결과 파일은 보관 기간과 접근 권한을 직접 관리하세요.

## 문의

[apick.app](https://apick.app) 또는 helloworld@codeline.kr

## 라이선스

[MIT](LICENSE)
