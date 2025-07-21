# css-layout-masterclass

## Yarn 글로벌 설정 방법

1. Choco로 nvm 설치
2. nvm으로 Node.js 설치
3. 코어팩 활성화: `corepack enable`

## 프로젝트별 Yarn 최초 설정 방법

📢 글로벌 설치 먼저 할 것

1. `package.json`에 `"packageManager": "yarn@x.x.x"` 추가
2. 비어있는 `yarn.lock` 파일 생성: `'' > yarn.lock`
3. `yarn` 실행
4. (선택) `yarn config set nodeLinker pnp` 실행

이지만... Yarn 현재 버전에 버그가 있는 것 같으니, 1번 후에 `yarn init`을 실행하고, `package.json`은 Yarn이 내용을 지웠을테니 되돌림. 

그 다음 3번 실행

## WebStorm 설정

`Preferences > Languages & Frameworks > Node.js`에서 `Package Manager` 항목을 `yarn`으로 변경.
