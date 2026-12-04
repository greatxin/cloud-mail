# greatxin.com 部署

- 网页入口： https://mail.greatxin.com
- 邮件域名： `greatxin.com`
- 管理员邮箱： `admin@greatxin.com`
- Cloudflare Worker： `cloud-mail`
- 附件存储： `cloud-mail-attachments`（R2）
- `greatxin.com` 的 Catch-all 路由指向 `cloud-mail`。
- `greatxin.ccwu.cc` 继续使用 `cloudflare-temp-email`，不迁移原邮箱数据。

部署使用上游的 `deploy-cloudflare.yml`，通过仓库 Actions Secrets 配置账号、域名、管理员初始密码和 JWT 密钥。密码和令牌不写入源码。`EMAIL` 启用 Cloudflare Email Sending。

`sync-upstream.yml` 每天北京时间 04:17（UTC 20:17）合并 `maillab/cloud-mail:main`，也可手动运行。使用仅授权本仓库的可写 Deploy key，私钥保存在 `UPSTREAM_SYNC_SSH_KEY`。SSH 推送可触发上游部署工作流；后端或前端有变更时自动部署。配置和本文档保留在 fork，发生冲突或上游改写历史时停止并报告失败，不强制覆盖。

首次更新前的版本保存在 `backup/main-before-deploy-20261205`。如需轮换凭据，同时更新对应的 Cloudflare API token / GitHub Deploy key 和 Actions Secret。

GitHub 可能在公开仓库长期无活动时停用定时工作流；如被停用，在 Actions 中重新启用。
