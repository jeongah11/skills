---
name: studylog
description: Organize today's learning into a clean, blog-style Korean markdown file for later review, then save it to the Desktop. Use when the user invokes /studylog to write up study notes.
---

사용자가 오늘 배운 내용을 나중에 복습할 수 있도록, 아래 서식에 맞춰 깔끔한 블로그 글로 정리하고 바탕화면에 md 파일로 저장한다.

## 입력 받기

정리할 내용은 세 가지 중 아무 형태로든 들어올 수 있다.

- 프롬프트에 붙여넣은 텍스트
- 파일 경로 — 그 파일을 읽어서 정리
- 현재 대화 내용

## 저장

- 위치: `C:\Users\Har16\Desktop\` (바탕화면 최상위)
- 파일명: `YYYYMMDD_주제.md` (예: `20260723_react.md`). 날짜는 오늘 날짜, 주제는 내용에서 뽑은 짧은 영어 키워드.
- 같은 이름의 파일이 이미 있으면 덮어쓰기 전에 사용자에게 물어본다 (덮어쓰기 / 다른 이름).

## 정리 규칙

- 내용은 요약하거나 생략하지 않는다. 단, 중복된 부분은 생략 가능하다.
- 보기 좋고 깔끔하게 다듬되 배운 내용 자체는 다 담는다.
- 섹션에 넘버링(01., 02.)을 붙이지 않는다 — 첨삭하기 편하도록.
- 요청 내용에 첨부된 파일명은 결과물에 언급하지 않는다.
- 예시 코드에서 불필요한 부분은 삭제한다 (예: `print("======")` 같은 구분선 출력).
- 기술 용어·코드·API 이름은 영어 그대로 둔다.
- 정리 내용에 링크(참고 링크, 문서·라이브러리·공식 홈페이지 이름 등)가 있는데 URL이 빠져 있으면, 아는 범위에서 실제 URL을 찾아 연결한다. 단 확실하지 않은 주소는 추측해서 붙이지 않는다 — 깨진 링크보다 텍스트만 두는 편이 낫다.
- 링크는 클릭 시 새 탭으로 열리도록 markdown 링크(`[텍스트](url)`) 대신 HTML 앵커 태그로 쓴다: `<a href="url" target="_blank" rel="noopener noreferrer">텍스트</a>`.
- Claude에게 물어봤던 Q&A는 사용자가 "그것도 같이 정리해줘"라고 요청할 때만 포함한다. 포함할 때는 별도 섹션으로 두지 말고 관련 내용에 자연스럽게 첨가한다. 단순 실행 에러에 대한 문답은 삭제한다.
- 문체는 `~이다 / ~임 / ~함`을 섞어 쓰고, 같은 어미를 연달아 반복하지 않는다.

## 서식

참고 스타일은 아래와 같다.

**맨 위 제목** — `# [카테고리] 제목`. 카테고리는 내용에서 판단한다 (예: `[React]`, `[Python]`). 제목 밑에 한 줄 요약은 넣지 않는다.

**섹션 구분** — `---`

**섹션 제목** — `## 이모지 제목`. 주제에 맞는 이모지 + 제목만 쓴다 (숫자 없이).

**코드** — 언어 태그를 단 코드블록 + 한국어 주석.

```jsx
const [count, setCount] = useState(0)  // [현재값, 업데이트함수] = useState(시작값)
```

**표** — 아래처럼 inline style을 단 HTML 표를 쓴다. 열 개수는 내용에 맞게 정한다 (여러 열 허용).

```html
<table style="border-collapse: collapse; width: 100%;">
  <thead>
    <tr style="background-color: #f5f5f5;">
      <th style="border: 1px solid #aaaaaa; padding: 8px;">열1</th>
      <th style="border: 1px solid #aaaaaa; padding: 8px;">열2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #aaaaaa; padding: 8px;">값1</td>
      <td style="border: 1px solid #aaaaaa; padding: 8px;">값2</td>
    </tr>
  </tbody>
</table>
```

**콜아웃** — `> 💡`, `> ⚠️` 는 정말 중요한 포인트에만 쓴다. 너무 자주 쓰지 않는다.

**강조** — 옳은 예 / 틀린 예는 ✅ / ❌ 로 표시한다.
