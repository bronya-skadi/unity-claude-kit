# Unity 项目用的 Claude Code 配置

给用 Claude Code 做 Unity 独立游戏的人。它让 Claude 少犯几类代价很大的错：弄丢预制体引用和 Inspector 里填好的数值、用错 Unity 版本的写法、没验证就说"完成"。

| 文件 | 作用 | 什么时候读 |
| --- | --- | --- |
| `CLAUDE.md` | 你的项目是什么样的，加上 7 条硬性规则 | 每次对话 |
| `skills/unity-guard/` | 具体做法、可直接运行的命令、版本差异表 | Claude 做 Unity 工作时 |

全部是文字文件，不含可执行脚本，不会改动你的 Unity 工程设置。

## 安装

先下载：点本页面右上方绿色的 **Code** 按钮，选 **Download ZIP**，然后解压。

1. 把解压出来的 `CLAUDE.md` 复制到 Unity 项目根目录，也就是 `Assets` 文件夹所在的那一层。已经有 `CLAUDE.md` 的话，把内容合并进去，不要覆盖。
2. 在同一层新建文件夹 `.claude`，里面再建 `skills`，把 `skills` 里的 `unity-guard` 整个文件夹复制进去。

放好后是这样：

```text
你的Unity项目/
├─ Assets/
├─ Packages/
├─ ProjectSettings/
├─ CLAUDE.md
└─ .claude/
   └─ skills/
      └─ unity-guard/
         ├─ SKILL.md
         └─ references/
```

3. 在这个文件夹里重新打开 Claude Code，说："读一下项目设置，把 CLAUDE.md 里的 <待填> 填好，不确定的问我。"

想让所有 Unity 项目都能用这个 skill，可以改为放到 `C:\Users\你的用户名\.claude\skills\unity-guard`。`CLAUDE.md` 仍然要每个项目放一份。

检查是否装好：输入 `/`，列表里应该有 `unity-guard`。Claude 应该会在做 Unity 工作时自己读取；没有读取时，手动输入 `/unity-guard`。

## 使用时知道这几点

- 命令行编译和测试要求 Unity 编辑器没有打开这个项目。开着的时候，Claude 会请你关闭，或者让你看 Console。
- 建议用 Git 之类的版本控制。改动前先提交一次，出错可以退回。
- 手感、画面、动画和手柄，Claude 验证不了，要你自己试。

## 和已有项目的区别

Unity 在 2026 年 9 月发布了[官方 Claude Code 插件](https://github.com/Unity-Technologies/unity-agent-plugin)，功能多得多：操作编辑器、装包、UI、联网、内购等。**建议优先装它，再加上这一套。** 两者不冲突。

| | 主要内容 | 这一套补充的部分 |
| --- | --- | --- |
| [Unity 官方插件](https://github.com/Unity-Technologies/unity-agent-plugin) | 通过 `unity` 命令行工具操作编辑器，加上几十个功能专题。要求 Unity 6 以上 | 查看时，它没有提到 `FormerlySerializedAs`；`.meta` 只在个别专题里顺带提到；没有项目用的 `CLAUDE.md` 模板 |
| [ArkTarusov/unity-cli-plugin](https://github.com/ArkTarusov/unity-cli-plugin) | `unity` 命令行工具的用法 | 改名、移动文件和版本差异 |
| [newtro/UnityPlugin](https://github.com/newtro/UnityPlugin) | 通过第三方 MCP 搭场景，带有针对作者自己项目的 `CLAUDE.md` 模板 | 不绑定某个项目和素材包，不需要 MCP |

这一套只管"别弄坏、别误报"，不教怎么做具体玩法。对比查看于 2026 年 12 月 25 日，内容是自己写的，没有复制上述项目。

## 适用范围

- 在 Windows 11 上用 Unity 6000.3.30f1 和 6000.7.1f1 实测。
- Unity 2022.3 的内容只查了官方文档，没有实测。macOS 和 Linux 没有测试。
- 哪些说法测过、依据是什么，见[测试与来源](测试与来源.md)。

这不是 Unity 或 Anthropic 的官方产品。

## 开源协议

采用 [MIT 协议](LICENSE)：可以免费使用、修改和分发，包括商用，保留版权和协议声明即可。
