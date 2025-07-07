# css-layout-masterclass

## Yarn 글로벌 설정 방법

1. Choco로 nvm 설치
2. nvm으로 Node.js 설치
3. 코어팩 활성화: `corepack enable`

## 프로젝트별 Yarn 최초 설정 방법

📢 글로벌 설치 먼저 할 것

1. `package.json`에 `"packageManager": "yarn@x.x.x"` 추가
2. 비어있는 `yarn.lock` 파일 생성
3. `yarn install` 실행
4. (선택) `yarn config set nodeLinker pnp` 실행
