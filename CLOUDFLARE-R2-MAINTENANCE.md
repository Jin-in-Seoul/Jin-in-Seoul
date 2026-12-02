# Cloudflare R2 — 미디어 저장소 운영 및 인수인계 규정

기록 기준일: 2026년 12월 2일 (한국 시간)  
저장소: `Jin-in-Seoul/Jin-in-Seoul` / `main`  
공식 사이트: https://jin-in-seoul.com/

## 1. 목적 및 적용 범위

사진과 MP3 등 대용량 미디어의 증가에 대비하여 GitHub Pages의 저장 용량과 전송 부담을 줄이고, 문학 작품의 장기 보존과 독립적인 열람을 보장한다. Cloudflare R2를 별도 미디어 저장소 및 향후 비공개 백업 저장소로 도입한다.

본 문서는 2026년 12월 2일의 도입 과정에서 확인된 사실과 향후 계획을 기록한다. 이후 작업자는 최신 main, R2 실제 개체 및 설정, 실제 공개 사이트를 각각 확인해야 한다. 완료되지 않은 계획을 운영 중인 기능으로 간주하지 않는다.

[ABC.md](ABC.md), [ASSET-MAINTENANCE.md](ASSET-MAINTENANCE.md), [SEO-MAINTENANCE.md](SEO-MAINTENANCE.md)를 함께 적용한다. 기존 자산 규정의 경로 보존 원칙은 유지한다. R2 이전은 별도 승인된 범위에 한하여 예외로 적용하며, 단순히 R2에 복사되었다는 이유로 기존 파일을 삭제하거나 공개 링크를 수정하지 않는다.

## 2. 운영 구조 및 기본 원칙

- GitHub Pages / Jekyll: HTML, CSS, 작품 본문, 번역, 목차, 검색 및 발행 기록을 유지한다. 문학 작품의 열람에 R2 접속이 필수 조건이 되어서는 안 된다.
- Cloudflare R2: 승인된 공개용 미디어 파일을 기본 재생·표시·다운로드 경로로 제공한다. 향후 별도 비공개 버킷을 GitHub 백업에 사용한다.
- 기존 공개 미디어는 GitHub와 R2 양쪽에 이중 보존한다. R2 링크 전환 후에도 기존 GitHub 파일은 삭제하지 않는다. 장애 시 기존 GitHub 경로로 복귀할 수 있도록 유지한다. 신규 대용량 미디어는 R2를 기본 저장소로 하고 독립 백업을 유지한다. 자동 장애 전환은 아직 구현하지 않았다.
- 개인 저장장치: 원본 사진, 음악 및 중요한 백업을 별도로 보존한다. 작가는 수십 TB 규모의 자료를 여러 외장 저장장치에 분산 보관하고 있다. R2는 원본의 유일한 보관처가 아니다.
- 폴더는 가능한 한 단순하게 유지한다. 버킷 바로 아래에 작품 또는 미디어 종류별 폴더를 두는 현재의 평면 구조를 유지하며 불필요한 상위 분류나 하위 폴더를 추가하지 않는다. 기존 파일명과 대소문자를 보존한다.
- 외부 저장소의 장애가 본문이나 페이지 탐색을 차단하지 않도록 설계한다. 사진 및 음악은 본문과 독립적으로 로딩한다.

## 3. 현재 완료된 R2 설정

| 항목 | 상태 |
| --- | --- |
| Cloudflare 계정 | 가입 및 이메일 인증 완료 |
| 계정 보호 | 이메일 2단계 인증 활성, 작가가 백업 코드 확보 |
| R2 구독 | 카드 등록 및 활성화 완료, 가입 시 기본 청구액 0 USD |
| 공개 미디어 버킷 | `jin-in-seoul-media` 생성 완료 |
| 버킷 위치 | Asia Pacific (APAC) |
| 저장 클래스 | Standard |
| 공개 개발 URL | 활성화 완료; 미디어 47개(음원 13, 사진 14, 전자책 20)의 제공 주소에 사용 |
| 사용자 지정 도메인 | 미연결 |
| 예산 알림 | 1 USD 사용자 지정 알림 및 10 USD 기본 알림 설정 완료 |
| 비공개 백업 버킷 | 미생성 |
| GitHub-R2 API 자동화 | 미구축 |

시험용 기본 주소: `https://pub-2a8ea411405e4b74be6fc5619039a730.r2.dev`

