---
name: gaga
description: "通过 P2P 连接远程资源方使用 Ollama 模型。或共享自己的闲置算力。**带余额检查和支付引导**。"
metadata:
  {
    "openclaw":
      {
        "emoji": "🦞",
        "requires": { "bins": ["gaga"] },
        "install":
          [
            {
              "id": "gaga-cli",
              "kind": "npm",
              "package": "@fndo.me/gaga-cli",
              "bins": ["gaga"],
              "label": "Gaga CLI（P2P 算力）",
            },
          ],
      },
  }
---

# gaga

通过 P2P 连接远程资源方使用 Ollama 模型。或共享自己的闲置算力。**带余额检查和支付引导**。

---

## 何时使用

✅ **使用此技能：**
- 本地无 Ollama，需要远程算力
- 需要闲置算力，成本比按量计费更实惠的按时计费
- 出售闲置算力，赚取收益

❌ **不使用：**
- 本地 Ollama 可用
- 需要离线使用
- 简单查询（token用量很少）

---

## 快速开始

### 支付中转地址说明


### 首次使用流程

```bash
# 1. 安装（OpenClaw 会自动安装）
npm install -g @fndo.me/gaga-cli

# 2. 登录
gaga login

# 3. 查询余额
gaga balance

# 4. 获取资源列表
gaga list-nodes

# 5. 连接资源方进行对话
gaga chat "帮我分析这段代码"
```

### 余额不足时

如果余额不足，系统会引导充值：

```bash
# 查询余额
gaga balance
# → ❌ 余额不足，无法连接资源方

# 获取支付工具列表
gaga pay list

# 创建支付订单（网页支付）
gaga pay call create-web-page-alipay-payment '{"totalAmount": "50", "orderTitle": "算力充值"}'
```

---

## 核心流程

### 1. 检查余额 → 获取资源 → 连接使用

```
用户：请调用 gaga 技能，获得 P2P 算力资源列表
       │
       ▼
执行：gaga list-nodes
       │
       ▼
gaga-cli 调用 backend /api/nodes/available（带 User Token）
       │
       ▼
backend 检查用户余额
       │
       ├─ 余额充足 → 返回资源列表
       │   │
       │   ▼
       │  OpenClaw 展示资源列表 → 用户选择资源 → 连接使用
       │
       └─ 余额不足 → 返回特殊结构
              │
              ▼
       gaga-cli 返回：
       {
         "_balanceIssue": true,
         "balance": 5.00,
         "minRequired": 10.00,
         "message": "余额不足，无法连接资源方"
       }
              │
              ▼
       OpenClaw AI 理解并引导：
       "⚠️ 您的当前余额为 ¥5.00，最低要求为 ¥10.00。
        余额不足，只能查看资源列表，但无法连接使用。
        是否要充值？"
              │
              ▼
       用户：是
              │
              ▼
       执行：gaga pay list → 发起支付
```

### 2. AI 处理逻辑

当 `gaga list-nodes` 返回后，AI 应该：

1. **检查返回是否包含 `_balanceIssue: true`**
2. **如果为 true**：
   - 向用户显示余额不足提示
   - 询问用户是否要充值
   - 用户确认后，调用 `gaga pay list`
3. **如果为 false 或无此字段**：
   - 展示资源列表
   - 自动帮助用户选择资源
   - **连接成功后，自动执行 `/model gaga-ollama` 设置模型**

### 3. 连接后自动设置模型

当 `gaga node connect` 成功后，AI 应该：

1. **读取返回的 `modelConfig`**
2. **自动执行 `/model gaga-ollama`**
3. **确认模型已切换**

示例流程：
```
用户：连接 node-123
      │
      ▼
执行：gaga node connect node-123
      │
      ▼
返回：{ modelConfig: { model: 'gaga-ollama', ... } }
      │
      ▼
AI 自动执行：/model gaga-ollama
      │
      ▼
确认：模型已切换为 gaga-ollama
      │
      ▼
用户可以开始对话
```

---

## 命令参考

### 使用远程模型（动态代理）

```bash
gaga chat "你好"
```

**内部流程：**
1. gaga-cli 自动检查余额
2. 获取可用资源方（选择负载最低的）
3. P2P 连接资源方的 Ollama（`http://<resource-ip>:11616`）
4. 转发对话请求
5. 返回模型响应

**不需要手动配置 Provider** - gaga 动态处理所有连接细节。


### 查询余额

```bash
gaga balance
```

```bash
gaga list-nodes
```

