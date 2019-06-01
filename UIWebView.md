### 1.通过xib创建控制器OAuthViewController  
  
### 2.控制器中添加UIWebView：  
(1)虽然WebView有导航栏管理，但WebView继承自UIScrollview，当UIScrollview发现有导航栏时，会自动将内容向下移64，所以，约束y值设置为0  
(2)添加依赖  
```
//MARK:- 属性
@IBOutlet weak var webView: UIWebView!
```
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/f0kCb1NuLf7ha1OJoIh4Bdr8gzacITVL5TxL1DAIdnA!/b/dDQBAAAAAAAA&bo=vQY4BAAAAAADB6U!&rf=viewer_4" width=700>  
  
### 3.加载网页  
```
private func loadPage() {
    // 1.获取urlString
    let urlString = "https://api.weibo.com/oauth2/authorize?client_id=\(sina_App_Key)&response_type=code&redirect_uri=\(sina_redirect_uri)"
        
    // 2.创建对应NSURL
    guard let url = URL(string: urlString) else {
        return
    }
        
    // 3.创建NSURLRequest
    let request = URLRequest(url: url)
        
    // 4.加载request对象
    webView.loadRequest(request)
}
```  
### 4.设置UIWebView的代理  
<img src="http://m.qpic.cn/psb?/V101DxLS17iEyz/gTEmU3cmFKIIaPEYghRap3qId2zdltx3IVPhiIsXGbg!/b/dFMBAAAAAAAA&bo=0AU4BAAAAAADN*s!&rf=viewer_4" width=700>  

### 5.代理方法  
```
//webView开始加载网页
func webViewDidStartLoad(_ webView: UIWebView) {
}
//webView网页加载完成    
func webViewDidFinishLoad(_ webView: UIWebView) {
}
//webView加载网页失败    
func webView(_ webView: UIWebView, didFailLoadWithError error: Error) {
}
//当准备加载某一个页面时，会执行该方法  
//返回值：true -> 继续加载该页面   false -> 不会加载该页面
func webView(_ webView: UIWebView, shouldStartLoadWith request: URLRequest, navigationType: UIWebView.NavigationType) -> Bool {
}
```  
  
### 6.其它方法  
```
//webView执行js代码  
webView.stringByEvaluatingJavaScript(from: js字符串)
```