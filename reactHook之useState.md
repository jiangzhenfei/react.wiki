我们的例子
```js
import React, { useState }from 'react';
export default ()=>{
  const [count, setCount] = useState(0);
  return (
    <div>
      <h1>{count}</h1>
      <button onClick={()=> setCount(count + 1)}>点击我</button>
    </div>
  )
}
```
react在首次渲染时候如果遇到functionComponent 会去执行这个方法，如下：
```js
let children = Component(props, secondArg)
```
那么自然在执行过程中就会执行到hook相关的方法,在执行 const [count, setCount] = useState(0)时候，我们看看 useState 到底做了什么

#### useState
```js
export function useState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  const dispatcher = resolveDispatcher();
  // 仅仅返回了dispatcher.useState
  return dispatcher.useState(initialState);
}
// 我们深入dispatcher内的useState方法看一看
useState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  try {
    // 主要就是调用了 mountState(initialState);
    return mountState(initialState);
  } finally {
    ReactCurrentDispatcher.current = prevDispatcher;
  }
}

function mountState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  // 创建了workInProgressHook，
  // 如果workInProgressHook存在就把新建的hook插入链表的尾部        // ********* 当前hook创建的 *********
  const hook = mountWorkInProgressHook();                     // baseQueue:null
  // ... 把initialState赋值给memoizedState和baseState           // baseState:0
  hook.memoizedState = hook.baseState = initialState;         // memoizedState:0
  const queue = hook.queue = {                                // next:null
    pending: null,                                            // queue:
    dispatch: null,                                           //   dispatch:function () { … }
    lastRenderedReducer: basicStateReducer,                   //   lastRenderedState:0
    lastRenderedState: (initialState: any),                   //   lastRenderedReducer: basicStateReducer
  }                                                           //   pending:null
  const dispatch = queue.dispatch = dispatchAction.bind(
    null,
    currentlyRenderingFiber,
    queue,
  )
  // 然后我们返回了状态和触发方法
  return [hook.memoizedState, dispatch];
}
```
接下来我们点击了按钮，时间触发最后调用上述的dispatch，即dispatchAction
#### dispatchAction
```js
// 当前的fiber queue是前面绑定的queue，action就是count+1=1
function dispatchAction(fiber, queue, action){
  ...
  var lastRenderedReducer = queue.lastRenderedReducer
  var currentState = queue.lastRenderedState
  var eagerState = lastRenderedReducer(currentState, action)

  update.eagerReducer = lastRenderedReducer
  update.eagerState = eagerState
 
  // 到了这里我靠，很熟悉的感觉，这不就是初始渲染在updateContainer内调用的
  // updateContainer 
  //    -> enqueueUpdate(current, update)
  //    -> scheduleUpdateOnFiber(current, expirationTime)

  scheduleUpdateOnFiber(fiber, expirationTime)
}
```


