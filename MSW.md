# MSW

[PR](https://github.com/SEEYA-ARCHIVE/SEEYA-ARCHIVE-FRONT/pull/83)

## MSW 도입 배경

프로그라피 활동이 마무리 되면서 aws 서버가 닫혔다. 기존에 모든 API의 목데이터를 구축해 놓지 않았기 때문에 프론트 개발이 진행이 안되는 상황이다. 

기존에도 백엔드에서 에러가 나면 특정 페이지는 작업이 힘들기 때문에 목데이터를 구축해야지라는 생각만 하고 있었는데 이번에 정비할 기회에 작업하기로했다.

목데이터를 두고 Promise로 목데이터를 관리할 수 있지만 MSW라는 것을 사용해볼 계획이다. 

## msw 진행하며 다이나믹 import 관련한 이슈를 만났다.

결국 이 이슈는 async 함수 내 await를 만났을 시 어떻게 실행되는 지 잘 몰랐기 때문에 발생한 이슈.

await을 만나면 await걸린 함수를 실행하고 뒤의 컨텍스트는 마이크로태스크큐에 넣어둔다. async함수 밖 컨텍스트를 다 실행하고 다시 꺼내와서 await 뒤의 작업을 진행한다. 

아래 1번, 2번 케이스에서는 import+then, async+await에서 setUpMocks함수를 import하고 실행하기 전에 외부 컨텍스트가 실행된다. 그렇기 때문에 msw가 setup되기 전에 API콜이 발생하는 이슈였다.

```
const isServer = typeof window === 'undefined';

export const setUpMocks = async () => {
  if (isServer) {
    const { server } = await import('./server');
    server.listen();
  } else {
    const { worker } = await import('./browser');
    worker.start();
  }
};

```

```
/**
 * 1번 실패
 */
// (async () => {
//   await import('../src/api/mock/index').then(({ setUpMocks }) => setUpMocks());
// })();

/**
 * 2번 실패
 */

// (async () => {
//   const { setUpMocks } = await import('../src/api/mock/index');
//   setUpMocks();
// })();

/**
 * 3 -성공
import { setUpMocks } from '../src/api/mock/index';
 * 
 * (async () => {
  await setUpMocks();
})();
 */
```

## 서버 내부의 fetch 요청이 msw에 intercept되지 않는 이슈 

- 노드 버전 18에서 fetch가 도입되면서 기존의 msw는 해당 내용까지 커버되지 않음
- https://github.com/mswjs/msw/issues/1226

스크립트에 experimental기능 끄는 것을 추가해서 해결 `NODE_OPTIONS=' --no-experimental-fetch'`

---

MSW를 적용했다. 서버가 닫혀있기 때문에 목데이터를 관리하지 않고 있던 상황에서 개발을 할 방법이 없었는데, msw를 적용하면서 기존 코드 수정은 없이 프론트 개발이 가능해졌다.

MSW의 최대 장점은 기존 코드 수정이 필요 없다는 것 아닐까? 

셋팅하면서 이슈들이 많이 발생했지만 이슈에서 배운점도 있었고, msw 도입이 필요한 시기여서 잘 적용한 것 같다. 
