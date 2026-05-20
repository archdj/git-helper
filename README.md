# git-helper

Git 작업을 도와주는 Claude Code 스킬.

커밋, 브랜치, 머지, push/pull, 실수 복구 등 Git 관련 질문을 하면 안전한 명령어를 선택해서 안내해줍니다.

## 설치

```bash
npx skills@latest add archdj/git-helper
```

## 트리거

`commit`, `branch`, `merge`, `push`, `rebase`, `conflict`, `stash` 등 Git 관련 키워드 언급 시 자동 작동.