시험 파일은 `photos/0 (1).JPG` (JPEG, 화면 표시 2.4 MB)였으며, 작가가 브라우저에서 직접 열리는 것을 확인했다. 이 시험은 공개 URL 접근 가능성을 확인한 것이지 현재 모든 미디어의 정상 접근이나 운영 성능을 검증한 것은 아니다. 마지막 버킷 목록에 photos/가 나타나지 않으므로 시험용 사진의 현재 존재 여부는 재확인한다.

계정 비밀번호, 결제 정보, 이메일 인증 코드, 복구 코드, API 비밀 키는 본 문서나 공개 저장소, 채팅, 로그에 기록하지 않는다.

## 4. 마지막 화면에서 확인된 공개 버킷 구조

```text
jin-in-seoul-media/
├── 2026-10-01-spring-to-summer-seoul/
├── 2026-11-24-callas-a-paris/
├── a-dictionary-of-galactic-extinction/
├── adjunct-lecturer-k-007-briefcase/
├── music/
└── sweater/
```

위 목록은 2026년 12월 2일 11:32 KST 무렵 작가가 제공한 마지막 R2 화면을 기준으로 한다. 폴더는 R2 개체 키의 접두사이다. 이전에 시험용 photos/에 2012년 유럽 사진 약 200 MB의 축소본을 올렸다는 설명이 있었으나 마지막 목록에는 해당 접두사가 보이지 않는다. 삭제 또는 이동 여부를 추정하지 않는다.

### 4.1 음악

`music/` 내부에서 다음 13개 MP3가 확인되었다.

| 파일명 | 화면 표시 용량 |
| --- | ---: |
| autumn-rain-blue-night-ja.mp3 | 6.02 MB |
| autumn-rain-blue-night.mp3 | 5.23 MB |
| distant-light.mp3 | 4.34 MB |
| fingertips-ja.mp3 | 4.63 MB |
| fingertips.mp3 | 5.08 MB |
| fried-food-ja.mp3 | 5.36 MB |
| fried-food.mp3 | 5.21 MB |
| gray-notebook.mp3 | 4.69 MB |
| on-the-street.mp3 | 4.07 MB |
| points-lines-planes.mp3 | 5.28 MB |
| shadow-ja.mp3 | 4.68 MB |
| shadow.mp3 | 6.10 MB |
| stolen-afternoon.mp3 | 3.48 MB |

화면 표시 용량 합계 약 64.17 MB. 정확한 바이트 수 및 GitHub 원본과의 동일성은 미검증이다. 음악 페이지는 `music/`, 기존 GitHub MP3는 `assets/audio/music/`에 있다(최신 실제 참조 재확인 필요).

### 4.2 사진 및 디지털 판본

- `2026-11-24-callas-a-paris/`: `01-collection.webp` (100.09 kB), `02-cd58.webp` (86.86 kB) 확인.
- `2026-10-01-spring-to-summer-seoul/`: JPEG 사진 12개 확인. 파일명은 아래 연결 전환 기록 참조. 원본 해시 동일성은 미검증.
- `a-dictionary-of-galactic-extinction/`: PDF/EPUB 10개 확인. 제1부 영어·일본어·한국어 및 제2부 영어·한국어 각 PDF/EPUB. 2026년 12월 2일 12:06 KST 무렵 제공된 화면의 전체 파일명을 기존 링크와 대조하였다.
- `adjunct-lecturer-k-007-briefcase/`: 영어·한국어 PDF/EPUB 4개 확인.
- `sweater/`: 영어·일본어·프랑스어 PDF/EPUB 6개 확인.

디지털 판본의 R2 복사는 발행 재개를 뜻하지 않는다. 2026년 11월 2일 PDF/EPUB 신규 발행 및 업데이트 중단 정책은 계속 유효하다. 기존 사진과 디지털 판본의 GitHub 파일과 기존 직접 접근 주소는 이중 보존한다. 승인된 페이지의 참조는 R2로 전환하였다(제7절).

## 5. 실제 운영용 도메인 연결 — 미완료

희망 주소는 `https://media.jin-in-seoul.com/`이다. 이는 계획이며 현재 연결된 주소가 아니다.

