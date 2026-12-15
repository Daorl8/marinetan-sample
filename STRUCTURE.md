# STRUCTURE — marinetan-sample (마린탠 MARINE TAN)

> 배포 주소(예정): https://marinetan-sample.lgt3232.workers.dev/ · 레포 Daorl8/marinetan-sample(**비공개 · 이름 그대로**) · v0.1.0

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(뼈대 sample_base + CSS · JS 인라인) · 「Concrete Issue」 | ✅ |
| mt-concrete.webp | 콘크리트 결 512px 이음새 없는 타일(빌더 생성) | ✅ |
| mt-cover.webp | 표지 사진 1080×1350(655816956 카운터 · 핑크 네온) | ✅ |
| mt-booth1~3.webp | 부스 사진 720×1080(624283524 · 639997326 · 502952925) | ✅ |
| mt-back.webp · mt-shop.webp | 부스 안 뒷모습 1440×960 · 카운터 선반 1080×900 | ✅ |
| mt-pretendard.woff2 | Pretendard 400–800 서브셋 | ✅ |
| mt-anton.woff2 · mt-mono.woff2 | Anton · IBM Plex Mono 500 ASCII 서브셋 | ✅ |
| og-mt.jpg · favicon-mt.png | 공유 이미지 1200×630 · 아이콘 180×180 | ✅ |
| wrangler.toml | name = marinetan-sample | 설정 |
| .assetsignore | 뼈대 assetsignore.txt 그대로 | 설정 |
| CHANGELOG.md · STRUCTURE.md | 문서(배포 제외) | ❌ |
| img/ | 사장님 원본 이미지 · _원문.md (배포 제외) | ❌ |

## 페이지 구조
헤더(sticky 콘크리트 · 「MARINE TAN」 · 메뉴 5 · 카카오톡문의 / 900 미만 한글 섹션 링크 줄) → 표지(이슈 줄 · 거대 「MARINE TAN 마린탠」 · 커버 문구 3 + 카톡 · 전화 | 표지 사진) → #about(초록 · 소개 한 문장 · 포인트 4) → #menu(브라운 · 화이트 · 멜라닌 3칸 · 가격 변동 · 마린멜라 계정) → #booth(검정 · 「THE BOOTHS」 · 부스 3 + 뒷모습 · 선반) → 24H(초록 거대 숫자 · 24시간 영업 · 연중무휴) → #ask(카톡 포스터 질문 3) → #visit(주소 · 찾아가는길 · 주차 · 영업시간 · 전화 · 좌표 지도) → 푸터(짙은 초록) → 모바일 하단 바(카카오톡문의 · 전화 · 오시는길)

## 토큰
콘크리트 #D6D4CF · #C9C7C1 · 먹 #121212 · 본문 #2E2E2C · 연한 #4F4E4A · 초록 #22402F · #1A3325 · 미스트 #EDEBE6 · 네온 #FF4FD8(점 · 밑줄만) · 선 2px 검정 · 모서리 2px · --head PC 68 / 모바일 108
