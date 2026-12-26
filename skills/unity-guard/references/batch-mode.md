# 命令行编译、测试、打包

以下命令在 Unity 项目根目录、用 PowerShell 运行。只看退出码会误判，每一步都要看写明的那个依据。

## 哪些结果会骗人

| 情况 | 表面现象 | 实际 |
| --- | --- | --- |
| `-runTests` 和 `-quit` 一起用 | 退出码 0 | 一个测试都没跑，也没有结果文件 |
| 测试筛选条件写错 | 退出码 0，结果写着 `Passed` | `total="0"` |
| 用 `-executeMethod` 或只编译时漏了 `-quit` | 事情做完了，日志也正常 | Unity 一直不退出。只有 `-runTests` 不加 `-quit` |
| 项目没装 Test Framework 却用 `-runTests` | 没有报错 | Unity 一直不退出 |
| 打包方法没检查 `BuildReport` | 退出码 0 | 包没有打出来 |
| 编辑器脚本保存预制体失败 | 退出码 0 | 文件没有变化，只在日志里有一行错误 |
| PowerShell 直接写 `& Unity.exe ...` | 马上返回 | Unity 还在后台运行，`$LASTEXITCODE` 是空的 |

## 准备

```powershell
$proj  = (Resolve-Path .).Path
$ver   = (Select-String "$proj\ProjectSettings\ProjectVersion.txt" -Pattern 'm_EditorVersion: (\S+)').Matches[0].Groups[1].Value
$unity = "C:\Program Files\Unity\Hub\Editor\$ver\Editor\Unity.exe"
$stamp = Get-Date -Format 'HHmmss'
New-Item -ItemType Directory -Force "$proj\Logs" | Out-Null
"$ver  found=$(Test-Path $unity)"
```

- 找不到这个版本时，问用户装在哪里。不要换别的版本打开，那会升级项目。
- 同一个项目不能同时开两个 Unity。编辑器开着时，批处理会以退出码 1 结束，日志里有 `another Unity instance is running with this project open`。这时请用户保存并关闭编辑器，或者直接看编辑器的 Console。不要替用户结束 Unity 进程。
- `Temp/UnityLockfile` 存在不代表编辑器开着，崩溃后也会留下。不用删它，直接运行，以日志为准。
- 每次工具调用都是新的 shell，变量不会保留。把准备部分和后面的命令放在同一次调用里。
- 运行后可能多出 `.vsconfig` 之类由 Unity 生成的文件，不是出错。
- 第一次导入或清空 `Library` 之后可能要很多分钟，放到后台运行。

## 编译

