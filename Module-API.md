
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
#### 支持 async/await，发起异步动作获取该动作return的状态数据，获得状态数据的时候该状态数据已更新到应用状态树
````JavaScript
const list = await this.dispatch('moduleName.requestList');
````

## Decorators
### @create
将所修饰的**类**及父类的方法重新封装，构造成为**状态管理模块**，处理模块初始化的状态数据
````javascript
@create
class ModuleName{ constructor(){ this.state = { };}}
@create({isolate: 'deep'})
class ModuleName{ constructor(){ this.state = { };}}
````
> 由于uglifyjs压缩模块类名的尴尬，需要通过向create传入类名或者使用**[tunk-loader](https://github.com/tunkjs/tunk-loader)**在打包构建时避免丢失模块名
````javascript
@create('moduleName')
class moduleName{ constructor(){ this.state = { };}}
@create('moduleName2', {isolate: 'deep'})
class moduleName2{ constructor(){ this.state = { };}}
````
#### 类型为对象的参数，可单独配置该模块的特性，目前仅支持配置模块数据的隔离模式
为何要隔离？
> 因为团队协作开发中，在view组件内或在模块内拿到对象数据后，不同开发人员协作开发或个人开发也可能经常故意或无意地改动对象数据，若该对象被应用状态树所引用，会使状态树数据发生变更，此种变更可能不会被有效监控，容易产生BUG并难以debug的问题。这种情况无法通过团队口头协议去限制彻底避免，需要从框架上保证数据是在可预知的情况下发生变更。隔离数据其实是对数据起到保护作用，避免编程意外致BUG的发生。

不同隔离模式有不同效率，开发人员可以根据具体情况选择三种隔离模式：
1. isolate:**deep** 该模块关联的状态树数据的存入及读取，都将深拷贝整个对象，以隔离所有对象的引用关系
2. isolate:**shallow** 存入及读取，仅改变对象指针，进行浅拷贝，此为默认的隔离模式
3. isolate:**none** 不隔离 

### @action
定义类的方法为模块动作，同一模块内的动作可通过this.直接发起动作执行，也可通过this.dispatch发起动作
````javascript
@create
class moduleName{ 
   constructor(){ this.state = { };}

   @action
   addPage(){
      const {page} = this.state;
      return {page: page + 1};
   }
}
````
#### 支持定义异步动作 async/await
````javascript
@create
class moduleName{ 
   constructor(){ this.state = { };}

   @action
   async requestList(page, pageSize){
      // request异步处理需要返回Promise对象
      const list = await request({...});
      return {list};
   }

   @action 
   async getList(){
      const {page, pageSize} = this.state;
      const list = await this.dispatch('moduleName.requestList', page, pageSize);
      console.log('i got the list', list);
   }
}
````

### @watch








