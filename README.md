# AI Bridge

**실제 업무 자료로 AI 활용을 연습하는 Windows 학습 도우미**

Electron 앱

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

## 확인한 검증

2026-12-06, 커밋 `3baff330`의 상태 복원·백업·가이드 테스트 42개를 재실행해 통과했습니다.

```sh
node --test test/state.test.js test/controller.test.js test/desktop-guide.test.js
```

## 저장소 구성

| 경로 | 내용 |
|---|---|
| `AI bridge/` | 앱·웹·확장 소스와 테스트 |
| `발표자료/` | 정리된 발표·시연 자료 |
