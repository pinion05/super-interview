# Interview file

discovery 라운드마다 질문, 사용자 답변, 해석/결정, 남은 ambiguity를 누적하는 process artifact다. canonical design artifact는 여전히 spec이다.

## 초기화

첫 실제 discovery 질문을 던지기 전에 interview file을 만든다.

기본 경로:
`docs/super-interview/interviews/YYYY-MM-DD-<topic>-interview.md`

운영 규칙:
- 첫 질문 전에 metadata, baseline, 현재 목표를 먼저 적는다.
- 질문을 하나 던질 때마다 그 질문 문구를 즉시 append한다.
- 사용자가 답하면 그 답변을 요약/정규화하지 않은 형태에 가깝게 append한다.
- 그 다음 `해석/결정`과 `남은 ambiguity`를 짧게 append한 뒤에만 다음 질문으로 넘어간다.
- 사용자가 전제를 교정하거나 주제를 변경하면, 그 사실도 interview file에 명시적으로 남긴다.

## 권장 interview file 구조

```md
# Interview Log: {title}

## Metadata
- Mode: quick | standard | deep
- Type: greenfield | brownfield
- Baseline: {target repo/worktree/branch}
- Topic: {topic}

## Round 1
### Question
...

### User Answer
...

### Interpretation / Decision
...

### Remaining Ambiguity
...

## Round 2
...
```

운영 원칙:
- 한 질문-한 답변이 하나의 round다.
- 질문을 보낸 직후 `Question`을 먼저 적고, 답변 수신 후 `User Answer`를 추가한다.
- agent가 다음 질문으로 넘어가기 전에 `Interpretation / Decision`과 `Remaining Ambiguity`를 반드시 채운다.
- 최종 spec으로 수렴된 내용과 인터뷰 로그는 모순되면 안 된다.
