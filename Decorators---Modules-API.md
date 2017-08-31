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


