# LSPosed 模块

NotifyFilter 自带一个可选的 LSPosed 模块端，开启后过滤发生在更早的阶段。

## 能力

- **入队前拦截**：hook system_server，在通知入队（enqueue）前完成判定与拦截，早于通知监听器回调，因此没有过滤延迟（不会先弹一下再消失）。
- **阻止系统停服务**：阻止系统停止通知监听服务，缓解部分 ROM 上监听被反复杀死的问题。

## 启用方式

1. 设备已 root 并安装 LSPosed。
2. 在 LSPosed 管理器中启用 NotifyFilter 模块，作用域选择 **system**。
3. 重启 system_server 或整机重启；模块声明支持热重载。

模块的作用域是静态声明的（`META-INF/xposed/scope.list`，值为 `system`），无需在界面上勾选应用。

## 实现说明

- 基于 libxposed Modern API 102（`minApiVersion=101` / `targetApiVersion=102`）。
- `exceptionMode=protective`：hook 位于 system_server 内，异常必须被框架吞掉并放行原方法，避免把系统服务打崩。
- 模块端只做系统内拦截与保活，模型推理与学习仍由 APP 侧共享同一份模型与学习数据。
