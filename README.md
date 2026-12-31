<p align="center">
<a href="#代表项目">
  <picture>
    <source media="(max-width: 659px) and (prefers-color-scheme: dark) and (prefers-reduced-motion: reduce), (min-width: 768px) and (max-width: 959px) and (prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="./assets/still-desk-night-mobile.svg">
    <source media="(max-width: 659px) and (prefers-reduced-motion: reduce), (min-width: 768px) and (max-width: 959px) and (prefers-reduced-motion: reduce)" srcset="./assets/still-desk-day-mobile.svg">
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="./assets/still-desk-night.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still-desk-day.svg">
    <source media="(max-width: 659px) and (prefers-color-scheme: dark), (min-width: 768px) and (max-width: 959px) and (prefers-color-scheme: dark)" srcset="./assets/desk-night-mobile.svg">
    <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/desk-day-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/desk-night.svg">
    <img src="./assets/desk-day.svg" width="100%" alt="陈团炜（团仔）· AI 产品经理。看我的作品。个人网站筹备中。">
  </picture>
</a>
</p>

我做 **AI 创作工具** 和 **模型评测**。从重写一章报告到换两小节鼓点，怎么让 AI **只改这一处**？

[**岗位与合作（公开）**](https://github.com/tuanzaai/tuanzaai/issues/new)　[文章与工具](#文章与工具)

<a name="代表项目"></a>

## [氢能可研报告助手](https://github.com/tuanzaai/hydrogen-feasibility-report-docs)

我用虚构资料在本机生成一份九章报告，**第六章四次未通过结构校验**。我改了提示词里的示例段数，只重跑第六章，另外八章原样保留。

<a href="https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/ITERATIONS.md#第六章失败之后">
  <picture>
    <source media="(max-width: 659px) and (prefers-reduced-motion: reduce), (min-width: 768px) and (max-width: 959px) and (prefers-reduced-motion: reduce)" srcset="./assets/still-report-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still-report.svg">
    <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/report-mobile.svg">
    <img src="./assets/report.svg" width="100%" alt="本机测试示意。第六章重试后通过结构校验，其余八章保持不变。点击看复盘。">
  </picture>
</a>

[大纲界面](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/docs/evidence/阶段3-2/大纲编辑排序-1440px.png) · [14 次请求记录](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/docs/evidence/阶段3-4/冒烟记录.md) · [复盘](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/ITERATIONS.md#第六章失败之后)

<details>
<summary>九章齐了，怎么验内容？</summary>

我用虚构资料给大纲生成器出了[五道测试题](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/docs/evidence/阶段2-1/Prompt-V2真实复测.md)。其中一题，同一个项目的两份材料把年产量分别写成了 **5000 吨** 和 **8000 吨**。

- [第一版](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/examples/3-规模冲突.md)把两个数字写成了备选方案，原始材料里并没有人提出要比选。
- [第二版](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/examples/v2-3-规模冲突.md)只说年产规模待补充。数字都消失了，读者无从核对。

下一轮我会检查大纲有没有留下两个数字、分别注明来源，并提醒读者核实。这条标准还要复测。

</details>

## [产品 PRD 推演](https://github.com/tuanzaai/product-prd)

**勾了三种颜色，怎么导出了八种？** 我让 Agent 先问你想怎么用这套配色，再把选择写成验收条件。换个用途，导出的图片也会变。

<details open>
<summary>我只想把这三色发给设计师</summary>

<picture>
  <source media="(max-width: 659px) and (prefers-reduced-motion: reduce), (min-width: 768px) and (max-width: 959px) and (prefers-reduced-motion: reduce)" srcset="./assets/still-palette-picked-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still-palette-picked.svg">
  <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/palette-picked-mobile.svg">
  <img src="./assets/palette-picked.svg" width="100%" alt="选中第 2、4、6 色，仅导出蓝、黄、橙红，保留原顺序。">
</picture>

按原顺序导出第 2、4、6 色。清空选择后，导出按钮不可用，提示「请先选择颜色」。

</details>
<details>
<summary>我想存下整套配色</summary>

<picture>
  <source media="(max-width: 659px) and (prefers-reduced-motion: reduce), (min-width: 768px) and (max-width: 959px) and (prefers-reduced-motion: reduce)" srcset="./assets/still-palette-full-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still-palette-full.svg">
  <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/palette-full-mobile.svg">
  <img src="./assets/palette-full.svg" width="100%" alt="选中第 2、4、6 色，仍导出完整八色。">
</picture>

整套导出时，勾不勾选都保留八色。若两种用途都很常见，我会把操作分成「导出整组」和「导出所选」。

</details>

[看这道例题怎么写进 PRD](https://github.com/tuanzaai/product-prd#从竞品观察到导出规则)

## AI 配乐 · 设计练习

**鼓点再密一点，这句吉他能留下吗？** 我把编辑范围拆成时间和乐器。圈出第 5、6 小节，只改鼓轨，让两版配乐从同一拍开始试听。

<picture>
  <source media="(max-width: 659px) and (prefers-reduced-motion: reduce), (min-width: 768px) and (max-width: 959px) and (prefers-reduced-motion: reduce)" srcset="./assets/still-sampler-mobile.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still-sampler.svg">
  <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/sampler-mobile.svg">
  <img src="./assets/sampler.svg" width="100%" alt="无声示意。八小节里，黄色尖角标出第 5、6 小节新增的鼓点。吉他与贝斯不变。">
</picture>

<details>
<summary>为什么要多听前后一小节？</summary>

从第 4 小节听到第 7 小节，检查新鼓点接得顺不顺，吉他、贝斯和前后两小节有没有跟着变。最后撤销一次，确认原片段和时间轴都能恢复。上图是无声的交互示意。

</details>

## 文章与工具

我也写文章、拍短片。给一篇 AI 短片教程改标题时，我把工具分工写清了，却删掉了最让人好奇的那个「为什么」。

- [标题更具体，怎么反而不想点了？](https://github.com/tuanzaai/ai-headline-guide/blob/main/ITERATIONS.md)
- [如何写好标题](https://github.com/tuanzaai/ai-headline-guide)　检查标题答应读者的事，正文有没有做到。
- [Product Scout](https://github.com/tuanzaai/product-scout)　找同类产品，也看看刚冒头的开源项目。
- [browser-pilot](https://github.com/tuanzaai/browser-pilot)　让 Agent 在动手前先问清目标和交付方式。

<p>
<a href="https://github.com/tuanzaai/tuanzaai/issues/new">
  <picture>
    <source media="(max-width: 659px) and (prefers-reduced-motion: reduce), (min-width: 768px) and (max-width: 959px) and (prefers-reduced-motion: reduce)" srcset="./assets/still-letter-mobile.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/still-letter.svg">
    <source media="(max-width: 659px), (min-width: 768px) and (max-width: 959px)" srcset="./assets/letter-mobile.svg">
    <img src="./assets/letter.svg" width="100%" alt="欢迎聊 AI 产品经理岗位与项目合作。点击在 GitHub 公开留言。">
  </picture>
</a>
</p>

**陈团炜（团仔）· AI 产品经理**　我关注创作工具、模型评测和 Agent 应用。欢迎留下岗位或项目链接。留言公开可见，请勿填写私人联系方式。