```powershell
$log = "$proj\Logs\claude-compile-$stamp.log"
$p = Start-Process $unity -PassThru -ArgumentList '-batchmode','-quit','-projectPath',"`"$proj`"",'-logFile',"`"$log`""
$null = $p.Handle
if ($p.WaitForExit(1800000)) { "exit=$($p.ExitCode)" } else { "30 分钟还没结束，进程号 $($p.Id)" }
Select-String $log -Pattern 'error CS\d+','warning CS06(12|18)','another Unity instance' | Select-Object -ExpandProperty Line -Unique
```

成功的依据：退出码 0，并且没有 `error CS`。语法错误会挡住其他错误，修完一批要再编译一次。

编译通过不代表能打包，编辑器编译发现不了运行时代码误用 `UnityEditor`。

`-accept-apiupdate` 会让 Unity 自动改写源代码。批处理默认不做这件事，只在用户同意升级 API 时才加。

## 测试

先确认 `Packages/manifest.json` 里有 `com.unity.test-framework`。没有就不要运行，先问用户要不要装。

```powershell
$log = "$proj\Logs\claude-test-$stamp.log"; $out = "$proj\Logs\claude-test-$stamp.xml"
$p = Start-Process $unity -PassThru -ArgumentList '-batchmode','-projectPath',"`"$proj`"",'-runTests','-testPlatform','EditMode','-testResults',"`"$out`"",'-logFile',"`"$log`""
$null = $p.Handle
if ($p.WaitForExit(1800000)) { "exit=$($p.ExitCode)" } else { "30 分钟还没结束，进程号 $($p.Id)" }
if (Test-Path $out) {
  $x = New-Object xml; $x.Load($out)
  $x.DocumentElement | Select-Object total, passed, failed, skipped
  $x.SelectNodes("//test-case[@result='Failed']") | ForEach-Object { "FAILED $($_.fullname)"; $_.failure.message.InnerText }
} else { '没有结果文件，不算通过'; Select-String $log -Pattern 'error CS\d+','another Unity instance' | Select-Object -ExpandProperty Line -Unique }
```

- 不要加 `-quit`，测试跑完 Unity 会自己退出。
- 播放模式测试把 `EditMode` 换成 `PlayMode`。只跑一部分加 `'-testFilter','类名或正则'`。
- 成功的依据：有结果文件，`total` 大于 0，`failed` 等于 0。
- 退出码：0 正常结束，2 有测试失败，1 编译错误或无法启动。

测试程序集的 `.asmdef` 至少要这样写，被测代码也要有自己的 `.asmdef`（下例中叫 `Game`）：

```json
{
    "name": "Game.Tests.EditMode",
    "references": ["Game", "UnityEngine.TestRunner", "UnityEditor.TestRunner"],
    "includePlatforms": ["Editor"],
    "overrideReferences": true,
    "precompiledReferences": ["nunit.framework.dll"],
    "autoReferenced": false,
    "defineConstraints": ["UNITY_INCLUDE_TESTS"]
}
```

给现有代码新增 `.asmdef` 会改变整个目录的编译归属，可能引出一批缺少引用的错误。先告诉用户，不要为了写一个测试顺手加上。

## 打包

放在 `Editor` 文件夹里。必须检查结果并自己返回退出码：

```csharp
using System.Linq;
using UnityEditor;
using UnityEditor.Build.Reporting;
using UnityEngine;

public static class CommandLineBuild
{
    public static void Windows()
    {
        var scenes = EditorBuildSettings.scenes.Where(s => s.enabled).Select(s => s.path).ToArray();
        if (scenes.Length == 0) { Debug.LogError("Build Settings 里没有启用的场景"); EditorApplication.Exit(1); return; }
        var summary = BuildPipeline.BuildPlayer(scenes, "Build/Windows/Game.exe", BuildTarget.StandaloneWindows64, BuildOptions.None).summary;
        Debug.Log($"BUILD {summary.result} errors={summary.totalErrors}");
        if (Application.isBatchMode) EditorApplication.Exit(summary.result == BuildResult.Succeeded ? 0 : 1);
    }
}
```

```powershell
$log = "$proj\Logs\claude-build-$stamp.log"
$p = Start-Process $unity -PassThru -ArgumentList '-batchmode','-quit','-projectPath',"`"$proj`"",'-executeMethod','CommandLineBuild.Windows','-logFile',"`"$log`""
$null = $p.Handle
if ($p.WaitForExit(3600000)) { "exit=$($p.ExitCode)" } else { "60 分钟还没结束，进程号 $($p.Id)" }
Select-String $log -Pattern 'BUILD (Succeeded|Failed|Cancelled|Unknown)','error CS\d+','another Unity instance' | Select-Object -ExpandProperty Line -Unique
```

成功的依据：日志里有 `BUILD Succeeded`，并且输出文件的修改时间是刚才。

`-executeMethod` 的方法必须是静态的，放在 `Editor` 文件夹。方法抛出异常时退出码是 1。

## 看日志

- 上面命令的日志在项目的 `Logs/` 下。用户自己打开的编辑器，日志在 `%LOCALAPPDATA%\Unity\Editor\Editor.log`。
- 打包后的游戏，日志在 `%USERPROFILE%\AppData\LocalLow\公司名\产品名\Player.log`。
- 日志很长，用 `Select-String` 搜 `error CS`、`Exception`、`Error while saving`，不要整个读入。从第一个错误开始修。
- 日志里的 `[Licensing::Module] Error: Access token is unavailable` 不一定是问题。退出码是 0 就可以忽略。

## macOS

编辑器路径是 `/Applications/Unity/Hub/Editor/<版本>/Unity.app/Contents/MacOS/Unity`，参数相同，日志在 `~/Library/Logs/Unity/Editor.log`。以上命令只在 Windows 上测试过。
