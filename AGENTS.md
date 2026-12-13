# 项目约定

- `origin` 指向公开的 GitHub fork，`upstream` 指向 `xubiaolin/docker-zerotier-planet`。在 `master` 合并上游更新。
- 管理菜单复用 ztncui 的登录会话，下载文件固定为 `/app/dist/planet`。独立文件服务沿用部署目录内的密钥。管理页面、升级日志和仓库中不得包含实际下载密钥。
- `patch/ztncui/Dockerfile` 固定基础镜像版本和摘要。升级前用隔离的数据副本核对节点身份、网络成员、登录和两种下载方式。
- 部署数据和备份放在镜像构建目录以外，禁止提交。
