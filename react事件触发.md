#### 上篇文章讲到最后我们click事件绑定的是dispatchDiscreteEvent
```js
listener = dispatchDiscreteEvent.bind(null, topLevelType, PLUGIN_EVENT_SYSTEM, container);
```
那么最终点击事件触发document的dispatchDiscreteEvent方法，这个方法最终调用的是  
dispatchEvent(topLevelType, eventSystemFlags, container, nativeEvent)  
我们以click事件举例 dispatchEvent("click",1, document, nativeEvent)  

```js
function dispatchEvent(
  topLevelType: DOMTopLevelEventType,
  eventSystemFlags: EventSystemFlags,
  targetContainer: null | EventTarget,
  nativeEvent: AnyNativeEvent,
): void {
  if (!_enabled) {
    return;
  }
  const blockedOn = attemptToDispatchEvent(
    topLevelType,
    eventSystemFlags,
    targetContainer,
    nativeEvent,
  );
}

export function attemptToDispatchEvent(
  topLevelType: DOMTopLevelEventType,
  eventSystemFlags: EventSystemFlags,
  targetContainer: EventTarget | null,
  nativeEvent: AnyNativeEvent,
): null | Container | SuspenseInstance {
  // 获取事件触发的真是dom元素
  const nativeEventTarget = getEventTarget(nativeEvent);
  // 获取真是dom元素的fiber
  let targetInst = getClosestInstanceFromNode(nativeEventTarget);
  if (targetInst !== null) {
    // 判断该fiber有没有被挂载
    let nearestMounted = getNearestMountedFiber(targetInst);
    if (nearestMounted === null) {
      // This tree has been unmounted already. Dispatch without a target.
      targetInst = null;
    } else {
      
    }
  }
}

export function dispatchEventForLegacyPluginEventSystem(
  topLevelType: DOMTopLevelEventType,
  eventSystemFlags: EventSystemFlags,
  nativeEvent: AnyNativeEvent,
  targetInst: null | Fiber,
): void {
 // 维护一个callbackBookkeepingPool对象池
 // 池子内有数据，直接从头部取出，赋值对象的数据为传入的数据
 // bookKeeping 属性如右边显示
 // 这里主要创建了bookKeeping对象，包含了事件名称，原始事件对象，以及最近的Fiber对象
  const bookKeeping = getTopLevelCallbackBookKeeping( // ancestors:Array(0) []
    topLevelType,                                     // eventSystemFlags:1
    nativeEvent,                                      // nativeEvent:
    targetInst,                                       // targetInst: fiber
    eventSystemFlags,                                 // topLevelType:"click"
  );

  try {
    // 经过一系列处理最终调用的是handleTopLevel(bookKeeping)
    // 接下来我们看看handleTopLevel做了什么
    batchedEventUpdates(handleTopLevel, bookKeeping);
  } finally {
    releaseTopLevelCallbackBookKeeping(bookKeeping);
  }
}
```

