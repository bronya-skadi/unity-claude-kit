# 版本、输入系统、渲染管线的差异

先看 `ProjectSettings/ProjectVersion.txt`。`6000.3` 就是 Unity 6.3，`6000.7` 就是 6.7。下表整理于 2026 年 12 月。表里没有的，查对应版本的文档：`https://docs.unity3d.com/<版本，如 6000.3>/Documentation/ScriptReference/<类>.<方法>.html`。最终以该项目自己的编译结果为准。

## API

| 用途 | 2022.3 | 6000.0 至 6000.3 | 6000.7 |
| --- | --- | --- | --- |
| 找一个物体 | `FindAnyObjectByType<T>()` | `FindAnyObjectByType<T>()` | `FindAnyObjectByType<T>()` |
| 找所有物体 | `FindObjectsByType<T>(FindObjectsSortMode.None)` | 同左 | `FindObjectsByType<T>()`；带排序参数的写法已弃用 |
| 物体 ID | `GetInstanceID()`，`int` | 同左 | `GetEntityId()`，类型是 `EntityId`；旧方法编译报错 |
| 刚体速度 | `velocity` | `linearVelocity` | `linearVelocity` |
| 刚体阻力 | `drag` | `linearDamping` | `linearDamping` |
| 3D 物理材质类 | `PhysicMaterial` | `PhysicsMaterial`；旧名编译报错 | `PhysicsMaterial` |
| 2D 刚体运动学 | `isKinematic` 或 `bodyType` | `bodyType` | `bodyType` |
| `Awaitable` | 没有 | 有 | 有 |

- `FindFirstObjectByType` 在 6000.3 里正常，在 6000.7 里已弃用。各版本都能用的是 `FindAnyObjectByType`。
- 6000.3 里 `FindObjectsByType<T>()` 不带参数会编译报错。6000.4 到 6000.6 没有逐个确认，以编译结果为准。
- `GetInstanceID()` 从 6000.5 开始不能用。`EntityId` 是 8 字节，不要转成 `int`，不要用它的 `GetHashCode()` 当字典的键，也不要存进存档。
- 6000.3 起，`[SerializeField]` 写在属性上是编译错误，要写 `[field: SerializeField]`。
- 6000.6 起，`DEVELOPMENT_BUILD` 和 `UNITY_64` 编译符号已弃用，官方说 6.8 会移除。前者的替代是 `UNITY_ENABLE_CHECKS` 或 `UNITY_INCLUDE_INSTRUMENTATION`。

现有代码里的旧写法只是警告时，不要顺手全部替换，除非用户要求升级。

## C# 语言

到 6000.7 仍是 C# 9。不能用 C# 10 以后的写法：文件级 `namespace X;`、`global using`、集合表达式 `[1, 2]`、`"""` 原始字符串、`required`、主构造函数。`record` 和 `init` 缺少 `IsExternalInit` 类型，直接写会报 CS0518；`record` 也不会被 Unity 序列化。

## 静态变量在进入播放模式时会不会重置

- 6000.5 及更早：默认会重新加载程序域，静态变量会重置。
- 6000.6 起：默认不重新加载，静态变量和静态事件会保留上一次播放的值。
- 实际以 `ProjectSettings/EditorSettings.asset` 为准：`m_EnterPlayModeOptionsEnabled` 为 1，并且 `m_EnterPlayModeOptions` 为 1 或 3 时，不会重置。

现象是"第一次播放正常，第二次开始分数不清零、事件触发两次、单例指向已销毁的物体"，打包后又正常。写单例、静态计数、静态事件时都要处理重置。

6000.5 起有官方特性，会把静态字段、属性、事件恢复成初始值。类型和它外层的类型都必须是 `partial`：

```cs
using Unity.Scripting.LifecycleManagement;

[AutoStaticsCleanup]
public static partial class GameStats { public static int Kills { get; private set; } }
```

6000.4 及更早，自己写：

```csharp
public static int Score { get; private set; }

[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
private static void ResetStatics() => Score = 0;
```

`RuntimeInitializeOnLoadMethod` 不能写在泛型类里，泛型单例基类要在具体的子类里重置。6000.7 编译时如果出现 `UAL0010` 或 `UAL0013` 警告，说明有静态成员没标注：需要重置的加 `[AutoStaticsCleanup]`，确实不需要重置或已经自己重置的加 `[NoAutoStaticsCleanup]`。不要用"重新打开程序域重载"来代替修代码，除非用户要求。

## 输入系统

看 `activeInputHandler`：

- `0`：只能用旧的 `Input.GetKey`、`Input.GetAxis`。
- `1`：只能用 `UnityEngine.InputSystem`。这时旧 `Input` 类照样能编译，运行时才抛 `InvalidOperationException`。
- `2`：两者都能用，跟随项目现有写法。

使用新系统时：

- `.asmdef` 要引用 `Unity.InputSystem`。
- 项目里已经有 `.inputactions` 就用现有的动作，不要另外写死按键。
- `Keyboard.current`、`Gamepad.current` 没有设备时是 `null`，它们是普通 C# 对象，可以用 `?.`。
- uGUI 的 `EventSystem` 要用 `InputSystemUIInputModule`，不是 `StandaloneInputModule`，否则按钮点不动。

切换 `activeInputHandler` 要重启编辑器，并且影响整个项目，先问用户。旧输入系统官方已标为弃用，新项目用 Input System。

## 渲染管线

- 内置管线从 6.5 起已弃用，支持到 6.7 LTS 周期结束。不要因此主动迁移用户的项目。
- 材质颜色和贴图：URP Lit 是 `_BaseColor`、`_BaseMap`，内置 Standard 是 `_Color`、`_MainTex`。`SetColor` 用错属性名看不到效果。只改主颜色时，用 `material.color` 更稳妥。
- 访问 `renderer.material` 会给这个物体复制一份材质，要自己销毁；`sharedMaterial` 改的是所有使用者，在编辑器里还会改到资源文件。
- Surface Shader 只能用于内置管线。物体变成粉色，通常是 Shader 和管线不匹配。
- URP 自定义渲染通道：6000.0 至 6000.2 可以用兼容模式，6000.3 默认去掉，6000.4 起完全移除。Unity 6 里一律写 Render Graph 版本，也就是 `RecordRenderGraph`。
- 后处理：URP 和 HDRP 用 Volume，不要给它们安装 `com.unity.postprocessing`。
