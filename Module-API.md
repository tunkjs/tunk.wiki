
## constructor
在constructor内定义模块的初始化状态，定义了初始状态之后也可以使用dispatch发起动作的执行

## Attribute
### state 
用于初始化模块关联的状态及执行动作时状态的读取，tunk初始化模块的时候会读取模块的state字段的初始化数据作为该模块的初始数据更新到应用状态树中，该模块的状态数据在应用状态树存储在以 模块类名 的字段中，该初始化数据也是注入到订阅该数据的view组件中的初始数据
````javascript
this.state = {
   page: 0,
   pageSize: 10,
   list: [{
      id: '',
      name: ''
   }]
};
````
#### 注意：初始化模块状态仅可以在constructor中进行，this.state不可二次赋值，否则将会报错，后续this.state仅起到读数据的作用
#### this.state 实际上不存储类的状态数据，其读取的是应用状态树存储的数据





