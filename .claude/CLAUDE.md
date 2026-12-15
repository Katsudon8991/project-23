# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

브라우저용 Project Moon IP 비공식 팬 게임
스택: TypeScript + Phaser 3 + Vite + Vitest. 추후 Vercel 배포, Supabase 연동 예정.

## 명령어

- `npm run dev` : 개발 서버 (http://localhost:5173)
- `npm run build` : 타입 체크 후 `dist/`로 빌드
- `npm run test:run` : 테스트 전체 1회 실행
- `npx vitest run src/logic/<파일명>` : 테스트 하나만 실행

## 아키텍처

- `src/main.ts` : Phaser.Game 설정과 씬 등록
- `src/scenes/` : 화면 단위 씬 (BootScene에서 에셋 로드, 그 다음 BattleScene)
- `src/logic/` : 게임 규칙 (데미지, 상성 등). **Phaser를 import하지 않는 순수 TS**로 유지하고, Vitest 테스트는 여기에 작성합니다.
- `public/assets/` : 스프라이트·사운드. Phaser에서 `assets/...` URL 경로로 로드합니다 (import하지 않음).

## 규칙

- 테스트 파일은 대상 옆에 `*.test.ts`로 둡니다. Vitest 환경은 `node`.
- 사용자는 단계별로 직접 작업 중입니다. 요청 없이 파일을 생성하거나 수정하지 말고 방법을 안내합니다.
- Project Moon 2차 창작 가이드라인은 @CLAUDE.local.md를 참고합니다.
    * 공식 이미지·로고·사운드를 에셋으로 사용하지 않습니다 (자체 제작 또는 라이선스 확인된 무료 에셋만)
    * 게임 내에 비공식 팬 게임임을 표기합니다.
    * 광고·결제 등 수익화 기능을 넣지 않습니다.

## 환경

- Windows, 프로젝트 경로에 한글 포함 (`D:\23프로젝트\project-23`). 셸 명령에서는 경로를 따옴표로 감쌉니다.