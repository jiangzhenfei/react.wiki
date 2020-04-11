我们先来看ReactDOM的入口文件，里面有这么一句代码：
```js
import './ReactDOMClientInjection'
```
这就是注入的开始，这个 js 的代码如下：
```js
mport {setComponentTree} from 'legacy-events/EventPluginUtils';

import {
  getFiberCurrentPropsFromNode,
  getInstanceFromNode,
  getNodeFromInstance,
} from './ReactDOMComponentTree';
// 下面导入都是具体的插件，先介绍插件是什么样子
import BeforeInputEventPlugin from '../events/BeforeInputEventPlugin';
import ChangeEventPlugin from '../events/ChangeEventPlugin';
import EnterLeaveEventPlugin from '../events/EnterLeaveEventPlugin';
import SelectEventPlugin from '../events/SelectEventPlugin';
import SimpleEventPlugin from '../events/SimpleEventPlugin';
import {
  injectEventPluginOrder,
  injectEventPluginsByName,
} from 'legacy-events/EventPluginRegistry';

const DOMEventPluginOrder = [
  'ResponderEventPlugin',
  'SimpleEventPlugin',
  'EnterLeaveEventPlugin',
  'ChangeEventPlugin',
  'SelectEventPlugin',
  'BeforeInputEventPlugin',
];
// 下面第二个介绍的
injectEventPluginOrder(DOMEventPluginOrder);
setComponentTree(
  getFiberCurrentPropsFromNode,
  getInstanceFromNode,
  getNodeFromInstance,
);
// 下面第三个介绍的
injectEventPluginsByName({
  SimpleEventPlugin: SimpleEventPlugin,
  EnterLeaveEventPlugin: EnterLeaveEventPlugin,
  ChangeEventPlugin: ChangeEventPlugin,
  SelectEventPlugin: SelectEventPlugin,
  BeforeInputEventPlugin: BeforeInputEventPlugin,
});
```

1.首先介绍一个插件的样子，我们拿ChangeEventPlugin看  
2.然后介绍injectEventPluginOrder做了啥  
3.injectEventPluginsByName做了啥  

#### ChangeEventPlugin 插件具体内容
```js
const ChangeEventPlugin = {
  eventTypes: {
    change: {
      phasedRegistrationNames: {
        bubbled: 'onChange',
        captured: 'onChangeCapture',
      },
      isInteractive: boolean, // 标志是否高优先级反馈
      registrationName: string,
      dependencies: [
        TOP_BLUR,
        TOP_CHANGE,
        TOP_CLICK,
        TOP_FOCUS,
        TOP_INPUT,
        TOP_KEY_DOWN,
        TOP_KEY_UP,
        TOP_SELECTION_CHANGE,
      ],
    },
  },

  _isInputEventSupported: isInputEventSupported,

  extractEvents: function(
    topLevelType,
    targetInst,
    nativeEvent,
    nativeEventTarget,
  ) {
    // 创建event对象并return
  },
}
```

#### 我们看看injectEventPluginOrder做了啥  
```js
function injectEventPluginOrder(
  injectedEventPluginOrder: EventPluginOrder,
): void {
  // 克隆了一份injectedEventPluginOrder，以便我们这这个文件内修改操作eventPluginOrder
  // eventPluginOrder和injectedEventPluginOrder 一模一样
  eventPluginOrder = Array.prototype.slice.call(injectedEventPluginOrder);
  // 改方法会根据遍历 namesToPlugins ，当然现在还是空对象，所以什么也没做
  recomputePluginOrdering();
}
```
#### injectEventPluginsByName
上面说了namesToPlugins，这个方法就是往namesToPlugins里添加属性，完成后namesToPlugins如下：

