# 1.APP主框架：选项卡控制器(UITabBarController)+导航栏控制器(UINavigationController)
### 全面屏iPhone X 
![iPhone X](http://m.qpic.cn/psb?/V101DxLS17iEyz/r0EXEMoHQjPGXL4ahp2KaFgg9X1T3ugcjVfV6eS6Wp8!/b/dAcBAAAAAAAA&bo=QAa2AwAAAAADB9E!&rf=viewer_4)  
### iPhone7
![iPhone7](http://m.qpic.cn/psb?/V101DxLS17iEyz/xvjkEhos2tuN8foeiJzACn.nH*iP7yeOi8p60cYkYBs!/b/dL4AAAAAAAAA&bo=QAZWAwAAAAADd0E!&rf=viewer_4)  
# 2.选项卡控制器(UITabBarController)  
### (1)苹果选项卡图标尺寸  
https://developer.apple.com/design/human-interface-guidelines/ios/icons-and-images/custom-icons/  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/lzHbDsG*DCKV3LzdFKUFYudanbVcTTIISarvTuC9gTU!/b/dL8AAAAAAAAA&bo=ZQo4BAAAAAADB3E!&rf=viewer_4" width="700">  
(2)命名  
tabbar_功能@2x.png  
tabbar_功能@3x.png  
tabbar_功能_highlighted@2x.png  
tabbar_功能_highlighted@3x.png  
(3)设置全局属性，如颜色  
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
   // 设置全局颜色
   UITabBar.appearance().tintColor = UIColor.orange
   return true
}

```  
(4)调整tabBar的代码应写在viewWillAppear中，如设置tabBar下标为2不可与用户交互，如果实现方法写在viewDidLoad中，会在调用viewWillAppear时，将tabBar调回原样： 
```
override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    //调整tabBar
    guard let count = tabBar.items?.count else {
        print("tabBar没有自控制器")
        return
    }
    // 遍历所有的item
    for i in 0..<count {
        // 如果下标值是2，则该item不可以和用户交互
        if i == 2 {
            let item = tabBar.items![i]
            item.isEnabled = false
        }
     }
}
```
# 3.导航栏控制器(UINavigationController)  
(1)苹果导航栏图标尺寸
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/ukLpT.KQ*vrgxbgTgu8YflyK3.XO4cSPp*5xOJTi3VM!/b/dL4AAAAAAAAA&bo=EAYCAgAAAAADBzQ!&rf=viewer_4" width="700">  
# 4.隐藏导航栏  
(1)tabbar切换隐藏导航栏：常见APP中切换至我的界面，隐藏导航栏，显示状态栏；切换到其他界面，显示导航栏；  
(2)界面跳转隐藏导航栏；  
### 说明：  
选项卡控制器为MainTabbarController  
各模块控制器为  
首页HomeViewController  
消息MessageViewController  
发现DiscoverViewController  
我的ProfileViewController
# 5.Swift代码  
(1)创建继承自UITabBarController的控制器MainTabbarController  
(2)封装添加子控制器的方法
```
// Swift 支持方法的重载
// 方法的重载: 方法名称相同，但是参数不同， --> 1.参数的类型不同  2.参数的个数不同
// private在当前文件中可以访问，但是其他文件不能访问
private func addChild(_ childController: UIViewController, title : String, imageName : String) {
    // 1.设置子控制器的属性
    childController.title = title
    childController.tabBarItem.image = UIImage(named: imageName)
    childController.tabBarItem.selectedImage = UIImage(named: imageName + "_highlighted")
        
    // 2.包装导航栏控制器
    let childNav = UINavigationController(rootViewController: childController)
        
    // 3.添加控制器
    addChild(childNav)
}
```
(3)在viewDidLoad()中调用  
addChild(对应的控制器, title: "标题", imageName: "图片名") 如： 
```
addChild(MessageViewController(), title: "消息", imageName: "tabbar_message_center")  
```  
截图：  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/uEF7LkKvCigllK.1NRcXYL0HosLtmUjPctBG4xw.s3c!/b/dFQBAAAAAAAA&bo=AAYeBAAAAAADBz4!&rf=viewer_4" width="700"> 
# 6.OC代码  

# 7.storyboard reference  
(1)设置主window，Main Interface为Main；  
(2)删除Main.storyboard无用控制器；  
(3)在Main中拖入TabbarController，勾选Is Initial View Controller；  
(4)拖入4个Navigation Controller，选中TabbarController，右键，由view controllers到4个Navigation Controller连线；  
(5)选中Navigation Controller中Tabbar，设置文字、图片、选中图片；  
(6)将每个模块单独分出一个storyboard，即storyboard reference：选中Navigation Controller和对应的Root View Controller，Edit -- Refactor to Storyboard -- 重新命名，放到对应模块中；  
(7)设置TabbarController的Class为MainTabbarController；  
(8)设置Home.storyboard的Class为HomeViewController；Message.storyboard的Class为MessageViewController等等...
 