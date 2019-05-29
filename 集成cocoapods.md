# Pod安装  
* 打开终端  
* $ cd进入项目目录  
* 输入以下终端命令建立或编辑Podfile  
```
$ pod init
```
* 将Podfile拖入Xcode输入以下内容  
```
use_frameworks!
platform :ios, '8.0'
pod 'AFNetworking'
pod 'SDWebImage'
pod 'SVProgressHUD'
pod 'SnapKit'
```
* 输入以下命令安装第三方框架  
```
$ pod install --no-repo-update
```
* 如果第三方框架不能正常工作或者升级，可以输入以下命令更新  
```
$ pod update --no-repo-update
```
* 在Swift项目中，cocoapod仅支持以Framework方式添加框架，因此需要在Podfile中添加use_frameworks!