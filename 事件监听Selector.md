Swift4  
推荐写法：#selector(类名.方法名)  
注意：方法名前必须加@objc  
```
composeBtn.addTarget(self, action: #selector(MainViewController.composeBtnClick), for: .touchUpInside)

// MARK:- 事件监听
extension MainViewController {
    @objc func composeBtnClick() {
        print("composeBtnClick")
    }
}
```