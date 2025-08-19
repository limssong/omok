# 오목게임 (Omok Game)

Vue.js, Nuxt.js, SCSS, Bootstrap을 사용하여 만든 오목게임 사이트입니다.

## 기능

- 15x15 오목판
- 흑돌/백돌 번갈아가며 플레이
- 5목 완성 시 승리 판정
- 게임 재시작 기능
- 반응형 디자인

## 기술 스택

- **Frontend**: Vue.js 2.x, Nuxt.js 2.x
- **Styling**: SCSS, Bootstrap 5
- **Build Tool**: Nuxt.js
- **Package Manager**: npm

## 설치 및 실행

1. 의존성 설치:
```bash
npm install
```

2. 개발 서버 실행:
```bash
npm run dev
```

3. 프로덕션 빌드:
```bash
npm run build
npm start
```

## 게임 규칙

- 흑돌이 먼저 시작합니다
- 번갈아가며 돌을 놓습니다
- 가로, 세로, 대각선으로 5목을 완성하면 승리합니다
- 이미 돌이 놓인 위치에는 놓을 수 없습니다

## 프로젝트 구조

```
omok/
├── pages/          # 페이지 컴포넌트
├── components/     # 재사용 가능한 컴포넌트
├── layouts/        # 레이아웃 컴포넌트
├── plugins/        # 플러그인
├── assets/         # 정적 자산 (SCSS 등)
├── static/         # 정적 파일
├── nuxt.config.js  # Nuxt 설정
└── package.json    # 프로젝트 의존성
```

## 라이선스

MIT License


