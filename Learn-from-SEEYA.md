# useEffect deps의 eslint 에러 트래킹

- 함수 내부 setState에서 콜백으로 넘겼을 때 
  - useEffect 빈배열 deps인 상황에서 eslint에 에러가 발생하지 않음 => 해당 함수가 최신이 아니어도 setState가 잘 동작할 수 있기 때문
- 함수 내부에서 setState에서 콜백으로 넘기지 않을 때 (Ex. `function foo () { setCount(count+1) }` )
  - useEffect 빈배열을 넣었을 시 eslint가 해당 함수를 넣으라고 알람이 나온다.  