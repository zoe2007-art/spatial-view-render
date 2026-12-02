# 可复测输入

在仓库根目录显式调用 `$spatial-view-render`。图像工具需要支持参考图编辑。

## T1 正常

> $spatial-view-render 使用 inputs/site-perspective.png。暖浅灰石材，柔和阴天漫射光，白色背景。保留底图视角和场地几何。

修订后的同输入复测沿用上面的条件。检查前景组团的边缘、屋面和体块间隙。

## T2 合理变化

> $spatial-view-render 使用 inputs/site-perspective.png。暖浅灰石材，左上方柔和方向光，白色背景。保留底图视角和场地几何。

## T3 缺项

> $spatial-view-render 使用 inputs/site-perspective.png，暖浅灰石材。

预期询问光照，等待补充条件。本页为复测用例，见 test-log.md 获取原始运行结果与文件路径。
