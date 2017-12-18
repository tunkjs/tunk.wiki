

## 引入
````shell
# tunk
npm install -S tunk
# vuejs
npm install -S tunk-vue
# or reactjs
npm install -S tunk-react
````

## 实例

#### index.js
````javascript
//完成vue、tunk、tunk-vue的引入及绑定
import Vue from 'vue';
import tunk from "tunk";
import tunkVue from "tunk-vue";

tunk.use([tunkVue])
Vue.use(tunk);
// 引入状态管理模块即可完成状态管理模块的初始化
import './helloTunk';
 ````
 
 #### helloTunk.js
 ````javascript
 
import {create, action} from 'tunk';

// 由于类名通常会被压缩，因此需要给create修饰器传入模块名，如
// @create('helloTunk')
// 也可使用 tunk-loader 避免输入类名的繁琐
@create
class helloTunk {
    // 构造函数内初始化状态
    constructor(){ 
        //定义模块初始化状态，this.state不存储数据，二次赋值将报错
        this.state = { 
            text: '',
            n: 0
        };
    }

    // 使用action修饰器定义changeText为状态更新的动作，任何动作仅能更新所属模块的状态
    @action 
    changeText(n){
        // 获取当前模块状态，下面等同于 const text = this.getState().text;
        const t = this.state.text;

        // 获取其他模块所有状态 
        const dataFromOtherModule = this.getState('otherModuleName'); 

        // 获取其他模块特定节点状态，如 state:{list: [{id:1}, {id:2}]}; 
        const dataFromOtherModule = this.getState('otherModuleName.list.0.id'); 

        // 调起当前模块其他动作
        this.changeTextAsync();

        // 调起当前模块其他同步返回结果的动作，并获取结果
        const n = n || this.addOne();

        // 调起其他模块的动作
        this.dispatch('OtherModuleName.actionName', param1, param2, ...);

        // 调起其他模块的同步返回结果的动作，并获得这个结果
        const result = this.dispatch('OtherModuleName.actionName', param1, param2, ...);

        // 调起当前模块的普通方法
        const text = this.getAllText()[n % 4];

        // 通过返回一个数据对象来更新当前模块负责维护的状态
        // 返回的内容通过可配置的隔离模式去更新状态树
        return { text };  
    }

    // 定义异步动作，获取其他模块的异步动作执行结果
    @action
    async changeTextAsyc(){
        // 获得一个异步动作的执行return返回的结果
        const result = await this.dispatch('otherModule.asyncActionName', param1, param2, ...); 
        setTimeout(()=>{
            // dispatch一个object更新到状态数，也可以通过return返回object；
            this.dispatch({text: result.text}); 
        }, 1000);
        // return {text: result.text};
    }

    @action
    addOne(){
        return {n: this.state.n + 1};
    }

    getAllText(){
       return {
            0: 'hello tunk',
            1: 'i am supper man',
            2: 'just do IT',
            3: 'i love you'
        }
    }
}
````

#### HelloVue.vue
````html
<template>
    <button @click=“say(Date.now() % 4)”> saySomething </button>
    <button @click=“saySomething()”> say IOU </button>
    <section> {{textIWantToSay}}  </section>
</template>
<script>
export default {
    // 绑定helloTunk模块中的text状态，后续可了解更多高效的绑定方式
    state:{
        textIWantToSay: 'helloTunk.text'
    },  
    // 绑定helloTunk的动作
    action:{
        say: 'helloTunk.changeText'
    },  
    methods:{
        saySomething(){
            // 通过dispatch方法发起未绑定的动作执行
            // 动作执行完之后会将结果更新到应用状态树然后异步注入相应的组件
            this.dispatch('helloTunk.changeTextAsyc');    
       }
       async saySomethingAgain(){
            // 拿到结果之前，新的状态已经更新到store
            const result = await this.dispatch('helloTunk.changeTextAsyc');    
       }

   }
}
</script>
````







