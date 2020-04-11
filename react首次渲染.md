### 首次渲染
render -> legacyRenderSubtreeIntoContainer -> updateContainer(首次是不走批处理)  
其中fiberRoot和RootFiber的创建就不说了，比较简单

#### 说一说 currentTime
```js
// 首次渲染中调用requestCurrentTimeForUpdate获取currentTime
// 直接返回 msToExpirationTime(now())
const currentTime = requestCurrentTimeForUpdate();
```

```js
// now()返回是 currentTime，这是个常量，初始化为 0
// 相当于 msToExpirationTime（0）
msToExpirationTime(now())
```
```js
function msToExpirationTime(ms: number): ExpirationTime {
  // MAGIC_NUMBER_OFFSET = Batched -1 而 Batched = Sync -1, Sync = MAX_SIGNED_31_BIT_INT = 1073741823;
  // 记住1073741823这个数字，在首次渲染常客
  // UNIT_SIZE是一个常量 = 10
  // 那么结果很显然了为 1073741821
  return MAGIC_NUMBER_OFFSET - ((ms / UNIT_SIZE) | 0);
}
```
到现在为止我们得到了我们的currentTime了为 1073741821

#### 通过 currentTime 来获取 expirationTime
```js
function computeExpirationForFiber(
  currentTime: ExpirationTime,
  fiber: Fiber,
  suspenseConfig: null | SuspenseConfig,
): ExpirationTime {
  // fiber 的mode生成过程
  // if (tag === ConcurrentRoot) {
  // mode = ConcurrentMode | BlockingMode | StrictMode;
  // } else if (tag === BlockingRoot) {
  //  mode = BlockingMode | StrictMode;
  //} else {
  // mode = NoMode;
  // }
  const mode = fiber.mode;                  // LegacyRoot = 0      NoMode = 0b0000;
  // 首次渲染 mode = 0 直接返回sync            //                     StrictMode = 0b0001;
  if ((mode & BlockingMode) === NoMode) {  //  BlockingRoot = 1    BlockingMode = 0b0010;
    return Sync;                           //  ConcurrentRoot = 2  ConcurrentMode = 0b0100;
  }                                        //                      ProfileMode = 0b1000;
  // ...
  return expirationTime;
}
```
目前已经得到了rootFiber的的expirationTime  
接下来创建了update，并且update.payload = {element}  
然后把update关联到RootFiber的updateQueue上具体代码如下
```js
function enqueueUpdate<State>(fiber: Fiber, update: Update<State>) {
  const updateQueue = fiber.updateQueue;
  if (updateQueue === null) {
    // Only occurs if the fiber has been unmounted.
    return;
  }
  const sharedQueue = updateQueue.shared;
  const pending = sharedQueue.pending;
  // 下面的操作就是把当前的update插到单项列表的队头
  // 个人感觉这里存在bug，就是已经存在两个update的时候，现在第三个进去会有问题，可能我理解不到位
  if (pending === null) {
    update.next = update;
  } else {
    update.next = pending.next;
    pending.next = update;
  }
  sharedQueue.pending = update;
  
}
```
得到了这里开始调用scheduleUpdateOnFiber

#### scheduleUpdateOnFiber
我们挑重点开始看
```js
export function scheduleUpdateOnFiber(
  fiber: Fiber,
  expirationTime: ExpirationTime,
) {
  // 找到rootFiber并遍历更新子节点的expirationTime
  const root = markUpdateTimeFromFiberToRoot(fiber, expirationTime)
  // 判断是否有高优先级任务打断当前正在执行的任务
  // 如果有则用interruptedBy标记打断其他任务的Fiber，在开发模式下，renderRoot的时候给予提醒
  checkForInterruption(fiber, expirationTime);

  // getCurrentPriorityLevel 方法内通过 currentPriorityLevel（初始值为NormalPriority = 3)
  // 来返回对应的优先级
  // Scheduler_ImmediatePriority = 1      ImmediatePriority = 99
  // Scheduler_UserBlockingPriority = 2   UserBlockingPriority = 98
  // Scheduler_NormalPriority = 3         NormalPriority = 97
  // Scheduler_LowPriority = 4            LowPriority = 96
  // Scheduler_IdlePriority = 5           IdlePriority = 95
  // 
  const priorityLevel = getCurrentPriorityLevel();

  // expirationTime === Sync 并且 检查不是在非批量的更新状态下
  performSyncWorkOnRoot(root)
}
```
调用 performSyncWorkOnRoot，生成 workInProgress fiber节点，  
启动 workLoopSync 循环，深度遍历此 fiber 所有后代子节点，并收集 effect 更新；  
最后调用 commitRoot 提交更新；  
函数调用栈：render > legacyRenderSubtreeIntoContainer > updateContainer > scheduleWork > scheduleUpdateOnFiber > performSyncWorkOnRoot

#### performSyncWorkOnRoot
```js
function performSyncWorkOnRoot(root) {
  // 通过父fiber不断创建子fiber的过程
  // 根据子fiber的类型，比如classComponent, hostRoot, hostComponent...创建不同的更新
  // 根据子element的类型，调用不同的方法，并且返回下一个fiber
  // 可以说是react中最重要的方法之一
  let exitStatus = renderRootSync(root, expirationTime)

  root.finishedWork = (root.current.alternate: any);
  root.finishedExpirationTime = expirationTime;

  commitRoot(root);

  ensureRootIsScheduled(root);

  return null
}
```
下一章我们就开始讲解renderRootSync方法干了啥















