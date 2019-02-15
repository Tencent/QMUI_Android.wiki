`QMUIRoundButton` 是一个提供了圆角功能的按钮。

### xml 属性

`QMUIRoundButton` 的圆角功能是通过将 `QMUIRoundButtonDrawable` 作为 background 来实现，支持的 xml 属性见 [`QMUIRoundButtonDrawable`](https://github.com/Tencent/QMUI_Android/wiki/QMUIRoundButtonDrawable)

各个属性的默认样式配置见 [qmui_style_widget.xml](https://github.com/Tencent/QMUI_Android/blob/master/qmui/src/main/res/values/qmui_style_widget.xml#L29)

### 在 Java 中修改按钮样式

`QMUIRoundButton` 的圆角功能是通过将 [`QMUIRoundButtonDrawable`](https://github.com/Tencent/QMUI_Android/wiki/QMUIRoundButtonDrawable) 作为 background 来实现，所以修改样式时需要获取到其 background 来做修改。

```
QMUIRoundButton button = new QMUIRoundButton(getContext());
QMUIRoundButtonDrawable roundButtonDrawable = (QMUIRoundButtonDrawable) button.getBackground();
// 再对 roundButtonDrawable 设置样式
```
具体支持的方法见 [QMUIRoundButtonDrawable](https://github.com/Tencent/QMUI_Android/wiki/QMUIRoundButtonDrawable)

### 全局配置组件样式的示例

```
<!-- 在 App 的 theme 中添加 -->
<item name="QMUIButtonStyle">@style/YourStyle</item>

<!-- 并添加自己的 style -->
<style name="YourStyle" parent="QMUI.RoundButton">
    <item name="qmui_backgroundColor">@color/your_color</item>
</style>
```

### 注意

因为该控件的圆角采用 View 的 background 实现，所以与原生的 `android:background` 有冲突。

### 相关类

- [QMUIRoundButtonDrawable](https://github.com/Tencent/QMUI_Android/wiki/QMUIRoundButtonDrawable)