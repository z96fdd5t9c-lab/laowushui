# 劳务费代扣增值税计算器 · 部署说明（laowushui.com）

## 文件
- `index.html` 计算器页面（单文件，含 FAQ 与结构化数据）
- `robots.txt` / `sitemap.xml` 搜索引擎收录
- `wrangler.toml` Cloudflare 部署配置（项目名 laowushui）

## 上线步骤
1. GitHub 新建仓库 `laowushui`（Public），把本文件夹里的文件（不要传 zip 本身）上传到仓库根目录。
2. Cloudflare 控制台 → Workers & Pages → Create → 连接 GitHub，选择 `laowushui` 仓库部署。
3. 部署成功后先打开 workers.dev 临时地址验收计算结果。
4. 项目设置里添加自定义域名 `laowushui.com`（子域名留空、生产环境），等 HTTPS 证书生效。
5. 关掉小火箭打开 https://laowushui.com 实测国内可访问。
6. Google Search Console 添加 laowushui.com 并提交 sitemap.xml；百度搜索资源平台同样提交。
7. Cloudflare 安全设置里确认没有拦截搜索引擎与 AI 爬虫（如 AI Bots 拦截开关保持关闭）。

## 验收算例
- 含税 3000 元咨询费、市区、未开票 → 实得 2535.20 元
- 含税 900 元 → 不扣增值税、个税 20 元、实得 880 元，提示仍须申报
- 含税 1010 元 → 增值税 10 元、实得 959.65 元
- 已代开票 3000 元 → 单位只扣个税，实付 2565.94 元
