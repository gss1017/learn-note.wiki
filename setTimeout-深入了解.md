
### 3 和 4 之间的输出为啥没有延迟？？？
- [ ] 从事程序console.time输出来看 3 和 4 之间的输出是存在延时的
- [ ] 从理论上来讲setTimeout 是通过自身函数执行时开始延时的, 底下代码的time输出验证了这一点

> 然而实际并不是这样的，从程序在浏览器的实时输出来看，当主程序执行时间过长，
大于setTimeout设置的延时时间，执行到了setTiemout函数，setTimeout内的回调函数会直接传入事件队列，等待调用栈调用

- [x] 所以可以得出，所有定时器的延时时间始终是相对于 主程序（js引擎的调用栈）开始执行 的那个时间算的

> 如果setTimeout **嵌套** setTiemout时 子定时器的延时 也是相对于 调用栈开始这个时间算的，不过它真正的延时时间是 所有父级定时器延时和自身定时延时时间的总和，如果调用栈执行时间大于该时间，(child)setTimeout内的回调函数会直接传入事件队列
 ```sum
  (子定时器真正的延时时间)childDelay = self_delay1 + P_delay1 + P_delay2 + ....;  
 ```
```
console.time('a');
        setTimeout(function() {

        	console.timeEnd('b'); //4389.459228515625ms
        	console.time('c');

			console.log(3);
		}, 5000);

       
		for(var i = 0; i < 10000; i ++) {
			console.log(1);
		}
		console.log(2);
		

		console.time('b');
		console.time('b2');
		setTimeout(function() {
			console.timeEnd('b2'); //5001.294189453125ms
			console.timeEnd('c'); //611.77099609375ms 

			console.log(4);

			console.time('d');
			
			setTimeout(function() {
				console.timeEnd('d'); //3000.415283203125ms
				console.log(5);
			}, 3000);
		}, 5000);
		console.timeEnd('a'); //610.926025390625ms
```
