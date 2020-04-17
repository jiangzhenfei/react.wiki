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
  // 如果workInProgressHook存在就把新建的hook插入链表的尾部 
  // fiber.memoizedState = workInProgressHook          // ********* 当前hook创建的 *********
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
  // 先创建update
  const update = {
    expirationTime,
    suspenseConfig,
    action,
    eagerReducer: null,
    eagerState: null,
    next: (null: any),
  }
  // 把update 添加到 queue.pending的尾部
  // Append the update to the end of the list.
  const pending = queue.pending
  if (pending === null) {
    // This is the first update. Create a circular list.
    update.next = update;
  } else {
    update.next = pending.next;
    pending.next = update;
  }
  queue.pending = update;

  const currentState= queue.lastRenderedState
 
  // 这里 lastRenderedReducer 就是 basicStateReducer
  // basicStateReducer内部做的就是 
  // return typeof action === 'function' ? action(state) : action
  const eagerState = lastRenderedReducer(currentState, action)

  update.eagerReducer = lastRenderedReducer
  update.eagerState = eagerState
  /*** 上面主要一大串就是为了就是在当前的fiber的 memoizedState生成的 pending 添加 update
  {
    dispatch:function () { … }
    lastRenderedReducer:function basicStateReducer(state, action) { … }
    lastRenderedState:0
    pending: {
        action:1
        eagerReducer:function basicStateReducer(state, action) { … }
        eagerState:1
        expirationTime:1073741823
        next:Object {expirationTime: 1073741823, suspenseConfig: null, action: 1, …}
        priority:98
        suspenseConfig:null
    }
  }
  上面主要一大串就是为了*** /
   
  scheduleUpdateOnFiber(fiber, expirationTime)
}
```
然后开始执行我们熟悉的scheduleUpdateOnFiber  
scheduleUpdateOnFiber ——-> 会去更新我们的function组件 ——-> updateFunctionComponent ——-> 更新我们的children，就要执行组件方法 ——->  
此时又会跑进 const [count, setCount] = React.useState(0) ——-> 最后执行 updateReducer

#### updateReducer
```js
function updateReducer<S, I, A>(
  reducer: (S, A) => S, // useState 所代表的 reducer为 basicStateReducer
  initialArg: I,
  init?: I => S,
): [S, Dispatch<A>] {
  // 找到当前执行的hook
  /*** 数据结构如下
    baseQueue:null
    baseState:0
    memoizedState:0
    next:null
    queue: {
      dispatch:function () { … }
      lastRenderedReducer:function basicStateReducer(state, action) { … }
      lastRenderedState:0
      pending:Object
    }
  数据结构如下 ***/  
  const hook = updateWorkInProgressHook()
  
  ....
  
  // Process this update.
  if (update.eagerReducer === reducer) {
    // If this update was processed eagerly, and its reducer matches the
    // current reducer, we can use the eagerly computed state.
    newState = ((update.eagerState: any): S);
  } else {
    const action = update.action;
    newState = reducer(newState, action);
  }
  // 更新hook的状态
  hook.memoizedState = newState;
  hook.baseState = newBaseState;
  hook.baseQueue = newBaseQueueLast;
  // 更新queue的lastRenderedState值为算出来的值
  queue.lastRenderedState = newState;
  
  const dispatch = queue.dispatch
  // 返回新的值和方法
  return [hook.memoizedState, dispatch]
  
}
```
function 组件内 const [count, setCount] = React.useState(0)就拿到了新的值  
然后执行后面的function 组件跟新流程