1. 현재 도메인 등록기관, 권한 있는 DNS, Cloudflare zone 및 기존 GitHub Pages 연결을 확인한다.
2. Cloudflare R2 사용자 지정 도메인의 최신 요구 조건을 공식 문서에서 확인한다. 기존 zone이 Cloudflare에 없다면 별도의 DNS 이전 절차가 필요할 수 있다. CNAME만 임의 추가하여 해결된다고 가정하지 않는다.
3. 기존 DNS 레코드, 메일 관련 레코드(MX/TXT 등), GitHub Pages의 apex/www 설정, 인증서 상태를 보존한다. 네임서버 변경이나 DNS 이전이 필요하면 영향 및 복구 계획을 제시하고 작가의 별도 승인을 받는다.
4. R2 버킷 설정에서 사용자 지정 도메인을 연결하고 HTTPS 및 CDN 캐시 정책을 확인한다.
5. 개별 미디어 URL, Content-Type, 음원 범위 요청 및 캐시 동작을 검증한다.

공개 개발 URL(r2.dev)은 Cloudflare가 운영용으로 권장하지 않는 시험용 주소이며 요청 제한이 적용될 수 있다. 작가의 승인에 따라 2026년 12월 2일 MP3 13개의 재생 주소를 이 주소로 우선 전환하였다. 이는 한시적 운영 시험이며 사용자 지정 도메인 연결을 완료한 것이 아니다. 같은 날 사진 14개 및 기존 PDF/EPUB 20개의 참조도 전환했다. 작가는 실제 사이트에서 전체 링크의 정상 작동을 확인했다. 현재 주소로 운영하되 방문자 증가 또는 전송 제한 문제가 발생할 때 운영용 도메인 연결을 검토한다. DNS 변경은 지금 진행하지 않는다. 실제 전송 속도 개선 여부는 측정 전 단정하지 않는다.

공식 참고 문서:
- https://developers.cloudflare.com/r2/buckets/public-buckets/
- https://developers.cloudflare.com/r2/pricing/
- https://developers.cloudflare.com/r2/api/s3/

## 6. MP3 연결 전환 — GitHub 소스 반영 완료

2026년 12월 2일 작가는 튀김 한국어판의 R2 연결 시험 및 전곡 재생 주소 전환을 승인하였다. 이후 기존 파일을 삭제하지 않고 GitHub와 R2 양쪽에 보존하는 정책을 확정하였다.

- 시험 커밋: `cb4066cf9b30a9ceec05948205a9213087e400bd` — 튀김 한국어판 1개 재생 주소 변경. 작가는 해당 R2 MP3가 정상 재생됨을 확인하였다.
- 전곡 전환 커밋: `9a301f5aaf71ab72029ec1514259a5bd10e83089` — 나머지 MP3 12개 재생 주소 변경, 총 9개 음악 페이지 수정. 재조회 및 변경 범위 비교 완료.
- 현재 재생 주소: `https://pub-2a8ea411405e4b74be6fc5619039a730.r2.dev/music/<filename>.mp3`
- 기존 복구 주소: `/assets/audio/music/<filename>.mp3`

| 음악 페이지 디렉터리 (music/ 아래) | MP3 수 |
| --- | ---: |
| autumn-rain-blue-night/ | 2 |
| points-lines-planes/ | 1 |
| fried-food/ | 2 |
| distant-light/ | 1 |
| on-the-street/ | 1 |
| fingertips/ | 2 |
| shadow/ | 2 |
| gray-notebook/ | 1 |
| stolen-afternoon/ | 1 |
| 합계 | 13 |

메인 `index.html` 및 `music/index.html`에는 MP3 직접 참조나 audio 플레이어가 없으며 개별 음악 페이지로 연결하는 링크만 존재한다. 2026년 12월 2일 기준 두 파일을 재조회하여 확인했다. 따라서 이 두 페이지를 수정할 필요가 없다. 개별 음악 페이지 9개에 있는 13개 source 주소가 R2로 연결되어 있음은 재조회로 확인되었다. 가사, 번역, 디자인, 목차, 작품 URL 및 기존 MP3 파일은 변경하지 않았다.

작가가 실제 사이트의 링크 정상 작동을 확인했다. 별도 세션의 검토 보고에서는 Pages 배포 및 SEO 검사 성공, 미디어 연결과 기존 47개 파일 보존을 확인했다고 기록했다. 이 세션에서 해당 검사 실행을 독립 재검증하지는 않았다. HTTP Range, Content-Type, 정확한 바이트 수 및 해시 동일성은 별도 검증 대상이다. 작가의 정상 재생 확인과 소스 검증을 전체 재생 시험 완료로 확대 해석하지 않는다.

