# UIApplication：应用程序  
1.每一个应用都有自己的UIApplication对象，而且是单例；  
2.获取UIApplication对象：
```
Swift
UIApplication.shared  
OC
[UIApplication sharedApplication]
```
3.一个iOS程序启动后创建的第一个对象就是UIApplication对象；  
4.利用UIApplication对象，能进行一些应用级别的操作；  
# UIApplication的常用属性  
### 1.设置应用程序图标右上角的红色提醒数字applicationIconBadgeNumber，运行程序后，要允许接收推送，才有效  
```
Swift
let application = UIApplication.shared
let notification = UIUserNotificationSettings(types: .badge, categories: nil)
application.registerUserNotificationSettings(notification)
application.applicationIconBadgeNumber = 10

OC
[UIApplication sharedApplication].applicationIconBadgeNumber = 10;
float systemVersion = [[[UIDevice currentDevice] systemVersion] floatValue];
if (systemVersion >= 8.0 && systemVersion <= 10.0)
{
    UIUserNotificationSettings *notification = [UIUserNotificationSettings settingsForTypes:UIUserNotificationTypeBadge categories:nil];
    [[UIApplication sharedApplication] registerUserNotificationSettings:notification];
}
else
{
    UNUserNotificationCenter *center = [UNUserNotificationCenter currentNotificationCenter];
    [center requestAuthorizationWithOptions:UNAuthorizationOptionBadge completionHandler:^(BOOL granted, NSError * _Nullable error) {
            
    }];
}
```
### 2.设置联网指示器的可见性  
  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/QXVMozvMRY5*sS49r7A9vKDgkqikR49CRhl42Pp.kBU!/b/dDIBAAAAAAAA&bo=rgJ2AAAAAAADB*g!&rf=viewer_4" width=300> 

```
Swift
UIApplication.shared.isNetworkActivityIndicatorVisible = true
OC 
[UIApplication sharedApplication].networkActivityIndicatorVisible = YES;
```  
### 3.状态栏 
从iOS7之后，系统提供2种管理状态栏的方式  
1. 通过UIViewController管理(每一个UIViewController都可以拥有自己不同的状态栏)  
2. 通过UIApplication管理(一个应用程序的状态栏统一由它管理)   
3. 默认情况下，状态栏都是由UIViewController管理，提供2中方法，设置自己的状态栏  
```  
Swift
override var preferredStatusBarStyle: UIStatusBarStyle {
    return .lightContent
}
    
override var prefersStatusBarHidden: Bool {
    return true
}
OC
- (UIStatusBarStyle)preferredStatusBarStyle {
    return UIStatusBarStyleLightContent;
}

- (BOOL)prefersStatusBarHidden {
    return YES;
}
```  
(1)如果该控制器UIViewController由导航UINavgationController来管理，那么在控制器中设置preferredStatusBarStyle没有作用，因为由UINavigationController自己管理状态栏；  
### 4.打开网页openURL:  
UIApplication有个功能十分强大的openURL:方法    
``` 
- (BOOL)openURL:(NSURL *)url; 

[[UIApplication sharedApplication] openURL:[NSURL URLWithString:@""] options:@{UIApplicationOpenURLOptionUniversalLinksOnly : @YES}  completionHandler:^(BOOL success) {
        
    }];
UIApplicationOpenURLOptionUniversalLinksOnly ???

//打电话  

//发短信

//发邮件 

//打开一个网页
```  
# UIApplication和delegate  
所有的移动操作系统都有个致命的缺点，APP很容易受到打扰，比如一个来电或锁屏会导致APP进入后台，甚至被终止。在受到干扰时，会产生一些系统事件，这时Application会通知它的delegate对象，让delegate代理来处理这些系统事件。  
### delegate可处理的事件包括：  
* 应用程序的生命周期事件(如程序启动和关闭)  
* 系统事件(如来电)  
* 内存警告  
UIApplication代理协议UIApplicationDelegate  
```
代理方法：  
// 应用程序启动完毕时调用
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    return YES;
}

// 应用程序失去焦点
- (void)applicationWillResignActive:(UIApplication *)application {
     // 不能与用户交互
}

// 应用程序进入后台时调用
- (void)applicationDidEnterBackground:(UIApplication *)application {
    
}

// 应用程序进入前台时调用
- (void)applicationWillEnterForeground:(UIApplication *)application {
    
}

// 应用程序获取焦点
// 焦点：能否与用户进行交互
- (void)applicationDidBecomeActive:(UIApplication *)application {
    // 能够与用户交互了
}

// 当应用程序退出时候调用
- (void)applicationWillTerminate:(UIApplication *)application {
    
}

// 当应用程序收到内存警告时调用
- (void)applicationDidReceiveMemoryWarning:(UIApplication *)application {
    //清理缓存，图片视频等
}
```  
(1)运行程序，启动完毕后调用didFinishLaunchingWithOptions:-->获取焦点applicationDidBecomeActive  
(2)按Home键，经历失去焦点applicationWillResignActive-->进入后台applicationDidEnterBackground  
(3)再点程序启动(为杀死状态)，进入前台applicationWillEnterForeground-->获取焦点applicationDidBecomeActive  
(4)按2下Home键，杀死程序，失去焦点applicationWillResignActive-->进入后台applicationDidEnterBackground-->杀死applicationWillTerminate  