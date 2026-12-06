# AI Bridge

**실제 업무 자료로 AI 활용을 연습하는 Windows 학습 도우미**

현재 중심 구현은 `AI bridge/desktop`의 Electron 앱입니다. 문서에서 작업을 제안하고, 실제 ChatGPT 실습에 맞춰 요청·확인·수정·독립 실습을 안내합니다. 기존 웹·Chrome 확장 소스도 함께 보관합니다.

## 먼저 보기

- [앱 기능과 개발 실행 안내](AI%20bridge/README.md)
- [데스크톱 앱 상세 설명](AI%20bridge/desktop/README.md)
- [포트폴리오 사례 설명](https://github.com/jhoh-0v/portfolio/blob/main/projects/ai-bridge.md)
- [이전 웹 데모](https://ai-bridge-lab-bd5373.mystic-grape-2563.chatgpt.site/) — 데스크톱 최신 버전과 기능이 다를 수 있습니다.

## 핵심 구현

- 샘플 학습 / 내 업무 학습, 8개 과정과 단계별 기록 복원
- XLSX·DOCX·PPTX·CSV 문서 읽기와 원자료·실제 결과 대조
- 87개 교육 문단의 BM25 검색과 인용 근거 검증
- 실제 대화·생성 파일을 연결한 코칭과 독립 실습 중 피드백 차단

## 실행

Windows와 Node.js 24 환경에서:

```sh
cd "AI bridge"
npm ci
npm ci --prefix desktop
npm run desktop
```

코치 생성에는 해당 PC의 Codex 연결이 필요합니다. 설정과 한계는 상세 문서를 참고하세요.

## 확인한 검증

2026-12-06, 커밋 `3baff330`의 상태 복원·백업·가이드 테스트 42개를 재실행해 통과했습니다.

```sh
node --test test/state.test.js test/controller.test.js test/desktop-guide.test.js
```

기존 상세 문서의 164개 테스트 기록과 이번 부분 재검증은 구분합니다. 이번 정리에서는 유료 AI 호출이나 학습자 성과 실험을 수행하지 않았습니다.

## 저장소 구성

| 경로 | 내용 |
|---|---|
| `AI bridge/` | 앱·웹·확장 소스와 테스트 |
| `발표자료/` | 정리된 발표·시연 자료 |

작업용 중간 이미지·세션 기록·원본 파일은 기본 브랜치에서 제외했습니다. 기존 Git 이력은 보존했으며 비밀값이나 개인 원자료를 새로 올리지 않습니다.
