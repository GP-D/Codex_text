# Ansible Playbook 批量执行

> 状态：待填写。执行位置为实际使用的堡垒机或控制节点。

| 项目 | 记录 |
| --- | --- |
| Inventory 路径和目标组 | 待填写 |
| 样机别名、总目标数和批次划分 | 待填写 |
| Playbook 路径、版本和依赖顺序 | 待填写 |
| 登录用户、提权方式、连接入口 | 待填写 |
| 失败停止条件、恢复方式和负责人 | 待填写 |

## 检查目标并试跑

以下变量赋值为示例。替换路径和样机别名，先核对限制条件匹配的主机。

```bash
inventory=./inventory.ini
playbook=./site.yml
pilot_host=ubuntu-pilot

ansible-inventory -i "$inventory" --graph
ansible-playbook -i "$inventory" "$playbook" --syntax-check
ansible-playbook -i "$inventory" "$playbook" --limit "$pilot_host" --list-hosts
```

- 如使用 SSH 密钥，从实际执行账户发起单机登录验证，再进行 Ansible 连接检查。
- 使用 `--check` 前查看相关任务是否支持检查模式，以及是否有显式绕过检查模式的任务。记录试跑输出。
- 多个 Playbook 按实际依赖列出执行顺序。复用已有流程时，对照成功记录核对哪些步骤必须先执行、哪些步骤必须最后执行。

## 执行与重跑

1. 使用同一 inventory 和 playbook，只对样机执行。记录 `PLAY RECAP` 和业务验收结果。
2. 每批执行前核对 `--list-hosts`，执行后记录 `changed`、`failed`、`unreachable` 及业务验证。遇到记录中约定的停止条件，暂停下一批。
3. 重跑前查明失败节点执行到哪个阶段，核对相关任务的幂等性、前置依赖和回滚状态。使用明确的主机列表限制重跑范围，完成后记录二次验证。

| 批次与范围 | 结果摘要 | 验收证据 | 待恢复节点 |
| --- | --- | --- | --- |
| 样机 | 待填写 | 待验证 | 待填写 |
| 第一批 | 待填写 | 待验证 | 待填写 |
