# 资源文件与序列化数据

场景和预制体不是按文件名找脚本，而是按 `.meta` 里的 GUID；字段的值按字段名保存。C# 编译器看不到这两种联系，所以改坏了也照样编译通过。

## 移动、重命名、删除

- 文件和 `.meta` 一起动。有 Git 时用 `git mv` 分别移动两个文件；移动文件夹时，文件夹自己的 `.meta` 也要一起动。
- 编辑器开着时，最稳妥的是请用户在 Project 窗口里移动，或者用编辑器脚本调用 `AssetDatabase.MoveAsset`。
- 删除脚本前，先查谁在用它：

```powershell
$guid = (Select-String 'Assets\Scripts\Enemy.cs.meta' -Pattern '^guid: (\w+)').Matches[0].Groups[1].Value
Get-ChildItem Assets -Recurse -Include *.unity,*.prefab,*.asset | Select-String $guid -List | Select-Object -ExpandProperty Path
```

- 不要手写 `.meta`，也不要把一个 `.meta` 复制给另一个文件，那样会出现重复的 GUID。新建文件后由 Unity 在下次导入时生成，提交时要包含它。
- `.meta` 里也保存导入设置。只改导入设置时，不要改 `guid` 那一行。

## 改名对照表

| 改什么 | 会发生什么 | 正确做法 |
| --- | --- | --- |
| 序列化字段名 | 所有场景和预制体里的值变回默认，不报错 | 加 `[FormerlySerializedAs("旧名")]` |
| MonoBehaviour 或 ScriptableObject 的类名 | 文件名对不上或 GUID 变了就会丢失脚本 | 类名、`.cs`、`.cs.meta` 三者一起改，GUID 不变 |
| 枚举中间插入、删除、重排 | 已保存的值指向别的成员，不报错 | 新成员加在末尾，或给每个成员写明数值 |
| 字段类型 | 旧值可能读不出来 | 先加新字段，写编辑器脚本迁移，再删旧字段 |
| `[SerializeReference]` 所存类的类名、命名空间、程序集 | 按类型名保存，改名后找不到类型 | 改之前查 `MovedFrom` 在当前版本的文档 |

```csharp
using UnityEngine;
using UnityEngine.Serialization;

public class Enemy : MonoBehaviour
{
    [SerializeField, FormerlySerializedAs("hp")] private int health = 1;
}
```

`FormerlySerializedAs` 不要顺手删掉。资源文件在重新保存之前，磁盘上仍然是旧字段名，删掉特性就会丢值。

改了字段名之后，还要搜索动画曲线、`SerializedObject.FindProperty("旧名")` 和自定义 Inspector 里写成字符串的旧名字，`FormerlySerializedAs` 不处理它们。

改完以后只编译是不够的，数据丢了也能编译通过。写一个临时编辑器脚本，加载用到它的预制体，读回改名后的数值，和改之前的比较，写法见 [editor-work.md](editor-work.md) 的回读部分。

改代码里的默认值（如 `health = 1` 改成 `5`）不会影响已经保存过的物体，它们用的是存下来的值。需要一起改时，写编辑器脚本或告诉用户。

## 出现 Missing Script

1. 不要先去预制体里删掉丢失的组件，那样会把组件上的数据一起删掉。
2. 用 `git log --follow -- 路径.cs.meta` 和 `git diff` 找到原来的 GUID。
3. 恢复原来的 `.meta`，让 GUID 变回去，引用会自己恢复。
4. 没有版本历史时，说明情况，请用户重新挂组件并填写数值。

带有丢失脚本的预制体不能用编辑器脚本保存。用户只是要改别的数值时，做法见 [editor-work.md](editor-work.md) 里的例外，不必因此停下。

## 只读检查

改动文件后运行。第一条列出没有 `.meta` 的资源（刚新建的文件属于正常情况），第二条列出找不到对应资源的 `.meta`，第三条列出重复的 GUID：

```powershell
$len = (Resolve-Path Assets).Path.Length
$a = Get-ChildItem Assets -Recurse | Where-Object { $_.FullName.Substring($len) -notmatch '\\\.|~(\\|$)' }
$a | Where-Object { $_.Extension -ne '.meta' -and -not (Test-Path -LiteralPath "$($_.FullName).meta") } | Select-Object -ExpandProperty FullName
$m = $a | Where-Object { $_.Extension -eq '.meta' }
$m | Where-Object { -not (Test-Path -LiteralPath ($_.FullName -replace '\.meta$')) } | Select-Object -ExpandProperty FullName
$m | Select-String -Pattern '^guid: (\w+)' | Group-Object { $_.Matches[0].Groups[1].Value } | Where-Object Count -gt 1 | ForEach-Object { $_.Group.Path }
```

## 版本控制

- 提交：`Assets/`（含 `.meta`）、`Packages/`、`ProjectSettings/`。
- 忽略：`Library/`、`Temp/`、`Logs/`、`obj/`、`UserSettings/`、打包输出目录。`.gitignore` 里绝不能忽略 `*.meta`。
- 场景和预制体冲突时，不要手工拼接 YAML。Unity 自带 `UnityYAMLMerge`（在编辑器的 `Data/Tools` 目录），或者和用户确认保留哪一边。
