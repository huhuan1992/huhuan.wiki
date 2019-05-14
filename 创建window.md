### Swift  
```
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // 创建window  
        window = UIWindow(frame: UIScreen.main.bounds)  
        window?.backgroundColor = UIColor.white  
        // 设置window的根控制器  
        window?.rootViewController = MainViewController()  
        window?.makeKeyAndVisible()
        return true
 }

```