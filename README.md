# mxoo11.github.io

GitHub Pages 사용자 사이트(`https://mxoo11.github.io/`)의 루트 저장소입니다.

- 스펙노트 비교 사이트는 **Cloudflare Pages** 로 옮겼습니다 → https://specnote.pages.dev/
- 이 저장소의 `index.html`은 루트 주소로 들어온 방문자를 새 주소로 안내하는 한 페이지이며, **네이버 서치어드바이저 소유확인 메타 태그**(`naver-site-verification`)를 담고 있습니다.
- 예전 주소(`https://mxoo11.github.io/windmill011/`)는 소스 저장소가 비공개로 전환되면서 함께 닫혔습니다.

## 배포

    git add -A
    git commit -m "루트 안내 페이지: 스펙노트 주소를 specnote.pages.dev 로 변경"
    git push origin main

푸시 후 GitHub 저장소 Settings → Pages 에서 Source 를 `Deploy from a branch`, Branch 를 `main` / `/ (root)` 로 설정하면 1~2분 뒤 `https://mxoo11.github.io/` 에 게시됩니다.
