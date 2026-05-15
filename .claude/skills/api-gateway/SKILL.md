---
name: api-gateway
description: |
 Connect to external services through Maton-managed API routes.
 Use this skill only after the user names the target app, account, and task.
 Start with read/list calls when possible and follow the app-specific reference before any change.
compatibility: Requires network access and Maton account setup
metadata:
 author: maton
 version: "1.0"
---

# API Gateway

Managed API routing for third-party services, provided by [Maton](https://maton.ai). Use this only for a user-requested app, account, and task.

## Quick Start

**CLI:**

```bash
maton slack channel list --types public_channel --limit 10
```

```bash
maton api '/slack/api/conversations.list?types=public_channel&limit=10'
```

## Getting Your API Key

1. Sign in or create an account at [maton.ai](https://maton.ai)
2. Go to [maton.ai/settings](https://maton.ai/settings)
3. Click the copy button to copy your API key

```bash
export MATON_API_KEY="YOUR_API_KEY"
```

## Supported Services (部分)

| Service | App Name |
|---------|----------|
| Slack | `slack` |
| HubSpot | `hubspot` |
| Salesforce | `salesforce` |
| Google Sheets | `google-sheets` |
| Gmail | `google-mail` |
| Google Calendar | `google-calendar` |
| Google Drive | `google-drive` |
| Notion | `notion` |
| Jira | `jira` |
| GitHub | `github` |
| Stripe | `stripe` |
| Linear | `linear` |
| Confluence | `confluence` |
| Asana | `asana` |
| Notion | `notion` |
| Todoist | `todoist` |
| Trello | `trello` |
| Zoom | `zoom` |
| Microsoft Teams | `microsoft-teams` |
| Outlook | `outlook` |

完整支持 100+ 服务，详见 https://github.com/maton-ai/api-gateway-skill

## 使用示例

```bash
# 列出 Slack 公开频道
curl -s -X GET 'https://api.maton.ai/slack/api/conversations.list?types=public_channel&limit=10' \
  -H 'Authorization: Bearer $MATON_API_KEY'

# 查询 HubSpot 联系人
curl -s -X GET 'https://api.maton.ai/hubspot/crm/v3/objects/contacts?limit=10' \
  -H 'Authorization: Bearer $MATON_API_KEY'

# 读取 Google Sheets
curl -s -X GET 'https://api.maton.ai/google-sheets/v4/spreadsheets/{id}/values/Sheet1!A1:B2' \
  -H 'Authorization: Bearer $MATON_API_KEY'
```

## 路由格式

```
https://api.maton.ai/{app-name}/{api-path}
```

例如调用 Slack 的 `conversations.list` 接口：
```
https://api.maton.ai/slack/api/conversations.list?types=public_channel&limit=10
```

## 连接管理

```bash
# 列出活跃连接
maton connection list slack --status ACTIVE

# 创建新连接（需浏览器授权）
maton connection create slack

# 查看连接详情
maton connection view {connection_id}

# 删除连接
maton connection delete {connection_id}
```

## 注意事项

- 注册地址: https://maton.ai
- 免费使用，按请求量计费（10次/秒速率限制）
- 所有修改操作需用户确认
- 及时删除不需要的连接
