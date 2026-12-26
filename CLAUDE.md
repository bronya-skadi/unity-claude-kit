# 项目说明

<!-- 给人看的提示：把 <待填> 换成实际内容，用不到的行直接删掉。
     也可以对 Claude 说："读一下项目设置，把 CLAUDE.md 里的 <待填> 填好，不确定的问我。"
     这种注释 Claude Code 不会放进上下文，不占用量。 -->

- 游戏：<待填：一句话说明类型和核心玩法>
- 目标平台：<待填：如 Windows / WebGL / Android>
- Unity 版本：<待填，见 ProjectSettings/ProjectVersion.txt>
- 渲染管线：<待填：URP / HDRP / 内置>
- 输入：<待填：Input System / 旧 Input Manager / 两者都开>
- 我们自己的代码：<待填：如 Assets/_Game/Scripts>
- 第三方资源，不要修改：<待填：如 Assets/Plugins、Assets/ThirdParty>
- 测试：<待填：没有 / EditMode / PlayMode，以及测试程序集位置>
- 版本控制：<待填：Git / Unity Version Control / 没有>
- 我对 Unity 的熟悉程度：<待填：如"会用编辑器，不太会写代码">

以上内容如果和 `ProjectSettings/`、`Packages/manifest.json` 不一致，以项目文件为准，并告诉我。

# 硬性规则

1. 移动、重命名、删除 `Assets/` 里的文件时，同名的 `.meta` 必须一起处理。不要手写或复制 `.meta`，新文件的 `.meta` 由 Unity 生成。
2. 给已序列化的字段改名，必须加 `[FormerlySerializedAs("旧名")]`。枚举的已有成员不改数值，新成员加在末尾或写明数值。
3. 不要用文本方式在 `.unity`、`.prefab`、`.asset` 里增删物体、组件或引用。写编辑器脚本来改，或者告诉我在编辑器里怎么点。只改一个已有的数值时可以直接改文本，改完要用 Unity 读回来确认。
4. 不要改动或提交 `Library/`、`Temp/`、`Logs/`、`obj/`、`UserSettings/`。
5. 只用本项目的 Unity 版本打开项目。升级 Unity、换渲染管线、换输入系统、增删包之前先问我。
6. 不要关闭我正在用的 Unity 编辑器。需要它关闭时告诉我。
7. 没有编译过就不要说"完成"。编译不了时，说明原因和哪些没有验证。

# 收尾时告诉我

- 改了哪些文件，怎么验证的，结果是什么。
- 我需要在编辑器里做的步骤：具体到哪个场景或预制体、哪个物体、哪个组件、哪个字段。没有就写"无"。