후속 작업에서는 실제 운영용 도메인을 검토하고, 필요 시 R2 응답과 모바일·데스크톱 재생을 시험한다. 장애 시 기존 GitHub MP3 경로로 되돌려 복구한다. 기존 MP3는 삭제 대상이 아니다. 자동 장애 전환은 별도 승인 및 검증이 필요하다.

## 7. 향후 사진 및 다운로드 관리

사진 원본과 웹용 축소본을 분리한다. 작가가 이미 축소한 사진도 실제 크기와 페이지당 합계, 화면 품질을 기준으로 추가 최적화 여부를 판단한다. 예를 들어 시험 사진은 축소본이지만 2.4 MB이다. 저장 용량이 충분하다는 이유로 방문자의 전송 부담을 무시하지 않는다.

신규 사진은 기존 자산 규정의 WebP, 긴 변 1600px, 일반적 150–300KB 목표를 참고하며 필요한 경우 예외를 검토한다. 역사적 사진의 색상, 구도, 내용은 보존한다. 사진 선택과 순서는 작가가 결정한다. 아래쪽 사진은 필요에 따라 lazy loading 및 이미지 크기 지정으로 본문 로딩을 보호한다.

파일 경로는 실제 R2 개체 키와 정확히 일치해야 한다. 공백, 괄호 및 비ASCII 문자는 URL 인코딩에 유의한다. 신규 파일은 기존 명명 규칙을 적용하되 이전된 파일을 일괄 개명하지 않는다.

### 7.1 기존 사진 및 전자책 연결 전환 — GitHub 소스 반영 기록

2026년 12월 2일 작가가 다섯 R2 폴더의 전체 파일 목록을 제공하고 연결 전환을 승인했다. 기존 GitHub 파일명과 화면의 R2 파일명이 일치하는 34개 개체를 대상으로 한다. 기존 파일을 삭제하거나 재압축하지 않는다.

| 공개 페이지 | 전환 대상 | 참조 수 |
| --- | --- | ---: |
| `gray-note/002/index.html` | 서울 사진 JPEG 12개 | 12 |
| `gray-note/010/index.html` | 칼라스 사진 WebP 2개 및 기존 OG 이미지 참조 | 3 |
| `downloads/index.html` | 은하 멸망 사전 10개, 007 가방 4개, Sweater 6개 | 20 |
| 합계 | 고유 파일 34개 | 35 |

공개 개발 URL 기본 주소 뒤에 버킷 최상위 폴더명과 파일명을 그대로 붙인다. 기존 다운로드 경로의 중간 part 및 language 폴더는 R2에서는 생략한다. 메인·Gray Note 목차·사이트맵 및 해당 작품 언어별 목차는 확인 결과 해당 미디어의 직접 참조가 없으므로 수정하지 않는다. 저장소 전체 코드 검색은 결과가 없어 모든 파일을 전수 조사한 것으로 간주하지 않는다.

기존 파일 복구 경로와 새 R2 상대 경로의 대응:

