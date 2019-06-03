# 闭包和OC中的block非常相似  
* OC中的block是匿名的函数  
* Swift中的闭包是一个特殊的函数  
* block和闭包都经常用于回调  
  
# block  
### 什么是block  
* block是iOS中一种比较特殊的数据类型  
* block是苹果官方特别推荐使用的数据类型，应用场景比较广泛：动画、多线程、集合遍历、网络请求回调  
### block作用  
* 用来保存某一段代码，可以在恰当的时间再取出来调用  
* 功能类似于函数和方法  
### block的格式
```  
返回值类型(^block变量名)(形参列表) = ^(形参列表){};  

block最简单形式：  
void(^myBlock)() = ^{};  

block带参数：
void(^myBlock)(int) = ^(int num){};

block带参数和返回值：
void(^myBlock)(int, int) = ^(int num1, int num2){};    
```  
### 调用block保存的代码  
```
block变量名(实参);
```  

### block注意事项：  
在block内部可以访问block外部的变量  
```
int  a = 10;
void (^myBlock)() = ^{
    NSLog(@"a = %i", a);
    }
myBlock();
输出结果: 10
```  

block内部可以定义和block外部同名的变量，内部该变量也称局部变量，会暂时屏蔽外部  
```
int  a = 10;
void (^myBlock)() = ^{
    int a = 50;
    NSLog(@"a = %i", a);
    }
myBlock();
输出结果: 50
```  

默认情况下，block内部不能修改外面的局部变量  
```
int b = 5;
void (^myBlock)() = ^{
    b = 20; // 报错
    NSLog(@"b = %i", b);
    };
myBlock();
```  

block内部可以修改使用__block修饰局部变量  
```
__block int b = 5;
void (^myBlock)() = ^{
  b = 20;
  NSLog(@"b = %i", b);
  };
myBlock();
输出结果: 20
```  
  
# 闭包  
```
闭包类型: (参数列表) -> (返回值类型)  
```