# React 기반 프론트엔드 개발 환경 (프레임워크) 구축

## 개요

CRA와 같은 프레임워크 툴을 사용하여 프론트엔드 개발 환경을 구축하는 것보다 React 기반의 프레임워크를 직접 만들어 개발 환경을 구축하자는 의견이 나옴

### 필요성과 이유

1. 25.2.14일 React에서 공식적으로 Create React App(CRA)를 지원 중단한다고 밝힘
   (출처: https://okky.kr/articles/1527414, React 공식 문서 : https://react.dev/blog/2025/02/14/sunsetting-create-react-app)

   - 지원 중단 글 요약

   1. CRA를 가지고 고성능 프로덕션 제작이 어렵다.
   2. 프론트 엔드 최적화 기술을 위한 기능을 기본적으로 제공하지 않는다.
   3. 내부적으로 활성 유지 보수자가 없다.

2. Next.js, React-Router, Expo 등 다른 프레임워크 팀에서 만든 패키지를 사용하는 경우도 있으나 해당 프레임워크를 필요로 하지 않을 수 있다.

   - 사용을 한다면 vite에서 제공하는 패키지 또는 React-Router 팀에서 관리하는 패키지 정도 사용 가능

3. CRA를 사용하여 프로젝트 생성 시 필요하지 않은 패키지도 포함되어 의도하지 않은 프로젝트 성능 저하를 발생시킬 수 있다.

   - 컴파일, 번들링 등 프론트엔드 최적화 문제와 연관

4. 컴파일, 번들링, 트랜스파일, js 모듈에 대한 이해 등 프론트엔드의 개발 환경에 대한 전반적인 지식 습득

5. 개발 환경을 구축 후 해당 개발 환경을 지속적으로 사용 가능하다. (boiler-plate)

6. 사용하고 싶은 패키지를 자유롭게 선택하여 프로젝트 환경에 포함할 수 있다.

### 단점

1. Webpack, vite, rollup, parcel 등 js, react 빌드 툴에 대한 이해가 필요하다.

2. 빌드 툴 포함 lint, babel 등 다른 툴에 대한 configuration 학습 시간이 필요하다. (툴의 공식 문서 활용 또는 명확한 레퍼런스 조사)

3. 프로젝트 관리 (배포 환경, 개발 환경 구분 등) 또는 자원 관리에 대해 다수의 plugin 설치가 필요할 수 있다.

4. 3의 이유로 개발 작업 시 예상하지 못한 문제에 직면할 수 있다.

5. 위의 이유로 프로젝트 개발 환경 구축에 많은 시간 자원이 필요할 수 있다.

### 필요 학습

- 컴파일, 트랜스파일 등 빌드 과정 학습 (예상 기간: 1 ~ 2일)
- 빌드 툴이 정해지면 해당 빌드 툴의 공식 문서 우선 학습 후 레퍼런스 조사 (조사 내용은 밋업 시 팀원 간 공유, 예상 기간: 2 ~ 3일)
- 이 외 다른 툴의 configuration 기능 학습 또는 js의 모듈에 대한 학습 (예상 기간: 2일, 필요한 툴의 수 또는 설계에 따라 상이함)

### 개발 환경 구축 과정 요약 (Rollup 기준)

개인적으로 작업했던 boiler-plate는 CRA로 생성한 프로젝트와 최대한 동일한 환경을 맞추기 위해 작업했던 내용이라 불필요한 내용이 추가되었을 수도 있습니다. 또한 config 파일 내 내용은 최소한으로만 동작할 수 있도록 설정하였습니다.

    - https://github.com/fstwon/ts_react_boiler_plate

1. npm 또는 yarn init 으로 node package 프로젝트 초기 세팅

2. react 설치

3. rollup 설치

4. package.json 내 scripts 설정

5. rollup configuration 파일 생성 (rollup.config.js) 설정

6. babel configuration 파일 생성 (babel.config.js) 설정

7. eslint configuration 파일 생성 (eslint.config.js) 설정

8. 그 외 작업 환경에 필요한 plugin 설치
