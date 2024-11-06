[캐러샐의 초기값을 설정하기 위해](https://github.com/Project-aniwhere/Aniwhere-FE/wiki/%EC%BA%90%EB%9F%AC%EC%83%90%EC%9D%98-%EC%B4%88%EA%B8%B0%EA%B0%92%EC%9D%84-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%B4)에서 이어집니다.
# 어쩌다보니 모든 컴포넌트가 SSR이 되어버렸다!
저번에 jotai의 useHydrateAtoms을 통해 서버에서 얻은 기기타입을 jotai의 초기 상태값으로 지정해주었습니다.
그런데 예상치 못한 문제가 발생했습니다.  
![image](https://github.com/user-attachments/assets/f5ef4073-55ba-48d1-911f-b2799cfd7c9c)  
빌드하고 보니까 모든 컴포넌트가 SSR으로 변해있었습니다!  
서버에서 필요한 값이 하위 컴포넌트에 필요한 모양이라 그런듯 합니다
![image](https://github.com/user-attachments/assets/44114de3-864d-4183-8efe-5b5e2dae51d4)  
이전에는 이랬습니다.  

사실 한두명 들어오는 서비스의 사용자 입장에서는 별 상관 없습니다. 로딩해야할 용량이 커진것도 아니고 한두명 서비스하는데 SSR이라고 성능에 문제를 미치지 않을 테니까요. 그러나 만약? 천명이 동시에 사용하는 서비스라면 어떨까요?

k6 를 통해 한번 간단하게 테스트 해보죠.

# k6란?
[참고자료] (https://velog.io/@bubblegum95/TIL-K6%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%9C-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8)
```
k6는 Go로 작성된 성능 및 부하 테스트 도구로, 환경 설정이나 테스트 스크립트를 JavaScript 파일(.js) 형식으로 작성합니다. YAML이나 다른 형식이 아닌, JavaScript를 사용하는 것이 k6의 특징 중 하나입니다. 이를 통해 사용자는 테스트 시나리오를 프로그래밍 방식으로 세밀하게 제어할 수 있으며, 조건부 로직, 변수 사용, 외부 데이터 소스로부터 데이터 가져오기 등 복잡한 테스트 케이스를 구현할 수 있습니다.
```
라고 합니다

## 작성 시나리오
간략하게 동시접속자 1000명을 예시로 테스트해봤습니다.
![image](https://github.com/user-attachments/assets/816df884-03b0-4995-80ea-2755854dc690)
SSR의 경우
![image](https://github.com/user-attachments/assets/5bf7f80e-4988-4ec9-9b42-8d3c2d102580)
SSG의 경우

속도가 어마어마하게 느려졌습니다. 모든 페이지가 SSR인 경우입니다 전반적으로 4배 정도 느려지는 경향이 있습니다.

[개발로만 해결하는 것이 답은 아니다](https://github.com/Project-aniwhere/Aniwhere-FE/wiki/%EA%B0%9C%EB%B0%9C%EB%A1%9C%EB%A7%8C-%ED%95%B4%EA%B2%B0%ED%95%98%EB%8A%94%EA%B2%8C-%EB%8A%A5%EC%82%AC%EB%8A%94-%EC%95%84%EB%8B%88%EB%8B%A4)
