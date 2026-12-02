# AGENTS.md

## 프로젝트

- **의도**: GitBook 편집기의 한글 IME 입력 버그를 우회하는 유저스크립트를 만든다. 방식은 편집기(구버전 Slate) 내부 상태 보정이다.
- **사용자**: GitBook 편집기에서 한글로 문서를 쓰는 사용자.
- **성공 기준**: README의 "성공 기준과 결과" 표.
- **하지 않을 것**: `app.gitbook.com` 밖의 사이트, GitBook 공개 문서 화면, 일본어·중국어 IME.

## 실행과 검증

- 검증은 [tools/ime-send-keys.ps1](tools/ime-send-keys.ps1)로 실제 한글 IME 키 입력을 보내서 한다. 완성된 글자를 넣는 방식은 증상이 나타나지 않아 검증이 되지 않는다.
- 시나리오, 대조군 절차, 키를 보내기 전 확인할 것(시험 탭이 별도 창의 활성 탭이고 창 제목이 유일한지)은 [docs/attempts.md](docs/attempts.md)의 "시험 방법"을 따른다.
- 시험은 제작자의 시험용 변경 요청 안의 시험 전용 페이지에서만 하고, 발행·병합하지 않는다.
- [tools/ime-send-keys.ps1](tools/ime-send-keys.ps1)은 Windows 키 입력 API와 Microsoft IME에 의존하는 Windows 전용 시험 도구이며, 플랫폼 중립 규칙의 예외다. 유저스크립트 본체는 플랫폼 중립이다.

<!-- ysm:commit-lang=ko -->

<!-- ysm-baseline:start rev=2270854182 -->
## 공통 작업 규칙

이 구역은 [`ysm-skills` 프로젝트 적용 표준](https://github.com/yimsemin/ysm-skills/blob/main/baseline/project-standard.md)에 따라 갱신한다. 프로젝트 고유 규칙과 채택한 [조건부 기준](https://github.com/yimsemin/ysm-skills/blob/main/baseline/conditional-rules.md)은 관리 구역 밖에 둔다.

- Git 훅은 `core.hooksPath=.githooks`로 활성화한다. 커밋 메시지와 PR 제목·본문에는 기여자와 봇 모두 AI 표식·트레일러를 넣지 않는다. PR이 필요한 보호 브랜치에서는 GitHub 기여 검사를 필수로 둔다.
- 저장소 내부 작업 브랜치는 `feat/`, `fix/`, `docs/`, `chore/`, `ci/` 뒤에 kebab-case를 권장한다. 커밋·PR 제목은 `<type>(<선택 scope>): <요약>` 형식을 따른다.
- `main`과 `develop`은 PR로 갱신한다. `main`의 첫 커밋과 쓰기 권한자가 한 명인 저장소의 직행 선언은 예외다. 보호 브랜치와 태그의 강제 변경은 팀의 승인과 [표준에 명시된 보호 절차](https://github.com/yimsemin/ysm-skills/blob/main/baseline/project-standard.md#git-예외와-프로젝트별-설정)를 따른다.
- Dependabot이 지원하는 의존성 또는 외부 GitHub Actions를 실제로 사용하는 활성 저장소에는 Dependabot을 설정한다. Dependabot PR은 유지관리자가 검토 후 승인해 병합하고 작업 브랜치를 정리한다. 자동 병합은 금지한다.
- 프로젝트 전용 의존성, 가상환경, 캐시와 생성물을 프로젝트 폴더에 둔다. 폴더를 삭제하면 프로젝트 전용 설치물과 파일도 함께 삭제되는 구성을 유지한다.
- 비밀값과 개인·운영 데이터는 Git에 넣지 않는다. GitHub Actions는 기본 읽기 권한을 쓰고 필요한 작업에만 쓰기 권한을 준다. 포크 PR에 시크릿을 노출하지 않는다.
<!-- ysm-baseline:end -->
