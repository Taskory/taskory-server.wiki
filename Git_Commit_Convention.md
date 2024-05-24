# Git Commit Convention

### 커밋 전략

#### **커밋 메시지 형식**

```
<타입>: <제목>

<본문>

<푸터>
```

##### 타입(type)

**feat:** 새로운 기능 추가

**fix:** 버그 수정

**docs:** 문서 변경

**style:** 코드 포맷팅, 세미콜론 누락 등 코드 변경이 없는 경우

**refactor:** 코드 리팩토링

**test:** 누락된 테스트 추가 또는 기존 테스트 수정

**chore:** 빌드 업무, 패키지 매니저 설정 등 수정

ex) 

```
feat: 사용자 로그인 기능 추가

사용자가 이메일과 비밀번호로 로그인할 수 있는 기능을 추가했습니다.
JWT 토큰을 사용하여 인증을 처리합니다.
```

### 브랜치 전략

#### **브랜치 종류**

**main 브랜치:** 배포 가능한 상태를 유지하는 브랜치

**feature 브랜치:** 새로운 기능이나 개선 사항을 개발하는 브랜치 (feature/기능-설명)

- ex: feature/login

**bugfix 브랜치:** 버그를 수정하는 브랜치 (bugfix/버그-설명)

- ex: bugfix/fix-login-error

**hotfix 브랜치:** 긴급하게 수정해야 하는 버그를 다루는 브랜치 (hotfix/버그-설명)

- ex: hotfix/fix-critical-bug

### 코드 스타일

sonarlint 사용







