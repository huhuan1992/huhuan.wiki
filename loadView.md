### 1.loadView作用：  
用来创建控制器的view；  
### 2.什么时候调用：  
当控制器的view，第一次使用的时候调用  
### 3.loadView底层原理：  
* 先判断当前控制器是不是从Storyboard中加载的，如果是，那么loadView会将Storyboard中的控制器的view，设置为当前控制器的view；  
* 如果不是，判断当前控制器是不是从xib中加载的，如果是，那么loadView会将xib中指定的view，设置为当前控制器的view；  
* 如果不是从xib加载，那么loadView会创建空白的view；  
### 一旦重写了loadView方法，说明要自定义view； 