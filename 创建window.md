### Swift  
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    // 创建window  
    window = UIWindow(frame: UIScreen.main.bounds)  
    window?.backgroundColor = UIColor.white  
    // 设置window的根控制器  
    window?.rootViewController = 根控制器  
    window?.makeKeyAndVisible()
    return true
 }

```
### storyboard
(1)选中工程 -- TARGETS -- Main Interface -- 设置对应storyboard(一般设置Main.storyboard)  
(2)Main.storyboard默认展示ViewController  
(2.1)删除默认ViewController  