```js
// namesToPlugins
{
 BeforeInputEventPlugin:Object {eventTypes: Object, extractEvents: }
 ChangeEventPlugin:Object {eventTypes: Object, _isInputEventSupported: true, extractEvents: }
 EnterLeaveEventPlugin:Object {eventTypes: Object, extractEvents: }
 SelectEventPlugin:Object {eventTypes: Object, extractEvents: }
 SimpleEventPlugin:Object {eventTypes: Object, extractEvents:}
}
```
injectEventPluginsByName方法简单的说就是如下代码
```js
export function injectEventPluginsByName(
  injectedNamesToPlugins: NamesToPlugins,
): void {
  for (const pluginName in injectedNamesToPlugins) {
    const pluginModule = injectedNamesToPlugins[pluginName]
    namesToPlugins[pluginName] = pluginModule
  }
  recomputePluginOrdering() // 这个时候namesToPlugins就有东西了，
}
```
#### recomputePluginOrdering做了什么呢
```js
function recomputePluginOrdering(): void {
  if (!eventPluginOrder) {
    return;
  }
  for (const pluginName in namesToPlugins) {
    // plugin的内容：
    /*{ 
     eventTypes: eventTypes,
     _isInputEventSupported: isInputEventSupported,
     extractEvents: function(){}
    }*/
    const pluginModule = namesToPlugins[pluginName]; // 获取具体的plugin内容
    const pluginIndex = eventPluginOrder.indexOf(pluginName); // 拿到eventPluginOrder的下标
    
    if (plugins[pluginIndex]) {
      continue;
    }
    
    plugins[pluginIndex] = pluginModule;
    const publishedEvents = pluginModule.eventTypes;
    // publishedEvents 如左边所示
    for (const eventName in publishedEvents) { // { 
      publishEventForPlugin(                   //   change: {
        publishedEvents[eventName],            //     dependencies
        pluginModule,                          //     phasedRegistrationNames:{...}
        eventName,                             //   }
      ),                                       // }
    }
  }
}
```

#### publishEventForPlugin
```js
function publishEventForPlugin(
  dispatchConfig: DispatchConfig,
  pluginModule: PluginModule<AnyNativeEvent>,
  eventName: string,
): boolean {
  // 此时eventNameDispatchConfigs是这样的{change: ChangeEventPlugin.eventTypes.change}
  // {
  //   change:Object {phasedRegistrationNames: Object, dependencies: Array(8)}
  // }
  eventNameDispatchConfigs[eventName] = dispatchConfig;
  
  // phasedRegistrationNames = {bubbled:"onChange", captured:"onChangeCapture"}
  const phasedRegistrationNames = dispatchConfig.phasedRegistrationNames
  for (const phaseName in phasedRegistrationNames) {
    const phasedRegistrationName = phasedRegistrationNames[phaseName]
    publishRegistrationName(
      phasedRegistrationName, // onChange | onChangeCapture
      pluginModule,           // 整个plugin (ChangeEventPlugin)
      eventName,              // change
    );
  }
}
```
我们看看 publishRegistrationName做了什么
```js
function publishRegistrationName(
  registrationName: string,
  pluginModule: PluginModule<AnyNativeEvent>,
  eventName: string,
): void {
  // registrationNameModules = {onChange: 整个 ChangeEventPlugin }
  // 因为还有onChangeCapture，所以遍历完全后
  // registrationNameModules = {
  //   onChange: 整个 ChangeEventPlugin, 
  //   onChangeCapture: ChangeEventPlugin 
  // }
  registrationNameModules[registrationName] = pluginModule

  // registrationNameDependencies也是维护了对象
  // {
  //   onChange:Array(8) ["blur", "change", "click", …]
  //   onChangeCapture:Array(8) ["blur", "change",...]
  // }
  registrationNameDependencies[registrationName] = pluginModule.eventTypes[eventName].dependencies
}
```
上述注册后得到了很多的变量
|变量名|作用|
|:-|:-|
| eventPluginOrder |记录插件的调用顺序|
| namesToPlugins |以插件名为key的插件 map|
| plugins|按照eventPluginOrder顺序存储的插件模块数组|
| eventNameDispatchConfigs| 按照每个插件中的eventTypes中的每一项为key，其对应的对象为value的对象|
| registrationNameModules|存储有phasedRegistrationNames或者registrationName的插件的事件对应的模块|
| registrationNameDependencies|registrationName 对应的 dependencies|

### 结构
#### ChangeEventPlugin 插件具体内容
```js
const ChangeEventPlugin = {
  eventTypes: {
    change: {
      phasedRegistrationNames: {
        bubbled: 'onChange',
        captured: 'onChangeCapture',
      },
      isInteractive: boolean, // 标志是否高优先级反馈
      registrationName: string,
      dependencies: [
        TOP_BLUR,
        TOP_CHANGE,
        ...
      ],
    },
  },
  _isInputEventSupported: isInputEventSupported,
  extractEvents: function(
    topLevelType,
    targetInst,
    nativeEvent,
    nativeEventTarget,
  ) {
    // 创建event对象并return
  },
}

#### eventNameDispatchConfigs
```js
{
  change: ChangePlugin.eventTypes.change,
  // ...other plugins
}
```

#### registrationNameModules
```js
{
  onChange: ChangePlugin,
  onChangeCapture: ChangePlugin
}
```

#### registrationNameDependencies
```js
{
  onChange: ChangePlugin.eventTypes.change.dependencies,
  onChangeCapture: ChangePlugin.eventTypes.change.dependencies
}
```

