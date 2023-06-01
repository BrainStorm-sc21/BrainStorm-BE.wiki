<h1>🖤 Git Commit Message Convention</h1>

<!--StartFragment--><h3>1. 커밋 유형 지정</h3>
<ul>
<li>
<p>{Gitmoji} {Type} {TaskId}_{Subject} 형태로 작성</p>


깃모지 | 커밋 유형 | 의미
-- | -- | --
➕ | Add | 새로운 기능 추가
🔨 | Update | 기능 업데이트
🐛 | Fix | 버그 수정
♻️ | Refactor | 코드 리팩토링
✅ | Test | 테스트 코드, 리팩토링 테스트 코드 추가
👷 | Chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
💡 | Comment | 필요한 주석 추가 및 변경
🚚 | Rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업
➖ | Remove | 코드 및 파일 삭제
🙈 | Fix gitignore file | .gitignore 파일 수정
💚 | Fix CI Build | CI pipeline 수정
🚧 | In progress | 진행중인 사항 중간 커밋

</li>
</ul>
<h3>2. 제목과 본문을 빈행으로 분리</h3>
<ul>
<li>커밋 유형 이후 제목은 영어, 본문은 한글로 작성하여 내용이 잘 전달될 수 있도록 할 것</li>
<li>본문에는 변경한 내용과 이유 설명 (어떻게보다는 무엇 &amp; 왜를 설명)</li>
</ul>
<h3>3. 하나의 task 단위로 commit 작성을 권장</h3>
<h3>4. 제목은 영문 기준 50자 이내로 할 것</h3>
<h3>5. 자신의 코드가 직관적으로 바로 파악할 수 있다고 생각하지 말자</h3>
<h3>6. 여러가지 항목이 있다면 글머리 기호를 통해 가독성 높이기</h3>    
<br/>

---

<br/>
<h1>🖤 Code convention</h1>

<h2>Code layout</h2>
<h3>1. 자바 코드의 첫 번째 줄에 package name 을 작성하고, 그 아래로 import 문을 작성한다.</h3>
<h3>2. 들여쓰기는 공백 4 개로 한다.</h3>

<br/>

<h2>Naming scheme</h2>
<h3>1. package name 은 공백 없이 전부 소문자로 작성한다.</h3>
<h3>2. class name 은 PascalCase 로 작성한다.</h3>
<h3>3. method name 은 camelCase 로 작성한다.</h3>
<h3>4. variable name 은 전부 소문자 snake_case 로 작성한다.</h3>

<br/>

<h2>Structure</h2>
<h3>1. 패키지는 목적별로 나누어 생성한다.</h3>
<h3>2. Controller 에서는 별도의 비즈니스 로직을 구현하지 않는다.</h3>
<h3>3. Controller 에서는 되도록 Entity를 참조하지 않는다.</h3>
<h3>4. ApiResponse 형식을 공통되게 통일하여 사용한다.</h3>

<br/>

<h2>Test</h2>
<h3>1. given, when, then 형식을 따른다.</h3>


<!--EndFragment-->
</body>
</html>
<!--EndFragment-->
</body>
</html>

