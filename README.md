# 星硕AI 更新分发仓库

本仓库**只存放安装包与更新清单，不含任何源码**（源码在私有仓库）。

## 给软件用
软件 → 左侧「软件更新」→ 更新地址填：

```
https://github.com/zl8008008-hash/xingshuo-releases/releases/download/1362/manifest.json
```

清单由 Ed25519 签名，客户端内置公钥验签；清单被改动一个字节就会被拒绝。

## 给客服/技术用
| 文件 | 用途 |
|---|---|
| `manifest.json` | 签名清单，客户端只认这个 |
| `xingshuo-delta-*.zip` | 增量包，只含变更文件（几百 KB） |
| `xingshuo-full-*.zip` | 完整程序包（约 400 MB，增量不适用时用） |
| `xingshuo-bootstrap-*.zip` | 手工起步包，解压得 `_update_src`，整个放进安装目录 |
