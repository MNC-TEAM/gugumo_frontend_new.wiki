## 개요
라이브러리 없이 Redux-toolkit으로 커스텀모달을 만들었으나 해당 오류가 저를 반겨줬습니다.

```jsx
A non-serializable value was detected in an action, in the path: `payload.Component`. Value: ƒ Login(param) {
    let { isOpen, onClose } = param;
    _s();
    const { register, handleSubmit } = (0,react_hook_form__WEBPACK_IMPORTED_MODULE_6__.useForm)();
    const router = (0,next_navigation_… 
Take a look at the logic that dispatched this action:  
{type: 'modal/open', payload: {…}}
 
(See https://redux.js.org/faq/actions#why-should-type-be-a-string-or-at-least-serializable-why-should-my-action-types-be-constants) 
(To allow non-serializable values see: https://redux-toolkit.js.org/usage/usage-guide#working-with-non-serializable-data)
```

## 왜 이런 오류가 나는걸까?
Redux Toolkit은 상태가 직렬화가 가능해야합니다.
React 컴포넌트 같은경우 직렬화가 불가능한 값이기 때문에 오류가 발생하는것이며
여기서 직렬화는 redux에서 값을 주고 받을때 값을 string 형태로 변환하고 다시 원래 형태로 돌리는 과정이 필요한데
(JSON stringfy, JSON parse)
컴포넌트는 이것을 할 수 없기 때문에 발생하는 오류 입니다.


## 해결방법
1. Store State에 함수 및 직렬화가 불가능한 값을 넣지 않는것이 가장 좋은방법 입니다.
2. middleware을 통해서 직렬화 가능한 값을 체크하는 기능을 꺼줍니다.
```tsx
export const makeStore = () => {
  return configureStore({
    reducer: {
      modal
    },
    middleware: (getDefaultMiddleware) => getDefaultMiddleware({
      serializableCheck: false,
    })
  })
}
```
