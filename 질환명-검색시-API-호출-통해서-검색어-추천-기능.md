## 1. Best Practice 선정

### a. useFetch custom hook을 이용한 상태분리

 initialState 작성 후, useReducer를 사용하여 ‘FETCHING’, ‘FETCHED’, ‘FETCH_ERROR’ case를 분류 하였습니다. 위의 사항을  api binding 시 적용했습니다.

- useFetch.ts
    
    ```jsx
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
    ```
    
- app.tsx
    
    ```jsx
    const url =
        keyword && `${process.env.REACT_APP_SERVER_URL}/sick?q=${keyword}`;
    const { data: searchResult } = useFetch(url);
    ```
    

### b. 검색 결과에 대한 input focus 처리

focus 라는 상태값과 검색값인 keword 상태값을 사용하여 input focus 시의 style 처리를 및 리스트 출력을 조건부로 처리하였습니다. 또한 a 에서 바인딩한 값을 사용하여, 결과값이 없을 경우 ‘검색어 없음’을 출력합니다.

```jsx
//검색창 input 내부
<input
  type="text"
  onFocus={() => setFocus(true)}
  onBlur={() => setFocus(false)}
  onChange={MemoizedHandleChange}
  className={!keyword ? 'search-input' : 'search-input keyword'}
  placeholder={!focus ? '질환명을 입력해 주세요' : ''}
/>

//focus 및 keword가 있을 시 list의 결과 출력
{focus && keyword.trim() && (
        <div className="keyword-contents">
          <p className="keyword-sub-title">추천 검색어</p>
          {searchResult?.length === 0 && (
            <p className="keyword-none">검색어 없음</p>
          )}
          {searchResult && (
            <ul className="keyword-list">
              {searchResult.map((result: any, index: any) => (
                <li
                  key={result.sickCd}
                  className="keyword-item"
                  style={index === cursor ? { backgroundColor: '#ededed' } : {}}
                  onClick={() => setSelected(result)}
                  onMouseEnter={() => setHovered(result)}
                  onMouseLeave={() => setHovered({ sickCd: '', sickNm: '' })}
                >
                  <img
                    src="images/icon_search.png"
                    alt="search-icon"
                    className="search-icon"
                  />

                  {result.sickNm.split(keyword)[0]}
                  <strong>{keyword}</strong>
                  {result.sickNm.split(keyword)[1]}
                </li>
              ))}
            </ul>
          )}
```