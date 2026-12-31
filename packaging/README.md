# 安装包构建与发布

1. 修改根目录 `VERSION`。
2. 运行 `.\packaging\build.ps1` 构建，产物与 SHA256 校验文件输出到 `dist/`。
3. 创建 `v<version>` GitHub Release，上传 `dist/dsh-web-tray-<version>-setup.exe` 与 `dist/dsh-web-tray-<version>-setup.exe.sha256`。
