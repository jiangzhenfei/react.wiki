在completeUnitOfWork阶段，会创建fiber对应的dom，并且绑定属性  
completeUnitOfWork -> completeWork   
completeWork 先创建dom实例：instance = createInstance()，然后调用调用finalizeInitialChildren  
finalizeInitialChildren接着就调用setInitialProperties方法，这个方法会根据不同的tag有不同的处理，比如iframe，video等标签会有其他的处理，这里我们先不说，接着会为dom设置属性，就是调用->setInitialDOMProperties  
setInitialDOMProperties 终于到了我们要说的方法了，一看就知道这个方法就是给dom设置属性的方法，会根据不同的属性类型，设置不同的属性，在这里就要绑定事件了
#### setInitialDOMProperties
```js
function setInitialDOMProperties(
  tag: string,
  domElement: Element,
  rootContainerElement: Element | Document,
  nextProps: Object,
  isCustomComponentTag: boolean,
): void {
  for (const propKey in nextProps) {
    if (!nextProps.hasOwnProperty(propKey)) {
      continue;
    }
    const nextProp = nextProps[propKey]
    // ... 正常的属性绑定就不说了
    
    // 到了onChange事件了,registrationNameModules的属性如下
    // {
    //    onChange: ChangePlugin,
    //    onChangeCapture: ChangePlugin
    // }
    if (registrationNameModules.hasOwnProperty(propKey)) {
      if (nextProp != null) {
        ensureListeningTo(rootContainerElement, propKey);
      }
  }
}
```
在这里我们看到一句ensureListeningTo(rootContainerElement, propKey)，就开始了事件的绑定

#### ensureListeningTo
```js
function ensureListeningTo(
  rootContainerInstance: Element | Node,
  registrationName: string,
): void {
  // DOCUMENT_NODE = 9 DOCUMENT_FRAGMENT_NODE = 11
  const isDocumentOrFragment =
    rootContainerInstance.nodeType === DOCUMENT_NODE ||
    rootContainerInstance.nodeType === DOCUMENT_FRAGMENT_NODE;
  // 这里找到 ownerDocument 在浏览器就是 document
  const doc = isDocumentOrFragment
    ? rootContainerInstance
    : rootContainerInstance.ownerDocument;
  legacyListenToEvent(registrationName, ((doc: any): Document));
}
```

#### legacyListenToEvent
```js
function legacyListenToEvent(
  registrationName: string,     // onClick 我的例子
  mountAt: Document | Element,  // document
): void {
  const listenerMap = getListenerMapForElement(mountAt);
  // ['click']
  const dependencies = registrationNameDependencies[registrationName];

  for (let i = 0; i < dependencies.length; i++) {
    const dependency = dependencies[i];
    legacyListenToTopLevelEvent(dependency, mountAt, listenerMap);
  }
}
```
#### legacyListenToTopLevelEvent
legacyListenToTopLevelEvent对特殊的事件做了处理比如TOP_FOCUS，TOP_BLUR等调用legacyTrapCapturedEvent  
最终判断不是媒体标签的事件就会调用legacyTrapBubbledEvent  
```js
function legacyTrapBubbledEvent(
  topLevelType: DOMTopLevelEventType, // click 
  element: Document | Element,        // document
  listenerMap?: ElementListenerMap,   // map
): void {
  const listener = addTrappedEventListener(element, topLevelType, false);
  if (listenerMap) {
    listenerMap.set(topLevelType, {passive: undefined, listener});
  }
}
```  

#### addTrappedEventListener
先会获取当前的事件的的类型，这个类型跟优先级关系很大，根据这个优先级绑定的事件不同  
定义在DOMEventProperties.js内的discreteEventPairsForSimpleEventPlugin这个包括了[blur,click,drop,keyPress...]  
discreteEventPairsForSimpleEventPlugin ----> DiscreteEvent = 0  
userBlockingPairsForSimpleEventPlugin  ----> UserBlockingEvent = 1  
continuousPairsForSimpleEventPlugin    ----> ContinuousEvent = 2  
```js
function addTrappedEventListener(
  targetContainer: EventTarget,
  topLevelType: DOMTopLevelEventType,
  capture: boolean,
  isDeferredListenerForLegacyFBSupport?: boolean,
  passive?: boolean,
  priority?: EventPriority,
): any => void {
  // 获取时间类型，也就是优先级，click为0
  const eventPriority = priority === undefined ? getEventPriorityForPluginSystem(topLevelType) : priority 
 
  let listener
  let listenerWrapper
  switch (eventPriority) { // 0 对应 DiscreteEvent
    case DiscreteEvent:
      listenerWrapper = dispatchDiscreteEvent; // 也就是我们的 listenerWrapper 为 dispatchDiscreteEvent
      break;
    case UserBlockingEvent:
      listenerWrapper = dispatchUserBlockingUpdate;
      break;
    case ContinuousEvent:
    default:
      listenerWrapper = dispatchEvent;
      break;
  }
  listener = listenerWrapper.bind(
    null,
    topLevelType,
    eventSystemFlags, // 1
    targetContainer,  // document
  )
  unsubscribeListener = addEventBubbleListener(
    targetContainer,
    rawEventName,
    listener,
  )
  return unsubscribeListener
}
```
这里调用了addEventBubbleListener,终于要把事件绑定到document上面了

#### addEventBubbleListener
```js
export function addEventBubbleListener(
  target: EventTarget,
  eventType: string,
  listener: Function,
): Function {
  target.addEventListener(eventType, listener, false);
  return listener;
}
```
其实冒泡和捕获到最终事件绑定只不过是target.addEventListener(eventType, listener, false)的最后参数为true还是false

