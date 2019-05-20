# 1.什么是Category  
Category是OC特有的语法，其他语言没有的语法；  
Category作用：  
(1)可以在不修改原来类的基础上，为这个类扩充一些方法  
(2)一个庞大的类可以分模块开发，如NSArray，有分类  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/yzsEWy1pNkFz75pBvQotRJwLhrPfKxXuCy262BdSTaY!/b/dL8AAAAAAAAA&bo=DASGAAAAAAADF7w!&rf=viewer_4" width= 400>  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/5xIchmoG.r3Z7NkoIQOpB2uVyIOY1QVxScYzqmjpzd8!/b/dL4AAAAAAAAA&bo=sgNkAAAAAAADF.c!&rf=viewer_4" width = 400>  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/1gREHhKeWb8miaZPRRgMdraYM3oyrpABcNPPRDdjZM8!/b/dEABAAAAAAAA&bo=wgN2AAAAAAADF4U!&rf=viewer_4" width = 400>    
(3)一个庞大的类可以由多人来编写，更利于团队合作  
# 2.书写格式  
方法：分为方法的声明、方法的实现，所以，通过分类给某一个类扩充方法，也分为声明和实现两部分；  
ClassName：需要给哪个类扩充方法  
CategoryName：分类的名称  
NewMethod：扩充的方法   
(1)分类的声明  
```
@interface ClassName (CategoryName)  
NewMethod;  //在类别中添加方法  
// 不允许在类别中添加变量
@end   
```
(2)分类的实现  
```
@implementation ClassName (CategoryName)  
NewMethod;  
... ...
@end  
```
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/olY8Tytg4Rg2TK4cRzjpcDIphbk9SC21yzvRxqIzHxE!/b/dL4AAAAAAAAA&bo=BAK4AAAAAAADF4w!&rf=viewer_4" width= 400>  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/M0KaqZ9DIcj.iTe2rpTr*xSsy6CMyuWNm5RRjXDXoF4!/b/dL8AAAAAAAAA&bo=ggIwAQAAAAADF4M!&rf=viewer_4" width= 400>  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/qpqVA3.iQ7NEKbi1eOcv*I2DQAB8ahCOea2NYfcPGRw!/b/dEEBAAAAAAAA&bo=pAJWAQAAAAADF8M!&rf=viewer_4" width= 400>  

# 3.新建  
新建File -- Objective-C File  
File：分类名称，两种命名方式，(1)分类是谁写的，写谁的名字 (2)按照分类用途  
File Type：Category  
Class：选择给哪个类扩充分类  
完成后，生成分类名称为“类名+分类名”  

4.分类注意事项  
(1)分类是用于给原有类添加方法的，它只能添加方法，不能添加属性（成员变量）；  
(2)分类中的@property，只会生成setter/getter方法的声明，不会生成实现以及私有的成员变量；  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/plhZFeNYqGB*8p*ML4adY5CUM7snxx7KsS*qiB16*Fg!/b/dDQBAAAAAAAA&bo=LARSAQAAAAADJ3k!&rf=viewer_4" width = 400>  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/QH3RHn.XZ4qSDiVH4JVt3gXTjBAcv7jrKU9IxIYU6CE!/b/dIQAAAAAAAAA&bo=RgS4AgAAAAADN.o!&rf=viewer_4" width = 400>  
(3)可以在分类中访问原有类.h中的属性；  
(4)注意：如果分类中有和原有类同名的方法，会调用分类中的方法；也就是说会忽略原有类的方法；在开发中尽量不要这样写；  
(5)如果多个分类中都有和原有类中同名的方法，那么调用该方法时执行谁由编译器决定，会执行最后一个参与编译的分类中的方法；  
文件编译顺序：TARGETS -- Build Phases -- Compile Sources，编译的顺序是里面的文件顺序；  
(6)方法的调用顺序：按照 分类 -- 本类 -- 父类 顺序类查找方法，某类中有该方法时，调用该类中的方法；  

# 5.Extension(匿名分类、类扩展、延展)  
(1)为某个类扩充私有的成员变量和方法；  
(2)格式：  
```
@interface 类名 ()
@end
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/vb5CTOMswPxEM75zHf7*e.x5WdFUcrZmoU70rvn2WqA!/b/dFMBAAAAAAAA&bo=IgPsAQAAAAADB.4!&rf=viewer_4" width = 400>
```
对比分类, 就少了一个分类名称,因此也有人称它为”匿名分类”，是Category的特例  
(3)