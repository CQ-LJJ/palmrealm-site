# 掌中洞天 · 上架站点（GitHub Pages 版）

这四页是 Google Play 要求的**公开可匿名访问**的法律页面。全部是纯静态 HTML，无脚本、无外链字体、无统计代码，推到 GitHub 就能用，不需要买域名。

| 文件 | 对应地址 | 用途 |
| --- | --- | --- |
| `index.html` | `/` | 落地页，三页入口 |
| `privacy.html` | `/privacy.html` | 隐私政策（中英） |
| `terms.html` | `/terms.html` | 用户协议（中英） |
| `delete-account.html` | `/delete-account.html` | 账号注销说明（中英） |

---

## 一、当前状态（2026-12-01 已上线）

| 页面 | 线上地址 |
| --- | --- |
| 落地页 | https://cq-ljj.github.io/palmrealm-site/ |
| 隐私政策 | https://cq-ljj.github.io/palmrealm-site/privacy.html |
| 用户协议 | https://cq-ljj.github.io/palmrealm-site/terms.html |
| 账号注销 | https://cq-ljj.github.io/palmrealm-site/delete-account.html |

仓库：`CQ-LJJ/palmrealm-site`（Public，GitHub Pages，Source = main / root，HTTPS 已强制）。
源码在另一个仓库 `CQ-LJJ/palmrealm-android`（**Private**），两者互不包含。

下面是当初从零部署的步骤，留作换域名或重建时参考。

1. 登录 GitHub，新建仓库：名字 `palmrealm-site`，可见性 **Public**（免费版 Pages 只支持公开仓库），不要勾 README。
2. 在本目录打开 PowerShell，执行（把 `<你的用户名>` 换掉）：

```powershell
cd D:\掌中洞天\上架站点
git init
git add .
git commit -m "legal pages"
git branch -M main
git remote add origin https://github.com/<你的用户名>/palmrealm-site.git
git push -u origin main
```

3. 仓库页 → **Settings → Pages** → Source 选 *Deploy from a branch* → Branch 选 `main` / `/ (root)` → Save。
4. 等 1–2 分钟，访问 `https://<你的用户名>.github.io/palmrealm-site/`，四个页面互相能跳通即可。
5. 这三个地址填进 Play Console：
   - 隐私政策网址：`https://<用户名>.github.io/palmrealm-site/privacy.html`
   - 账号删除网址：`https://<用户名>.github.io/palmrealm-site/delete-account.html`

> 以后换了公司域名，把同样的四个文件放到新域名下，再改 Play Console 里的两个 URL 即可，页面内容不用动。

---

## 二、联系邮箱（已完成）

全站联系邮箱已统一为 **laujin@163.com**，原占位符 `REPLACE_ME@example.com` 已全部清除（共 10 处：可见文本 + `mailto:` 链接各算一处）。

Play 会实际点这个地址，**务必保持可收信**；退信或长期无人回会被判为无效通道后驳回。
以后有了公司域名，建议换成 `privacy@你的域名`，改完同步推一次即可，页面结构不用动。

---

## 三、一处口径冲突，必须先定（重要）

`privacy.html` 第 4.1 条现在写的是：

> 账号数据存储于**中华人民共和国境内的服务器**

而方案里的部署（Cloudflare Workers / Railway / Fly）都在境外。**声明与实现不符，是审核驳回的常见原因**，也会在欧盟/英国用户那里变成合规问题。

两个改法，选一个，然后 **App 内 `LegalDocs.kt` 的 `privacyZh` / `privacyEn` 同步改**（不能只改网页）：

- **A（推荐，照实写）**：改成「账号数据存储于我们开通的云服务所在地区（目前为美国/新加坡），仅用于提供服务」；
- **B（留在境内）**：后端部署到境内云（阿里云/腾讯云）并完成 ICP 备案，政策不动。

选 A 的话告我一声，我把 App 内文本与网页一起改，保证两边逐字一致。

另外协议第 7.1 条写「适用中华人民共和国法律」。面向国际用户时这一条通常保留（对国内主体合理），但如果主体注册在境外，需要改成对应法域。

---

## 四、两条别踩的坑

1. **不要把 APK 放进这个公开仓库**。公开仓库等于公开下载链接，测试包会被抓走分发，也容易触发"未发布应用外泄"。测试包走 Play 内部测试轨道，或私有仓库的 Release。
2. **页面文本必须与 App 内一致**。Play 审核会比对两边；改一边忘另一边，就是"声明与实现不符"。目前两边逐字一致（含 intl 版「不读取应用使用情况」的分支措辞）。

---

## 五、和方案的关系

这一步替代了原方案里的「买域名 + 托管静态站」，成本从 $10/年降到 0，也不影响后续换域名。

剩下的免费替代：

| 原计划 | 免费替代 | 限制 |
| --- | --- | --- |
| 自有域名 | `*.github.io` | 不能自定义 404/自定义域名需有自己的域名 |
| Railway 部署 auth | **Cloudflare Workers + D1**（10 万请求/天、5 GB 免费） | 需要把 FastAPI 改写成 Worker（我可以写） |
| 独立 CI 服务器 | **GitHub Actions** | 私有仓库每月 2000 分钟，够用 |
