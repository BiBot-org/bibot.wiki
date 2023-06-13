## **CodeRecipe Convention**

### **Tag Category Convention**

**feat** : 기능 개발 및 변경 시 사용

**fix** : 기능에 문제가 생겨 수정 시 사용 ex) 버그나 오류

**refactor** : 기능에 변경은 없지만, 코드 가독성이나 효율성 개선한 경우 사용

**chore** : 코드를 제외한 것을 변경한 경우 ex) 들여쓰기, 주석 등

**HOTFIX** : 치명적인 버그를 급하게 고쳐야하는 경우 (main branch 한정)

**docs** : 문서를 수정한 경우 ex) readme or wiki

### **Env**

**{WorkType}** = Common, Frontend, Backend

**{TagCategory}** \= feat, fix, refactor, chore, HOTFIX, docs

**{Jira_issue_code}** = Jira에서 할당한 이슈번호

**{Summary}** = 요약 메세지

**{Tag}** = 버전 ex) 0.0.1

### **Jira Convention**

**에픽 생성 시 : \[{WorkType}\] {Summary}** (예시 : \[Frontend\] 유저서비스 개발)

**이슈 생성 시 : \[{WorkType}\] {TagCategory} : {Summary}** (예시 : \[Frontend\]feat : 로그인 페이지 개발)

### **Git Convention**

**브랜치 생성 시 : {Jira_issue_code}-{TagCategory}** (예시 : jira2-001-feat)

**커밋 메세지 생성 시 : {TagCategory} : {Summary} #{Jira_issue_code}** (예시 : feat : 아이디 입력 기능 구현 #jira2-001-feat)

**devleop Branch로 PR 시 : {TageCategory} #{Jira_issue_code}** (예시 : feat #jira2-001)

**devleop → main으로 PR 시 : {Tag}** (예시 : v 0.0.1)
