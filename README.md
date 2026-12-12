# 저축필승

남색 톤의 개인 자산관리 웹앱입니다. 휴대폰 홈 화면에 설치(PWA)할 수 있고, 한 번 연 뒤에는 인터넷 없이도 열립니다.
모든 거래·자산·보험·대출·카드 정보는 지어낸 샘플이며, 계좌번호나 비밀번호를 받는 칸은 없습니다.

## 화면 바로 열기
`?s=home|ledger|asset|rank|insure|loan|card` 또는 `#ledger` 같은 주소로 화면 하나를 바로 엽니다.
`?demo=1`(또는 `#demo`)이면 홈 → 자산 차트 → 가계부 → 카드 추천 → 또래 순위 → 대출 금리 인하까지 약 24초 동안 자동 재생됩니다.

## 파일
- `public/index.html` 앱 전체(샘플 데이터가 안에 들어 있음)
- `public/data/sample.json` 홍길동 3개월치 샘플 거래 120건
- `public/manifest.webmanifest`, `public/sw.js`, `public/icons/` 설치와 오프라인 실행용

## 로컬에서 실행
```
cd public && python3 -m http.server 8080
```
브라우저에서 http://localhost:8080 을 엽니다. 서비스 워커는 http(s)로 열 때만 동작합니다.

## 배포
Cloudflare Workers(정적 파일 전용)로 배포합니다. `wrangler.jsonc`가 `public/` 폴더만 내보내며, 빌드 명령은 없고 배포 명령은 `npx wrangler deploy`입니다. main에 올리면 자동으로 다시 배포됩니다.

정적 파일뿐이라 GitHub Pages, Netlify, Cloudflare Pages, Vercel 어디에나 그대로 올리면 됩니다. 설치 기능은 https 주소에서만 켜집니다.
