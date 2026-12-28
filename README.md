# Marco Movie 影视配置（自用副本 · 自动同步）

本项目是 [Warqiz/tvbox-config](https://github.com/Warqiz/tvbox-config) 的**个人副本**，用 GitHub Actions 每天自动拉取上游配置，做规范化与校验后再提交。
**本仓库不代表原作者官方发布**，原项目的版权与许可条件仍然适用。

<!-- STATS:START -->
- 当前片源：**33** 个点播源 + **38** 个直播源
- 自动剔除：**1** 项可疑源（sites 建安资源┃刺桐 无域名裸 IP）
- 最近同步：2026-12-28 13:00 (UTC+8)
- 配置文件大小：12.3 KB
<!-- STATS:END -->

## 使用方法

在 Marco Movie / 影视仓 / TVBox / 映匣 的「设置 → 配置地址」填入下面任一地址：

| 用途 | 地址 | 说明 |
| --- | --- | --- |
| 主用 | `https://cdn.jsdelivr.net/gh/dangtaotao123/tvbox-config@main/marco_config.json` | jsDelivr 全球 CDN，国内通常可直连 |
| 备用 1 | `https://raw.githubusercontent.com/dangtaotao123/tvbox-config/main/marco_config.json` | GitHub 源，国内可能需代理 |
| 备用 2 | `https://fastly.jsdelivr.net/gh/dangtaotao123/tvbox-config@main/marco_config.json` | jsDelivr 备用节点 |

> 地址填一次即可。之后由 Actions 自动更新配置，不需要你再改。

## 更新机制

- **触发**：每天 02:00 UTC（北京时间 10:00）自动运行；也可以进 **Actions → Sync upstream config → Run workflow** 手动跑一次。
- **流程**：拉取上游 → **JSON 校验**（坏包直接失败，不会覆盖现有配置）→ 规范化 → 重写本页统计块 → 直接提交到 `main`。
- **规范化规则**（每次同步都会执行，结果计入上方统计）：
  - 移除值为空的 `spider` / `wallpaper`（空值会让部分 TVBox 分支去请求空地址）；
  - 剔除 `sites` 缺 `key`/`name`/`api`、`lives` 缺 `name`/`url` 的条目；
  - 剔除**无域名裸 IP** 的源（形如 `http://1.2.3.4:9981/...`）：这类源既无法做 HTTPS，又随 IP 变动随时失效；
  - 非 `https` 的源只提示、不删除（上游数据不擅自改动）。
- **注意**：仓库连续 60 天没有任何提交，GitHub 会自动暂停定时任务，需要到 Actions 页面重新启用。

## 配置字段说明

| 字段 | 作用 | 本仓库现状 |
| --- | --- | --- |
| `sites` | 点播源列表，每项含 `key` `name` `type` `api` `searchable` `filterable` `quickSearch` | 数量见上方统计（随上游变动）；`type` 全为 `1`（标准采集接口，不需要解析器） |
| `lives` | 直播源列表，每项含 `name` `url` `ua` | 全部为 `https` |
| `parses` | 解析器列表，`csp_` 类源才需要 | 空数组；因为 `sites` 里没有 `csp_` 源，属正常 |
| `flags` | 播放器、搜索等开关 | 11 项 |
| `spider` | 爬虫 jar 地址 | 已移除：空值会让部分 TVBox 分支去请求空地址 |
| `wallpaper` | 壁纸接口 | 已移除：同上 |

## 缓存与刷新

jsDelivr 对 `@main` 这类分支地址有缓存（最长约 12 小时）。改完配置后 TVBox 里还是旧内容时：

1. 浏览器打开下面这个地址，返回 `status: finished` 表示缓存已清：

   ```
   https://purge.jsdelivr.net/gh/dangtaotao123/tvbox-config@main/marco_config.json
   ```

2. 或在 TVBox 里换个带参数的地址强制绕过缓存，例如在末尾加 `?v=20261228`。

需要绝对稳定的版本时，可以把 `@main` 换成某个提交号（如 `@a1b2c3d`），那样内容永久不变、永不刷新。

## 失效反馈

某个源打不开时，提一个 Issue，写清四件事：源 `name`、`api`（直播写 `url`）、现象截图、使用的 App 与版本。
上游修复后，次日自动同步就会带上。

## 自建反代（仅自有域名可用）

⚠️ **免费二级域名（如 `xxx.eu.cc`、`xxx.ccwu.cc` 这类）绑不上**：这类域名在 Cloudflare 里不是你自己完整接入的 zone，Worker 的 `Connect domain` 会一直提示 `No zones match`。要自建反代，前提是**你自己买的正经域名、且已完整接入 Cloudflare**。

另外 `xxx.workers.dev` 的默认地址在中国大陆被 DNS 污染，**只能靠自定义域名访问**。

自有域名时这么做：

1. **Workers & Pages → Create → Worker** → 起名 → Deploy；
2. 右上角 **Edit code** → 清空 → 粘贴下面的代码 → **Deploy**；
3. 顶部 **Domains** 标签 → **+ Add Domain** → 填 `tvbox.你的域名`；
4. 配置地址填 `https://tvbox.你的域名/marco_config.json`。

```js
const UPSTREAM = "https://raw.githubusercontent.com/dangtaotao123/tvbox-config/main";

export default {
  async fetch(request) {
    const { pathname, search } = new URL(request.url);
    // 只放行 .json，避免被当成通用代理（也符合免费版 Worker 的使用条款）
    if (!pathname.endsWith(".json")) {
      return new Response("TVBox config proxy\n用法: /marco_config.json\n", {
        headers: { "content-type": "text/plain; charset=utf-8" }
      });
    }
    const res = await fetch(UPSTREAM + pathname + search, {
      cf: { cacheTtl: 300, cacheEverything: true }
    });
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
- **许可**：本仓库自有内容（README、Workflow 脚本）采用 [MIT](./LICENSE) 许可；`marco_config.json` 中的源数据来自上游，版权与使用条件归原作者
- **风险提示**：影视点播与直播源聚合涉及版权风险，可能被版权方投诉导致仓库下架，请自行评估是否继续公开
