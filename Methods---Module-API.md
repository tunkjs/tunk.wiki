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
#### 支持 async/await，发起异步动作获取该动作return的状态数据，获得状态数据的时候该状态数据已更新到应用状态树
````JavaScript
const list = await this.dispatch('moduleName.requestList');
````