1.xib和Storyboard对比  
共同点：  
(1)都用来描述软件界面  
(2)都用Interface Builder工具来编辑  
(3)本质都是转换成代码去创建控件  
不同点：  
(1)xib是轻量级，用来描述局部的UI界面  
(2)Storyboard是重量级，用来描述整个软件的多个界面，并且能展示多个界面之间的跳转关系  
2.  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/lUFW1S6f6JK0H39ooWTAcnb5atPlFMQaB5KE6ov.ciw!/b/dL4AAAAAAAAA&bo=nAREAgAAAAADB*w!&rf=viewer_4" width=400>  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/e8UqwADhYbsc9sUpPO.Dd3ju2RUwMV2Gp69LeHAMlRk!/b/dLYAAAAAAAAA&bo=QAjcAQAAAAADF6c!&rf=viewer_4" width=400>  

3.xib的加载  
Swift  
```
方式一：
let testView : UIView = Bundle.main.loadNibNamed("xib名称", owner: nil, options: nil)?.first as! UIView
方式二：
let testView : UIView = UINib.init(nibName: "xib名称", bundle: nil).instantiate(withOwner: nil, options: nil).first as! UIView
```
