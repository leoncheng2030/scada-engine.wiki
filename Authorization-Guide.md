# 授权指南 (Authorization Guide)

## 概述

Scada Engine 使用 **ECDSA P-256 数字签名** 机制来验证授权。这种机制是非对称的：
- **私钥 (Private Key)**：由软件发行方持有，用于签发授权令牌 (Token)。
- **公钥 (Public Key)**：分发给客户端用户，用于验证 Token 的合法性。

---

## 👨‍💻 客户端使用 (For Users)

如果你是 Scada Engine 的使用者，你需要从发行方获取以下两样东西：
1. **Token 字符串**
2. **公钥内容** (`public.pem`)

### 在 Vue 中使用

在 `ScadaCanvas` 组件中传入：

```vue
<template>
  <ScadaCanvas 
    :auth-code="licenseToken"
    :public-key-pem="publicKey"
    :custom-footer="footerConfig"
  />
</template>

<script setup lang="ts">
// 1. 填入 Token
const licenseToken = 'eyJh...<很长的字符串>'

// 2. 填入公钥 (保留 PEM 格式换行)
const publicKey = `-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAExxxxxxxxxxxxxxxxxxxxxxxxxxxx
...
-----END PUBLIC KEY-----`

// 3. (可选) 自定义底部文字
const footerConfig = {
  copyright: '© 2025 我的物联网平台',
  license: '企业版授权',
  contact: '技术支持: 400-123-4567'
}
</script>
```

### 验证状态
- ✅ **验证成功**：控制台输出绿色成功日志，Footer 显示自定义内容或隐藏。
- ❌ **验证失败**：控制台警告，Footer 强制显示默认版权信息。

---

## 🔑 管理员操作 (For Maintainers)

如果你是库的维护者，需要签发新的授权给客户，请使用项目自带的工具链。

### 1. 环境准备
确保你已拉取项目源码，并在项目根目录下。

```bash
# 生成密钥对 (仅需运行一次，生成的 keys/ 会被 git 忽略)
node tools/license-signer.cjs gen
```
> **注意**：请妥善保管 `tools/keys/private.pem`，切勿泄露给客户。

### 2. 签发 Token
运行 `sign` 命令生成授权文件：

```bash
# 语法
node tools/license-signer.cjs sign --company "客户名称" --expiry "过期日期"

# 示例
node tools/license-signer.cjs sign --company "Acme Corp" --expiry "2026-12-31"
```

### 3. 交付产物
命令执行后，查看 `tools/licenses/` 目录：
- `license-xxx.token.txt`：**发给客户的 Token**。
- `license-xxx.license.json`：存档用的明文信息。

同时，将 `tools/keys/public.pem` 的内容也发送给客户（或硬编码在你的发行版中）。