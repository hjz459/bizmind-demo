# BizMind 商智引擎 · 商业计划书 Demo 页

单文件、零外部依赖的创业项目演示页，内容取自《商务大数据与AI创业商业计划书》(2026-12)。

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 全部内容（HTML + CSS + JS 内联），约 76 KB，无需联网即可打开 |

页面无任何 CDN、字体、图片外链，双击即可离线运行，也可直接放到任意静态托管上。

## 本地查看

直接双击 `index.html`，或在本目录执行：

```powershell
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

## 发布到公网（任选其一，课程/路演前建议选 1 或 2）

1. **Netlify Drop（最快，无需注册命令行）**
   打开 https://app.netlify.com/drop ，把整个 `bizmind-demo` 文件夹拖进去，立即得到 `https://xxx.netlify.app` 永久地址。
2. **Vercel**
   ```powershell
   npx vercel --prod
   ```
   按提示登录，得到 `https://xxx.vercel.app`。
3. **GitHub Pages**
   ```powershell
   git init
   git add index.html
   git commit -m "BizMind demo"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/bizmind-demo.git
   git push -u origin main
   ```
   仓库 Settings → Pages → Source 选 `main` / root，几分钟后可通过 `https://<用户名>.github.io/bizmind-demo/` 访问。
4. **Cloudflare Pages**：Workers & Pages → Create → Pages → Upload assets，拖入文件夹即可。

> 国内访问速度：Vercel / Netlify 默认域名在部分网络下可能较慢，Cloudflare Pages 通常更稳；需要国内域名请自行备案后接入 CDN。

## 页面结构

- **Hero**：品牌定位 + 4 个核心指标（8,400 万主体、2.6 亿关系边、43 家付费客户、91% 续费）
- **产品演示**（可交互）
  - 商机雷达：12 条模拟商机，按赛道筛选 / 关键词搜索 / 点击查看「为什么现在联系」与推荐话术
  - 客户画像：5 家企业的五维拆解、热度分、90 天成交概率、雷达图
  - 动态风控：T+1 预警列表 + 三节点拦截（可开关）
  - AI 商务助手：4 类可交互问答，带打字机效果与证据链
  - 企业知识图谱：8 节点 / 8 关系边，点击查看多跳推演
- **商业模式**：62/15/18/5 收入结构、UE 六项、三档定价
- **财务预测**：2026–2028 收入堆叠柱 + 核心财务表
- **融资计划**：3,000 万 / 15% / 投前 1.7 亿，资金用途环形图与明细
- **竞争格局**：四类竞品对比表 + 三层壁垒 + 风险应对
- **里程碑**：2026 验证期 / 2027 复制期 / 2028 规模化期 + 团队

## 修改数据

所有演示数据集中在 `index.html` 底部 `<script>` 内：

- `LEADS` — 商机雷达列表（名称、行业、热度分、信号、话术）
- `PROFILES` — 客户画像五维数据
- `RISKS` — 风控预警
- `REPLIES` — AI 助手回答与引用
- `NODES` / `EDGES` / `INFO` — 知识图谱与多跳说明

文案与财务数字如需同步真实 BP，直接改这些数组与页面内静态文本即可。

## 说明

页面中部分客户名称为演示而虚构，财务数据来自商业计划书中的预测，不构成投资建议。
