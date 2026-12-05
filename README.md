# AI Agent 동아리 2026년 가을 강의

동아리 강의를 위한 HTML 발표자료와 학기 포트폴리오 프로젝트다. 1회차는 [기획 문서](lectures/2026-fall/01-agent-ai-intro/brief.md)를 입력으로, [강의 데이터](lectures/2026-fall/01-agent-ai-intro/deck.json)를 화면·한국어 발표 원고의 정본으로 사용한다. 현재 1회차는 **공개 초안**이며, 수업 실시나 내용 검토 완료를 뜻하지 않는다.

## 지금 준비된 것

- Pretendard를 로컬에서 불러오는 1920×1080 HTML 발표 엔진. 키보드 이동, 목차, deep link, 전체화면, 발표자 화면을 지원한다.
- 반응형 학기 포트폴리오. 예정 일정과 실제 실시·공개 상태를 구분한다.
- `brief.md`를 반영한 본편 60장과 장별 한국어 발표 메모, [출처 목록](lectures/2026-fall/01-agent-ai-intro/sources.yaml).
- 직접 만든 설명용 SVG 18개와 세 YouTube 영상의 썸네일을 연결한 비공개 검토용 화면.
- HTML 패키지, 슬라이드 PDF, 16:9 시각 호환 PPTX 내보내기. 별도 발표 대본 파일은 생성하지 않는다.
- 검증·브라우저 QA와 승인 범위를 확인하는 GitHub Pages workflow.

## 로컬 사용

GitHub CI는 Ubuntu에서 Node.js 22와 Playwright Chromium으로 검증한다. 프로젝트가 지원하는 Node.js 버전은 22 이상 25 미만이다. 최초 패키지·브라우저 설치에는 인터넷이 필요하다. [패키지 설정](package.json) · [CI 실행 절차](.github/workflows/ci.yml)

```bash
npm ci
npx playwright install chromium
npm run validate
npm test
npm run build
npm run qa -- --lecture 01-agent-ai-intro
npm run export -- --lecture 01-agent-ai-intro
npm run serve -- --dir dist/private
```

마지막 명령이 표시하는 로컬 주소에서 포트폴리오를 열고, 1회차 카드로 발표자료에 들어간다. 발표자 화면은 `dist/private/lectures/01-agent-ai-intro/presenter.html`이다. `--help`로 각 명령의 인자를 확인할 수 있다. 설치 후 HTML 발표 자체는 오프라인으로 재생되지만, YouTube 원본 영상을 여는 데에는 인터넷과 소리가 필요하다.

내보낸 파일은 `exports/2026-fall/01-agent-ai-intro/<개정>/`에 생성된다. 현재 강의 데이터의 개정은 `0.6.6`이다. PDF와 PPTX는 화면을 이미지로 보존하는 방식이므로 PowerPoint의 개별 텍스트·도형 편집을 지원하지 않는다. 발표 메모는 `deck.json`, 발표자 화면과 PPTX 노트에 연결되어 있으며 별도 문서로 내보내지 않는다.

## 1회차 진행 전 확인

세 영상의 재생 시간은 합계 **16분 49초**다. 개정 0.6.6의 설명·전환 **67분 30초**를 더하면 예상 본편은 **84분 19초**로, 60분 수업보다 **24분 19초** 길다. 고정 질의응답은 0분이고 질문은 유동적으로 받는다. 60분에 맞추려면 발표자가 리허설에서 줄일 구간을 정해야 한다. [슬라이드별 시간과 수업 합계](lectures/2026-fall/01-agent-ai-intro/deck.json)

가격·모델·기능은 `sources.yaml`의 확인일과 검증 상태를 함께 읽어야 한다. URL의 HTTP 응답만 확인된 항목을 본문 사실 검증 완료로 취급하지 않는다. 강의 전 현재 요금·학생 혜택·학교 제공 조건을 다시 확인한다.

## 새 회차와 공개 경계

`npm run lecture:new -- --slug 02-prompt-and-workflow --title "프롬프트와 작업 흐름"`는 한국어를 기본값으로 하는 빈 기획 틀만 만든다. 기획을 고치면 Codex가 한국어 `deck.json`과 출처를 재작성해야 하며, 해시 검사만 통과시키는 수정은 허용하지 않는다. 활성 규칙은 [AGENTS.md](AGENTS.md), 상세 계약은 [docs/PROJECT_SPEC.md](docs/PROJECT_SPEC.md)와 [docs/QA_AND_ACCEPTANCE.md](docs/QA_AND_ACCEPTANCE.md)에 있다.

새 발표자료는 로컬 초안을 먼저 검토하고 요청한 수정을 모두 반영한다. 사용자가 수정 완료를 확인하거나 업로드를 지시한 뒤 GitHub에 올린다. GitHub 소스 업로드와 GitHub Pages 게시의 범위는 따로 정한다.

1회차의 [공개 승인 기록](lectures/2026-fall/01-agent-ai-intro/publication.approval.json)은 콘텐츠 해시와 공개 범위를 담는다. 공개 포트폴리오의 1회차 카드에서 학생용 슬라이드와 승인된 PDF·PPTX를 연다. 공개 저장소의 `deck.json`에는 발표 메모가 포함된다. 발표자 전용 웹 화면은 로컬 빌드에서 제공하고, 재배포 권리가 확인되지 않은 영상 썸네일은 공개 페이지에서 제목과 링크로 대체한다. [공개 포트폴리오](https://phjrab.github.io/ai-agent-club-2026-fall/) · [자료 이용 정책](docs/LICENSE_POLICY.md)

`main`을 기준으로 짧은 작업 브랜치를 만들고, 변경과 검증 결과를 PR로 검토한다.

생성물(`dist/`, `exports/`, `reports/`)과 개인 메모(`.private/`)는 Git에서 제외한다. 검수 산출물의 실제 상태와 남은 항목은 [HANDOFF.md](HANDOFF.md)를 본다.

GitHub Pages의 한 포트폴리오 주소에 공개 승인된 회차가 카드로 함께 표시된다. 새 회차의 날짜와 요약 목표는 해당 `brief.md`의 `date`와 `portfolio_goals`를 사용한다. 비공개 초안은 공개 목록에서 제외된다. 자료를 로컬에서 만들기만 하면 Pages에 자동으로 나타나는 것은 아니며, 해당 회차의 공개 승인과 사이트 배포가 필요하다.
