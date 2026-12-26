# 场景、预制体与需要人做的步骤

Unity 官方手册写明：避免直接生成或编辑 Unity YAML 文件。按下面的顺序选方法：

1. 改动少，或者要看效果才能决定：告诉用户在编辑器里怎么做。
2. 改动多、重复、数值明确：写编辑器脚本，用命令行运行。
3. 会话里有能操作编辑器的工具（官方 `unity` 命令行工具或 MCP）：用它。

例外：只改已有的一个数值、文字或开关时，可以直接改那一行。条件是编辑器没有打开这个项目，并且文件在版本控制里没有未提交的改动。改完用 `git diff` 确认只动了那一行，再用编辑器脚本加载这个资源，读回数值。预制体带有丢失的脚本、编辑器脚本保存不了时，也用这个办法，不必先等用户处理丢失的脚本，但要告诉用户有这个问题。

不要手写新的物体、组件、引用或 `fileID`，也不要替换整个文件。根物体的 `fileID` 一变，场景里对这个预制体的位置等修改就对不上了。

## 编辑器脚本

放在 `Editor` 文件夹，写完后重新读取一遍来确认，失败时抛异常，这样退出码才是 1。运行方法见 [batch-mode.md](batch-mode.md) 的编译命令，保留 `-quit`，再加上 `'-executeMethod','类名.方法名'`。

改预制体：

```csharp
using System;
using UnityEditor;
using UnityEngine;

public static class SetEnemyHealth
{
    public static void Run()
    {
        const string path = "Assets/Prefabs/Enemy.prefab";
        using (var scope = new PrefabUtility.EditPrefabContentsScope(path))
        {
            var so = new SerializedObject(scope.prefabContentsRoot.GetComponent<Enemy>());
            so.FindProperty("health").intValue = 50;
            so.ApplyModifiedPropertiesWithoutUndo();
        }

        var saved = new SerializedObject(AssetDatabase.LoadAssetAtPath<GameObject>(path).GetComponent<Enemy>());
        if (saved.FindProperty("health").intValue != 50) throw new Exception("没有保存成功，看日志里的 Error while saving Prefab");
        Debug.Log("已确认保存");
    }
}
```

预制体上只要有一个丢失的脚本，保存就会失败，而且不抛异常。所以必须有上面的回读检查。

改场景：

```csharp
var scene = EditorSceneManager.OpenScene("Assets/Scenes/Main.unity", OpenSceneMode.Single);
var enemy = (GameObject)PrefabUtility.InstantiatePrefab(AssetDatabase.LoadAssetAtPath<GameObject>("Assets/Prefabs/Enemy.prefab"), scene);
enemy.transform.position = new Vector3(3, 0, 0);
EditorSceneManager.MarkSceneDirty(scene);
if (!EditorSceneManager.SaveScene(scene)) throw new Exception("场景没有保存");
```

- 场景里放预制体用 `PrefabUtility.InstantiatePrefab`。`Object.Instantiate` 得到的是断开联系的副本。
- 私有的序列化字段通过 `SerializedObject.FindProperty` 修改，不要为此改成 `public`。
- `OpenScene` 会丢弃当前场景没保存的改动。这段代码如果做成菜单给用户点，先调用 `EditorSceneManager.SaveCurrentModifiedScenesIfUserWantsTo()`。
- 一次性的脚本用完后，连同它的 `.meta` 一起删除，并告诉用户。

## 需要用户来做的事

- 在 Inspector 里拖引用（引用关系明确时可以用上面的脚本代替）。
- 判断手感、画面、动画过渡、音量、关卡布局。
- 接手柄、手机等真机测试。
- 登录 Unity 账号、激活许可证、接受协议、从 Asset Store 获取资源。
- 重启编辑器才能生效的设置。

步骤要写到能照着点，每步只做一件事，最后写明怎样算成功。例如：

> 1. 在 Project 窗口打开 `Assets/Scenes/Main.unity`。
> 2. 在 Hierarchy 里选中 `Player`。
> 3. 在 Inspector 里点 Add Component，搜索并添加 `PlayerHealth`。
> 4. 把 Hierarchy 里的 `HealthBar` 拖到 `PlayerHealth` 的 Bar 字段。
> 5. 按 Ctrl+S 保存，点播放。角色碰到敌人时，血条应该变短。

新字段如果没填会导致空引用，要在说明里写清楚，并在代码里给出能看懂的提示，例如在 `Awake` 里 `if (bar == null) Debug.LogError("PlayerHealth 的 Bar 没有设置", this);`。
