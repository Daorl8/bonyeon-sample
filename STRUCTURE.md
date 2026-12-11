# STRUCTURE — bonyeon-sample (본연에스테틱 BONEYEON)

배포: https://bonyeon-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) · 방향성 A 「Ivory Bridal」 | ✅ |
| bn-hero.webp | 히어로 880×1100 (img 509713710… 웨딩드레스 · 부케) | ✅ |
| bn-d100.webp | D-100 880×1100 (img 583320134… 베일 · 드레스) | ✅ |
| bn-room1.webp · bn-room2.webp | 프라이빗 룸 880×1100 (img 491465437… · 497803493…) | ✅ |
| bn-mark-ink-v01.png · bn-mark-w-v01.png | 사장님 로고 모노그램 추출(213×360 · 잉크 / 흰색) | ✅ |
| bn-bellefair-v01.woff2 | Bellefair 영문 서브셋(ASCII + · – — ’ “ ”) | ✅ |
| bn-pretendard-v01.woff2 | Pretendard 400–700 서브셋(화면 글자 + ASCII 전부 · R-99) | ✅ |
| og-bn-v01.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-bn-v01.png | 파비콘 180×180 (아이보리 바탕 모노그램) | ✅ |
| wrangler.toml | name = bonyeon-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky · 모노그램 + BONEYEON · 네이버 예약) → 히어로(문구 + 드레스 사진 이중 테두리) → #care → #dress → #d100 → #price → #room → #visit(정보표 · 구글 지도 좌표 핀) → 푸터 → 모바일 하단 바(네이버 예약 · 카톡 상담 · 전화)

## 토큰
ivory #FBF7F1 · white · cream #F3EADF · champ #B89A72(선) · toffee #7A5C3A · ink #3A2F26 · soft #6B5E52 · 모서리 2px
