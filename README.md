# 향동원부동산중개 — 공식 홈페이지

고양시 덕양구 향동·덕은·창릉 권역 공인중개사 사무소 **향동원부동산중개**의 공식 홈페이지입니다.
GitHub Pages로 배포되며, 빌드 과정 없이 `index.html` 한 파일로 동작합니다.

- 배포 주소: https://ltender-art.github.io/test_landing-one/
- 매물 브리핑 시스템: https://ltender-art.github.io/bdmmj-brief/

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 홈페이지 본문 (HTML + CSS + 구조화 데이터 포함) |
| `robots.txt` | 검색·AI 크롤러 허용 및 사이트맵 위치 안내 |
| `sitemap.xml` | 사이트맵 |
| `og.png` | 카카오톡·문자 공유 시 미리보기 이미지 (1200×630) |
| `favicon.svg`, `apple-touch-icon.png` | 파비콘, 홈 화면 아이콘 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 그대로 배포 |

## 수정할 때 손대는 곳

`index.html` 안에서 아래 항목만 바꾸면 됩니다.

1. **매물 바꾸기** — `<!-- ===================== 추천 매물 =====================` 아래 `listing` 블록
   (제목, 보증금·월세, 면적, 네이버 매물번호, 링크 3곳)
2. **전화번호** — `010-6490-6053`, `02-3158-3303` 문자열 전체 바꾸기
3. **5대 전문 분야** — `fields` 목록의 각 `li` 항목

## 법정 표시 사항 (공인중개사법 제18조의2)

푸터에 아래 정보를 항상 유지합니다.

- 상호: 향동원부동산중개
- 대표자: 김성운
- 중개사무소 개설등록번호: 제41281-2025-00106호
- 소재지: 경기도 고양시 덕양구 향동동 522 로데오프라자 107호
- 연락처: 010-6490-6053 / 02-3158-3303

## 배포 방법

GitHub Pages 배포 소스는 현재 **`gh-pages` 브랜치**로 설정되어 있습니다.
(저장소 Settings → Pages에서 확인할 수 있습니다.)

그래서 수정한 내용은 `main`과 `gh-pages` **두 곳에 모두** 올려야 사이트에 반영됩니다.

```
git add -A
git commit -m "매물 업데이트"
git push origin main
git push origin main:gh-pages
```

두 번째 줄이 사이트에 실제로 반영되는 단계이고, 반영까지 보통 30초~1분 걸립니다.

> Settings → Pages → Source를 **Deploy from a branch → `main` / (root)** 로 바꾸면
> `main`에 push하는 것만으로 배포됩니다. 바꿔 두시면 위 두 줄 명령이 한 줄로 줄어듭니다.

## 검색 노출

- 네이버 서치어드바이저(https://searchadvisor.naver.com)와 구글 서치콘솔(https://search.google.com/search-console)에
  `https://ltender-art.github.io/test_landing-one/` 주소를 등록하고 `sitemap.xml`을 제출하면 색인 생성이 빨라집니다.
- 사이트 구조화 데이터(`RealEstateAgent`, `FAQPage`)를 고치면 구글 리치 결과 테스트에서 확인할 수 있습니다.
