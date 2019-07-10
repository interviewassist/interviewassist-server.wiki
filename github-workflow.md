**한 번만 해줘도 되는 작업**
```
git remote add upstream https://github.com/interviewassist/interviewassist.git
```

fork를 따 온 interviewassist/interviewassist 저장소를 upstream으로 지정합니다. 여기서 제시하는 workflow는 개발한 기능들을 Pull Request를 통해 upstream 저장소에 merge 하는 과정을 설명하고 있습니다.

---

*develop 브랜치에서 시작합니다*

먼저 `upstream` 저장소의 develop 브랜치와 로컬의 develop 브랜치의 상태를 동일하게 맞춥니다.
```
git fetch upstream develop
git rebase upstream/develop
``` 
> rebase 명령어를 사용하면 commit 히스토리를 깔끔하게 유지할 수 있습니다.

상태를 맞춰준 develop 브랜치를 `origin` 의 develop 에도 한 번 push 해 줍시다.
```
git push origin develop
```
작업을 시작할 새로운 feature 브랜치를 만듭니다.
```
git checkout -b feature/[new_feature_name]
```
기능 구현을 진행합니다. 여러 번 commit이 이루어졌다고 가정합시다.
```
git add .
git commit -m "[commit_message]"
.
.
.
git add .
git commit -m "[commit_message]"
```
> Pull Request를 날려 merge를 시도할 `upstream`의 develop 브랜치에 변경 사항이 있으면 conflict이 날 수 있으므로 로컬에서 conflict을 해결 한 다음 push 합시다.  

develop 브랜치로 이동하여 `upstream` develop 브랜치와 상태를 맞춰줍니다.
```
git checkout develop
git fetch upstream develop
git rebase upstream/develop
```
feature 브랜치로 이동하여 develop 브랜치를 merge 시켜 줍니다.
```
git checkout feature/[new_feature_name]
git merge develop
```
conflict이 발생했다면 적절히 수정한 후 한 번 commit 해 줍니다.
```
git add .
git commit -m "Fix merge conflict"
```
`origin` 저장소에 로컬 브랜치명과 동일한 브랜치로 push 해 줍니다.
```
git push origin feature/[new_feature_name]
```
github 으로 이동하면 새로운 Pull Request를 작성할 수 있는 알림이 뜹니다.  
description에 작업 내용에 대해 간단히 설명을 쓰고 assignee에 다른 팀원들을 등록합니다.  
label도 등록해 주시면 보기가 좋습니다. 😃  
팀원이 코드리뷰를 한 뒤 괜찮다는 표시 (👍) 를 하면 merge 합니다.  
commit 메시지 들을 하나로 묶으려면 squash merge를 하면 됩니다.  
`upstream`의 develop에 변경 사항이 생겼으므로 처음과 같이 fetch & rebase 를 해주고 새로운 feature 브랜치를 따서  
새로운 기능 구현을 시작하시면 됩니다.
 

