# Plos Store

Plos 远程商店源。只放商店元数据和 `.plp` 应用包，不放源码。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `index.json` | 商店清单：id / 名称 / 版本 / 大小 / SHA-256 / 下载地址 |
| `packages/<id>.plp` | 应用包（browser、code、music…） |

## 地址

- 清单：`https://raw.githubusercontent.com/Gao-472698/plos-store/main/index.json`
- 应用包：`https://raw.githubusercontent.com/Gao-472698/plos-store/main/packages/<id>.plp`

## 信任模型

- Plos 内置公钥 `plos-official`（ES256）校验索引签名（`PLOS-INDEX-V1`）
- 每个包下载后按 `index.json` 中的 `sha256` / `size` 再校验一次
- 校验不通过一律拒绝安装

> 当前 `index.json` 为草稿：`sig` 为空，需用 `tools/PlpSigner.java index` 配合 plos-official 私钥签名后发布。私钥不进仓库。
