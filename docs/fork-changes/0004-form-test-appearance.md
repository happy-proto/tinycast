# 0004 表单测试外观

## 目的与行为

原生表单测试固定测试窗口为深色外观，使浅色文字的像素测量不受本机系统外观影响。
只修改测试进程，不改变应用的外观偏好或实际界面。

## 入口与验证

- [原生输入表单测试](../../Tests/TinycastTests/DesignSystem/FormInputTests.swift)。
- `xcodebuild test -scheme Tinycast -only-testing:TinycastTests/FormInputTests` 验证原生控件编辑、尺寸及像素对齐。

## 同步边界

检查截图与像素测量是否仍需要固定外观；若测试不再依赖文字亮度，可移除此改造。
