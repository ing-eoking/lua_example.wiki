### 루아 스크립트를 활용한 간단한 사칙연산 기능 구현
- 루아 스크립트 실행만으로도 사칙 연산 실행이 가능
- But, 해당 샘플은 루아와 C 언어와 어떻게 결합하여 사용하는지 보여주는 목적

  - C 언어에서 루아 스크립트를 호출하는 방식
  - 루아 스크립트에 C 함수를 등록하는 방식
- 가상 스택? 
  - 한 프로그램에 2가지 언어(C, 루아)를 활용하여 동작을 수행
  - 이 때 C 와 루아, 서로 직접적인 값 공유나 전달이 불가
  - C 에서 루아에 값을 전달하거나 스크립트 수행 결과를 가져오고 싶을 때 활용되는 공간

      <img src=https://github.com/ing-eoking/lua_example/assets/78298368/ca45d279-babd-4d6c-9e25-ec2e9d5d8f93 width=300>
- 샘플
  - 루아에 C 사칙연산 함수를 등록하고, C에서 이 사칙연산 함수를 루아를 통해 호출
  - 의미없는 과정같아 보이지만 해당 방식의 이유

    - C 에서 사용중이던 데이터를 모두 일일히 가상 스택을 통해 루아에 전달이 힘듬
    - 루아 스크립트 자체로 큰 프로그램 연산 처리보다는 간단한 로직(ex. if 문) 처리
    - 등록된 C 함수 결과를 다시 이어서 루아 스크립트 내에서 활용이 가능
  - 왜 루아를 사용하는가?
    - 배우고 다루기 쉬운 언어
    - C, C++ 과 결합성이 좋음
      - Java에서는 LuaJ(Java로 만든 루아)를 통해 활용이 가능하다고 함
    - 다른 스크립트 언어에 비해 비교적 빠름
- 동작 방식
1. 루아 스크립트에 전달할 C 사칙연산 함수들을 미리 정의
    - 해당 함수 또한 C 이므로 가상스택을 통해 parameter를 받음
    - 관련 코드 (ex. add)
    ```c
      int add(lua_State *L)
      {
          int a = (int)lua_tointeger(L, -2); //가상 스택에서 첫 번째 인자를 받음 
          int b = (int)lua_tointeger(L, -1); //가상 스택에서 두 번째 인자를 받음
          lua_pushnumber(L, a + b); // 연산 결과를 가상 스택에 넣음
          return 1;
      }
    ```
2. 루아 스크립트에 C 사칙연산 함수(`add`, `sub`, `mult`, `div`, `mod`)들을 사전에 등록
    - 관련 코드
    ```c
      void register_function(lua_State *L) // C 사칙연산 함수들을 루아에 등록하는 함수
      {
          int i = CALC_NUM; // CALC_NUM = 5
          int (*calcPointer[CALC_NUM])(lua_State *L) = {add, sub, mult, div, mod};
          char *calcName[CALC_NUM] = {"add", "sub", "mult", "div", "mod"};
          // 총 5가지의 사칙연산 함수 포인터를 루아에 전달
          lua_newtable(L); 
          // 이 때에 편의성을 위해 함수 이름과 함수 포인터를 'calc'라는 map 자료형에 저장
          while(i--) {
              lua_pushstring(L, calcName[i]); // 함수 이름을 key로
              lua_pushcfunction(L, calcPointer[i]); // 함수 포인터를 value로 하여 저장
              lua_settable(L, -3);
          }
          lua_setglobal(L, "calc"); // 함수들이 저장된 map 자료형의 이름을 'calc'로 지정
      }
    ```
2. C 에서 루아를 통해 함수 호출
```c
cmd = "return calc.add(10, 20)"
luaL_dostring(L, cmd); // string 형태의 lua code를 수행
printf("result : %.2f\n", lua_tonumber(L, -1));
```