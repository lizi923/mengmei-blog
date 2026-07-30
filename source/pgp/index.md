---
title: PGP 公钥
date: 2026-07-29
type: page
---

## 为什么需要 PGP

如果你需要向我报告安全漏洞，或发送敏感信息，请使用以下 PGP 公钥加密你的邮件。

## 我的公钥

```
-----BEGIN PGP PUBLIC KEY BLOCK-----
（在此粘贴你的 PGP 公钥）
-----END PGP PUBLIC KEY BLOCK-----
```

## 使用方法

1. 复制上方公钥，保存为 `public_key.asc`
2. 导入公钥：
   ```bash
   gpg --import public_key.asc
   ```
3. 加密文件发送给我：
   ```bash
   gpg --encrypt --recipient 你的KeyID message.txt
   ```

> 还没有 PGP 密钥？用 `gpg --full-generate-key` 生成一个。
