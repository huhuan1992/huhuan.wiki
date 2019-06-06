1. getter和setter方法：由于我们经常需要定义一些方法来操作成员变量，每个方法都必须有个有意义的名称，由此产生getter和setter方法，来解决起名困难的问题，它们格式和写法都是固定的；  
2. setter方法：  
作用：设置成员变量的值  
3. getter方法：  
作用：获取成员变量的值  
```
.h文件中：

int _size;

- (void)setSize:(int)size;
- (int)size;

.m文件中：
- (void)setSize:(int)size {
    _size = size;
}

- (int)size {
    return _size;
}
```