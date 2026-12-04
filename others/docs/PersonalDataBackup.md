# 个人词库加密备份与换机清单

整理日期：2026-12-04。下列路径均相对于 Rime 用户目录；本机为 `D:\CloudStation\Rime`。
本文只记录文件名和操作方法，不包含个人词条或加密密码。

## 需要加密备份的个人数据

| 文件或目录 | 用途 | 处理方式 |
| --- | --- | --- |
| `custom_phrase.txt` | 手动维护的个人短语、缩写及固定候选 | 必须备份；只上传加密包 |
| `rime_ice.userdb/` | 雾凇拼音学习的词条和词频 | 必须备份整个目录 |
| `luna_pinyin.userdb/` | 旧方案留下的学习词库 | 保留整个目录 |
| `melt_eng.userdb/` | 英文方案的用户词库 | 保留整个目录，可能内容很少 |
| `liangfen.userdb/` | 两分方案的用户词库 | 保留整个目录，可能内容很少 |

以后新增的 `*.userdb/` 目录也应一起备份。不要只挑选目录里的 `.ldb` 文件；运行中的数据库也不要直接复制或打包。

下列项目目前不在新目录中，今后生成或创建后可以一并加密备份：

- `custom_phrase_double.txt`：双拼个人短语。
- `sync/`：Rime 自带同步生成的备份，其中可能包含 `*.userdb.txt` 和个人短语的明文副本。
- 其他自行添加、未公开的个人词典：按照实际文件名补充进清单。

Rime 将自定义词组、学习词库和运行状态保存在用户目录中，详细分类见 [Rime 用户数据说明](https://github.com/rime/home/wiki/UserData)。

## 已经由 Git 明文同步的配置

这些文件已经提交到仓库，换机 `git clone` 后就能取得，无须重复放进个人词库加密包：

```text
default.custom.yaml
rime_ice.custom.yaml
squirrel.custom.yaml
weasel.custom.yaml
opencc/emoji.private.json
opencc/others.private.json
opencc/others.private.txt
```

这里的 `.private` 只是文件名的一部分，这几个符号文件目前已经公开。

`installation.yaml` 是机器安装信息，换机时保留新电脑自己的文件和独立安装标识，不用旧电脑的文件覆盖。
`user.yaml` 是当前方案、开关等运行状态，属于可选的本机备份内容，不是个人词库，下面的换机加密包不包含它。
`build/` 是可重新部署生成的缓存，不需要打包；`.git/` 也不需要打包。

## 在本机创建加密包

先退出小狼毫，确认输入法进程已结束，再在独立的 PowerShell 终端运行以下命令。打包结束后重新启动小狼毫。
本机已安装 `7z`；其他电脑执行打包或解包命令前也需要安装 7-Zip。

使用 7z 格式、设置密码，并加密文件名；7z 支持 AES-256 加密，见 [7-Zip 官方说明](https://7-zip.org/7z.html)。

```powershell
Set-Location 'D:\CloudStation\Rime'

$personalItems = @(
    'custom_phrase.txt'
    'rime_ice.userdb'
    'luna_pinyin.userdb'
    'melt_eng.userdb'
    'liangfen.userdb'
)
foreach ($item in $personalItems) {
    if (!(Test-Path -LiteralPath $item)) { throw "缺少备份项目：$item" }
}
# 今后新增的学习词库和可选文件也一起纳入。
$personalItems += @(Get-ChildItem -Directory -Filter '*.userdb' | Select-Object -ExpandProperty Name)
foreach ($item in @('custom_phrase_double.txt', 'sync')) {
    if (Test-Path -LiteralPath $item) { $personalItems += $item }
}
$personalItems = @($personalItems | Sort-Object -Unique)

New-Item -ItemType Directory -Path 'encrypted-backups' -Force | Out-Null
$stamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$archive = "encrypted-backups/rime-data-$stamp.7z"
if (Test-Path -LiteralPath $archive) { throw '压缩包已存在，请重新生成文件名' }

7z a -t7z -mhe=on -p $archive @personalItems
if ($LASTEXITCODE -ne 0) { throw '打包未成功，请勿上传' }
7z t $archive
if ($LASTEXITCODE -ne 0) { throw '压缩包校验未通过，请勿上传' }
```

`-p` 后不填写密码，按终端提示交互输入；密码放在独立的密码管理器中，不写进脚本、本文或 Git 提交信息。
每次使用新的压缩包文件名。退出输入法和测试压缩包后，仍应自行确认打包过程没有漏项或警告。

## 将加密包同步到 Git

当前仓库是公开仓库，只提交清单和已经加密、校验通过的 `.7z` 文件。
在上一步同一个 PowerShell 会话中执行：

```powershell
git add -- 'others/docs/PersonalDataBackup.md' $archive
git diff --cached --name-only
# 确认暂存区只有准备公开的清单和加密包后，再提交。
git commit -m 'chore: 更新个人词库加密备份'
git push origin main
```

不要使用 `git add .` 或 `git add -A` 上传个人数据。本仓库的 `custom_phrase.txt` 已受 Git 跟踪，个人修改目前仅在本地；即使补写 `.gitignore`，也不会自动停止跟踪它。上传前应始终检查整个暂存区，确保没有明文个人短语、词库或密码。

## 在其他电脑恢复

1. 先克隆或拉取仓库，安装 Rime，并确认新电脑实际使用的用户目录。
2. 将加密包解压到仓库外的临时目录，输入密码；确认目录结构与清单一致。
3. 退出目标电脑上的输入法。先将目标目录中已有的个人短语和整个同名 `*.userdb/` 目录另存备份，不要把两份数据库目录里的内部文件混在一起。
4. 如果是首次迁移、目标电脑尚无需要保留的学习数据，将解密后的个人短语及完整词库目录复制到目标用户目录；保留目标电脑自己的 `installation.yaml`。
5. 启动输入法并重新部署，检查个人短语和学习词库是否可用。原电脑的明文数据与恢复前的备份继续保留。

如果两台电脑都已经积累了学习数据，需要合并时使用 Rime 自带的同步功能。可在源电脑执行「同步用户资料」后，将生成的 `sync/` 目录加密传输，在目标电脑放入对应同步目录，再执行同步；不要直接覆盖目标电脑的学习词库。同步快照及合并机制见 [Rime 使用说明](https://github.com/rime/home/wiki/UserGuide)。个人短语的修改仍需自行对比、合并；Git 无法自动合并加密包内部的文件。

本文的数据库目录备份主要用于同类环境的完整恢复；跨操作系统或数据库后端迁移时，优先通过 Rime 的同步快照或词库管理导出、导入。不同电脑宜分别保存带时间戳的加密备份，避免相互覆盖尚未合并的数据。