#### handleTopLevel
```js
function handleTopLevel(bookKeeping: BookKeepingInstance) {
  let targetInst = bookKeeping.targetInst; // 触发事件的dom对应的fiber对象
  let ancestor = targetInst;
  // 这个循环主要就是把当前fiber和父fiber都添加到bookKeeping.ancestors内
  do {
    if (!ancestor) {
      const ancestors = bookKeeping.ancestors;
      ((ancestors: any): Array<Fiber | null>).push(ancestor);
      break;
    }
    // 找到root节点，就是实例挂载的节点
    const root = findRootContainerNode(ancestor);
    if (!root) {
      break;
    }
    const tag = ancestor.tag;
    if (tag === HostComponent || tag === HostText) {
     // bookKeeping.ancestors新增 fiber
      bookKeeping.ancestors.push(ancestor);
    }
    // 不断找当前fiber的父fiber，父fiber存在就不断插入到 bookKeeping.ancestors内
    ancestor = getClosestInstanceFromNode(root);
  } while (ancestor);

  for (let i = 0; i < bookKeeping.ancestors.length; i++) {
    targetInst = bookKeeping.ancestors[i];
    const eventTarget = getEventTarget(bookKeeping.nativeEvent);
    const topLevelType = ((bookKeeping.topLevelType: any): DOMTopLevelEventType);
    const nativeEvent = ((bookKeeping.nativeEvent: any): AnyNativeEvent);
    let eventSystemFlags = bookKeeping.eventSystemFlags;

    // If this is the first ancestor, we mark it on the system flags
    if (i === 0) {
      eventSystemFlags |= IS_FIRST_ANCESTOR;
    }
   // 里面调用 events = extractPluginEvents(topLevelType,targetInst,nativeEvent,nativeEventTarget,eventSystemFlags)
   // 然后    runEventsInBatch(events);
   // 下面我们看看关键的 extractPluginEvents 方法
    runExtractedPluginEventsInBatch(
      topLevelType,     // click
      targetInst,       // fiber
      nativeEvent,      // nativeEvent 原生事件对象
      eventTarget,      // dom
      eventSystemFlags, // 65
    );
  }
}
```
``` js
function extractPluginEvents(
  topLevelType: TopLevelType,
  targetInst: null | Fiber,
  nativeEvent: AnyNativeEvent,
  nativeEventTarget: EventTarget,
): Array<ReactSyntheticEvent> | ReactSyntheticEvent | null {
  let events = null
  // plugins 是按照 eventPluginOrder 顺序存放的插件
  for (let i = 0; i < plugins.length; i++) {
    // 第一个是undefined，第二个是 SimpleEventPlugin , EnterLeaveEventPlugin, ChangeEventPlugin, SelectEventPlugin
    // BeforeInputEventPlugin
    const possiblePlugin = plugins[i]
    if (possiblePlugin) {
     // 调用每个插件的extractEvents方法，来合成事件
     // 内部会通过topLevelType，在这里是click来判断生成合成事件，大部分在click事件下会返回null或者undefined
     // click 属于SimpleEventPlugin ，所以主要的事件对象在这个插件内生成
      const extractedEvents = possiblePlugin.extractEvents(
        topLevelType,
        targetInst,
        nativeEvent,
        nativeEventTarget,
      )
      if (extractedEvents) {
       // 这个方法主要是判断当前的events和next对应的刚产生的event，
       // 因为他们都可能是单个事件或者是数组，最终目的是要达成数组合并，
       // 最终返回一个数组，
        events = accumulateInto(events, extractedEvents)
      }
    }
  }
  // 返回合成事件
  return events
}
```
这里开始生成事件，调用每个plugin的extractEvents方法来生产事件，并调用accumulateInto来合并事件

#### 我们深入处理click事件插件 SimpleEventPlugin  内部看看 插件的extractEvents做了什么
```js
/* {
     phasedRegistrationNames:{
       bubbled: "onClick",
       captured: "onClickCapture"
     },
     dependencies: ["click"],
     eventPriority: 0
   }
*/
  var dispatchConfig = topLevelEventsToDispatchConfig.get(topLevelType)
  switch (topLevelType) {
    // ...
    case: 条件符合
    EventConstructor = SyntheticMouseEvent
    break;
  }
  // 此时EventConstructor就是SyntheticMouseEvent
  // getPooled会根据对象池是否存在来新建和复用之前的
  var event = EventConstructor.getPooled(dispatchConfig, targetInst, nativeEvent, nativeEventTarget);
  accumulateTwoPhaseDispatches(event);
  return event;



// 看看 getPooledEvent 做了什么
// 事件对象池内有直接复用，否则new一个
function getPooledEvent(dispatchConfig, targetInst, nativeEvent, nativeInst) {
  var EventConstructor = this
  if (EventConstructor.eventPool.length) {
    var instance = EventConstructor.eventPool.pop();
    EventConstructor.call(instance, dispatchConfig, targetInst, nativeEvent, nativeInst);
    return instance;
  }
  return new EventConstructor(dispatchConfig, targetInst, nativeEvent, nativeInst);
}

// 介绍下 SyntheticEvent 对象
function SyntheticEvent(dispatchConfig, targetInst, nativeEvent, nativeEventTarget) {
  // 删除一些属性

  this.dispatchConfig = dispatchConfig;
  this._targetInst = targetInst;             // fiber
  this.nativeEvent = nativeEvent;            // 原生事件
  //需要映射的属性,比如type,target,currentTarget,eventPhase,bubbles,cancelable,screenX,screenY,clientX,clientY,pageX
  var Interface = this.constructor.Interface 
  
  // 下面循环主要就是把Interface的属性绑定到this上
  for (var propName in Interface) {
    if (!Interface.hasOwnProperty(propName)) {
      continue;
    }
    {
      delete this[propName]; // this has a getter/setter for warnings
    }
    var normalize = Interface[propName];

    if (normalize) {
      this[propName] = normalize(nativeEvent);
    } else {
      if (propName === 'target') {
        this.target = nativeEventTarget;
      } else {
        this[propName] = nativeEvent[propName];
      }
    }
  }
  // 下面一段主要是根据原生事件的defaultPrevented是否存在来决定事件对象isDefaultPrevented使用哪个方法
  var defaultPrevented = nativeEvent.defaultPrevented != null ? nativeEvent.defaultPrevented : nativeEvent.returnValue === false;
  if (defaultPrevented) {
    this.isDefaultPrevented = functionThatReturnsTrue;
  } else {
    this.isDefaultPrevented = functionThatReturnsFalse;
  }
  // isPropagationStopped使用 functionThatReturnsFalse
  this.isPropagationStopped = functionThatReturnsFalse;
  return this;
}
```

