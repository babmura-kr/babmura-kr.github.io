# 밥무라 최저가 링크모음 (유튜브 @할미밥상쇼츠)

- 고정 주소: **https://babmura-kr.github.io/**
- 깃허브 저장소: `babmura-kr/babmura-kr.github.io` (main 브랜치 = 배포되는 내용)
- 원본 디자인: muse.ai 의 '할미밥상 링크모음' 페이지를 그대로 옮긴 것

## 파일

| 파일 | 무엇 | 고칠 일 |
|---|---|---|
| `index.html` | 화면·디자인(CSS)·동작(스크립트) | 거의 없음 |
| `data.js` | 영상·쿠팡 링크·재료 목록·오늘의 궁금증 | **내용은 여기만 고치면 됨** |
| `assets/halmi-table.webp` | 상단 밥상 일러스트 | |
| `assets/halmi-profile.webp` | 할머니 프로필 이미지 | |

## 새 영상 + 쿠팡 링크 추가하는 법

1. GitHub에서 이 저장소의 `data.js` 를 열고 오른쪽 위 연필 아이콘(Edit this file)을 누른다.
2. `videos: [` 바로 아래에 아래 블록을 복사해서 채워 넣는다 (맨 위 = 가장 최신 영상).
3. 오른쪽 위 **Commit changes** → 초록 버튼(Commit changes)을 누르면 1~2분 안에 https://babmura-kr.github.io/ 에 반영된다.

```js
    {
      title: "동지 팥죽",
      desc: "한 줄 소개 문구 (할머니 말투로)",
      youtube: "https://www.youtube.com/shorts/영상ID",
      kicker: "",   // 비워두면 "두 번째 영상 · 재료 4개 최저가 링크" 처럼 자동
      items: [
        { initial: "팥", name: "국산 팥 1kg", price: "12,900원", link: "https://link.coupang.com/a/...." },
        { initial: "찹", name: "찹쌀가루 500g", price: "4,980원", link: "https://link.coupang.com/a/...." }
      ]
    },
```

- `initial` 은 카드 왼쪽 동그란 칸에 들어가는 한 글자(상품 이름 첫 글자를 쓰면 됨).
- `price` 는 "확인 가격" 으로 표시되는 값. 모르면 빼도 된다.
- `link` 에 쿠팡파트너스 링크를 넣는다. 빼면 "쿠팡 최저가 링크 준비 중" 으로 표시된다.

## 재료·도구 목록(38개)에 링크 달기

`data.js` 의 `items: [` 안에서 해당 항목을 찾아 `link: "https://link.coupang.com/a/...."` 한 줄을 추가한다.

```js
{ cat: "주방식기", name: "뚝배기", badge: "영상 속 그거", tip: "...", link: "https://link.coupang.com/a/...." },
```

## 오늘의 궁금증 고치기 / 늘리기

`data.js` 의 `faqs: [` 안의 항목을 고치거나 복사해서 늘린다.
`body` 안에는 `<b>굵게</b>` 같은 간단한 HTML을 쓸 수 있고, `link` 를 비우면 유튜브 채널로 연결된다.

## 고칠 때 주의

- 문장 안에 큰따옴표(`"`)를 쓸 때는 `\"` 처럼 앞에 역슬래시를 붙이거나 `'작은따옴표'` 로 감싼다.
- 항목 사이 쉼표(`,`)를 빠뜨리면 페이지 내용이 비어 보인다. 고친 뒤 페이지를 새로고침해서 확인할 것.
- `index.html` 의 CSS(디자인)는 원본 그대로이니 되도록 건드리지 않는다.

## 배포

- `main` 브랜치에 커밋/업로드되면 GitHub Pages가 자동으로 다시 올린다(보통 1~2분).
- GitHub 계정: `babmura-kr` (가입 이메일 `gjwnsgus0907@gmail.com`, 비밀번호는 Pickle 볼트 `github.com` 에 저장)
- 배포 설정: Settings → Pages → Source: Deploy from a branch → `main` / `(root)`
