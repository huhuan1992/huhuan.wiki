Swift：  


OC:  
### 1.description基本概念  
* NSLog(@"%@", objectA);这会自动调用objectA的description方法来输出objectA的描述信息；  
* description方法默认返回对象的描述信息(默认实现是返回类名和对象的内存地址)；  
* description方法是基类NSObject所带的方法，因为其默认实现是返回类名和对象的内存地址，这样的话，使用NSLog输出OC对象，意义不大，因为我们不关心对象的内存地址，比较关心对象内部一些成员变量的值，因此，会经常重写description方法，覆盖description方法的默认实现；  

### 2.重写description方法  
* 对象方法  
```
//如果通过%@打印对象就会调用-号开头的

现有类Person；
Person *p = [Person new];  
NSLog(@"%@", p);

- (NSString *)description
{
    return @"-开头的description方法";
}
```
* 类方法  
```
//如果通过%@打印类对象就会调用+号开头的

Class c = [Person calss]; //只要给类发送class消息，就会返回当前类的类对象
NSLog(@"%@", c);

+ (NSString *)description
{
    return @"+开头的description方法";
}
```  
### 3.description陷阱  
千万不要在description方法中同时使用%@和self，下面写法是错误的  
```
- (NSString *)description {
    return [NSString stringWithFormat:@"%@", self];
}
```  

### 3.description和%@  
建议：在description方法中尽量不要使用self来获取成员变量：  
因为如果你经常在description方法中使用self，可能一不小心就写成 %@,self ，会造成死循环；  
如现有Person类，在main.h有如下代码：
```
Person *p = [Person new];
NSLog(@"%@", p);
```
Person.m中重写了description方法：  
```
- (NSString *)description
{
    return [NSString stringWithFormat:@"%@", self];
}
```  
NSLog(@"%@", p); --> 调用description方法；  
此时，self在description对象方法中，代表调用该方法的对象，即p，相当于NSLog(@"%@", p); --> 调用description方法；形成死循环  

