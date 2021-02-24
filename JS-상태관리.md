## 상태관리 컴포넌트 모듈 구조

![Component_flow](https://user-images.githubusercontent.com/41738385/108870238-47855300-763b-11eb-987d-573f5d73a8ee.png)

- **constructor**  
  $target, props, 초기화 

- **setup**  
  state 초기화, 데이터 흐름에 포함되지 않는 개별 필드 추가 등. init, mount가 더 어울리는듯

- **render**  
getTemplate에서 반환받은 컴포넌트의 template를 innerHTML에 추가, mounted 호출 

- **getTemplate**  
state값을 기반으로 템플릿 리터럴 형태 반환 

- **mounted**  
자식 컴포넌트 생성 및 props 전달

- **setEvent**  
render가 완료된 컴포넌트에 이벤트 등록 (addEvent 호출)

- **addEvent**  
**컴포넌트 $target**에 대상, 콜백 함수를 받아 이벤트 위임 등록

- **setState**  
컴포넌트의 상태를 변경하고 render 호출 

### 문제점

1. 상태가 변경되면 컴포넌트 **전체**가 다시 렌더링된다. (위 이미지의 빨간선 흐름)

2. 그 과정에서 **자식 컴포넌트는 전부 새로 생성된다(모든 과정을 다시 반복)** (위 이미지의 실선 - 검은선 흐름)

3. 변경된 상태를 기반으로 작성된 새로운 템플릿 리터럴(새로운 DOM객체)을 innerHTML에 할당하게 되어 **애니메이션이 적용되지 않는다**
($target은 적용 됨.)  
https://codepen.io/dmgpgdmgpg/pen/eYBeeVg
애니메이션 관련 테스트 코드. 

### 개선 방향 

0. 컴포넌트가 생성되는 것을 mount라고 한다. 기존에 사용하던 mounted나 setup을 적절하게 수정한다.

1. setState로 state가 변경되었을 때, 이후 렌더링이 필요한지, 아닌지 구분하고 render를 호출한다. (기존에는 무조건 호출했음)

2. 상태 변경값이 적용되는 해당 DOM만 다시 렌더링하는 구조로 개선시킨다. 가상돔 적용 (기존에는 컴포넌트 전체를 렌더링함) 

3. 자식 컴포넌트가 받는 props에 변경사항이 없다면, 리렌더링 하지 않는다.
자기 자신의 변경은 state를 기반으로, 자식요소의 변경은 전달해주는 props를 기반으로한다.
즉 자식 입장에서 전달받는 props값이 변경되어 **자신의 state가 변경된다면**  1번의 과정을 거친다.

4. innerHTML에 template를 할당한 후에 애니메이션 효과를 위한 class를 추가한다. (혹은 반대로 class를 먼저 추가하고 진행한다.)
두 방식에 차이점이 있는지는 아직 파악하지 못 함. 

### 2차 고려 사항..

도저히 지금의 구조로는 **부모 요소가 렌더링 될 때, 자식 요소의 렌더링을 막는 방법**이 떠오르지 않는다.

리액트의 구조를 찾아보니 **부모 요소는 자식 요소를 생성하는 요소가 아니다**, 생성은 App(최상위 컴포넌트)에서 한다.
render도 App에서한다. 



