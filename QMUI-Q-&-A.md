### 1.编译时提示 QDWidgetContainter 不存在

QDWidgetContainter 在 QDDataManager 中被使用到，它是通过java注解功能在编译时动态生成的，是为了给 QD 项目提供展示所需的 QMUI 组件信息。部分人员在拷贝 QD 项目中的代码时会带上 QDDataManager 相关的代码，不管是有心还是无意，都是不应该的。

### 2. 依赖包冲突

QMUI 内部会依赖 support 包，而一般项目也会引入 support 包，这难免会出现 support 版本冲突。gradle 有提供版本冲突的解决措施，所以在项目中添加如下代码即可：

```
configurations.all {
    resolutionStrategy {
        force "com.android.support:recyclerview-v7:$supportVersion"
        force "com.android.support:appcompat-v7:$supportVersion"
        force "com.android.support:design:$supportVersion"
        force "com.android.support:support-vector-drawable:$supportVersion"
    }
}
```



