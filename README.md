# Marco Movie 影视配置（自用副本 · 自动同步）

本项目是 [Warqiz/tvbox-config](https://github.com/Warqiz/tvbox-config) 的**个人副本**，用 GitHub Actions 每天自动拉取上游配置，做规范化与校验后再提交。
**本仓库不代表原作者官方发布**，原项目的版权与许可条件仍然适用。

<!-- STATS:START -->
- 当前片源：**34** 个点播源 + **38** 个直播源
- 最近同步：2026-12-28 12:08 (UTC+8)
- 配置文件大小：12.5 KB
<!-- STATS:END -->

## 使用方法

在 Marco Movie / 影视仓 / TVBox / 映匣 的「设置 → 配置地址」填入下面任一地址：

| 用途 | 地址 | 说明 |
| --- | --- | --- |
| 主地址 | `https://raw.githubusercontent.com/dangtaotao123/tvbox-config/main/marco_config.json` | 无缓存、始终最新；**国内网络通常直接打不开，需要代理** |
| 备用 1 | `https://cdn.jsdelivr.net/gh/dangtaotao123/tvbox-config@main/marco_config.json` | jsDelivr 有缓存（约 12 小时），更新会滞后；国内也不稳定 |
| 备用 2 | `https://tvbox.你的域名/marco_config.json` | 自建反代（Cloudflare Worker），见文末「自建反代」 |

> 地址填一次即可。之后由 Actions 自动更新配置，不需要你再改。

## 更新机制

- **触发**：每天 02:00 UTC（北京时间 10:00）自动运行；也可以进 **Actions → Sync upstream config → Run workflow** 手动跑一次。
- **流程**：拉取上游 → **JSON 校验**（坏包直接失败，不会覆盖现有配置）→ 清理空的 `spider`/`wallpaper`、剔除缺必填字段的条目 → 重写本页统计块 → 直接提交到 `main`。
- **注意**：仓库连续 60 天没有任何提交，GitHub 会自动暂停定时任务，需要到 Actions 页面重新启用。

## 配置字段说明

| 字段 | 作用 | 本仓库现状 |
| --- | --- | --- |
| `sites` | 点播源列表，每项含 `key` `name` `type` `api` `searchable` `filterable` `quickSearch` | 33 项，`type` 全为 `1`（标准采集接口，不需要解析器） |
| `lives` | 直播源列表，每项含 `name` `url` `ua` | 38 项，全部为 https |
| `parses` | 解析器列表，`csp_` 类源才需要 | 空数组；因为 `sites` 里没有 `csp_` 源，属正常 |
| `flags` | 播放器、搜索等开关 | 11 项 |
| `spider` | 爬虫 jar 地址 | 已移除：空值会让部分 TVBox 分支去请求空地址 |
| `wallpaper` | 壁纸接口 | 已移除：同上 |

## 失效反馈

某个源打不开时，提一个 Issue，写清四件事：源 `name`、`api`（直播写 `url`）、现象截图、使用的 App 与版本。
上游修复后，次日自动同步就会带上。

## 自建反代（可选，解决国内打不开 raw 的问题）

如果国内直连 `raw.githubusercontent.com` 失败，可以用 Cloudflare Worker 做一层转发，绑到自己的域名上：

1. Cloudflare 控制台 → **Workers & Pages → Create → Worker**，粘贴下面代码，部署；
2. Worker → **Settings → Triggers → Custom Domains**，绑定 `tvbox.你的域名`；
3. 配置地址填 `https://tvbox.你的域名/marco_config.json`。

```js
export default {
  async fetch(request) {
    const { pathname } = new URL(request.url);
    const upstream = "https://raw.githubusercontent.com/dangtaotao123/tvbox-config/main" + pathname;
    const res = await fetch(upstream, { cf: { cacheTtl: 300 } });
    return new Response(res.body, {
      status: res.status,
      headers: {
        "content-type": "application/json; charset=utf-8",
        "access-control-allow-origin": "*",
        "cache-control": "public, max-age=300"
      }
    });
  }
};
```

## 来源与风险

- 上游仓库：https://github.com/Warqiz/tvbox-config （作者：Warqiz）
- 本仓库定位：个人自用副本，用于学习 TVBox 配置的自动维护流程，不代表上游官方发布
- 仓库暂未声明 LICENSE
- **风险提示**：影视点播与直播源聚合涉及版权风险，可能被版权方投诉导致仓库下架，请自行评估是否继续公开
