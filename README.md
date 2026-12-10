# Song Ho — Portfolio

Hooh Books의 일러스트레이터 **Song Ho(송은혜)** 포트폴리오 홈페이지입니다.
GitHub Pages로 무료 호스팅되며, 작품과 글은 `data/portfolio.json` 하나에서 읽어옵니다.

## 주소

- 홈페이지: https://songho33335.github.io/
- 관리자: https://songho33335.github.io/admin/

## 직접 수정하는 방법 (관리자 페이지)

1. https://songho33335.github.io/admin/ 을 연다 (휴대폰·컴퓨터 모두 가능).
2. 처음 한 번만 GitHub 토큰을 붙여넣어 연결한다.
   - 토큰 만들기: https://github.com/settings/personal-access-tokens/new
   - Repository access → Only select repositories → `songho33335.github.io`
   - Permissions → Repository permissions → **Contents: Read and write**
3. 그림 추가 / 순서 바꾸기 / 글 고치기 → **저장하고 반영**.
4. 30~60초 뒤 홈페이지 새로고침하면 반영되어 있습니다.

토큰은 그 브라우저에만 저장되고 사이트에는 남지 않습니다.

## 구조

```
index.html                 홈페이지 (디자인/레이아웃)
data/portfolio.json        작품·글 데이터 (관리자 페이지가 고치는 파일)
data/portfolio.default.js  위 파일의 기본값 (불러오기 실패 시 대체용)
assets/                    작품 이미지
admin/index.html           관리자 페이지
```

디자인을 손대려면 `index.html`의 `<style>` 블록을, 내용을 바꾸려면 관리자 페이지를 쓰면 됩니다.
실수로 지운 내용은 GitHub의 커밋 기록(History)에서 되돌릴 수 있습니다.
