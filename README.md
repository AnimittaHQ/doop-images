# doop-images

本仓库使用 [doop](https://github.com/doop-design/doop) 稳定版的原始 Dockerfile 构建主服务镜像。Docker 会根据主机架构自动选择 `linux/amd64` 或 `linux/arm64`。

```sh
docker pull ghcr.io/animittahq/doop:latest
```

部署时可以把上游 `docker-compose.yml` 中 `services.doop.build` 替换为 `image: ghcr.io/animittahq/doop:vX.Y.Z`，并将版本号换成已发布的稳定版。数据库沿用上游 Compose 的配置。

CI 每天 04:23 UTC 检查一次正式发布的 `vX.Y.Z` 版本。如果最高版本已标记为 `latest`，则跳过构建。修改默认分支上的工作流，或在 Actions 页面手动运行 **Publish doop**，可以重建当前稳定版。

`animittahq-aws-arm64` 和 `animittahq-aws-x64` 分别从同一个上游提交原生构建镜像并按摘要推送。`animittahq-aws-any` 负责解析版本和合并摘要，为同一份多架构清单发布版本标签及 `latest`。
