Welcome to the call-of-anonymous-function wiki!

## 一般匿名函数的调用方式
  `(function(){...})()` 
  或者
  `(function(){...}())`  
  

  为什么() ! + - 能让匿名函数自调变得合法？  

## 原理：  
其实，() ! + - 这些操作符都做了一件相同的事情：**让函数声明变成了一个函数表达式**  

函数声明：  
`function test(){console.log("Hello")} // undefined`  

如果在函数声明后加()直接调用，解析器自然不会理解而报错  
`function test(){console.log("Hello")}() // VM214:1 Uncaught SyntaxError: Unexpected token )`  

用!将函数声明转换成函数表达式，再调用  
`!function test(){console.log("Hello")}()   
  // VM218:1 Hello   
  // true`

**所以，任何可以消除函数声明和函数表达式歧义的方法，都可以被解析器识别**  

赋值、逻辑操作符、甚至是逗号操作符，都可以告诉解析器，这个不是函数声明，是一个函数表达式。  

如果不在在乎返回值，一元操作符是消除歧义最快的方式， ! + - ~   
`!function test(){console.log("Hello")}();`  
`+function test(){console.log("Hello")}();`  
`-function test(){console.log("Hello")}();`  
`~function test(){console.log("Hello")}();`

括号做的事情也是一样，只是消除函数声明和函数表达式的歧义，并不是把函数看成一个整体，所以如上两种写法都是合法的。  
` ( function(){console.log("Hello")} ) ();`  
` ( function(){console.log("Hello")}() );`  

如下是各种将函数声明转为函数表达式的方法的性能测试结果  

![](C:\Users\d00357713.CHINA\Desktop\perf.PNG)
