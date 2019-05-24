1.UIButton创建类扩展Extension，UIButton-Extension.swift  
```
import UIKit

extension UIButton {
    convenience init(imageName: String, bgImageName: String) {
        self.init()
        setBackgroundImage(UIImage(named: bgImageName), for: .normal)
        setBackgroundImage(UIImage(named: bgImageName + "_highlighted"), for: .highlighted)
        setImage(UIImage(named: imageName), for: .normal)
        setImage(UIImage(named: imageName + "_highlighted"), for: .highlighted)
        sizeToFit()
    }
}
```   
2.自定义按钮 TitleButton.swift  
```
import UIKit

class TitleButton: UIButton {

    override init(frame: CGRect) {
        super.init(frame: frame)
        
        setImage(UIImage(named: "navigationbar_arrow_down"), for: .normal)
        setImage(UIImage(named: "navigationbar_arrow_up"), for: .selected)
        setTitleColor(UIColor.black, for: .normal)
        sizeToFit()
    }
    
    // Swift中规定：重写控件的init(frame方法)或者init()方法，必须重写init?(coder aDecoder: NSCoder)
    required init?(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    override func layoutSubviews() {
        super.layoutSubviews()
        
        // 按钮titleLabel靠左边
        titleLabel!.frame.origin.x = 0
        // 按钮imageView移到右边，由于文字和图片离得太近，给出5.0间距
        imageView!.frame.origin.x = titleLabel!.frame.size.width + 5.0
    }
}
```