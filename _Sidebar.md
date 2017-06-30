程序文档 在线 免费
import {create, action} from 'tunk';
@create('helloTunk') // 类名通常会被压缩因此需要给create修饰器传入模块名
class helloTunk {
    constructor(){ 
        this.state = { //定义状态内容，将确定统一存储于状态树中的初始数据
            text: ''
        };
    }
    @action // 使用action修饰器定义changeText为状态更新的动作，所有动作仅能更新所属模块的状态
    changeText(n){
        // 通过返回一个数据对象来更新当前模块负责维护的状态，
        // 返回的内容通过可配置的隔离模式去更新状态树
        return { text: this.getAllText()[n % 4]};  
    }
    getAllText(){
       return {
            0: 'hello world',
            1: 'i am supper man',
            2: 'just do IT',
            3: 'i love you'
        }
    }
}