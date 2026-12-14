# NVIDIA GPU 服务器部署

> 状态：待填写。复制后按实际 GPU、内核和安装包来源填写。

| 项目 | 当前值 | 目标值 |
| --- | --- | --- |
| Ubuntu 版本、内核和架构 | 待填写 | 待填写 |
| GPU 型号、数量、PCI ID | 待填写 | 待填写 |
| NVSwitch 和互连拓扑 | 待填写 | 待填写 |
| NVIDIA 驱动版本、分支和安装来源 | 待填写 | 待填写 |
| CUDA Toolkit 版本、安装来源和路径 | 待填写 | 待填写 |
| Fabric Manager 及平台所需配套包 | 待填写 | 待填写 |
| Docker 与 NVIDIA Container Toolkit | 待填写 | 待填写 |

## 部署前

```bash
cat /etc/os-release
uname -r
lspci -nn | grep -i nvidia
lsmod | grep -E 'nouveau|nvidia'
```

- 现有驱动来源和 GPU 任务：待填写。已有驱动的节点，记录 `nvidia-smi` 输出及正在使用 GPU 的任务。
- 软件包来源、离线包名、校验值、内网候选包版本：待填写。
- 内核头文件、编译工具、Secure Boot 状态、BMC/KVM 登录和维护窗口：待填写。

## 安装步骤

1. 安装目标内核所需的头文件和编译依赖，按驱动包要求记录内核模块相关的准备。
2. 记录本机采用的 Toolkit 和驱动安装顺序、各自的来源与完整命令。若沿用「CUDA `.run` 安装 Toolkit，APT 安装驱动」的流程，确认 `.run` 安装界面只选 Toolkit。驱动迁移单列旧驱动来源、卸载步骤和回滚包。
3. NVSwitch 节点按目标平台核对 Fabric Manager 和配套软件包的版本要求。记录软件包、服务状态及实际拓扑。
4. 需要容器使用 GPU 时，接续 [Docker Engine 部署](../docker/docker-engine-deployment.md) 并补录容器运行时验收。

## 验收

| 检查 | 证据 | 结果 |
| --- | --- | --- |
| 设备和驱动 | `nvidia-smi -L` 的卡数与 `nvidia-smi` 的驱动版本 | 待验证 |
| 实装 Toolkit | `nvcc --version` 或安装路径下的 `nvcc` | 待验证 |
| Fabric Manager 与互连 | 适用平台记录服务状态和 `nvidia-smi topo -m` | 待验证 |
| 实际 CUDA 计算 | 批准的样例或业务任务输出 | 待验证 |
| 容器 GPU | 业务镜像内的 GPU 检查或实际任务结果 | 待验证 |
| 重启持久性 | 维护窗口内重启后复查设备、驱动和相关服务 | 待验证 |

驱动显示的 CUDA 支持版本和实装 Toolkit 版本分别记录。设备识别和互连检查通过，不代表实际 CUDA 计算或重启复查通过。

## 回滚

记录触发条件、旧内核或驱动版本、旧包与配置备份的位置、带外恢复步骤和恢复后的验收结果。批量部署前先完成单台样机验证。
