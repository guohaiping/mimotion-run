# mimotion
![刷步数](https://github.com/guohaiping/mimotion-run/actions/workflows/run.yml/badge.svg)
[![GitHub forks](https://img.shields.io/github/forks/guohaiping/mimotion-run?style=flat-square)](https://github.com/guohaiping/mimotion-run/network)
[![GitHub stars](https://img.shields.io/github/stars/guohaiping/mimotion-run?style=flat-square)](https://github.com/guohaiping/mimotion-run/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/guohaiping/mimotion-run?style=flat-square)](https://github.com/guohaiping/mimotion-run/issues)

# 小米运动自动刷步数

> 基于 GitHub Actions 的小米运动（Zepp Life）自动刷步数工具，支持同步至微信运动、支付宝，内置网络重试、随机定时、持续失败与漏跑告警（GitHub Issue + Bark）。

## GitHub Actions 部署指南

### 一、Fork 此仓库

### 二、设置 Secrets 与 Variables

在仓库 `Settings -> Secrets and variables -> Actions` 中配置：

#### 1. `CONFIG`（必填 Secret）

使用如下 JSON 模板配置多账户（支持邮箱、手机号）及可选推送通道：

```json
{
  "TG_BOT_TOKEN": "Telegram 机器人 Token，不需要请留空",
  "TG_USER_ID": "Telegram User ID，不需要请留空（需与 TG_BOT_TOKEN 同时配置）",
  "SKEY": "酷推 skey，不需要请留空",
  "SCKEY": "Server酱 SendKey（优先新版 Turbo 接口 sctapi.ftqq.com），不需要请留空",
  "POSITION": false,
  "CORPID": "企业微信企业 ID，不需要请留空",
  "CORPSECRET": "企业微信自建应用 secret，不需要请留空",
  "AGENTID": "企业微信自建应用 AgentId（整数或数字字符串），不需要请留空",
  "TOUSER": "接收消息的成员 ID（多个用 | 分隔，全部填 @all），不需要请留空",
  "TOPARTY": "接收消息的部门 ID，不需要请留空",
  "TOTAG": "接收消息的标签 ID，不需要请留空",
  "MIMOTION": [
    {
      "max_step": "20000",
      "min_step": "10000",
      "password": "your_password",
      "user": "18888xxxxxx"
    },
    {
      "max_step": "多账号最大步数",
      "min_step": "多账号最小步数",
      "password": "多账号密码",
      "user": "多账号手机号或邮箱"
    }
  ]
}
```

**最小可用 `CONFIG` 示例**：
```json
{
  "TG_BOT_TOKEN": "",
  "TG_USER_ID": "",
  "SKEY": "",
  "SCKEY": "",
  "POSITION": false,
  "CORPID": "",
  "CORPSECRET": "",
  "AGENTID": "",
  "TOUSER": "",
  "TOPARTY": "",
  "TOTAG": "",
  "MIMOTION": [
    {
      "max_step": "20000",
      "min_step": "10000",
      "password": "your_password",
      "user": "18888xxxxxx"
    }
  ]
}
```

#### 2. 其他 Secrets / Variables

| 名称 | 类型 | 是否必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `PAT` | Secret | 必填 | GitHub Personal Access Token（需勾选 `repo` 和 `workflow` 权限），用于 `.github/workflows/cron.yml` 每日随机更新定时分钟数并保持仓库活跃。 |
| `BARK_URL` | Secret | 可选 | Bark 推送地址或 Device Key（如 `https://api.day.app/your_key`），用于 `.github/workflows/alert.yml` 在持续失败或漏跑时推送告警；可在 Actions 中手动触发 `刷步数失败告警` 并选择 `mode=test-bark` 进行测试。 |
| `ENABLE_SYNC_GITEE` | Variable | 可选 | 设为 `true` 时启用 `.github/workflows/sync2gitee.yml` 自动同步至 Gitee（同时需配置 `GITEE_PRIVATE_KEY`、`GITEE_TOKEN`、`GITEE_USER` 三个 Secret）；未设置时默认跳过，不消耗 Runner。 |

### 三、自定义启动时间与告警说明

- **定时时段**：编辑 `.github/workflows/run.yml` 中的 `schedule -> cron`（注意为 **UTC 时间**，即 `北京时间 - 8`）。分钟数由 `.github/workflows/cron.yml` 在每日首次刷步数成功后自动随机更新一次（范围 `10~55`）。
- **步数递增**：[main.py](main.py) 按北京时间分钟进度单调递增计算步数，**20:00 即达当日 100% 目标**，单日安全上限钳位在 `98800` 步以内；同一账号当天内多次运行不会倒退，且每天、每个账号在 `[min_step, max_step]` 内目标随机不同。
- **失败告警、自愈补跑与 PAT 巡检**：`.github/workflows/alert.yml` 在当日无成功记录且达到持续失败阈值（连续失败 ≥ 3 次、连续失败 ≥ 2 次且跨度 ≥ 4 小时、北京时间 ≥ 17:00 且距上次成功 ≥ 18 小时、或超 28 小时未成功）时发送 Issue + Bark 告警；每晚北京时间 **20:20 与 21:50** 双时点自动巡检（也可在 Actions 页面手动以 `mode=check` 触发）——若 **20:00 后尚无满额成功记录**且今日最近一次运行未处于故障态，则**自动触发一次刷步数满额补跑**，同时监控 `PAT` 有效性及仓库活跃度（`PAT` 失效、连续失败或超 7 天无提交即告警，防止 60 天不活跃停用定时任务）。告警具备同日去重与 20 小时冷却，恢复后自动关闭对应 Issue。

## 注意事项

1. 定时配置（`cron`）均为 **UTC 时间**，`北京时间 = UTC + 8`。
2. 多账号配置中每个元素的 `user`、`password`、`min_step`、`max_step` 请准确对应。
3. Server 酱注册地址：[点我](https://sct.ftqq.com/)；Telegram 推送获取方式见 [TG_PUSH.md](TG_PUSH.md)。
4. 如果支付宝没有更新步数，请到 Zepp Life（原小米运动）-> 设置 -> 账号 -> 注销账号 -> 清空数据，然后重新登录并重新绑定第三方。
5. 小米运动 App 内可能不会实时展示模拟步数，主要同步给已绑定的微信运动、支付宝等第三方平台。
6. 请注意，账号不是【小米账号】，而是【小米运动 / Zepp Life】的账号。

