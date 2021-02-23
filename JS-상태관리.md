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

1. 상태 변경시 렌더링이 필요한 state와, 값만 변경되고 렌더링이 필요 없는(경우가 있는지 모르겠지만) 값 변경은 개별필드로 구분한다.
2. 상태 변경값이 적용되는 해당 DOM만 다시 렌더링하는 구조로 개선시킨다. 가상돔 적용 
3. 자식 컴포넌트가 받는 props에 변경사항이 없다면, 리렌더링 하지 않는다. ( props 비교 함수 필요 )
4. innerHTML에 template를 할당한 후에 애니메이션 효과를 위한 class를 추가한다. (혹은 반대로 class를 먼저 추가하고 진행한다.)
두 방식에 차이점이 있는지는 아직 파악하지 못 함.

