## constructor
在constructor内定义模块的初始化状态，定义之后也可以使用dispatch发起动作的执行

## this.state [attr]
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
> 注意：初始化模块状态仅可以在constructor中进行，this.state不可二次赋值，否则将会报错，后续this.state仅起到读数据的作用
````javascript
const list = this.state.list;
````
> this.state 实际上不存储类的状态数据，都是读取应用状态树存储的数据

## this.getState() [func]
* ````const state = this.getState(); ```` 从状态树读取当前模块关联的所有状态数据 相当于 ````const state = this.state;````
* ````const otherModuleState = this.getState('moduleName');```` 从状态树中读取模块名为moduleName的模块的状态
* ````const id = this.getState('moduleName.list.0.id');```` 相当于 ````const id = this.getState('moduleName').list[0].id;````









