# Convention Guide

## Typescript

### Type 정의 원칙
- type이 필요한 경우를 제외하고 interface를 사용하는걸 원칙으로 한다. 
- 한개의 데이터는 최대한 extends, Pick, Omit 등을 사용하여 재사용한다.
- any의 사용을 자제한다. 필요 시 unknown을 사용할 수 있다.

### Components, hooks
- propType의 경우 해당 컴포넌트 최상위에서 관리한다.
- 해당 composable에서만 사용될 때는 composable 내부에서 관리를 원칙으로 하지만, 
2 곳 이상에서 사용되는 경우 무조건 types 내부의 공통 모듈로 분리한다.


### Hierarchy
- 카테고리 별로 관련있는 interface를 한 개의 파일에서 관리한다.
```
types
├── cart.ts
└── user.ts
```




- cart.ts 내부의 예시 
```
interface CartItem {
 ...
}

interface CartCard {
 ...
}
```

## State Library
- 서버와 주고받는 데이터를 React Query를 사용한다. 
- UI에 한정된 상태에만 Recoil을 사용한다.


## CSS
- 동적인 요소가 필요한 부분에만 CSS in JS 를 사용한다.
- 그 외의 부분에는 Tailwind를 사용하는걸 원칙으로 한다. 

## Commit Message
- feature: 새로운 기능 추가
- fix: 버그 수정
- doc: 문서 수정
- style: 코드 포맷팅, 세미콜론 누락, 코드 변경 없는 경우
- refactor: 리팩토링
- test: 테스트 코드, 리팩토링 테스트 코드 추가
- chore: 빌드 업무 수정, 패키지 매니저 수정
