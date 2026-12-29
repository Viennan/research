# Cordis 研究索引

固定版本为 DeepSeek Harness `dsh-v0.2.1-rc.3`（`1f81c047fc48fa190a683e469daa699857e9afe8`）。[主题来源索引](../README.md#source-index)

- [核心运行时](modules/core/plugin-lifecycle.md)跟踪一次插件挂载如何等待服务、执行、撤销并恢复，涵盖依赖作用域、服务调用中的资源归属、事件和配置更新。 [vendor/cordis](../sources/deepseek-harness/vendor/cordis)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [Loader](loader.md)从配置出发，解释 Entry 如何导入模块、管理 Fiber、应用配置变更和等待已发起的加载工作。 [vendor/loader](../sources/deepseek-harness/vendor/loader)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
- [HMR](hmr.md)从文件变化出发，解释受影响模块的选择、缓存逐出、插件替换及失败处理。 [vendor/hmr](../sources/deepseek-harness/vendor/hmr)<!-- doctidex: {cross-boundary-point: ../sources/deepseek-harness} -->
