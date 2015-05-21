# 环境配置

## window
* 右键菜单中增加一个缓冲区很大的命令提示窗口  

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Classes\Folder\shell\cmdline\command]
@="cmd.exe /k \"mode con:cols=120 lines=5000 && pushd %1\""
```