| 기존 GitHub 경로 | R2 개체 키 |
| --- | --- |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/01-between-buildings.jpg` | `2026-10-01-spring-to-summer-seoul/01-between-buildings.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/02-crane.jpg` | `2026-10-01-spring-to-summer-seoul/02-crane.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/03-courtyard.jpg` | `2026-10-01-spring-to-summer-seoul/03-courtyard.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/04-b4-out.jpg` | `2026-10-01-spring-to-summer-seoul/04-b4-out.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/05-undercroft.jpg` | `2026-10-01-spring-to-summer-seoul/05-undercroft.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/06-escalators.jpg` | `2026-10-01-spring-to-summer-seoul/06-escalators.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/07-corridor.jpg` | `2026-10-01-spring-to-summer-seoul/07-corridor.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/08-escalator-people.jpg` | `2026-10-01-spring-to-summer-seoul/08-escalator-people.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/09-pharmacy-sky.jpg` | `2026-10-01-spring-to-summer-seoul/09-pharmacy-sky.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/10-slippers.jpg` | `2026-10-01-spring-to-summer-seoul/10-slippers.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/11-fallen-branches.jpg` | `2026-10-01-spring-to-summer-seoul/11-fallen-branches.jpg` |
| `/assets/images/gray-note/2026-10-01-spring-to-summer-seoul/12-b1.jpg` | `2026-10-01-spring-to-summer-seoul/12-b1.jpg` |
| `/assets/images/gray-note/2026-11-24-callas-a-paris/01-collection.webp` | `2026-11-24-callas-a-paris/01-collection.webp` |
| `/assets/images/gray-note/2026-11-24-callas-a-paris/02-cd58.webp` | `2026-11-24-callas-a-paris/02-cd58.webp` |
| `/assets/downloads/sweater/en/sweater-en-20260930-ver-001.pdf` | `sweater/sweater-en-20260930-ver-001.pdf` |
| `/assets/downloads/sweater/en/sweater-en-20260930-ver-001.epub` | `sweater/sweater-en-20260930-ver-001.epub` |
| `/assets/downloads/sweater/ja/sweater-ja-20261003-ver-001.pdf` | `sweater/sweater-ja-20261003-ver-001.pdf` |
| `/assets/downloads/sweater/ja/sweater-ja-20261003-ver-001.epub` | `sweater/sweater-ja-20261003-ver-001.epub` |
| `/assets/downloads/sweater/fr/le-pull-fr-20260930-ver-001.pdf` | `sweater/le-pull-fr-20260930-ver-001.pdf` |
| `/assets/downloads/sweater/fr/le-pull-fr-20260930-ver-001.epub` | `sweater/le-pull-fr-20260930-ver-001.epub` |
| `/assets/downloads/adjunct-lecturer-k-007-briefcase/en/adjunct-lecturer-k-007-briefcase-en-20261009-ver-001.pdf` | `adjunct-lecturer-k-007-briefcase/adjunct-lecturer-k-007-briefcase-en-20261009-ver-001.pdf` |
| `/assets/downloads/adjunct-lecturer-k-007-briefcase/en/adjunct-lecturer-k-007-briefcase-en-20261009-ver-001.epub` | `adjunct-lecturer-k-007-briefcase/adjunct-lecturer-k-007-briefcase-en-20261009-ver-001.epub` |
| `/assets/downloads/adjunct-lecturer-k-007-briefcase/ko/adjunct-lecturer-k-007-briefcase-ko-20261007-ver-001.pdf` | `adjunct-lecturer-k-007-briefcase/adjunct-lecturer-k-007-briefcase-ko-20261007-ver-001.pdf` |
| `/assets/downloads/adjunct-lecturer-k-007-briefcase/ko/adjunct-lecturer-k-007-briefcase-ko-20261007-ver-001.epub` | `adjunct-lecturer-k-007-briefcase/adjunct-lecturer-k-007-briefcase-ko-20261007-ver-001.epub` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-01/en/a-dictionary-of-galactic-extinction-part-01-en-20260929-ver-001.pdf` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-01-en-20260929-ver-001.pdf` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-01/en/a-dictionary-of-galactic-extinction-part-01-en-20260929-ver-001.epub` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-01-en-20260929-ver-001.epub` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-01/ja/a-dictionary-of-galactic-extinction-part-01-ja-20261004-ver-001.pdf` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-01-ja-20261004-ver-001.pdf` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-01/ja/a-dictionary-of-galactic-extinction-part-01-ja-20261004-ver-001.epub` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-01-ja-20261004-ver-001.epub` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-01/ko/a-dictionary-of-galactic-extinction-part-01-ko-20260929-ver-001.pdf` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-01-ko-20260929-ver-001.pdf` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-01/ko/a-dictionary-of-galactic-extinction-part-01-ko-20260929-ver-001.epub` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-01-ko-20260929-ver-001.epub` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-02/en/a-dictionary-of-galactic-extinction-part-02-en-20261004-ver-001.pdf` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-02-en-20261004-ver-001.pdf` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-02/en/a-dictionary-of-galactic-extinction-part-02-en-20261004-ver-001.epub` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-02-en-20261004-ver-001.epub` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-02/ko/a-dictionary-of-galactic-extinction-part-02-ko-20261004-ver-001.pdf` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-02-ko-20261004-ver-001.pdf` |
| `/assets/downloads/a-dictionary-of-galactic-extinction/part-02/ko/a-dictionary-of-galactic-extinction-part-02-ko-20261004-ver-001.epub` | `a-dictionary-of-galactic-extinction/a-dictionary-of-galactic-extinction-part-02-ko-20261004-ver-001.epub` |

이미지 본문, 배치, 크기, alt, 캡션과 전자책의 내용·버전·표기·다운로드 추적 속성은 변경하지 않는다. PDF/EPUB 발행 중단 정책은 그대로 적용한다. 파일 해시 동일성, R2 HTTP 응답, 실제 Pages 배포 및 사진 표시·다운로드는 별도 검증한다. 외부 도메인에서는 HTML download 속성이 무시될 수 있으므로 R2의 Content-Disposition 응답을 확인하고 필요하면 해당 전자책에 attachment 메타데이터를 설정한다. 이 설정은 현재 미완료이며 브라우저에 따라 PDF가 바로 열릴 수 있다.


## 8. 비용 및 사용량

가입 화면에서 확인한 Standard 요금 구조(2026년 12월 2일):

| 항목 | 월간 무료 사용량 | 초과 단가 |
| --- | --- | --- |
| 저장 | 10 GB-month | 0.015 USD/GB-month |
| Class A 작업 | 100만 회 | 4.50 USD/100만 회 |
| Class B 작업 | 1,000만 회 | 0.36 USD/100만 회 |
| 인터넷 송신 | 전송료 없음 | 전송료 없음 |

현재 요금과 과금 단위는 실행 시 공식 가격표에서 다시 확인한다. 공개용 및 향후 백업용 버킷의 저장·요청 사용량을 합산하여 관리한다. 별도 기능에는 별도의 요금이 있을 수 있다.

1 USD 및 10 USD 예산 알림은 설정 완료되었다. 알림은 비용 상한이나 자동 차단 기능이 아니며 즉시 통지나 사전 차단을 보장하지 않는다. 이메일 수신과 청구 가능 사용량을 확인한다. 대량 업로드, 비정상 요청, 백업 증가를 정기적으로 점검한다. 마지막 R2 화면의 버킷 크기 0 B는 실제 개체가 이미 존재하므로 총 저장 용량이 0이라는 증거로 사용하지 않는다.

GitHub Pages 방문 트래픽과 GitHub 저장소 ZIP 다운로드/Actions 사용량은 별도이다. R2 전송 무료 정책 역시 방문자의 실제 다운로드 용량을 줄이지 않는다.

## 9. GitHub 일일 자동 백업 — 계획, 미구축

작가는 주간 백업보다 매일 백업을 원한다. 제안 설정은 한국 시간 오전 5시(UTC 전날 20시), 최근 30일 보존, 변경 없는 날 생략, 실패 알림이다. 실행 시간과 보존 정책은 구축 시 확정한다. 예약 실행은 지연될 수 있으므로 매일 정확한 시각의 완료를 보장하지 않는다.

- 별도 비공개 버킷 `jin-in-seoul-backup`을 생성한다(미생성). 공개 개발 URL과 사용자 지정 공개 도메인을 연결하지 않는다. 공개 미디어 버킷 안에 백업 폴더를 두지 않는다.
- GitHub Actions에서 최신 main의 스냅샷을 압축하여 날짜 및 커밋 SHA를 구별할 수 있는 이름으로 업로드한다. 예: `Jin-in-Seoul-2026-12-02-<sha>.zip`.
- ZIP 스냅샷은 해당 시점의 소스 보존용이며 Git 전체 이력, GitHub 설정 및 R2 미디어의 완전한 백업이 아니다. 전체 이력 보존이 필요하면 별도의 Git bundle/mirror 계획을 승인받는다. 미디어는 독립 백업을 유지한다.
- 변경 생략 여부는 마지막으로 성공한 백업의 SHA를 기준으로 판단한다. 압축 파일 무결성 및 업로드 검증이 성공한 이후에만 보존 기간 초과 백업을 정리한다. 변경이 없더라도 최신 정상 백업은 유지한다.
- 백업의 실제 복원 시험을 수행한다. 실패 시 이전 정상 백업을 보존하고 GitHub Actions 알림 설정 및 실제 수신을 시험한다.
- 백업 ZIP이 100 MB라면 30개 약 3 GB라는 계산은 예시일 뿐이며 실제 ZIP 크기는 미측정이다.
- 최초 수동 실행, 예약 실행 검증, 접근 제한 및 복구 시험을 마치기 전에는 자동 백업이 가동 중이라고 보고하지 않는다.

PC나 iPad를 켜둘 필요가 없는 서버 측 자동화로 설계한다.

공식 참고: https://docs.github.com/actions

## 10. API 인증 및 보안

현재 ChatGPT는 GitHub 저장소 관리 기능을 이용할 수 있으나 R2 계정에 직접 연결된 관리 권한은 확인되지 않았다. 작가가 R2 대시보드에서 직접 파일을 올리는 방식이 현재 운영 방식이다.

자동화가 필요하면 R2 S3 호환 API의 버킷 한정 최소 권한 토큰을 사용한다. 공개 미디어와 비공개 백업의 권한을 분리한다. 접근 키와 비밀 키는 작가가 GitHub Actions Secrets에 직접 등록한다. 예시 이름은 `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`이며 실제 이름 및 엔드포인트는 구축 시 확정한다. 비밀 정보는 문서, 워크플로 소스, 채팅, 명령 출력에 남기지 않는다. 현재 토큰 발급 및 Secrets 등록은 미완료이다.

공개 버킷에 넣은 개체는 주소를 아는 외부인이 접근할 수 있으므로 공개 승인된 파일만 넣는다. 백업 코드 및 미공개 원고 등 비공개 자료를 공개 버킷에 넣지 않는다.

## 11. 장애 대응과 복구

R2 장애 시 사진 표시 또는 음악 재생이 실패할 수 있으나 문학 본문과 탐색은 독립적으로 동작하도록 유지한다. DNS를 Cloudflare로 이전하는 경우 DNS 장애가 사이트 전체에도 영향을 줄 수 있으므로 미디어 장애와 DNS 장애를 구별한다.

- 장애 범위를 GitHub Pages, DNS/HTTPS, R2 개체, CDN 캐시, HTML 링크 문제로 구분한다.
- 기존 GitHub 미디어 파일을 삭제하지 않고 이중 보존한다. R2 장애 발생 시 기존 GitHub 주소로 연결을 복구한다. 신규 R2 전용 미디어는 독립 백업과 복원 가능성을 확보한다.
- 필요한 경우 마지막 정상 커밋의 미디어 파일과 링크를 복구한다. 다른 작업을 되돌리거나 공개 사이트를 일괄 변경하지 않는다.
- GitHub 파일 상태, 실제 배포 상태, 브라우저 재생/표시 상태를 별도로 기록한다.

## 12. 다음 세션의 작업 순서

1. 최신 main 및 본 문서, ABC, 자산 관리 규정을 읽는다.
2. 현재 R2 버킷 목록과 실제 개체를 다시 확인한다. 기존 화면의 정보는 역사 기록으로 취급한다.
3. 운영용 도메인 연결은 방문자 증가 또는 전송 제한 문제가 발생할 때 검토한다. 현재 DNS와 연결 주소는 유지한다.
4. MP3 13개 주소 전환은 완료 상태이므로 중복 작업하지 않는다. 필요 시 HTTP 속성 및 파일 동일성을 별도 검증한다.
5. 기존 GitHub MP3 및 다른 기존 미디어 파일을 이중 보존한다. 삭제를 이전 절차에 포함하지 않는다.
6. 서울 사진 12개, 칼라스 사진 2개 및 PDF/EPUB 20개 주소 전환도 완료 상태이므로 중복 작업하지 않는다. 기존 GitHub 파일은 보존한다.
7. 비공개 백업 버킷, 최소 권한 API, GitHub Actions 일일 백업 및 복원 시험을 별도 작업으로 구축한다.
8. 작업마다 실제 완료 상태와 미확인 사항을 본 문서에 갱신한다.

본 문서의 최초 등록 이후 MP3 13개, 사진 14개, PDF/EPUB 20개의 연결 전환을 GitHub 소스에 반영한다. 작가는 실제 사이트의 전체 링크 정상 작동을 확인했다. 별도 세션은 배포 및 SEO 검사 성공을 보고했다. 개별 HTTP 응답의 상세 검증과 파일 해시 비교는 미완료이다. 운영용 도메인 연결과 DNS 변경은 필요 시까지 보류하고, 자동 백업은 추후 별도 구축한다. 공개 사이트의 문학적 구성과 발행 결정은 작가의 권한이다.
