# 广告日报自动化脚本

> 把一个每天要手工做 30 分钟的活，变成了脚本几秒钟自动跑完。

## 一句话定位

每天固定要出一份广告日报，之前是手工从 Redash 导出 → Excel 算环比 → 调格式 → 截图发群。我把它做成了全自动。

## 我做了什么

- 用 Python 写了一个日报脚本：每天自动连数据库查询近 N 天数据 → matplotlib 渲染多面板仪表盘 → 生成 PNG → 可选飞书群自动推送
- 图表包含收入趋势、ARPU、KPI 卡片、国家收入分布、明细表格
- 支持命令行参数（`--days` 自定义天数、`--no-upload` 只出图不推送、`--dry-run` 终端预览）

## 关键技术点

- pymysql / mysql.connector 直连数据库
- matplotlib 多子图仪表盘 + 中文字体自动 fallback（Windows 默认没有中文字体）
- 飞书 Webhook 推送（先发交互式卡片再发 PNG）
- argparse 命令行工具化

## 成果

日报制作时间从手工约 30 分钟压缩到脚本执行约 30 秒。这个脚本后来被 mentor 拿去给组里另一位同事用了，是我实习期间最有成就感的一件事。

## 踩过的坑

- SQL 用 LEFT JOIN + RIGHT JOIN + UNION 导致日期重复，排查了半天
- matplotlib `rcParams` 全局污染中文字体配置，后来改用 `font_manager` 局部设置

## 📂 文件

- [drama_daily_report.py](drama_daily_report.py) — 完整脚本（脱敏版），支持 `--no-upload`（只出图不发飞书）和 `--dry-run`（只打印数据）
