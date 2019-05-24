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
1.设置应用程序图标右上角的红色提醒数字applicationIconBadgeNumber，运行程序后，要允许接收推送，才有效  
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
2.设置联网指示器的可见性  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/QXVMozvMRY5*sS49r7A9vKDgkqikR49CRhl42Pp.kBU!/b/dDIBAAAAAAAA&bo=rgJ2AAAAAAADB*g!&rf=viewer_4" width=300> 
```
Swift
UIApplication.shared.isNetworkActivityIndicatorVisible = true
OC 
[UIApplication sharedApplication].networkActivityIndicatorVisible = YES;
```