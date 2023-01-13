## 1. Best Practice

캐싱 기능을 제공하는 라이브러리를 사용하지 않고, 순수하게 로컬 캐싱을 하는 방법을 기존에는 생각해본적이 없었습니다. 따라서 로컬 캐싱을 하는 이유를 먼저 팀원들과 논의하였습니다. 로컬 캐싱을 도입함으로 인해 반복된 api 호출을 줄여 서버와의 통신 코스트를 조금이라도 더 줄일 수 있다는 것이 로컬 캐싱의 가장 큰 장점이라고 생각했습니다.

로컬 캐싱이라고 하면 `로컬 스토리지`나 `세션 스토리지` 등 브라우저에서 기본적으로 제공하는 웹 스토리지를 이용하는 방법을 흔하게 떠올릴 수 있겠지만, 이러한 웹 스토리지의 경우에는 디스크와의 I/O 작업을 거치기 때문에, 서버와의 통신 코스트와 디스크 I/O 작업 중 사실 무엇이 더 낫다고 하기 어려웠습니다. 따라서 이러한 디스크에 저장하는 방법이 아닌 In-Memory에 저장하는 방법을 선택하여 I/O 작업으로부터 오는 코스트를 없고자 하였습니다.

## 2. useRef

흔히 useRef 훅은 리액트에서 DOM을 조작할 때만 쓰인다고 알고 있는 경우가 많습니다. 하지만 `useState` 훅과 더불어 `useRef` 또한 리액트에서 어떠한 상태를 저장할 때 쓰이는 훅입니다. 그 둘의 가장 큰 차이점은 `useState`로 관리한 state는 변할 때마다 컴포넌트의 리렌더링이 발생하는 반면, `useRef`로 관리한 state는 리렌더링이 발생하지 않는 것입니다. 따라서 `useState` 대신 `useRef`를 사용한다면 state의 변화로 인한 불필요한 렌더링을 막을 수 있습니다. 또한 컴포넌트가 아무리 렌더링이 되어도 Ref 안에 저장되어 있는 값은 변화되지 않고 그대로 유지가 됩니다.

이 점이 로컬 캐싱에 `useRef` 훅을 택한 포인트입니다. api 호출로 인해 state가 변화할 때마다 리렌더링이 된다면, state 변화에 리렌더링 한번, 또 로컬 캐싱에 리렌더링 한번, 이렇게 비효율적인 리렌더링이 발생하기 때문이죠.

이렇게 `useRef`로 로컬 캐싱의 상태값을 관리하여 컴포넌트의 전 생애주기 동안 로컬 캐싱 값이 유지될 수 있도록 로컬 캐싱을 구현하였습니다.

```typescript
export const useFetch = (url: string) => {
  const cache = useRef<cacheTYPE>({});

  const initialState: stateType = {
    status: 'idle',
    error: null,
    data: [],
  };

  const [state, dispatch] = useReducer(
    (state: stateType, action: actionType) => {
      switch (action.type) {
        case 'FETCHING':
          return { ...initialState, status: 'fetching' };
        case 'FETCHED':
          return { ...initialState, status: 'fetched', data: action.payload };
        case 'FETCH_ERROR':
          return { ...initialState, status: 'error', error: action.payload };
        default:
          return state;
      }
    },
    initialState
  );

  useEffect(() => {
    let cancelRequest = false;

    if (!url || !url.trim()) {
      dispatch({ type: 'FETCHED', payload: [] });
      return function cleanup() {
        cancelRequest = true;
      };
    }

    const fetchData = async () => {
      dispatch({ type: 'FETCHING' });
      if (cache.current[url]) {
        console.info(
          '%ccached data',
          'background: radial-gradient(red, green, blue); padding: 1px;'
        );
        const data = cache.current[url];
        dispatch({ type: 'FETCHED', payload: data });
      } else {
        console.info(
          '%ccalling api',
          'background: radial-gradient(grey, black, grey); padding: 1px;'
        );
        const response = await fetch(url);
        const data = await response.json();
        cache.current[url] = data;
        if (cancelRequest) return;
        dispatch({ type: 'FETCHED', payload: data });
      }
    };

    fetchData();
    return function cleanup() {
      cancelRequest = true;
    };
  }, [url]);

  return state;
};

```
## 3. 결과

<img width="471" alt="image" src="https://user-images.githubusercontent.com/62709718/212235734-0c0521aa-c59a-4a28-825c-8b5545c4bd8f.png">

위 이미지와 같이 이미 한번 호출했던 api 결과값에 대해서는 또 한번의 api 호출이 아닌 로컬 캐싱된 값을 가져와 활용하는 것을 콘솔에서 확인할 수 있습니다.