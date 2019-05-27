# 通过storyboard加载控制器  
### 1.创建storyboard对象  

```
UIStoryboard *storyboard = [UIStoryboard storyboardWithName:@"名称" bundle:nil]; //bundle:在哪个包目录下面，传nil，默认为mainBundle  
```  

### 2.加载storyboard箭头指向的控制器  

<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/LqNDBROZ33PSyO0sPM1oF5evyfbYVZlTGV0Z3xeZE7M!/b/dAcBAAAAAAAA&bo=3gUyBAAAAAADB88!&rf=viewer_4" width=700>  

```
UIViewController *vc = [storyboard instantiateInitialViewController];  
如果没有箭头指向控制器，选中 is initial View Controller属性，就有了；
```   
### 3.加载指定的控制器  
```
UIViewController *vc = [storyboard instantiateViewControllerWithIdentifier:@"标识符"];  
同时，需要设置对应storyboard文件“Storyboard ID”值与标识符相同；
```  

# 通过xib加载控制器   
### 1.创建xib文件  
command+N，选择User Interface -- View  
  
### 2.指定加载的xib文件
```
ViewController *vc = [[ViewController alloc] initWithNibName:@"名称" bundle:nil];//bundle:在哪个包目录下面，传nil，默认为mainBundle
``` 
(1)initWithNibName:如果指定了特定名称的xib，会去加载指定的xib；  
(2)如果为nil：1.判断有没有跟当前控制器相同名称的xib，如果有，自己加载；如果没有，自动加载跟当前控制器相同名称且去掉Controller的xib；例如当前控制器为ViewController，有ViewController.xib，则加载它；如果没有加载View.xib；
### 3.xib与控制器建立联系  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/xfOlXJawyiDK0zIo7j6W6snfbLQ32InmOvYRweuzIa4!/b/dDYBAAAAAAAA&bo=Bwg4BAAAAAADBxE!&rf=viewer_4" width=700>  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/JcvDimMtUxut5Ba3buEB43rE70uyMHCG2iqgDrM2QmU!/b/dFQBAAAAAAAA&bo=Rwc4BAAAAAADN24!&rf=viewer_4" width=700>  
    
注：init底层自动调用initWithNibName方法  

7.xib和Storyboard对比  
共同点：  
(1)都用来描述软件界面  
(2)都用Interface Builder工具来编辑  
(3)本质都是转换成代码去创建控件  
不同点：  
(1)xib是轻量级，用来描述局部的UI界面  
(2)Storyboard是重量级，用来描述整个软件的多个界面，并且能展示多个界面之间的跳转关系  
8.  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/lUFW1S6f6JK0H39ooWTAcnb5atPlFMQaB5KE6ov.ciw!/b/dL4AAAAAAAAA&bo=nAREAgAAAAADB*w!&rf=viewer_4" width=400>  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/e8UqwADhYbsc9sUpPO.Dd3ju2RUwMV2Gp69LeHAMlRk!/b/dLYAAAAAAAAA&bo=QAjcAQAAAAADF6c!&rf=viewer_4" width=400>  

9.xib的加载  
Swift  
```
方式一：
let testView : UIView = Bundle.main.loadNibNamed("xib名称", owner: nil, options: nil)?.first as! UIView
方式二：
let testView : UIView = UINib.init(nibName: "xib名称", bundle: nil).instantiate(withOwner: nil, options: nil).first as! UIView
```  
10.如果view从xib加载，就会调用  
```
required init?(coder aDecoder: NSCoder) {
}
```  
 