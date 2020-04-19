首先看我们的例子：
```js
class Testx extends React.Component {
  constructor(props) {
    super(props)
    this.state = {
      name: 'jiang'
    }
  }
  render() {
    return (
      <p>{this.state.name}</p>
    )
  }
}
const instance = ReactDOM.render(<Testx />,document.querySelector('#app'));
instance.setState({
  name: 'fei'
})
```
在调用setState时候，经过中途复杂的调用后，会调用performSyncWorkOnRoot(root) ——> renderRootSync
#### renderRootSync 
函数会调用 createWorkInProgress 来创建workInProgress，下面1，2，3就是创建workInProgress的过程
1.该函数首先为当前的root更新创建workInProgress  
2.把let workInProgress = current.alternate;不存在则新建workInProgress  
3.把current的childExpirationTime，expirationTime，child，memoizedProps，memoizedState，updateQueue，sibling，index，ref等等复制到workInProgress上   
4.workLoopSync开始不断更新  

#### 先执行rootFiber的更新
由于rootfiber节点的 updateExpirationTime < renderExpirationTime直接执行了 ——> bailoutOnAlreadyFinishedWork  
此时由于childExpirationTime 不小于 renderExpirationTime,克隆所有的子fiber，并且返回第一个
```js
const childExpirationTime = workInProgress.childExpirationTime;
  if (childExpirationTime < renderExpirationTime) {
    // The children don't have any work either. We can skip them.
    // TODO: Once we add back resuming, we should check if the children are
    // a work-in-progress set. If so, we need to transfer their effects.
    return null;
  } else {
    // This fiber doesn't have work, but its subtree does. Clone the child
    // fibers and continue.
    cloneChildFibers(current, workInProgress);
    return workInProgress.child;
  }
```
接着更新Testx对应的fiber ——> updateClassComponent ——> shouldUpdate = updateClassInstance
```js
const oldState = workInProgress.memoizedState;
let newState = (instance.state = oldState);
// 根据workInProgress的updateQueue计算出新的state
// 内部会对updateQueue内的updateQueue.shared.pending进行操作等等
// 最后调用getStateFromUpdate来更新state
// 最后吧instance的state = 新的state，以便下次instance.render()拿到新的节点
processUpdateQueue(workInProgress, newProps, instance, renderExpirationTime)
newState = workInProgress.memoizedState

function getStateFromUpdate<State>(
  workInProgress: Fiber,
  queue: UpdateQueue<State>,
  update: Update<State>,
  prevState: State,
  nextProps: any,
  instance: any,
): any {
  switch (update.tag) {
    case ReplaceState: {
      ... 很多操作
    }
    case CaptureUpdate: {
      ...很多操作
    }
    // 一般的setState是update，走这里
    case UpdateState: {
      const payload = update.payload;
      let partialState
      // 如果是方法就执行方法
      if (typeof payload === 'function') {
        partialState = payload.call(instance, prevState, nextProps);
      } else {
        partialState = payload;
      }
      // 异常的处理
      if (partialState === null || partialState === undefined) {
        return prevState
      }
      // Merge the partial state and the previous state.
      // 我想大家都看得懂
      return Object.assign({}, prevState, partialState);
    }
    case ForceUpdate: {
      hasForceUpdate = true;
      return prevState;
    }
  }
  return prevState;
}

```

上面调用了updateClassInstance会返回一个布尔值来代表当前的classcomponent需要更新不  
接着调用了nextUnitOfWork = finishClassComponent(),里面传入了shouldUpdate，内部如果发现时不需要更新的则直接走  
return bailoutOnAlreadyFinishedWork(),这个上面提过了，直接复制子节点，跳过当前更新  
```js
function finishClassComponent(
  current: Fiber | null,
  workInProgress: Fiber,
  Component: any,
  shouldUpdate: boolean,
  hasContext: boolean,
  renderExpirationTime: ExpirationTime,
) {
  if (!shouldUpdate && !didCaptureError) {
    return bailoutOnAlreadyFinishedWork(
      current,
      workInProgress,
      renderExpirationTime,
    )
  }

  nextChildren = instance.render()

  ...
  reconcileChildren(
    current,
    workInProgress,
    nextChildren,
    renderExpirationTime,
  )
  ...
  return workInProgress.child
}
```

