# MSW

## MSW 도입 배경

프로그라피 활동이 마무리 되면서 aws 서버가 닫혔다. 기존에 모든 API의 목데이터를 구축해 놓지 않았기 때문에 프론트 개발이 진행이 안되는 상황이다. 

기존에도 백엔드에서 에러가 나면 특정 페이지는 작업이 힘들기 때문에 목데이터를 구축해야지라는 생각만 하고 있었는데 이번에 정비할 기회에 작업하기로했다.

목데이터를 두고 Promise로 목데이터를 관리할 수 있지만 MSW라는 것을 사용해볼 계획이다. 

## msw 진행하며 다이나믹 import 관련한 이슈를 만났다.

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