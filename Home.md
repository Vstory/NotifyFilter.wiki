# NotifyFilter · 通知净化

利用本地 AI 模型清理手机通知栏。模型推理、学习与规则匹配全部在设备本机完成，无云端依赖。

- **系统要求**：Android 13（API 33）及以上，arm64-v8a
- **最新版本**：[Releases](https://github.com/Vstory/NotifyFilter/releases/latest)
- **变更记录**：[CHANGELOG](https://github.com/Vstory/NotifyFilter/blob/ui-miuix/CHANGELOG.md)
- **问题反馈**：[Issues](https://github.com/Vstory/NotifyFilter/issues)

## 从这里开始

| 页面 | 内容 |
| --- | --- |
| [[安装与权限|Install]] | 下载、首次启动要授予的权限、可选增强 |
| [[功能说明|Features]] | 过滤与学习、规则、历史、诊断、监听自愈、界面与更新 |
| [[LSPosed 模块|LSPosed]] | 模块能做什么、如何启用、作用域要求 |
| [[诊断与日志|Diagnostics]] | 环形日志、ZIP / CSV 导出、反馈问题时该带什么 |
| [[构建|Build]] | 本地构建、模型训练、CI 与发版流程 |
| [[常见问题|FAQ]] | 误拦漏拦、监听失效提醒、更新失败等 |
| [[隐私说明|Privacy]] | 数据流向与本地化边界 |

## 一句话概括

通知进入时，先过内置保护（验证码、媒体、会话、常驻通知直接放行），再按你的手动规则与白名单匹配，命中则拦截；剩下的交给端上模型打分，超过阈值即判为广告。你对任意通知的「广告 / 正常」标注会增量写回模型，越用越贴合你自己的推送环境。
