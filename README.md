# mxoo11.github.io

GitHub Pages 사용자 사이트(`https://mxoo11.github.io/`)의 루트 저장소입니다.

- 실제 콘텐츠(스펙노트 비교 사이트)는 프로젝트 저장소 `mxoo11/windmill011`의 `gh-pages` 브랜치에서 `https://mxoo11.github.io/windmill011/`로 게시됩니다.
- 이 저장소의 `index.html`은 루트 주소로 들어온 방문자를 안내하는 한 페이지이며, **네이버 서치어드바이저 소유확인 메타 태그**(`naver-site-verification`)를 담고 있습니다.

## 배포

    git init
    git add -A
    git commit -m "Add root landing page with Naver site verification"
    git branch -M main
    git remote add origin https://github.com/mxoo11/mxoo11.github.io.git
    git push -u origin main

푸시 후 GitHub 저장소 Settings → Pages 에서 Source 를 `Deploy from a branch`, Branch 를 `main` / `/ (root)` 로 설정하면 1~2분 뒤 `https://mxoo11.github.io/` 에 게시됩니다.
