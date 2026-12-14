# Codex_text 运维文档

记录企业 Linux 服务器的部署、变更和故障排查。覆盖 Ubuntu、NVIDIA GPU、Docker、网络和 Ansible，供单台服务器操作和通过堡垒机开展的批量运维复用。

## 从这里开始

| 手头的任务 | 文档 |
| --- | --- |
| 新装 Ubuntu、核对内网 APT 源、确认基础环境 | [Ubuntu 服务器初始化](docs/ubuntu/ubuntu-baseline.md) |
| 部署 NVIDIA 驱动、CUDA Toolkit 和 Fabric Manager | [NVIDIA GPU 服务器部署](docs/gpu/nvidia-cuda-deployment.md) |
| 安装 Docker 和 Compose、规划容器网段、验证 GPU 容器 | [Docker Engine 部署](docs/docker/docker-engine-deployment.md) |
| 固定 Netplan 配置、核对 DNS、排查重启后配置还原 | [Ubuntu 静态网络配置](docs/network/netplan-static-network.md) |
| 核对 Ansible 目标、试跑单机、分批执行 | [Ansible Playbook 批量执行](docs/ansible/playbook-rollout.md) |
| 记录一次具体的升级、重启或配置修改 | [变更记录模板](docs/changes/_template.md) |
| 记录一次告警、排障和恢复过程 | [故障记录模板](docs/incidents/_template.md) |

## 使用方式

1. 先核对文档的系统版本、硬件和软件来源，再用目标环境的参数补齐执行步骤。
2. 同一操作有成熟流程时，在变更或故障记录里链接原文，补充这次的环境差异、实际输出和验证结果。
3. 正式流程写入各技术目录。单次变更和故障记录复制对应的 `_template.md`，文件名用 `YYYY-MM-DD-short-topic.md`。标题和内容可以使用中文。

初始文档均为待填写的模板。验收表统一使用「待验证」「通过」「失败」「不适用」。只有完成实际检查并附上结果，才标记为「通过」。

提交前将生产 IP、主机名、用户名、内部仓库地址、工单链接等替换为脱敏标识。密钥、口令和令牌留在现有的凭据管理系统，生产截图、原始日志和实际运维记录保留在授权的内部位置，不提交到公开仓库。

## 目录

- `docs/ubuntu/` 保存系统初始化与基础配置。
- `docs/gpu/` 保存驱动、CUDA、GPU 互连和验收流程。
- `docs/docker/` 保存容器运行时、镜像和网络配置流程。
- `docs/network/` 保存网卡、路由、DNS 和连接恢复流程。
- `docs/ansible/` 保存批量执行、分批验证和重跑方法。
- `docs/changes/` 保存单次变更的执行与回滚记录。
- `docs/incidents/` 保存故障时间线、证据和恢复结果。
