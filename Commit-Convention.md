# Commit Message Convention
https://www.conventionalcommits.org/en/v1.0.0/

Commit messages are important, especially since Git tracks your changes and then displays them as commits once they're pushed to the server. By writing clear commit messages, you can make it easier for other people to follow along and provide feedback.

## Commit Message를 위한 규칙
1. 제목과 본문을 한 줄 띄워 분리하기
2. 모두 영어로 표기
3. 제목은 영문 기준 50자 이내
4. 제목 첫글자는 대문자로 표기
5. 제목 끝에 `.` 쓰지않기
6. 제목은 `명령조` 로 작성
7. 본문은 `어떻게`보다 `무엇을`, `왜`에 맞춰 작성하기
8. 본문은 `- ` prefix를 사용하되, 과거형 동사로 시작할 것을 권장

## 1. Commit Message Structure
- 커밋 메세지는 제목/본문/꼬리말로 구성됩니다.
- 타이틀은 필수로 작성하되 body와 footer는 옵션입니다.


```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```


## 2. Type
- `feat`: A new feature
- `design`: A design change (css, layout, etc)
- `fix`: A bug fix
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `style`: Chabges that do not affect the meaning of the code (white-sopace, formatting, missing semi-colons, etc) 
- `perf`: A code change that imroves performance  
- `test`: Adding missing tests or correcting existing tests
- `docs`: Documentation only changes
- `build`: Changes that affect the build system or external dependencies (example scope: gulp, broccoli, npm)
- `ci`: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
- `chore`: Other changes that don't modify src or test files
- `revert`: Reverts a previous commit


### Example
With BREAKING CHANGE footer
```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

Commit message with `!` to draw attention to breaking change
```
refactor!: drop support for Node 6
```
Commit message with scope
```
feat(lang): add polish language
```

## 3. Commit description
과거시제를 사용하지 않고 명령어로 작성합니다.


## 4. Body
- 선택사항 입니다. 
- 부연설명이 필요하거나 커밋 이유를 설명할 경우 작성합니다.
- dash(-)를 prefix로 사용해 목록 형태로 작성하는 것을 권장합니다. 
- 과거시제를 사용합니다. 

## 5. Footer
- 선택사항 입니다.
- issue tracker id를 작성할 때 사용합니다.
- 커밋에 대한 공동 작업자가 존재할 경우 `Co-authored-by`를 덧붙입니다. 
```
Co-autored-by: dahyun <dahyun@kakao.com>
```

# GitBash Command
How to check commit log? <br/>
https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History

- commit 상태 확인: `$git status`
- commit 목록 확인: `$ git log`
- commit message 변경: `$ git commit --amend`
- commit 취소 후 staged: `$ git reset --soft HEAD^`
- commit 취소 후 unstaged
    - 첫번째 방법: `$ git reset --mixed HEAD^`
    - 두번째 방법: `$ git reset HEAD^`
<br>

- 작업 staging: `$ git add *`
- 선택한 파일 unstaging: `$ git reset HEAD filename`


