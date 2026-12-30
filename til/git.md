# Git과 GitHub

Git은 파일이 바뀐 기록을 남기는 도구이고, GitHub은 그 저장소를 올려 두는 곳이다.

## PR로 올리기
PR을 써도 push는 한다. `main`에 바로 push하지 않고, 다른 브랜치를 push한 뒤 `main`에 합쳐 달라고 요청하는 것이 PR이다.

```bash
git switch -c docs/git-note      # 브랜치를 만들고 옮겨 가기
git add til/git.md               # 커밋할 파일 고르기
git commit -m "docs: Git 정리 추가"
git push -u origin docs/git-note # 브랜치 올리기
```

그다음 GitHub에서 PR을 만들고, 바뀐 내용을 확인한 뒤 합친다. 합치기 전에 같은 브랜치에 push하면 PR에도 반영된다.
합친 뒤에는 내 컴퓨터에서 `git switch main`, `git pull`로 최신 상태를 받는다.

## 승인과 합치기는 다르다
승인을 누르면 합쳐지는 줄 알았는데 서로 다른 동작이었다.

| | 승인 (Approve) | 합치기 (Merge) |
|---|---|---|
| 뜻 | 내용을 봤고 괜찮다는 리뷰 | `main`에 실제로 넣기 |
| 하는 사람 | PR을 만든 사람이 아닌 다른 사람 | 저장소에 쓰기 권한이 있는 사람 (본인도 가능) |

GitHub의 브랜치 규칙에서 PR을 필수로 정하면 `main`에 바로 push할 수 없다.
이때 필요한 승인 수를 1로 두면 혼자 쓰는 저장소에서는 승인해 줄 사람이 없다. 그래서 0으로 둔다.

## 두 컴퓨터에서 이어서 작업하기

```text
컴퓨터 A: 커밋 → push → GitHub → pull → 컴퓨터 B
```

- 시작할 때 `git pull`, 끝낼 때 커밋하고 `git push`를 한다. push하지 않은 것은 다른 컴퓨터에서 볼 수 없다.
- 두 곳에서 같은 부분을 고치면 충돌이 날 수 있다. 한쪽에서 push한 뒤 다른 쪽에서 시작한다.

## 저장소 안에 저장소가 있으면

```text
practice/        ← 저장소 A
├── .gitignore   ← wiki/ 라고 적는다
└── wiki/        ← 저장소 B
```

A는 `wiki/` 안의 파일을 올리지 않는다. 그대로 `git add`를 하면 B의 어느 커밋인지만 기록되고 파일은 들어가지 않는다.
이 기록도 남지 않게 A의 `.gitignore`에 `wiki/`를 적는다. B는 `wiki/` 안에서 따로 커밋하고 push한다.

## 올리지 않을 것
- `.gitignore`는 아직 커밋하지 않은 파일에만 통한다. 이미 올린 파일은 `git rm --cached 파일`로 빼야 한다.
- 파일을 지우고 커밋해도 예전 커밋에는 남는다. 비밀번호는 처음부터 올리지 않고, 올렸다면 비밀번호를 바꾼다.
- GitHub은 100MiB가 넘는 파일을 받지 않는다. 데이터는 받는 방법을, VM은 설치 명령을 README에 적는다.

## worktree: 브랜치 두 개를 동시에 열기
한 폴더에서는 브랜치를 한 번에 하나만 열 수 있다. 브랜치를 바꾸면 폴더의 파일도 그 브랜치 내용으로 바뀐다.
작업 두 개를 함께 할 때는 다른 폴더에 브랜치를 하나 더 연다. 커밋 기록은 두 폴더가 함께 쓴다.

```bash
git worktree add -b docs/sql ../wiki-sql   # 새 브랜치를 새 폴더에 열기
git worktree list                          # 열린 폴더 보기
git worktree remove ../wiki-sql            # 끝나면 폴더 정리
```

같은 브랜치를 두 폴더에서 동시에 열 수는 없다. 작업을 하나만 하면 worktree는 필요 없다.

## 참고
[PR 승인](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews), [큰 파일 제한](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github), [gitignore](https://git-scm.com/docs/gitignore), [git worktree](https://git-scm.com/docs/git-worktree)

---
[목차로](../README.md)
