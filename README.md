# Plos Store

Plos 远程商店源。只放商店元数据和 `.plp` 包，不放源码。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `index.json` | 已签名商店清单（ES256 / plos-official）：id / 版本 / 大小 / SHA-256 / 下载地址 / 名称 / 描述 / kind / category |
| `packages/*.plp` | 8 个官方条目：应用 browser、code、music、dsh；插件 code-server、termux-compat、tools、webterm |

- 应用（`kind: app`）：browser / code / music 是 DEX 应用包，由 `PlosCatalog` 从远程 `packages/` 拉取、按 APK 内置 `catalog.json` 摘要校验后加载；dsh 是安装型应用。
- 插件（`kind: plugin`）：code-server、tools、webterm 由容器内安装任务（`install-component.sh`）完成；termux-compat 为内置命令别名插件。这 5 个的 `.plp` 是带 `plugin.sig` 的签名清单包，供远程索引与完整性校验。

## 下载地址（commit 固定，不可变缓存）

- 索引：`https://testingcf.jsdelivr.net/gh/Gao-472698/plos-store@a1a76cb633e880161392796342b32938cd5bf2b6/index.json`
- 新增 5 个包：`https://testingcf.jsdelivr.net/gh/Gao-472698/plos-store@e5232426db75414c76918b0699f5f6757fd87869/packages/<id>.plp`
- 旧 3 个应用包：`https://testingcf.jsdelivr.net/gh/Gao-472698/plos-store@7c55036ae7d95bdd55944236c3e2c1a6ba4c7b2b/packages/<id>.plp`
- 备用：`fastly.jsdelivr.net`、`gcore.jsdelivr.net`（同路径），以及 `gh-proxy.com/https://raw.githubusercontent.com/Gao-472698/plos-store/main/packages/<id>.plp`

## 信任模型

- Plos 内置公钥 `plos-official`（ES256）校验索引签名（`PLOS-INDEX-V1`）
- 每个包下载后按 `index.json` 中的 `sha256` / `size` 再校验一次；内置应用同时对照 APK 内置 `catalog.json`
- 校验不通过一律拒绝安装；签名私钥不进仓库

## 发新版本

1. 重新构建 `.plp` 并提交到 `packages/`（得到新 commit）
2. 用 `tools/PlpSigner.java index <私钥> ...` 重新生成签名 `index.json`（url 指向新的 commit 固定地址）
3. 更新 APK 的 `DEFAULT_INDEX_URL` / `DEFAULT_SOURCES` 指向新 commit 后重新打包
