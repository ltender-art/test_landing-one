# 향동원부동산중개 — 공식 홈페이지

고양시 덕양구 향동동에서 운영하는 공인중개사 사무소 **향동원부동산중개**의 공식 홈페이지입니다.
Apple Store KR(`apple.com/kr/store`) 스타일의 밝은 톤(`#f5f5f7` 배경 · 흰 카드 · `#0071e3` 포인트)으로 구성했습니다.
카테고리 아이콘 6개만 애플 스토어 `스토어` 의 딥 버건디(`#7D1230`)를 씁니다.
GitHub Pages로 배포되며, 빌드 과정 없이 `index.html` 한 파일로 동작합니다.

- 배포 주소: https://ltender-art.github.io/test_landing-one/
- 매물 브리핑 시스템: https://ltender-art.github.io/bdmmj-brief/
- 네이버 블로그: https://blog.naver.com/ltender

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 홈페이지 본문 (HTML + CSS + 구조화 데이터 포함) |
| `assets/` | 매물·프로필 이미지 (아래 표 참고) |
| `robots.txt` | 검색·AI 크롤러 허용 및 사이트맵 위치 안내 |
| `sitemap.xml` | 사이트맵 |
| `og.png` | 카카오톡·문자 공유 시 미리보기 이미지 (1200×630) |
| `favicon.svg`, `apple-touch-icon.png` | 파비콘, 홈 화면 아이콘 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 그대로 배포 |

### assets 이미지

| 파일 | 성격 |
| --- | --- |
| `seongsa-exterior.jpg` / `seongsa-exterior-wide.jpg` / `seongsa-parking.jpg` / `seongsa-deck.jpg` | **성사동 매물 실제 사진** (블로그 이미지에서 글자·주소 표기를 제외한 사진 영역만 잘라 사용) |
| `card-conversion.jpg`, `card-factory.jpg`, `card-factopia.jpg` | **임시 이미지** — 페이지에 `※ 임시 이미지 (실제 사진 교체 예정)` 캡션이 붙어 있음 |
| `briefings/2026-12-w2.jpg` `2026-12-w1.jpg` `2026-11-w4.jpg` `2026-11-w2.jpg` | **주간 부동산·경제 브리핑 인포그래픽** — 게시판 행을 누르면 라이트박스로 전체 이미지가 열림 |

**대표 인물 사진은 넣지 않았습니다.** AI로 만든 인물 사진이 실제 대표 사진처럼 보이던 문제를 없애고, 히어로 카드를 이름·직함·등록번호로 보여 주는 명함형으로 바꿨습니다. 실제 사진이 준비되면 `assets/profile-kim.jpg`로 올리고 `index.html`의 주석 처리된 `sp-photo` 이미지를 풀면 그대로 적용됩니다(원형 52px로 잘림).

> 임시 이미지 원본(PNG)은 저장소 밖 `promo/홈페이지-임시이미지-원본/`에 있습니다.

## 수정할 때 손대는 곳

1. **매물 바꾸기** — `<!-- 카드 1 -->` ~ `<!-- 카드 4 -->` 블록 (`card-title`, `card-price`, `card-specs`, 블로그 링크)
2. **전화번호** — `010-6490-6053`, `02-3158-3303` 문자열 전체 바꾸기
3. **브리핑·뉴스 게시판** — `#briefing` 섹션의 세 보드
   - 그룹 A `#weekly-briefing`: 주간 브리핑 행(`data-img` 경로·제목·키워드)
   - 그룹 B `#today-news`: `<!-- DAILY_NEWS_START -->` ~ `<!-- DAILY_NEWS_END -->` 사이만 고치면 매일 자동 갱신 가능
   - 그룹 C `#blog-column`: 네이버 블로그 칼럼 링크
4. **대표 사진 넣기** — `assets/profile-kim.jpg`로 사진을 올리고 `index.html` 히어로 카드의 `sp-photo` 주석을 풀면 됩니다. 그때는 명함형 이니셜 뱃지 `sp-monogram`을 지웁니다.
5. **모바일 구분선·테두리** — `index.html` CSS 맨 끝 `모바일(≤768px) 구분·테두리 강화` 블록 한 곳에서 카드 테두리·섹션 구분선·표 행 선을 모두 조절합니다(PC 화면에는 적용되지 않음).

## 표기 원칙 (꼭 지킬 것)

- 매물의 **상세 지번·도로명 주소와 네이버 매물번호는 표기하지 않습니다.** 성사동 매물은 `고양시 덕양구 성사동`까지만 씁니다.
  (사무소 주소 `경기도 고양시 덕양구 꽃마을로 68 로데오프라자 107호 (향동동 522)`만 전체 표기)
- 확인되지 않은 거래 건수·후기·수치는 넣지 않습니다.
- 실제 사진이 아닌 이미지에는 `※ 임시 이미지 (실제 사진 교체 예정)` 캡션을 유지합니다.

## 법정 표시 사항 (공인중개사법 제18조의2)

푸터에 아래 정보를 항상 유지합니다.

- 상호: 향동원부동산중개
- 대표자: 김성운
- 중개사무소 개설등록번호: 제41281-2025-00106호
- 소재지: 경기도 고양시 덕양구 꽃마을로 68 로데오프라자 107호 (향동동 522)
- 연락처: 010-6490-6053 / 02-3158-3303

## 배포 방법

GitHub Pages 배포 소스는 **`gh-pages` 브랜치**로 설정되어 있습니다.
수정한 내용은 `main`과 `gh-pages` 두 곳에 모두 올려야 사이트에 반영됩니다.

```
git add -A
git commit -m "매물 업데이트"
git push origin main
git push origin main:gh-pages
```

반영까지 보통 30초~1분 걸립니다.

## 검색 노출

- 네이버 서치어드바이저, 구글 서치콘솔에 `https://ltender-art.github.io/test_landing-one/` 등록 후 `sitemap.xml` 제출
- 구조화 데이터(`RealEstateAgent`, `FAQPage`)를 고치면 구글 리치 결과 테스트에서 확인
