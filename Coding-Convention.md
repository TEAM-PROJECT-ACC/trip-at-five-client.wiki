## Front-end
> 작성자 : [장원일](https://github.com/fstwon)

### 들여쓰기

- 들여쓰기는 space `2|4(선택해야 합니다)` 문자를 사용합니다.

### 문자열

- 특별한 경우를 제외하고 `문자열`은 `작은 따옴표`를 사용합니다.

```js
let text = '123';
```

### 문장

- 함수(메서드)를 제외한 문장의 끝에는 반드시 `;` (세미콜론)을 사용합니다.
- 한 줄에 하나의 문장만 허용합니다.

### 함수 선언문/함수 표현식

- `컴포넌트` 또는 `전역으로 선언된 함수`에 대해서 function 키워드를 사용한 `함수 선언문`을 사용합니다.
- `컴포넌트 내부 메서드` 또는 `콜백함수`, `익명함수`에 대해서는 `화살표 함수(함수 표현식)`를 사용합니다.

```js
// 함수 선언문을 사용한 컴포넌트 선언
function Component() {
  const func2 = () => {}; // 함수 표현식을 사용하여 컴포넌트 메서드 선언
}

[].map(() => {}); // map이 전달 받는 callback/익명 함수에 대한 함수 표현식 사용
```

### 식별자

- 컴포넌트를 제외한 식별자는 소문자로 시작합니다.
- 함수, 변수명에 대해서는 `camel-case`를 사용합니다.
- `상수`는 모두 `대문자`로 작성하며 `snake-case`를 사용합니다.
- `boolean` 타입의 변수명은 ` is, has, can`의 접두사를 사용하여 선언합니다.
- `boolean` 타입을 제외한 변수명은 `명사`로 선언합니다.
- 함수명은 `동사`로 선언합니다.
- 식별자만 보고 데이터의 형태 또는 기능을 유추할 수 있어야 합니다. (직관적 의미의 이름)
- 너무 길지 않은 식별자는 줄임말을 지양합니다.
- 배열의 변수명은 요소의 이름 뒤에 `list`를 붙여 선언합니다.
- 컴포넌트 내부에서 직접 정의하는 이벤트 핸들러 함수는 handle 로 시작합니다.
- props로 전달하는 이벤트 함수는 on으로 시작합니다.

```js
function ParentComponent() {
  const handelClick = () => {}

  return (
    <ChildComponent onClick={handleClick}>
  )
}
```

### default export / export

- 컴포넌트 또는 유틸리티와 같은 공용 기능의 함수 등을 내보낼 시 export default 가 아닌 `export`를 사용합니다.

```js
export function numUtil() {}

export function stringUtil() {}
```

### 반복되는 문자열의 사용

- 반복되는 문자열은 유형에 따라 객체로 묶어 사용합니다. (Enum 타입)
- `Object.freeze()` 메서드를 사용하여 데이터 타입의 불변성을 유지합니다.
- Enum 타입의 객체는 pascal-case로 선언합니다.

```js
// pascal-case 사용
const ColorSet = {
  RED: 'red',
  BLUE: 'blue',
  GREEN: 'green',
};

// Enum 객체 변환
Object.freeze(ColorSet);
```
