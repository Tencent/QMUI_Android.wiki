QMUI alpha widgets 是一套提供了在点击(pressed)和不可用(disabled)时改变 alpha 功能的控件，包括:

- [`QMUIAlphaButton`](https://github.com/Tencent/QMUI_Android/blob/master/qmui/src/main/java/com/qmuiteam/qmui/alpha/QMUIAlphaButton.java)
- [`QMUIAlphaFrameLayout`](https://github.com/Tencent/QMUI_Android/blob/master/qmui/src/main/java/com/qmuiteam/qmui/alpha/QMUIAlphaFrameLayout.java)
- [`QMUIAlphaLinearLayout`](https://github.com/Tencent/QMUI_Android/blob/master/qmui/src/main/java/com/qmuiteam/qmui/alpha/QMUIAlphaLinearLayout.java)
- [`QMUIAlphaRelativeLayout`](https://github.com/Tencent/QMUI_Android/blob/master/qmui/src/main/java/com/qmuiteam/qmui/alpha/QMUIAlphaRelativeLayout.java)
- [`QMUIAlphaImageButton`](https://github.com/Tencent/QMUI_Android/blob/master/qmui/src/main/java/com/qmuiteam/qmui/alpha/QMUIAlphaImageButton.java)
- [`QMUIAlphaTextView`](https://github.com/Tencent/QMUI_Android/blob/master/qmui/src/main/java/com/qmuiteam/qmui/alpha/QMUIAlphaTextView.java)

### xml 属性

|属性名|描述|
|:-|:-|
|qmui_alpha_pressed|点击时的透明度(0~1)|
|qmui_alpha_disabled|不可用时的透明度(0~1)|

### 主要方法

|方法名|描述|
|:-|:-|
|setChangeAlphaWhenPress(boolean changeAlphaWhenPress)|设置是否要在 pressed 时改变透明度|
|setChangeAlphaWhenDisabled(boolean changeAlphaWhenPress)|设置是否要在 disabled 时改变透明度|

### 使其他 View 支持 alpha 功能

通过简单的方式，可以使任何 View 支持 alpha 功能，参考 [`QMUIAlphaViewHelper`](https://github.com/Tencent/QMUI_Android/wiki/QMUIAlphaViewHelper)

### 相关类

- [QMUIAlphaViewHelper](https://github.com/Tencent/QMUI_Android/wiki/QMUIAlphaViewHelper)