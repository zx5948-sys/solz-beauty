# ssolz-효자동뷰티샵 공식 홈페이지

정적 HTML 사이트입니다. 빌드 도구 없이 폴더 그대로 배포할 수 있습니다.

## 반영된 내용
1. 배포 주소 `https://zx5948-sys.github.io/solz-beauty` 가 canonical, og:url, sitemap.xml, robots.txt, llms.txt, JSON-LD에 반영되어 있습니다.
2. 매장 전화 `010-8181-8747` 이 `contact.html`, 각 페이지 하단(footer), 모바일 하단 버튼, JSON-LD(`telephone`)에 반영되어 있습니다. 영업시간은 네이버 플레이스 연결로 되어 있습니다.
3. 실제 시술 사진이 준비되면 분위기 이미지 영역(`.ph`)을 `<img src="..." alt="전주 LED 속눈썹연장 시술 사진">` 로 교체하세요.

## GitHub Pages 무료 배포
1. github.com 가입 후 새 저장소(repository)를 만듭니다. (예: `solz-beauty`, Public)
2. 이 폴더의 파일 전체를 저장소에 업로드합니다. (Add file → Upload files)
3. 저장소 Settings → Pages → Branch를 `main`, 폴더를 `/ (root)`로 선택하고 저장합니다.
4. 잠시 후 `https://zx5948-sys.github.io/solz-beauty/` 주소로 접속됩니다. HTTPS가 자동 적용됩니다.
5. 나중에 자체 도메인을 사면 Settings → Pages → Custom domain에 연결할 수 있습니다.

## 구글 서치콘솔 등록
1. search.google.com/search-console 접속 → 속성 추가 → URL 접두어에 배포 주소 입력
2. 소유권 확인: HTML 파일 업로드 방식이면 받은 파일을 이 폴더에 넣고 다시 업로드하세요.
3. 왼쪽 메뉴 Sitemaps → `sitemap.xml` 제출

## 네이버 서치어드바이저 등록
1. searchadvisor.naver.com 접속 → 웹마스터 도구 → 사이트 등록에 배포 주소 입력
2. 소유권 확인: HTML 파일 업로드 또는 메타태그 방식 중 하나로 진행
3. 요청 → 사이트맵 제출에 `배포주소/sitemap.xml` 입력
4. 수집 요청으로 메인 페이지를 먼저 등록하면 색인이 빨라집니다.

## 수정 방법
- 글 수정: 해당 `.html` 파일을 메모장/편집기로 열어 텍스트만 바꾸고 다시 업로드하세요.
- 색상·디자인: `assets/style.css` 상단의 색상 변수(--ivory, --beige, --char 등)를 바꾸면 전체에 반영됩니다.
- 메뉴: 각 HTML 상단 `<nav class="menu">` 부분을 수정하세요. (모든 페이지에 동일하게 적용)
- 서비스 추가: `service-*.html` 중 하나를 복사해 내용과 파일명을 바꾸고, `index.html` 카드와 `sitemap.xml`에 추가하세요.

## 파일 구성
- index.html 메인 / about.html 소개 / led.html LED 시그니처 / nail.html 네일 전용
- service-*.html 서비스별 페이지 7개 / academy.html 교육 / faq.html FAQ / contact.html 위치·예약
- assets/style.css, assets/main.js
- sitemap.xml, robots.txt, llms.txt (AI 검색 안내 파일)
