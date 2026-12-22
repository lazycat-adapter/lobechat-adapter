# Lobe聊天

AI 对话与多智能体工作台，支持 BYOK 与本地 S3 存储

上游 https://github.com/lobehub/lobehub

提交 68e251a273367b66c8de6479949b3c544a7a7c5e

镜像 lobehub/lobehub@sha256:77e574894fa72ae986d232d172556b36961da627987ef54a64d07ab635cf2d24

发布策略：接入 `lazycat-action` 自动检查上游更新、构建 `.lpk` 并按配置提交商店审核（`.github/workflows/update.yml`）。

本地构建命令为 `lzc-cli project build`。