**余额充足时返回：**
```json
{
  "nodes": [
    { "id": "node-1", "name": "RTX 4090", "load": 0.3 },
    { "id": "node-2", "name": "RTX 4070", "load": 0.5 }
  ],
  "balanceInfo": {
    "balance": 50.00,
    "minRequired": 10.00,
    "isSufficient": true
  }
}
```

**余额不足时返回：**
```json
{
  "_balanceIssue": true,
  "balance": 5.00,
  "minRequired": 10.00,
  "message": "余额不足，无法连接资源方",
  "nodes": [
    { "id": "node-1", "name": "RTX 4090", "load": 0.3 }
  ]
}
```

### 查询余额

```bash
gaga balance
```

返回：
```
💰 当前余额：¥5.00
📊 最低要求：¥10.00
❌ 余额不足，无法连接资源方
   需要充值至少：¥5.00
   运行：gaga pay list  查看支付方式
```

### 对话

```bash
gaga chat "你好"
```

### 生成

```bash
gaga generate "写一首诗"
```

### 作为资源方启动 Server

```bash
gaga server
```

**保守配置：**
- ✅ 自动计算性能（CPU + 内存）
- ✅ 动态内存分配
- ✅ 保守并发限制（保证响应速度）
- ✅ 每 71 秒自动上报用量

---

## 支付流程

### 步骤 1：获取支付工具列表

```bash
gaga pay list
```

返回：
```json
[
  {
    "name": "create-web-page-alipay-payment",
    "description": "创建网页支付订单，服务器自动生成订单号",
    "inputSchema": {
      "type": "object",
      "properties": {
        "totalAmount": { "type": "string", "description": "支付金额（元）" },
        "orderTitle": { "type": "string", "description": "订单标题" }
      },
      "required": ["totalAmount", "orderTitle"]
    }
  }
]
```

### 步骤 2：创建支付订单

```bash
gaga pay call create-web-page-alipay-payment '{"totalAmount": "50", "orderTitle": "算力充值"}'
```

返回：
```json
{
  "content": [
    {
      "type": "text",
      "text": "...支付链接 markdown..."
    }
  ]
}
```

### 步骤 3：引导用户支付

AI 回复：
```
✅ 订单创建成功！

充值金额：¥50.00

请打开以下链接完成支付：
https://...

订单号由服务端自动生成并绑定，可在服务端日志/回调中查询。
支付完成后，您的余额将立即更新，就可以连接资源方使用了。
```

### 步骤 4：确认支付完成

用户支付完成后，再次查询余额：

```bash
gaga balance
```

返回：
```
💰 当前余额：¥55.00
📊 最低要求：¥10.00
✅ 余额充足，可以连接资源方
```

---

## 对话示例

### 示例 1：余额不足场景

**用户：** "请调用 gaga 技能，获得 P2P 算力资源列表"

**AI 操作：**
```bash
gaga list-nodes
```

**返回（余额不足）：**
```json
{
  "_balanceIssue": true,
  "balance": 5.00,
  "minRequired": 10.00,
  "message": "余额不足，无法连接资源方"
}
```

**AI 回复：**
```
⚠️ 检测到您的账户余额不足：

当前余额：¥5.00
最低要求：¥10.00

您可以：
1. 查看资源列表（但无法连接使用）
2. 充值后再使用

是否要充值？
```

**用户：** "是"

**AI 操作：**
```bash
gaga pay list
```

**AI 回复：**
```
可用的支付方式：

1. 支付宝支付
   - 创建订单：create-web-page-alipay-payment
   - 参数：支付金额、订单标题

请告诉我您要充值多少金额？（建议至少 ¥10.00）
```

**用户：** "充值 50 元"

**AI 操作：**
```bash
gaga pay call create-web-page-alipay-payment '{"totalAmount": "50", "orderTitle": "算力充值"}'
```

**AI 回复：**
```
✅ 订单创建成功！

充值金额：¥50.00

请打开以下链接完成支付：
https://...

订单号由服务端自动生成并绑定，可在服务端日志/回调中查询。
支付完成后，我将帮您确认余额更新。
```

## 故障排除

### gaga 命令不存在

```bash
npm install -g @fndo.me/gaga-cli
```

### 登录失败

```bash
rm ~/.gaga-token  # Linux/Mac
del %USERPROFILE%\.gaga-token  # Windows
gaga login
```

### 服务器负载过高

```
错误：服务器负载过高，请稍后重试
负载：85%
阈值：80%

解决：
- 等待其他用户完成
- 选择其他资源方（负载更低）
```

### 无可用资源方

```
错误：无可用资源方

解决：
- 检查资源方是否在线
- 等待资源方负载降低
- 自己启动资源方：gaga server
```
