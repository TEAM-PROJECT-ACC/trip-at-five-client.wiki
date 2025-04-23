> 작성자 : [장원일](https://github.com/fstwon)
## 개요

CRA와 같은 프레임워크 툴을 사용하여 프론트엔드 개발 환경을 구축하는 것보다 React 기반의 프레임워크를 직접 만들어 개발 환경을 구축하자는 의견이 나옴

## 필요성과 이유

1. **CRA 지원 종료**
   - 2025.02.14일 React에서 공식적으로 CRA 지원 중단
   - 출처: [React 공식 블로그](https://react.dev/blog/2025/02/14/sunsetting-create-react-app)

   요약:
   - CRA는 고성능 프로덕션 제작이 어렵다
   - 프론트엔드 최적화를 위한 기능 부족
   - 내부 유지보수자 부재

2. **불필요한 의존성 회피**
   - CRA는 불필요한 패키지를 포함함
   - 프로젝트 성능 저하 및 불필요한 코드 존재 가능성

3. **프레임워크 이해도 향상**
   - 빌드 도구 및 최적화 기술에 대한 이해도 향상

4. **자유로운 설계**
   - 필요한 패키지만 선택하여 프로젝트에 적용 가능

5. **지속 가능한 보일러플레이트**
   - 팀의 표준 환경으로 활용 가능

## 단점

1. 번들러, 트랜스파일러, Lint 도구 등 여러 개념 학습 필요
2. 빌드 도구의 config 작성 및 디버깅 시간 소요
3. 복잡한 플러그인 및 환경 구분 설정 필요
4. 예기치 못한 에러 발생 가능성
5. 환경 구축에 시간 자원이 많이 소요됨

---

## 필요 학습

- 컴파일, 트랜스파일 등 빌드 과정 학습 (1 ~ 2일 예상)
- 선택된 빌드 툴 공식 문서 학습 및 팀 내 공유 (2 ~ 3일)
- 기타 툴의 configuration 또는 JS 모듈 시스템 학습 (2일 이상)

---

## 직접 개발 환경 구성 시 고려 요소

| 항목 | 역할 | 추천 도구 |
|------|------|-----------|
| 번들러 | JS 모듈 번들링 | Vite, Rollup, Webpack |
| 트랜스파일러 | 최신 JS → 호환성 있는 코드 | Babel, SWC |
| 타입 시스템 | 정적 타입 검사 | TypeScript |
| 라우팅 | SPA 라우팅 기능 | React Router |
| Linter | 코드 스타일 통일 | ESLint + Prettier |
| 테스트 | 테스트 프레임워크 | Vitest, Jest |
| 환경 구분 | dev/prod 설정 분리 | dotenv |
| HMR | 실시간 반영 | Vite 내장, Webpack plugin |

---

## Rollup 기반 개발 환경 구축 요약

> 참고: https://github.com/fstwon/ts_react_boiler_plate

### 1. 프로젝트 초기화

```bash
npm init -y
npm install react react-dom
```
### 2. 개발 의존성 설치
```bash
npm install -D rollup @rollup/plugin-node-resolve @rollup/plugin-commonjs @rollup/plugin-babel rollup-plugin-terser
npm install -D @babel/core @babel/preset-env @babel/preset-react
npm install -D eslint
```
### 3. Babel 설정 (babel.config.js)
```js
module.exports = {
  presets: ['@babel/preset-env', '@babel/preset-react'],
};
```

### 4. Rollup 설정 (rollup.config.js)
```js
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';
import babel from '@rollup/plugin-babel';

export default {
  input: 'src/index.jsx',
  output: {
    file: 'dist/bundle.js',
    format: 'iife',
    sourcemap: true,
  },
  plugins: [resolve(), commonjs(), babel({ babelHelpers: 'bundled' })],
};
```

### 5. ESLint 설정 (.eslintrc.js)
```js
module.exports = {
  parser: '@babel/eslint-parser',
  env: {
    browser: true,
    es2021: true,
  },
  extends: ['eslint:recommended', 'plugin:react/recommended'],
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    requireConfigFile: false,
  },
  plugins: ['react'],
  rules: {},
};
```
## 📚 학습 자료 및 참고 링크

| 주제 | 링크 |
|------|------|
| MDN 컴파일 개념 | [https://developer.mozilla.org/ko/](https://developer.mozilla.org/ko/) |
| Rollup 공식 문서 | [https://rollupjs.org](https://rollupjs.org) |
| Babel 공식 문서 | [https://babeljs.io/docs/en/configuration](https://babeljs.io/docs/en/configuration) |
| ESLint 공식 문서 | [https://eslint.org](https://eslint.org) |
| React 보일러플레이트 예시 | [https://github.com/fstwon/ts_react_boiler_plate](https://github.com/fstwon/ts_react_boiler_plate) |

## 추가 제안
- Vite 기반 보일러플레이트도 병행하여 고려해볼 수 있음
- 향후 팀 내 boilerplate 저장소 관리 및 CI/CD 환경까지 구성하면 이상적