## 1. Git flow 방식
(Master / Develop / Feature)
<br />
<img src="https://techblog.woowahan.com/wp-content/uploads/img/2017-10-30/git-flow_overall_graph.png" width="330px" />


## 2. branch명 규칙
```sh
feature/{issueNumber}_{featureName}
```
1. 이슈 탭에서 이슈를 생성합니다. (기능이슈 템플릿 사용)
2. 위 규칙대로 이슈 넘버를 prefix로 붙입니다.
3. 커밋 시 이슈 넘버링이 되는 것을 확인할 수 있습니다.

```bash
# 예시
> git checkout -d feature/3_login
> git commit -m '회원 로그인 구현'
> git commit log -1
[Nexters#3] 회원 로그인 구현
```

## 작업 방식 
1. 이슈 생성 
2. 브랜치 딸 때 issue number를 달아주기 
3. gitmoji 이용해 커밋 (vscode plugin 이용..)
4. PR template 사용해 PR 날리기
5. approve 후 merge
