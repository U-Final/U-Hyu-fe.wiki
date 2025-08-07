<hr>
<h1>📌 <strong>브랜치 네이밍 규칙</strong></h1>

유형 | 접두어 예시 | 설명
-- | -- | --
배포 | main | 제품으로 출시될 수 있는 브랜치
개발 | develop | 잘 작동되는 코드만 모은 브랜치
기능 추가 | feature/ | 새로운 기능 개발 시 사용
버그 수정 | fix/ | 버그 수정 시 사용
문서 작업 | docs/ | 문서 관련 작업 시 사용
리팩토링 | refactor/ | 코드 리팩토링 (기능 변경 없음)
테스트 | test/ | 테스트 코드 추가 및 수정
배포 | release/ | 배포 관련 작업
설정 변경 | chore/ | 설정 파일 변경 등 기타 작업


<h1>📄 활용 예시</h1>
<h2>브랜치 생성 예시(지라 이슈 키 포함하기)</h2>
<pre><code class="language-bash">git checkout -b feature/UHYU-0-login-form
</code></pre>
<h2>커밋 메시지 예시</h2>
<pre><code class="language-bash">git commit -m &quot;[UHYU-1] feat: 로그인 폼 구현&quot;
</code></pre>
<!-- notionvc: a143ee2d-1d23-4686-a18c-756492449bec -->