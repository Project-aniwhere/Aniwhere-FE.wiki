# 초기에 쓰기로 한 Zustand

전역 상태관리 라이브러리는 redux,recoil,zustand 등 여러 라이브러리가 존재합니다.
그 중 저희는 zustand를 선택했는데 이유는 간단하게 두가지입니다.

1. 학습의 목적
2. 가볍고 쓰기 쉽다

두가지 목적에 의해 Zustand를 선택했었습니다.

# 하지만, Next.js와 Zustand는 상극이다.
사용하던 중 뭔가 이상함을 느낍니다.모든 상태라이브러리를 써본건 아니지만, 최소한 써본 Redux와 Jotai (아 물론 Jotai는 Provider를 쓰면 redux처럼, 안쓰면 zustand와 유사하게 동작합니다.), 좀 다른 이야기지만 React-Query에서조차 항상 최상단에 Provider를 제공해주며 개발을 했습니다. 근데 Zustand는? Provider를 제공해주지 않아도 사용이 가능했습니다.

## 왜 provider가 없는데?
결과부터 말씀드리면 zustand는 react에 종속된 상태관리 라이브러리가 아닙니다.
Redux를 예시로 들면, Redux를 리액트 외의 다른곳에서는 쓸 수가 없습니다. React의 Context에 종속되어 있으니까요.
하지만 zustand는 React Context에 종속된 것이 아닌, 모듈기반으로 관리됩니다. 클로저 기반으로 상태는 따로 관리되어 있습니다. 그래서 vue.js 같은 다른 라이브러리/프레임워크 에서도 사용이 가능합니다. 

## 근데 Provider가 없는거랑 Next.js랑 무슨 상관인데
Next.js는 이번 app router를 사용하면서 RSC를 적극적으로 사용중입니다. 
(RSC에 관한 내용은 https://velog.io/@leeguts/Next.js-%EB%A5%BC-%EC%B2%98%EC%9D%8C%EC%93%B0%EB%8A%94-%EC%82%AC%EB%9E%8C)
그래서 서버에서 초기 html을 만들어주고, 이걸 클라이언트가 받아서 Hydration을 거쳐 렌더링을 합니다. 그런데 초기에 Zustand는 모듈 기반으로 상태가 관리된다고 말씀드렸습니다. 모듈 기반이기 때문에 서버컴포넌트 입장에서는, 서버에 있는 모듈의 state를 가져와서 초기값을 구성해주고, 클라이언트는 클라이언트에서 사용할 모듈의 state가 각각 따로 놀게 됩니다. 별거 아닌건가? 라고 생각하시겠지만, 예를 들어 서버에서 현재 유저의 accessToken을 zustand에 hydrate 해놓으면 다른 클라이언트가 모두 접근해버리는 초유의 문제가 발생합니다. 

## Zustand store를 각 클라이언트마다 만들어주면 되는거잖아!
맞습니다! 이게 해결책이고 공식문서에서도 이렇게 안내 해 줍니다. 근데 이렇게 만들면 zustand를 사용하는 가장 큰 장점인 간단한 코드라는 장점이 사라집니다. 사실 쓸 이유가 70%는 빠지죠.

# jotai를 선택했다.
그래서 고른것이 jotai입니다. atomic하게 동작하면서, provider 또한 사용 가능해 react에 종속시킬 수 있고, 사용방법 또한 매우 쉽습니다.
jotai를 많이 써보진 않았지만, 앞으로 공부하며 새로운 방법을 모색해야합니다.

