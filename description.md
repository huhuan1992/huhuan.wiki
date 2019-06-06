Swift：  


OC:  
### 1.description基本概念  
* NSLog(@"%@", objectA);这会自动调用objectA的description方法来输出objectA的描述信息；  
* description方法默认返回对象的描述信息(默认实现是返回类名和对象的内存地址)；  
* description方法是基类NSObject所带的方法，因为其默认实现是返回类名和对象的内存地址，这样的话，使用NSLog输出OC对象，意义不大，因为我们不关心对象的内存地址，比较关心对象内部一些成员变量的值，因此，会经常重写description方法，覆盖description方法的默认实现；  
### 2.description方法重写  
* 对象方法  
```
/**对象方法：当使用NSLog输出该类的实例对象的时候调用*/
- (NSString *)description
{
    return [NSString stringWithFormat:@"狗腿数:%d,狗眼数%d\n",_legNum,_eyeNum];
}
```
* 类方法  
```
/**类方法：当使用NSLog输出该类的类对象的时候调用*/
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
同时使用