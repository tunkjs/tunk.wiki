
## constructor
在constructor内定义模块的初始化状态，定义了初始状态之后也可以使用dispatch发起动作的执行

## Attribut
### state 
用于初始化模块关联的状态及执行动作时状态的读取，tunk初始化模块的时候会读取模块的state字段的初始化数据作为该模块的初始数据更新到应用状态树中，该模块的状态数据在应用状态树存储在以 模块类名 的字段中，该初始化数据也是注入到订阅该数据的view组件中的初始数据
````javascript
this.state = {
   count: '',
   text: '',
   list: [{
      id: '',
      name: ''
   }]
};
````
#### 注意：初始化模块状态仅可以在constructor中进行，this.state不可二次赋值，否则将会报错，后续this.state仅起到读数据的作用
#### this.state 实际上不存储类的状态数据，其读取的是应用状态树存储的数据

## Methods
### getState 
````JavaScript
// 从状态树读取当前模块关联的所有状态数据 
const state = this.getState(); 
// 相当于 
const state = this.state;
```` 
````javascript
// 从状态树中获得模块名为moduleName的模块的状态
const otherModuleState = this.getState('moduleName');
```` 
````javascript
// 从状态树中获得一定路径深度的值
const id = this.getState('moduleName.list.0.id');
// 相当于
const id = this.getState('moduleName').list[0].id;
// 前者若某个节点为undefined或无值，都会返回undefined，而不会报错
````

### dispatch 
在动作中发起状态更新或动作执行
````JavaScript
//发布一个包含当前模块状态的对象更新到状态树种
this.dispatch({text:'hello tunk !'});
```` 
````JavaScript
// 发起其他模块的动作的执行，传递参数到执行的动作
this.dispatch('moduleName.actionName', [param1, param2, ...]);
```` 
#### 支持Promise async/await，发起的异步动作获取该动作return的状态数据，该状态数据已更新到应用状态树
````JavaScript
const list = await this.dispatch('moduleName.getListFromAjax');
````
## Decorators
### create
构造并初始化模块，将模块类的方法重新封装



