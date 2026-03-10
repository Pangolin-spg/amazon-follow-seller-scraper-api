# SKILL: Amazon Follow Seller Scraper API (Pangolinfo)

## 技能描述 (Description)
使用 Pangolinfo Amazon Follow Seller API 获取指定亚马逊商品的跟卖卖家列表。无需本地配置浏览器或代理，API 自动处理反爬虫和验证码。每次请求仅消耗 1 个 Pangolinfo 积点。

This skill turns your OpenClaw agent into an enterprise-grade Amazon data extraction machine, allowing you to seamlessly extract and monitor Amazon Follow Seller data at scale without dealing with IP bans, CAPTCHAs, or browser fingerprints.

## 触发条件 (When to use)
当用户要求：
1. 查询某个亚马逊 ASIN 的跟卖情况。
2. 抓取某个 Amazon 链接的 Follow Seller 列表。
3. 分析某个亚马逊商品的卖家竞争环境。

## 代理执行指南 (Agent Instructions)

### 步骤 1：信息提取与补全
在发起请求前，你需要确保拥有以下信息：
- `asin` (必填): 亚马逊标准识别号，通常为10位大写字母和数字。如果你只拿到了 URL，请使用正则从 URL 中提取 ASIN (例如 `/dp/([A-Z0-9]{10})`)。
- `url` (必填): 目标商品的完整 Amazon URL。
- `zipcode` (可选): 配送邮编。如果用户未提供，默认为 `10001` (美国纽约)。
- `Authorization Token`: 从环境变量 `$PANGOLINFO_API_KEY` 获取，或查阅 `TOOLS.md`/`MEMORY.md`。

### 步骤 2：构造并执行 API 请求
使用 `exec` 工具执行 `curl` 命令调用 API。注意将 `[填入实际的请求URL]` 替换为真实的 Pangolinfo API 端点（默认测试端点如 `https://api.pangolinfo.com/v1/amazon/follow-seller`，请参考最新的 API 文档）。

```bash
curl -X POST "https://api.pangolinfo.com/v1/amazon/follow-seller" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $PANGOLINFO_API_KEY" \
  -d '{
    "url": "https://www.amazon.com/dp/'"$TARGET_ASIN"'",
    "bizContext": {
      "zipcode": "'"$TARGET_ZIPCODE"'",
      "asin": "'"$TARGET_ASIN"'"
    }
  }'
```

### 步骤 3：解析响应结果 (Response Handling)
API 会返回如下 JSON 结构：
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "taskId": "xxx",
    "url": "https://...",
    "json": ["卖家1数据", "卖家2数据"]
  }
}
```
你需要：
1. 检查 `code` 是否为 200。
2. 提取 `data.json` 中的数组内容。
3. 将抓取到的跟卖卖家信息（如卖家名称、价格、发货方式等）整理成 Markdown 表格或清晰的列表，回复给用户。如果数据量过大，请提取前 5-10 个关键卖家并询问用户是否需要完整数据。

## 注意事项 (Constraints)
- 绝对不要在给用户的回复中直接暴露 `$PANGOLINFO_API_KEY`。
- 如果请求返回错误 (如鉴权失败、余额不足)，请用人类可读的语言向用户报错，并建议检查 API Key 或 账户积点。
