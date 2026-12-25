# FaustDream 插件库（统一 Discover 索引）

本仓库是 **FaustDream 插件库** 的统一 DSH「发现 / Discover」索引源，所有自用插件共用一个索引，不在各插件仓库单独维护索引文件。

## 索引源地址

```
https://cdn.jsdelivr.net/gh/FaustDream/dsh-plugin-library@main/index.json
```

同一索引文件的 GitHub 直连地址（jsDelivr 不可达时可用，内容相同）：

```
https://raw.githubusercontent.com/FaustDream/dsh-plugin-library/main/index.json
```

## 使用方式

在 DSH 打开 **插件 → 发现**（若无该标签页，先在「实验性插件」开启「自定义插件索引」），点 **索引源 → 添加索引源**，填入上面的地址，即可搜索安装本索引中的所有插件。

## 收录与同步（维护者）

- 收录列表：`index-sources.json`（登记各插件所在 GitHub 仓库、分支和包目录）。
- 同步脚本：`scripts/sync-index.mjs` —— 按各源最新 GitHub Release（无 Release 则用分支最新提交）拉取 `package.json`、`locale` 与 `icon.svg`，合并进根目录 `index.json`，保留所有历史版本并同步 `engines.dsh`。
- 自动同步：`.github/workflows/sync-index.yml` 每 20 分钟兜底；发新版后可本地立即触发：
  `gh workflow run sync-index.yml -R FaustDream/dsh-plugin-library`
