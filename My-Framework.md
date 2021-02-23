현재까지 사용하던 Component 구조 

![Component_flow](https://user-images.githubusercontent.com/41738385/108870238-47855300-763b-11eb-987d-573f5d73a8ee.png)

constructor - $target, props, 초기화 

setup - 컴포넌트 생성시 공통 생성자 이후, 여기가 mount라는 이름이 여기에 맞을 것 같다. state 초기화 (React 구조 참고)
constructor에 super 이후에 추가하고 삭제되어도 흐름상 차이 없음. 

render - state값을 기반으로 getTemplate 호출, innerHTML

mounted - 자식 컴포넌트 생성, this 바인딩을 통해 자식이 부모의 상태를 변경, rerender할 수 있게 함.

setEvent - render 된 후에 DOM을 탐색해서 이벤트리스너 등록 전체 관리

addEvent - setEvent에서 호출되며, 각 선택자에게 리스너 등록

setState - 상태를 변경하고 render 다시 호출 