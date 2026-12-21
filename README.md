# Plos Store

Plos 远程商店源。只放商店元数据和 `.plp` 应用包，不放源码。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `index.json` | 已签名商店清单（ES256 / plos-official）：id / 版本 / 大小 / SHA-256 / 下载地址 / 名称 / 描述 |
| `packages/<id>.plp` | 应用包（browser、code、music） |

## 下载地址（commit 固定，不可变缓存）

- 索引：`https://testingcf.jsdelivr.net/gh/Gao-472698/plos-store@e95c69b231b0b9838eb5399eed1f7302aa1450e4/index.json`
- 应用包：`https://testingcf.jsdelivr.net/gh/Gao-472698/plos-store@7c55036ae7d95bdd55944236c3e2c1a6ba4c7b2b/packages/<id>.plp`
- 备用：`fastly.jsdelivr.net`、`gcore.jsdelivr.net`（同路径），以及 `gh-proxy.com/https://raw.githubusercontent.com/Gao-472698/plos-store/main/packages/<id>.plp`

## 信任模型

- Plos 内置公钥 `plos-official`（ES256）校验索引签名（`PLOS-INDEX-V1`）
- 每个包下载后按 `index.json` 中的 `sha256` / `size` 再校验一次；内置应用同时对照 APK 内置 `catalog.json`
- 校验不通过一律拒绝安装；签名私钥不进仓库

## 发新版本

1. 重新构建 `.plp` 并提交到 `packages/`（得到新 commit）
2. 用 `tools/PlpSigner.java index <私钥> ...` 重新生成签名 `index.json`（url 指向新的 commit 固定地址）
3. 更新 APK 的 `DEFAULT_INDEX_URL` / `DEFAULT_SOURCES` 指向新 commit 后重新打包
