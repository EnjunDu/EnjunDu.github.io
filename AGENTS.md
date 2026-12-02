# 主页维护约定

新增论文时，无论在 Publications 默认展示还是收在 **Show more**，都要在同一次更新中附上对应的封面。
优先选用该论文的主图或方法图，也可使用官方海报或项目主页截图。把图片保存为论文目录中与 `index.md` 同级的 `featured.png` 或 `featured.jpg`，不要用通用占位图。WebP 原图先无损转成 PNG：当前 Hugo 直接缩放 WebP 会让白底变灰。

确认报告形式后，在论文的 `index.md` 单独填写 `presentation: Oral` 或 `presentation: Spotlight`；会议和 track（如 Main、Findings）仍放在 `publication_short` 中。不能仅凭 Main Conference 推断为 Oral。

发布前在渲染后的主页确认新卡片的封面能加载、与论文对应、亮度与原图一致；折叠条目要展开 **Show more** 检查。
