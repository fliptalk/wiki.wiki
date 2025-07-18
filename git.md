### git .bash_profile
```
#!/bin/bash

# Show git branch name
force_color_prompt=yes
color_prompt=yes
parse_git_branch() {
 git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
}
if [ "$color_prompt" = yes ]; then
 PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[01;31m\]$(parse_git_branch)\[\033[00m\]\$ '
else
 PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w$(parse_git_branch)\$ '
fi
unset color_prompt force_color_prompt

alias ll='ls -al --color=auto'

set -o vi
```


### git add 취소하기, git commit 취소하기, git push 취소하기
- https://gmlwjd9405.github.io/2018/05/25/git-add-cancle.html

### git branch 관리 
- [Vincent Driessen](https://nvie.com/about/) : A successful Git branching model
- git pull --rebase 로 커밋 깔끔하게 정리 : https://jusths.tistory.com/60, https://jasonspace.tistory.com/11
- `삭제할 브랜치를 머지할 때는 반드시 git merge --squash BRANCH_NAME 으로 할것. 그렇지 않으면 브랜치 삭제해도 그래프가 남음`
- 로컬 브랜치 리모트로 푸시 전에 리베이스로 스쿼시 : git rebase -i HASH_CODE  // HASH_CODE 이전까지 커밋 머지
- 최신 development 의 내용을 feature로 merge 함
- feature 브랜치를 development 나 master 머지 할때는 squash 머지 (feature 브랜치는 삭제. 그래프가 이어지지 않음.)
- development 를 master 에 머지할 때는 일반 merge (dev 브랜치를 삭제안할거고, 그래프가 이어짐. 기록에 남음)
- git merge -no-ff -ff 차이: https://koreabigname.tistory.com/65
```
1. -ff : 기본설정옵션입니다. 병합대상 브랜치가 fast-foward관계인 경우 병합커밋이 만들지않고 브랜치 태깅만 변경하게 됩니다.
출처: https://koreabigname.tistory.com/65 [순차적 처리 제어:티스토리]

2. --no-ff : fast-foward 관계인 경우에도 반드시 병합커밋을 만듭니다.$ git merge --no-ff topic

```


### tutorial
- husky 를 통한 테스트 및 린트 자동화 : https://blog.pumpkin-raccoon.com/85
- Git 협업 할 때 branch 생성 후 pull request까지의 과정 !!! : https://developer-eun-diary.tistory.com/42
- 리모트 저장소와 브랜치 최신화 하기 !! : git reset --hard & stash 사용, https://jnoony-code.tistory.com/32
- 프로젝트 진행 중 저장소로부터 최신 소스 받아오기 !! : https://awesometic.tistory.com/36
- Git Remote 관리 명령어 한눈에 보기 !! : https://velog.io/@towozy/%ED%8D%BC%EC%98%B4-Git-Remote-%EA%B4%80%EB%A6%AC-%EB%AA%85%EB%A0%B9%EC%96%B4-%ED%95%9C%EB%88%88%EC%97%90-%EB%B3%B4%EA%B8%B0
- 저장소 이관하기 : https://velog.io/@docchi/%EC%A0%80%EC%9E%A5%EC%86%8C-%EC%9D%B4%EA%B4%80%ED%95%98%EA%B8%B0-BFG-Repo-Cleaner-

- git fork 의 origin 업데이트 사항 반영, How do I update or sync a forked repository on GitHub? : https://stackoverflow.com/questions/7244321/how-do-i-update-or-sync-a-forked-repository-on-github

- 리모트의 태그나 브랜치 지울 때 : https://stackoverflow.com/questions/2003505/how-do-i-delete-a-git-branch-locally-and-remotely
```
$ git push <remote_name> :<branch_name>
which was added in Git v1.5.0 "to delete a remote branch or a tag."
```
- GIT 의 동작 원리 : https://m.blog.naver.com/dlaxodud2388/222321875323
- 커밋 히스토리를 이쁘게 단장하자 : https://evan-moon.github.io/2019/08/30/commit-history-merge-strategy/
- git with vscode !! : https://ingniya.me/git-with-vscode/
- git 사용법 기본 !! : https://backlog.com/git-tutorial/kr/stepup/stepup1_1.html
- git flow 정리 !!! 우아한형제들 : https://techblog.woowahan.com/2553/
- git-flow , github-flow, gitlab-flow : https://ujuc.github.io/2015/12/16/git-flow-github-flow-gitlab-flow/
- git rebase로 커밋 합치기 !!! : https://madplay.github.io/post/squash-git-commits-with-rebase `master dev 같이 공동사용 브랜치에선 사용금지` `push 시 강제 푸시`  
```
$ git log --oneline
8923928 (HEAD -> feature-rebase, origin/feature-rebase) add fourth, remove third, fourth
8f0a8df third
c636715 second
9e76605 (origin/master, origin/develop, master) first

$ git rebase -i 9e76605d   //8923928, 8923928, c636715 를 하나로 합치는 리베이스 실행
```
- git rebase 로 브랜치 깔끔하기 관리하기 !!! : https://flyingsquirrel.medium.com/git-rebase-%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95-ce6816fa859d
- git merge, merge and squash, rebase !!! : https://im-developer.tistory.com/182, https://meetup.toast.com/posts/122
- 매우중요 git rebase 브랜치 합치기 cherry-pick !!!!!! : https://readystory.tistory.com/151 , https://blog.naver.com/wordcloud/222553268491
- git fetch 연습 !!! : https://velog.io/@junghyunhao/git-%EC%93%B0%EB%8A%94-%EA%B2%83-%EB%A7%90%EA%B3%A0-%EB%8D%94-%EC%8D%A8%EB%B3%B4%EA%B8%B0
```
# git fetch -p   리모트 브랜치 리스트를 최신으로 업데이트 (삭제된건 로컬에서도 삭제) 

git fetch
git diff --stat FETCH_HEAD 
# git checkout FETCH_HEAD
git diff FETCH_HEAD
git merge FETCH_HEAD




$ git fetch origin master

This tells git to fetch the branch named 'master' from the remote named 'origin'. git fetch will not affect the files in your working directory; it does not try to merge changes like git pull does.
$ git diff --summary FETCH_HEAD
When the remote branch is fetched, it can be referenced locally via FETCH_HEAD. The command above tells git to diff the working directory files against FETCHed branch's HEAD and report the results in summary format. Summary format gives an overview of the changes, usually a good way to start. If you want a bit more info, use --stat instead of --summary.
$ git diff FETCH_HEAD -- mydir/myfile.js
If you want to see changes to a specific file, for example myfile.js, skip the --summary option and reference the file you want (or tree).

```

- tag 
```
# 태그 목록
git tag -l v1.0.*

# 태그 생성
git tag v1.0.0

# 원격지 태그 생성
git push origin v.1.0.1
git push origin --tags   # 모든 태그 생성

# 태그 삭제
git tag -d v1.0.0

# 원격지 태그 삭제
git push origin :v1.0.0

```

### branch 생성과 삭제 정리
```
# 생성
git branch new_branch from_branch
git checkout -b localBranchName
git push -u origin localBranchName  # 리모트에 localBranchName 로 생성하고 트래킹


# 삭제
git branch -d localBranchName
git push -d origin localBranchName  # 리모트에서 localBranchName 삭제


# 현재 로컬 브랜치에 리모트 브랜치 트래킹 설정하기   -u origin/branch, --set-upstream-to=origin/branch
git branch -u origin/development  

# 현재 브랜치 정보 및 업스트림 보기
yurey@yureyui-MacBookPro:~/vsworks/gitTest (feat/test2)$ git branch -avv
  develop                   215f45e [origin/develop] Squashed commit of the following:
  feat/test1                215f45e [origin/feat/test1] Squashed commit of the following:
* feat/test2                215f45e [origin/feat/test2: 없음] Squashed commit of the following:
  master                    215f45e [origin/master] Squashed commit of the following:
  remotes/origin/develop    215f45e Squashed commit of the following:
  remotes/origin/feat/test1 215f45e Squashed commit of the following:
  remotes/origin/master     215f45e Squashed commit of the following:
```

```
로컬 브랜치 생성 
git chekcout -b dev
리모트 브랜치 생성 : 자동 tracking
git push -u origin dev

리모트 브랜치 삭제 
git push -d origin dev
로컬 브랜치 삭제 
git branch -d dev

# 참고 : 리모트 브랜치 가져오고 체크아웃하기 , git checkout -t remotes/origin/...  처럼하면 remotes 까지 붙은 브랜치가 생성됨
git checkout -t origin/development

# 리모트의 브랜치로 로컬 리모트 목록을 업데이트 하기 (최신화) 중요!!
$ git remote update origin -p (--prune) // git remote update -p  : remote 하나일때

# remote origin 삭제 하기 
git remote remove origin 

# 이미 로컬에 있는 브랜치를 리모트 브랜치 트래킹하도록 변경 
git branch -u origin/dev
```

### git 초기생성하고 remote 에 푸시 
```
git init
git add . 
git commit -m 'init'
git remote add origin REMOTE_URL
git push -u origin master 
```

### tip

- 리모트에서 특정파일만 업데이트 받고 싶을 때 : https://velog.io/@elsa/git-remote%EC%97%90%EC%84%9C-%ED%8A%B9%EC%A0%95-%ED%8C%8C%EC%9D%BC%EB%A7%8C-%EB%B0%9B%EA%B3%A0-%EC%8B%B6%EC%9D%84-%EB%95%8C, https://stackoverflow.com/a/4427783

- .gitignore 에 파일 추가 후, 기존 관리되던 내용 삭제 하기. 
```
## 파일 이라면
git rm --cached test.txt

## 전체파일 이라면
git rm --cached *.txt

## 폴더 라면
git rm --cached test/ -r
출처: https://kcmschool.com/194 [web sprit:티스토리]
```

- vscode 를 git diff, git merge tool 로 사용하기 !!! : https://medium.com/@hohpark/vs-code%EB%A5%BC-git-diff-tool%EB%A1%9C-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0-88baa1d9f2b3
- git 원본 저장소 fork 및 동기화 : https://miiingo.tistory.com/202, https://rimkongs.tistory.com/131
```
# 원본 저장소 동기화
git fetch upstream
위에서 원본 저장소의 리모트를 upstream으로 설정했기 때문에 upstream으로 fetch해야 합니다.

git checkout -b master --track origin/master
checkout 명령 수행 시, 같은 이름을 가진 branch가 서로 다른 리모트에 존재하는 경우 오류가 발생하기 때문에 명시적으로 master branch를 설정해줍니다.

master branch를 한 번도 checkout하지 않은 상태에서, 리모트가 추가되고 데이터가 fetch 되면서 master branch가 두 개(origin/master과 upstream/master)가 생겼기 때문에 발생합니다.

git merge upstream/master
이제 자신이 수정한 코드(origin/master)와 원본 저장소의 업데이트 코드(upstream/master)를 merge 합니다.

git push -u origin master

마지막으로 자신의 리모트 저장소(origin)에 모든 소스 코드를 push하면 원본 저장소와의 동기화가 완료됩니다.
```

- git 로컬 마스터 리모트 마스터로 업데이트 후 브랜치 머지, 푸시 하기 : https://stackoverflow.com/questions/36540645/updating-local-master-with-remote-master
```
Checkout the master branch locally.
Run git pull --rebase origin master (This pulls down the most up-to-date changes on master locally)
Checkout local branch say my_branch
Run git pull --rebase origin master(This updates your local branch against the most recent master on remote. You may need to resolve the conflicts here (if any that is))
checkout the master branch locally, again.
Run git merge my_branch
Run git push origin master
```
- 로컬 브랜치가 트래킹하는 리모트 브랜치 목록 보기 : 
```
yurey@yureyui-MacBookPro:~/works/sticpay-web (alert)$ git branch -vv
* alert       688ae7c [origin/alert] Merge remote-tracking branch 'origin/development' into alert
  common      4f8b63e [origin/common] feat(common): Title, TitleNav, Layout 스타일
  development 43284be [origin/development] Merge branch 'alert' into development
  master      65ac1d5 [origin/master: 3개 뒤] setup: i18n translation for DEV
```
- rebase 설명 (매우중요) : https://tech.10000lab.xyz/git/git-rebase-workflow.html, https://blog.naver.com/wordcloud/222312345481
- git master 최신화 및 rebase 로 병합 : https://junlab.tistory.com/203
- git 정리 잘된 문서 : https://mylko72.gitbooks.io/git/content/branch/merge.html
- cherri-pick : https://mylko72.gitbooks.io/git/content/branch/merge.html

### git flow
- branch 효율적으로 관리하기 (중요) : https://wordcloud.blog.me/222154352380
- git flow 우아한형제들 사례 (중요) : https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html, https://wordcloud.blog.me/222154387552

### stash 
- stash 사용법 : https://helloinyong.tistory.com/202

### fetch
- 리모트에 변경사항 반영후 안전하게 푸시 : https://itips.tistory.com/26
```
git add . && git commit -m 'message' && git fetch origin master && git merge origin/master && git push origin master

```

### 단일 기기에서 여러 계정 사용 
- multiple .gitconfig : https://www.attosol.com/manage-multiple-git-accounts/



### git 복제하여 새로운 git 생성
```
# 프로젝트 복제하고 .git 삭제
git clone STARTER_URL
cd STARTER
rm -rf .git 

# git 새로 생성 
git init
git add .
git commit -m "init"
# 리모트 git url 등록
git remote add origin REMOTE_URL
git push -u origin master


### 이미 있는 remote 를 pull 할 경우 fatal: refusing to merge unrelated histories 발생시 
git pull --allow-unrelated-histories
```


### git log beautify 
```
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

git config --global alias.lga "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --all"

그 후
git lg 를 통해 UI 툴 부럽지 않게 볼 수 있습니다. 
git lg -p 를 통해 변경사항도 확인 가능합니다.
git lga로 전체를 볼 수 있습니다.
```

### git 에서만 파일 삭제하기
```
git rm file1.txt
git commit -m "remove file1.txt"

But if you want to remove the file only from the Git repository and not remove it from the filesystem, use:

git rm --cached file1.txt
git commit -m "remove file1.txt"

And to push changes to remote repo

git push origin branch_name  

```

```
Remove directory from git and local
You could checkout 'master' with both directories;

git rm -r one-of-the-directories
git commit -m "Remove duplicated directory"
git push origin <your-git-branch> (typically 'master', but not always)

Remove directory from git but NOT local
As mentioned in the comments, what you usually want to do is remove this directory from git but not delete it entirely from the filesystem (local)

In that case use:

git rm -r --cached myFolder
```

### 로컬 branch 만들기,  리모트 branch 만들기
```
로컬 브랜치 만들기 (브랜치 만들고 체크아웃)
git checkout -b your_branch
리모트 브랜치 만들기 (리모트 브랜치 만들고 push)
git push -u origin your_branch
```


### git remote branch 삭제
- git push origin -d [branch name]

### git remote branch 받아오기
```
As user masukomi points out in a comment, git checkout test will NOT work in modern git if you have multiple remotes. In this case use

git checkout -b test <name of remote>/test

or the shorthand

git checkout -t <name of remote>/test

```

### git 새로운 사용자 정보로 push 하기
```
git config --local credential.helper ""
git push origin master
```


### git 리모트 리스트 업데이트 
- https://stackoverflow.com/questions/36358265/when-does-git-refresh-the-list-of-remote-branches
```
To show all local and remote branches that (local) git knows about

로컬과 리모트 브랜치 목록 보기
git branch -a
To update the local list of remote branches:

리모트의 브랜치로 로컬 리모트 목록을 업데이트 하기 (최신화) 중요!!
$ git remote update origin -p (--prune)
```

### 특정 버전으로 갔다가 돌아오기 
```
이번 한 번으로 끝날게 아니라 기간 혹은 회별로 게시판리스트화해서 이전 진행했던 공모전도 이용자로 하여금 볼수 있도록 해야한다 라고했었다.
하지만 이번 한 번만 진행될지 어떻게 될지 모른다며, 지금 당장은 빨리 처리하자라는 식의 주먹구구식으로 진행할때 미리 준비해뒀어야 했었나 보다.
저번 회 공모전 갤러리 파일에 그냥 이번 신규 공모전 리스트페이지를 그대로 작성했다.
그럼 지난회 정보는 날아감....
나의 부주의도 있었지만 실컷 git으로 버전 관리 하면서도 만날 커밋만 했지, 롤백시켜 본 경험이 그다지 없어서 막상 파일을 롤백하려니 이래저래 삽질 중이었다 그러다 보니 알게 된 것들.
git checkout HEAD~1
일단 이렇게 하면 working directory 와 staging area를 모두 1단계 전 커밋으로 돌려 준다.
사실 브랜치 변경 용도로만 사용했던 명령어였고, 복원 명령어 리스트에도 있는 걸 봤지만
딱히 활용도를 알기 힘들었었다.
그런데 이렇게 쓰이는구나..
당연하겠지만 HEAD~ 뒤의 숫자는 몇단계로 돌아갈지의 개수다.
git checkout HEAD~10 
10단계 전 커밋으로 돌아간다.
다시 돌아오는 방법은
git checkout master
마스터 브랜치로 돌아오는 명령인데, 마스터 브랜치가 아닌 다른 브랜치명을 적어도 상관없댄다.
해당 브랜치로 복귀하게 된다. 신비롭다.

특정 커밋으로 돌아가기.
뭐 이런 로그가 있다.
commit a1d1bfe13a54a53ed8d6dd02c8ba08f4e6a96315
Author: Wasabi 
Date:   Tue Jun 16 10:08:29 2015 +0900

    커밋 3

commit 9d51a775c60d2358313645a6364975279cb2d28f
Author: Wasabi 
Date:   Mon Jun 15 16:36:37 2015 +0900

    커밋 2

commit dfdebeb772aa40af8cb2875fcb50143b17ca787f
Author: Wasabi 
Date:   Wed May 6 11:49:16 2015 +0900

    커밋 1

각각 commit 해시값이 있다.  이 고유번호의 앞 6자리만 적어 주면 알아서 식별을 한다..
여지껏 괜히 다 긁어다 붙였네..
커밋 2로 돌아가고 싶으면
git checkout 9d51a7
이러면 된댄다. 좋네.
```

### 충돌난 파일 확인
- git status

### git remote 추가
- git 트래킹 리모트 관련 설명 좋은 곳 : http://dogfeet.github.io/articles/2012/git-tracking-vs-remote-tracking.html

- http://minsone.github.io/git/github-managing-remotes-adding-a-remote
```
 $ git remote add origin https://github.com/user/repo.git
 # Set a new remote
 
 $ git remote -v
 # Verify new remote
 # origin  https://github.com/user/repo.git (fetch)
 # origin  https://github.com/user/repo.git (push)

아래와 같이 하면 git pull remote_name local_branch_name 없이 git pull 가능
 $ git remote add --track(-t) master origin  https://github.com/user/repo.git
(git pull origin master 대신 git pull)

원격 저장소 브랜치에서 로컬 브랜치를 선택하면 자동으로 추적 브랜치라는 것을 생성하므로 유의하세요. 
또한 저장소를 Clone 할 때 자동으로 origin/master를 추적하는 마스터 브랜치가 생성됩니다.

```

### git log에 이름과 이메일 정확하게 띄우기 
```
~/.gitconfig  에 아래와 같이 설정
[user]
    email = ju@aa.com
    name = ju

$ git config -l  (설정 확인)
user.email=ju@aa.com
user.name=ju

$ git commit -a -m '..'  (add 및 commit)
$ git log -5 
Author: ju <ju@aa.com>  (이름 <이메일> 이 정상적으로 보임)
```


### 안전한 merge 
- 단순 방법 
```
git checkout master
git pull origin master (git pull remote이름 branch이름)

git merge test
git push origin master  (git push remote이름 branch이름)
```
- rebase 사용 : https://stackoverflow.com/questions/5601931/what-is-the-best-and-safest-way-to-merge-a-git-branch-into-master
```
git checkout master
git pull
git checkout test
git pull
git rebase -i master
git checkout master
git merge test
```

### 명령어
```
git branch -a	List all branches (local and remote)
git branch [branch name]	Create a new branch
git branch -d [branch name]	Delete a branch
git push origin --delete [branch name]	Delete a remote branch

```

### 강제로 remote 최신 버전에 맞추기 
- 로컬 버전 모두 삭제됨. push 하면 리모트도 reset 버전 이후는 모두 삭제 됨.
~~~
git fetch --all
git reset --hard origin/master  or git reset --hard origin/<branch>
git reset --hard COMMIT-HASH 

git push -f (강제로 리모트도 reset 함. protect 되어 있는 브랜치는 먼저 해제 해줘야 함.)
~~~

### github 에서 받아서 gitlab으로 올리기
```
git clone https://github_url
git remote set-url origin https://gitlab//gitlab.git
git push
```

### 비밀번호 안물어보게 설정
- git config --global credential.helper 'cache --timeout=864000000'


### git refname 'origin/master' is ambiguous
- https://stackoverflow.com/questions/26046698/git-refname-origin-master-is-ambiguous
- https://stackoverflow.com/questions/32056324/there-is-no-tracking-information-for-the-current-branch


### gitlab 에 기존 프로젝트 등록
- VCS / import into version control / create git repository
- 프로젝트 오른버튼 메뉴 / git / repository / remotes 에 gitlab 주소 등록

### Tip
- ssl expired 에러 발생시
```
git config --global http.sslVerify false
```

- 사용자 정보 변경
~~~
git config --global user.name "Ju"
git config --global user.email ju@a.com

# 설정 확인
git config --list
~~~

- 사용자 정보 전역 설정
~~~
$ ~/.gitconfig

[credential]
        helper = cache
[user]
        name = ju
        password = 1234
~~~

- 프롬프트에 브랜치 설정 : bash 설정
~~~


parse_git_branch() {
    git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
__PS_COLOR=36
__PROMPT_FUNC() {
        local _ERRVAL=$?; local _PWD=${PWD/$HOME/~}; local _BASE=${_PWD##*/}
        PS1="\[\e[1;${__PS_COLOR}m\]\u\[\e[0;${__PS_COLOR}m\]@${HOSTNAME}\[\e[1;30;40m\]:"
        PS1="${PS1}\[\e[0;37m\]${_PWD%$_BASE}\[\e[1;37m\]${_BASE}"

        if test $_ERRVAL -eq 0; then
                PS1="${PS1}\[\e[32m\]$(parse_git_branch)\\$ \[\e[0m\]"
        else
                PS1="${PS1}\[\e[31m\]$(parse_git_branch)\\$ [${_ERRVAL}] \[\e[0m\]"
        fi
        echo -ne "\e]0;${USER}@${HOSTNAME}3: ${_PWD}\007"
}
PROMPT_COMMAND=__PROMPT_FUNC

export PS1="[\h:\W] "
~~~
- rollback
~~~
git branch crazyexperiment   # 백업
git reset --hard <tag/branch/commit id>
git push -f   (repository가 protected 설정 되어 있으면 먼저 풀어 주고 작업)
git branch -D crazyexperiment  # 작업 이상 없으면 임시 브랜치 삭제 


예) 
git reset --hard 35e4ae2bd08091d77f8ac77b1a7e922e9d2723f0
git push -f
~~~

- history : git log
- undo fetch : https://stackoverflow.com/questions/35591887/how-to-undo-git-fetch
~~~
You can undo all fetches from remote A simply by removing this remote:

git remote remove A
Now just add it again and fetch only single branch:

git remote add A <path/to/repository>
git fetch A <name of branch>
~~~

- 비밀번호 저장
~~~
먼저 git clone 하고 .git 디렉토리 있는 경우 

git config credential.helper store

https://stackoverflow.com/questions/35942754/how-to-save-username-and-password-in-git
~~~


### gitlab
- rollback : commit 한 애 특정 commit id 로 롤백 
~~~
git clone XXXX  // 최신 버전 clone (optional)
git log // commit 로그 및 id(해시키) 확인

// 특정 commit id 이후 변경 사항 모두 삭제하고 해당 id 로 돌아가기
git reset --hard afb2659612db85e6b44a91547028098f9ceb8ad4(commit id)
git push origin +master  // origin +master 에 강제로 push 하기 

gitlab 에서 You are not allowed to push code to this project....! [remote rejected] 오류 발생하면
해당 프로젝트 Settings > Repository > Protected Branches 에서 unprotect 함.
~~~

### 팁
- .gitignore
~~~
# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Runtime data
pids
*.pid
*.seed
*.pid.lock

# Directory for instrumented libs generated by jscoverage/JSCover
lib-cov

# Coverage directory used by tools like istanbul
coverage

# nyc test coverage
.nyc_output

# Grunt intermediate storage (http://gruntjs.com/creating-plugins#storing-task-files)
.grunt

# Bower dependency directory (https://bower.io/)
bower_components

# node-waf configuration
.lock-wscript

# Compiled binary addons (https://nodejs.org/api/addons.html)
build/Release

# Dependency directories
node_modules/
jspm_packages/

# Typescript v1 declaration files
typings/

# Optional npm cache directory
.npm

# Optional eslint cache
.eslintcache

# Optional REPL history
.node_repl_history

# Output of 'npm pack'
*.tgz

# Yarn Integrity file
.yarn-integrity

# dotenv environment variables file
.env

# next.js build output
.next

#webstorm
.idea

package-lock.json

secrets
secrets/*
~~~

- nodemon config in package.json
~~~
  "devDependencies": {
    "nodemon": "^1.18.4"
  },
  "nodemonConfig": {
    "ignore": [
      "test/*",
      "docs/*"
    ],
    "ext": "js json yaml"
  }

~~~
