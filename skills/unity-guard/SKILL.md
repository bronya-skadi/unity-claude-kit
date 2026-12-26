---
name: unity-guard
description: 在 Unity 项目里写或改 C# 脚本、改名或移动 Assets 文件、修改场景/预制体/ScriptableObject、处理编译错误、跑测试或打包时使用。防止丢失 .meta 引用和 Inspector 数据，避免用错版本的 API，并用命令行确认真的编译、测试、打包成功。Use for any Unity project work - C# scripts, MonoBehaviour, prefabs, scenes, .meta/GUID, serialized fields, asmdef, Input System, URP, batch mode compile, tests, builds, Missing Script, NullReferenceException.
---

# Unity 项目防错

Unity 里很多操作会"看起来成功，其实没成功"：退出码是 0，但测试没跑、数据丢了、包没打出来。下面的流程用来避开这些情况。

## 开工前：看项目，不要猜

读这几处，结论以它们为准，不以记忆或 CLAUDE.md 为准：

| 要知道的事 | 看哪里 |
| --- | --- |
| Unity 版本 | `ProjectSettings/ProjectVersion.txt` |
| 装了哪些包 | `Packages/manifest.json` |
| 输入系统 | `ProjectSettings/ProjectSettings.asset` 的 `activeInputHandler`：0 旧，1 新，2 两者 |
| 渲染管线 | manifest 里有没有 `render-pipelines.universal` / `high-definition`，以及 `GraphicsSettings.asset`、`QualitySettings.asset` 里的 `customRenderPipeline` |
| 进入播放模式时是否重置静态变量 | `ProjectSettings/EditorSettings.asset` 的 `m_EnterPlayModeOptionsEnabled` 和 `m_EnterPlayModeOptions` |
| 代码属于哪个程序集 | 从脚本所在目录往上找最近的 `.asmdef`；找不到就是 `Assembly-CSharp` |

只读和任务有关的部分。`.unity` 和 `.prefab` 可能很大，用搜索，不要整个读入。

## 按任务读参考文件

| 任务 | 先读 |
| --- | --- |
| 改名、移动、删除文件；改序列化字段、类名、枚举；查 Missing Script | [references/assets-and-serialization.md](references/assets-and-serialization.md) |
| 用到会随版本变化的 API、静态变量、输入、材质或 Shader | [references/version-differences.md](references/version-differences.md) |
| 编译、跑测试、打包、看日志 | [references/batch-mode.md](references/batch-mode.md) |
| 改场景、预制体、Inspector 引用；判断哪些要人来做 | [references/editor-work.md](references/editor-work.md) |

## 写代码时最容易错的地方

- **空值判断。** 对 `UnityEngine.Object`（组件、GameObject、资源）用 `== null` 或 `if (obj)`，不要用 `?.`、`??`、`is null`。物体销毁后 C# 引用还在，后三种会当它不为空。
- **编辑器代码。** 运行时脚本里用到 `UnityEditor` 时，要放进 `#if UNITY_EDITOR`，或者移到 `Editor` 文件夹、仅限 Editor 平台的程序集。漏了这一点，编辑器里编译是通过的，打包才报错。
- **程序集引用。** 加了 `using` 仍报 CS0246 时，先查当前 `.asmdef` 有没有引用对方。自定义程序集不能引用 `Assembly-CSharp` 里的代码，所以测试程序集测不到没有 `.asmdef` 的游戏代码。
- **启动顺序。** 不同物体之间同一个事件函数的先后顺序没有保证。`Awake` 里只取自己的组件，访问别的物体放到 `Start`。
- **每帧的代码。** `Update`、`FixedUpdate`、`LateUpdate` 里不要查找物体、`GetComponent`、拼接字符串、用 LINQ 或创建集合；在初始化时缓存，或只在数值变化时更新。只在每帧路径上这样要求，不要为此改写只执行一次的代码。
- **事件订阅。** `OnEnable` 订阅，`OnDisable` 取消。静态事件尤其要取消。
- **Inspector 字段。** 用 `[SerializeField] private`，不要为了显示在 Inspector 里改成 `public`。属性要写成 `[field: SerializeField]`。`Dictionary`、多维数组和嵌套集合不会被序列化。

## 完成前：验证

1. 按 [references/batch-mode.md](references/batch-mode.md) 编译。Unity 正开着这个项目时不能用批处理，请用户切回编辑器，看 Console 有没有报错。
2. 有相关测试就跑，并确认 `total` 大于 0。
3. 动过 `UnityEditor`、`#if`、`.asmdef` 或平台相关代码时，编辑器编译通过还不够，需要实际打包一次，或者明确告诉用户没有验证打包。
4. 手感、画面、动画、音效、手柄，命令行都验证不了，列给用户自己试。

汇报时把"已验证""没有验证""需要你在编辑器里做"分开写。编辑器步骤要写到具体的物体、组件和字段。

## 和 Unity 官方插件一起用

如果会话里有 `unity:using-unity` 或 `unity` 命令行工具，操作编辑器、安装包、搭建具体功能时优先用它们。本 skill 的数据安全规则和验证要求仍然适用。
