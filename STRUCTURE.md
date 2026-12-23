# STRUCTURE — bonyeon-sample (본연에스테틱 BONEYEON)

배포: https://bonyeon-sample.lgt3232.workers.dev/ (Cloudflare Workers · 정적 자산)

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(CSS · JS 인라인) · 방향성 A 「Ivory Bridal」 | ✅ |
| bn-hero1 · 2 · 3.webp | 히어로 슬라이드 880×1100 | ✅ |
| bn-svc-line · detox · face.webp | 웨딩케어 서비스 카드 840×630 | ✅ |
| bn-when.webp | 관리시기 880×1100(4:3로 보임) | ✅ |
| bn-ba-{line,back,arm,face}-{b,a}.webp | 전후 4쌍 660×880(b = 전 · a = 후) | ✅ |
| bn-room-hall · bn-room-mirror.webp | 오시는 길 룸 사진 880×1100 | ✅ |
| bn-hero · bn-d100 · bn-room2 · bn-room3.webp | v0.2까지 쓰던 사진 → .assetsignore | ❌ |
| _old/build_img.py | 사진 자르기(원본 파일 번호 · 위치) | ❌ |
| bn-mark-ink-v01.png · bn-mark-w-v01.png | 사장님 로고 모노그램 추출(213×360 · 잉크 / 흰색) | ✅ |
| bn-bellefair-v01.woff2 | Bellefair 영문 서브셋(ASCII + · – — ’ “ ”) | ✅ |
| bn-pretendard-v03.woff2 | Pretendard 400–700 서브셋(v02 글자 + v0.2 새 문구 + ASCII · R-99) | ✅ |
| bn-pretendard-v02.woff2 | 옛 폰트 · 레포에 남아 있음 → .assetsignore로 비공개(R-160) | ❌ |
| og-bn-v01.jpg | 공유 이미지 1200×630 | ✅ |
| favicon-bn-v01.png | 파비콘 180×180 (아이보리 바탕 모노그램) | ✅ |
| wrangler.toml | name = bonyeon-sample | 설정 |
| .assetsignore | .git · 문서 · img/ · _old · bn-pretendard-v02 제외 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조 (v0.3.0)
헤더(sticky · 모노그램 + BONEYEON · 메뉴 5개 + 네이버 예약 · 모바일 한 줄 메뉴, 400px 아래 「위치」) → 히어로(문구 + 사진 슬라이드 · 점 버튼) → #care 웨딩케어(인용 3 · 서비스 3 · 마무리) → #when 관리시기(D-180/90/60 · 추천 → #program) → #change 전후변화(전후 4쌍 슬라이드 · 후기 4 · 네이버 리뷰 버튼) → #program 프로그램(웨딩 패키지 3 · 첫방문 체험가 3) → #visit 오시는 길(룸 사진 2 · 캡션 · 정보표 · 구글 지도) → 푸터 → 모바일 하단 바(네이버 예약 · 카톡 상담 · 전화)

## 토큰
ivory #FBF7F1 · white · cream #F3EADF · champ #B89A72(선) · toffee #7A5C3A · ink #3A2F26 · soft #6B5E52 · 모서리 2px
