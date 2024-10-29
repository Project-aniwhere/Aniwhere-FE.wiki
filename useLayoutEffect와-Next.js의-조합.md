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



