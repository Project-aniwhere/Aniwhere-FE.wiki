# SSG가 적용되지 않는다.

저희 팀은 기존에 Next14 버전을 사용하고 있었습니다.  

모달을 만들때 Parallel Route와 Intercept Route를 조합해 모달 페이지를 구현했습니다.  
그러나 빌드 후 예상치 못한 문제를 발견했습니다.  
<img width="458" alt="image" src="https://github.com/user-attachments/assets/822717e5-62a6-45d0-8700-68d9acc63e7d" />  

현재 로그인 페이지가 모달페이지로 구현되어 있는데, SSG로 렌더링 되는 문제가 있었습니다.

https://github.com/vercel/next.js/issues/52842

# 해결책은? 
같은 문제를 겪는 이슈가 이미 존재했고 이에 대한 해결책은 15버전 업데이트 였습니다.
<img width="458" alt="image" src="https://github.com/user-attachments/assets/22f00965-7b6a-407c-8921-7b56280e370c" />  
15 버전 업데이트 후 정상적으로 모달에 SSG가 적용됨을 알 수 있었습니다.

# 업데이트 후 사이드 이팩트가 있었는가?
## framer motion 라이브러리가 동작하지 않는다.
framer motion은 react18 버전에 의존하고 있기 때문에 react19 버전을 사용하는 next15와 호환되지 않는 문제가 있습니다. 그러나 현재 framer-motion을 적극적으로 사용하고 있지는 않으므로 이를 대신해줄 다른 라이브러를 찾아야 할 예정입니다.
## 기존 request API들이 비동기로 변경됨
https://nextjs.org/blog/next-15#async-request-apis-breaking-change  
기존 headers, cookies 같은 함수가 비동기로 변경되었습니다. 이에 따라 동기적으로 동작하던 로직들을 비동기 로직으로 변경해야 합니다.