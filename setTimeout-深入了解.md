Welcome to the learn-note wiki!
### 3 和 4 之间的输出为啥没有延迟？？？
- 从理论上来讲setTimeout 是通过自身函数执行时开始延时的, 代码运行的时间也是验证了这一点

> 然而实际并不是这样，从程序在浏览器的输出的视觉角度来看，当主程序执行时间过长，
大于定时器延时时间，定时器内的回调函数会直接传入事件队列
> 根据以下程序得出结论，定时器的延时时间始终是相对于 主程序（js引擎的调用栈）开始执行 的那个时间算的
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
