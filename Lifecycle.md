### 클래스형 컴포넌트의 생명주기 메서드

#### constructor()
- 컴포넌트가 생성될 때 호출된다. 상태를 초기화하거나 메서드를 바인딩하는데 사용된다.

#### componentDidMount()
- 컴포넌트가 마운트된 후 한 번 호출된다. API호출, 구독 설정 등 컴포넌트가 DOM에 추가된 이후에 수행할 작업을 여기에 작성한다.

#### componentDidUpdate(prevProps, prevState)
- 컴포넌트가 업데이트된 후 호출된다. 이전 속성이나 상태를 참고하여 업데이트 후 작업을 수행할 수 있다.

#### componentWillUnmount()
- 컴포넌트가 언마운트 되기 전에 호출된다. 타이머 정리, 구독해제 등 리소스를 정리하는데 사용된다.

#### shouldComponentUpdate(nextProps, nextState)
- 컴포넌트가 업데이트되기 전에 호출된다. 업데이트 여부를 결정할 수 있는 논리를 작성할 수 있다. true를 반환하면 업데이트가 진행되고, false를 반환하면 업데이트가 중단된다.

```ts
import React, { useEffect } from "react";

const MyComponent = () => {
  useEffect(() => {
    // componentDidMount와 componentDidUpdate의 역할
    console.log("컴포넌트가 마운트되었습니다.");

    return () => {
      // componentWillUnmount의 역할
      console.log("컴포넌트가 언마운트됩니다.");
    };
  }, []); // 의존성 배열이 비어 있으면 마운트와 언마운트 시에만 실행

  return <div>안녕하세요!</div>;
};

```


메서드 | 호출 시점 | 설명
-- | -- | --
constructor() | 컴포넌트 생성 시 | 초기 상태 설정 및 메서드 바인딩
componentDidMount() | 마운트 후 | API 호출, 구독 설정 등
componentDidUpdate() | 업데이트 후 | 이전 props/state와 비교하여 작업 수행
componentWillUnmount() | 언마운트 전 | 리소스 정리
shouldComponentUpdate() | 업데이트 전 | 업데이트 여부 결정
useEffect | 마운트, 업데이트, 언마운트 시 | 생명 주기 관리 및 클린업

<p></p>