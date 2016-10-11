promise最早是在commonjs社区提出来的，当时提出了很多规范。比较接受的是promise/A规范。后来人们在这个基础上。提出了promise/A+规范，也就是实际上的业内推行的规范。es6也是采用的这种规范。

promise/A规范在这里

promise/A+规范在这里还有中文版

不过规范这种东西看着比较晦涩。下面具体说说promise的用法。

规范里的定义
什么是promise呢，说白了就是一个承诺，我承诺你叫我做的事情我将来会去做，不过要等我能去做的时候。

一个promise对象有三种状态，预备状态（pending），成功态（fulfilled），失败态（rejected）。

我们看下promise对象的构造函数：

## var promise = new Promise(function(resolve, reject) {
##     //if(报错){
##         //reject(new Error('promise出错啦。。'))
##     //}

##     //某个异步操作，比如ajax请求
##     setTimeout(function(){
##         resolve('异步请求结束了。。变成完成态')
##     },1000)

## });

http://purplebamboo.github.io/2015/01/16/promise/