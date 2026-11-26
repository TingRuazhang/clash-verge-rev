# Clash Verge Rev (Velox 定制分支)

本仓库基于 `clash-verge-rev/clash-verge-rev` Fork 定制，原生对接魔改极速内核仓库 [TingRuazhang/mihomo](https://github.com/TingRuazhang/mihomo)。

## 定制改动说明

1. **构建内核源默认指向 `TingRuazhang/mihomo`（[scripts/prebuild.mjs](./scripts/prebuild.mjs)）**：
   - 执行 `pnpm prebuild` 时默认优先从 `TingRuazhang/mihomo` 拉取带 `velox` 加速引擎的定制内核（支持通过环境变量 `MIHOMO_REPO=MetaCubeX/mihomo` 随时切回上游官方源，且在未提供对应架构产物时自动回退上游）。
2. **首页内核卡片原生集成 `VELOX` 遥测直达入口（[src/components/home/clash-info-card.tsx](./src/components/home/clash-info-card.tsx)）**：
   - 自动识别内核版本中的 `velox` 标识，在首页内核信息卡右上角展示闪电快捷图标，一键打开内核内置的实时加速与 `UCB1` 节点学习面板（`http://127.0.0.1:17908/velox`）。
3. **配合内核极速特性**：
   - 跨节点 `TLS ClientHello` 首包并发赛马 + 按域名 `UCB1` 强化学习选路；
   - 手动固定单节点 `55 ms` 同节点双路防丢包对冲（不跨区防风控）；
   - 底层 TCP 并发拨号、禁用 Nagle、4MiB 缓冲与 `15 s` 保活心跳；
   - 随内核同生共死的内嵌零握手 `H2` 热池与 8 路切片下载网关（`127.0.0.1:17908`）。
