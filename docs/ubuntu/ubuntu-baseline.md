# Ubuntu 服务器初始化

> 状态：待填写。适用于新装或重装后的 Ubuntu 服务器。升级现有系统时，另建 [变更记录](../changes/_template.md)。

| 项目 | 记录 |
| --- | --- |
| 系统版本、架构、运行内核 | 待填写 |
| 节点别名、用途、镜像来源 | 待填写 |
| SSH 登录路径、BMC/KVM 入口 | 待填写 |
| APT 镜像、发行版代号、组件和签名来源 | 待填写 |
| 维护窗口、执行人、验证日期 | 待填写 |

## 采集现状

在目标机核对实际系统版本和生效的软件包来源。

```bash
cat /etc/os-release
uname -r
dpkg --print-architecture
ls -la /etc/apt/sources.list.d/
apt-cache policy
ip -br addr
ip route
systemctl --failed
```

## 操作记录

1. 检查 `/etc/apt/sources.list` 和 `/etc/apt/sources.list.d/` 中现有的 `.list`、`.sources` 文件。备份要改的文件并记录备份位置。镜像地址、发行版代号和签名设置按目标系统填写。
2. 写入选定的镜像配置。执行 `sudo apt-get update` 后检查报错和网络访问，使用 `apt-cache policy <package>` 核实所需软件包的候选版本和来源。
3. 记录节点所需的基础软件包与服务。若继续安装 GPU 驱动，转到 [GPU 部署模板](../gpu/nvidia-cuda-deployment.md) 核对编译依赖和运行内核对应的头文件。
4. 如需修改静态地址或 DNS，使用 [静态网络配置模板](../network/netplan-static-network.md)，记录网络配置由谁生成。

## 验收与回滚

| 检查 | 通过条件 | 结果与证据 |
| --- | --- | --- |
| APT 更新 | 索引更新成功，候选包来自预期镜像 | 待验证 |
| 管理入口 | 从实际堡垒机开启新 SSH 会话 | 待验证 |
| 基础服务 | 所需服务正常，记录失败单元及处置 | 待验证 |
| 重启复查 | 如本次包含重启，重新核对网络、APT 和服务 | 待验证 |

APT 更新无法恢复时，记录需要还原的配置文件、恢复命令和再次执行 `apt-get update` 的结果。网络变更按对应网络记录回滚。
