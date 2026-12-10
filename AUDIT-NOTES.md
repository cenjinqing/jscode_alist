# 备份备注（alist）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 视频介绍请看同仓库的 `VIDEO-NOTES.md`。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/AlistGo/alist |
| 备份仓库 | https://github.com/cenjinqing/jscode_alist |
| 关系 | fork，默认分支 main |
| 许可证 | AGPL-3.0 |
| 星标 | 50,542（2026-12-10 查询） |
| 体积 | 6.7 MB |
| 语言 | Go |

## 视频中的位置

第 04 项 · Alist（封面标注 5.0 万星）

## 用途

一个支持多存储的文件列表 / WebDAV 程序：把阿里云盘、百度网盘、OneDrive、Google Drive、S3 等几十种存储挂到同一处，用一个网页界面统一浏览、下载、挂载。

## 审计结论

Go 项目，根目录无 `package.json`，因此**无 npm 安装钩子**；无 `install.sh`；20 个工作流均为构建、发版、语言文件同步、issue 自动处理。未发现可疑外发或混淆代码。

## 风险与注意事项

许可证为 **AGPL-3.0**（网络服务使用也触发开源义务）。仓库体积小、结构清晰，审计覆盖度较高；但仍为静态审查，未运行验证。挂载第三方网盘需自行配置各家的 Cookie/Token，注意这些凭据的保管。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/AlistGo/alist.git
git fetch upstream && git merge upstream/main
```
