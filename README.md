# Citadel for TerraMaster TOS

Citadel  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

Citadel 是一个集成 Web、邮件和群组协作服务的自托管协作套件。

- 上游项目：https://www.citadel.org/
- Docker 镜像：citadeldotorg/citadel:v17947067
- 项目仓库：https://github.com/waskevin/tnas-app-citadel

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 v17947067，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker 运行示例

```bash
docker compose up -d
```

TOS 将容器 Web 端口 80 映射为 10194、HTTPS 443 映射为 10195，并保留 SMTP 25、IMAP 143 和 Citadel 原生协议 504 的独立端口。`/citadel-data` 使用 `citadel_data` 持久化卷，保存邮件、账户和系统配置。

## 配置与数据

- 官方数据目录：`/citadel-data`。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 Citadel 上游项目许可证为准。

## 相关链接

- 上游：https://www.citadel.org/
- 镜像：https://hub.docker.com/r/citadeldotorg/citadel


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
