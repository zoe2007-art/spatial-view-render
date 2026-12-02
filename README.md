# spatial-view-render

将 Rhino 场地透视底图转换为材质与光照表现图。使用支持参考图像编辑的 Codex 环境。输入底图 PNG、材质与光照要求。调用时指定读取 .agents/skills/spatial-view-render/SKILL.md，再依据规则运行图像编辑工具。

inputs/site-perspective.png 来自提供的 Rhino 模型保存视角，由脚本用几何网格和曲线投影导出。暖灰石材、光照和检查对象是本次测试假设。图生图会改变局部几何，因此结果用于氛围比较。若需要施工、测绘或精确几何表达，使用原模型渲染。

测试输入、运行记录与判定见 [测试日志](tests/test-log.md)，三张原始输出都在 outputs。

## 复测与证据

在仓库根目录用 `$spatial-view-render` 显式调用。按 [测试输入](tests/test-inputs.md) 复测，每轮用新文件名保留原图。图像工具需支持读取并编辑参考图；纯文本环境只能复核输入与边界，无法执行出图。

仓库示例的锁定对象来自现有 Rhino 底图的可见几何。新项目应由设计者指定锁定的边界或对象。当前流程验证范围是固定机位透视。

[执行与验收证据](evidence/README.md) 包含用户录屏抽帧，可对应到实际工具生成、结果返回和底图对照。