#### accumulateTwoPhaseDispatches
目前为止合成事件生成好了，现在我们看SimpleEventPlugin插件的extractEvents方法的最后两句
```js
// 这个方法就是调用 new SyntheticEvent 返回事件对象
var event = EventConstructor.getPooled(dispatchConfig, targetInst, nativeEvent, nativeEventTarget)

// 主要就是给event添加了_dispatchListeners 和 _dispatchInstances 属性，来存储事件和fiber对象
accumulateTwoPhaseDispatches(event);

return event;
```
accumulateTwoPhaseDispatches(event) -> forEachAccumulated(events, accumulateTwoPhaseDispatchesSingle)  
-> traverseTwoPhase(event._targetInst, accumulateDirectionalDispatches, event)  
终于到了traverseTwoPhase
```js
// inst当前触发的fiber fn就是accumulateDirectionalDispatches arg就是前面生成的事件对象
function traverseTwoPhase(inst, fn, arg) {
  var path = [];
  // path 维护了触发元素开始的所有父元素fiber，并且安顺序排列好的      
  while (inst) {                                            真实dom         path
    path.push(inst);                                                   
    inst = getParent(inst);                                  div           fiber (div)
  }                                                           |              |
  var i;                                                      p            fiber (p)       
  for (i = path.length; i-- > 0;) {                           |              |            
    fn(path[i], 'captured', arg);                           button         fiber (button)
  }

  for (i = 0; i < path.length; i++) {
    fn(path[i], 'bubbled', arg);
  }
}
```

而accumulateDirectionalDispatches就比较简单了
```js
// listenerAtPhase先根据 phase,这里是 bubbled
// event.dispatchConfig.phasedRegistrationNames['bubbled']获取了真实事件属性 -> onClick
// 然后调用 getListener(inst, 'onClick') 一看就知道获取了fiber的props上的onClick属性，即绑定的那个方法
var listener = listenerAtPhase(inst, event, phase);
// 把这些方法和fiber都合成绑定到event的 _dispatchListeners 和 _dispatchInstances 属性上
// 
if (listener) {
  event._dispatchListeners = accumulateInto(event._dispatchListeners, listener);
  event._dispatchInstances = accumulateInto(event._dispatchInstances, inst);
}
```

现在 SimpleEventPlugin插件的extractEvents 调用 accumulateTwoPhaseDispatches完成，目前的event属性如下
```js
{
dispatchConfig: {phasedRegistrationNames: {…}, dependencies: Array(1), eventPriority: 0},
_targetInst: FiberNode {tag: 5, key: null, elementType: "button", type: "button", stateNode: button, …},
_dispatchListeners: (2) [ƒ, ƒ],
_dispatchInstances: (2) [FiberNode, FiberNode],
target: button,
type: "click",
bubbles: true,
//...
}
```
如果没有其他事件，那么其他pligin的extractEvents基本上返回是null  
那么extractPluginEvents 方法就返回了现在这个event  
回到之前逻辑
```js
// 拿到了events对象，就是上面讲了半天的东西
var events = extractPluginEvents(topLevelType, targetInst, nativeEvent, nativeEventTarget, eventSystemFlags)
// 执行事件了要开始 --> forEachAccumulated
// forEachAccumulated(processingEventQueue,/*经过处理的event*/ executeDispatchesAndReleaseTopLevel)
// forEachAccumulated根据processingEventQueue是否是数据不同处理，统一调用了 executeDispatchesAndRelease(e)
// 接着开始执行真实绑定的方法了--> executeDispatchesInOrder(event),下面介绍这个函数
runEventsInBatch(events)
```

#### executeDispatchesAndRelease
接下来我们看看方法怎么一个一个被触发的
```js
function executeDispatchesInOrder(event) {
  var dispatchListeners = event._dispatchListeners;
  var dispatchInstances = event._dispatchInstances;

  {
    validateEventDispatches(event);
  }

  if (Array.isArray(dispatchListeners)) {
    for (var i = 0; i < dispatchListeners.length; i++) {
     // 如果阻止事件冒泡，则直接跳过
      if (event.isPropagationStopped()) { 
        break;
      } 
      // Listeners and Instances are two parallel arrays that are always in sync.
      // 开始执行真正的函数，虽然内部还调用很多方法，但是可以简单理解为 dispatchListeners[i](event)
      executeDispatch(event, dispatchListeners[i], dispatchInstances[i]);
    }
  } else if (dispatchListeners) {
    executeDispatch(event, dispatchListeners, dispatchInstances);
  }

  event._dispatchListeners = null;
  event._dispatchInstances = null;
}




















