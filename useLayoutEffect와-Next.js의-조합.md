# useLayoutEffect는 어떤 함수일까?

한마디로, v-dom이 실제로 그려지기 전에 실행되는 useEffect입니다.
``` js
const Component = () => {
  const [count1, setCount1] = useState(0);
  const [count2, setCount2] = useState(0);

  useEffect(() => {
    setCount1(10);
  }, []);

  useLayoutEffect(() => {
    setCount2(10);
  }, []);

  return (
    <div>
      {count1}
      {count2}
    </div>
  );
};

```

이런 컴포넌트가 있다고 가정하면, count1은 useEffect에 의해, paint가 완료되고 나서 setCount1(10)이 동작하기 때문에 0으로 잠깐 보였다가 10으로 변경되는 깜빡이는 현상을 볼 수 있습니다.
하지만 useLayoutEffect는 paint가 되기 이전에 동작하기 때문에 바로 10으로 보입니다.

![image](https://github.com/user-attachments/assets/10fa7c65-89b6-4cf5-b54a-f89657ba280e)
![image](https://github.com/user-attachments/assets/eef5e3b2-9289-409a-b54d-52a4c90e6a64)

둘의 차이를 보면 실행시점에 차이가 있습니다.

# 그러면 Next.js와 조합한다면?
위에 있는 함수를 다시 실행해보도록 한다면? 둘다 0으로 보였다가 10으로 바뀌는 모습을 볼 수 있습니다.

## 왜 그럴까?
Next.js의 동작원리를 생각하면 이해 할 수 있습니다.

Next.js는 Client Component, Server Component로 나뉩니다. 
Client Component, Server Component 의 공통점은 둘 다 서버에서 렌더링을 해 줍니다.
차이점은 Client Component는 클라이언트에서 Hydration 과정을 한번 더 거칩니다.
그리고 Server Component는 브라우저 기반 컨텐츠(window, document)나 리액트 훅을 사용할 수 없습니다.

그러면 위의 컴포넌트는 Client Component라는 것을 알 수 있습니다. 리액트 훅을 사용했으니까요.
이때 위에서 말씀드렸다시피 Client Component 또한, 서버에서 1차적으로 기본값 (여기서는 useState(0) 이므로 0)을 사용해 html을 만들어서 클라이언트에 전달합니다.
이를 클라이언트가 받고, 클라이언트에서 실행할 useEffect,useLayoutEffect를 실행하게 되는데 이미 서버에서 초기값을 기반으로 렌더링 해 뒀기 때문에 사용자의 입장에서는 둘 다 깜빡이는 것으로 보입니다. 

결론으로는 둘은 상극입니다. 필요하다면 
```
function Parent() {
  const [showChild, setShowChild] = useState(false);
  
  useEffect(() => {
    setShowChild(true);
  }, []);
  
  if (!showChild) {
    return null;
  }

  return <Child {...props} />;
}

function Child(props) {
  useLayoutEffect(() => {
    // This is where your layout effect logic can be
  });
}
```
이런식으로 렌더링을 hydration이 다 될 때까지 지연시키는 방법이 있습니다. 


