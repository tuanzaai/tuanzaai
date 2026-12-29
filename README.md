<p align="center">
<a href="#代表项目">
  <picture>
    <source media="(max-width: 620px) and (prefers-color-scheme: dark)" srcset="./assets/cover-night-mobile.svg">
    <source media="(max-width: 620px)" srcset="./assets/cover-day-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-night.svg">
    <img src="./assets/cover-day.svg" width="100%" alt="陈团炜（团仔）· AI 产品经理。个人网站筹备中，点这里看代表项目。">
  </picture>
</a>
</p>

**陈团炜（团仔）· AI 产品经理**　欢迎交流岗位与项目合作。

我做 AI 创作工具和模型评测，也写文章、拍短片。拿到一个需求，我常问自己两件事。<br>
**哪些选择该留给人？怎么判断 AI 做对了？**

[代表项目](#代表项目)　[文章与工具](#文章与工具)　[**公开留言**](https://github.com/tuanzaai/tuanzaai/issues/new)

## 代表项目

<img align="right" width="19%" src="./assets/hydrogen.jpg" alt="用放大镜核对氢能工厂的图纸">

### [氢能可研报告助手](https://github.com/tuanzaai/hydrogen-feasibility-report-docs) · 模型评测

**年产 5000 吨，还是 8000 吨？**<br>
我用五组虚构资料测试报告助手。有一组材料里，同一个项目写了两个年产量。第一版把它们当成两个备选方案。改过提示词，第二版连两个数字都没留下。

<details>
<summary>对照两版原文，看我会怎么验收</summary>

- [第一版大纲](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/examples/3-规模冲突.md)写了「绿氢年产5000吨与8000吨方案比选待补充」。材料里只有互相矛盾的数字，没人提出要做方案比选。
- [第二版大纲](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/examples/v2-3-规模冲突.md)改成「技术路线与年产规模（待补充）」。读者已经看不出需要核对哪两个数。

下一轮我会检查三个细节。两个数字都在吗？分别出自哪份材料？有没有明确提醒读者核实？这套标准还需要复测。

</details>

[读版本复盘](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/ITERATIONS.md) · [查看原始复测记录](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/docs/evidence/阶段2-1/Prompt-V2真实复测.md)

---

<img align="right" width="20%" src="./assets/music.png" alt="团仔戴着耳机，手指按下两个鼓垫">

### AI 配乐 · 局部编辑设计

**只换几下鼓，能把这句吉他留下吗？**<br>
给视频配乐时，喜欢的常常是某一句。要是只想改动两秒，我希望能先圈出时间，再选鼓轨。试听时，两版从同一拍开始，吉他有没有被改，一听就知道。

<details>
<summary>试着把「只换鼓点」写成一道验收题</summary>

假设有一段八小节的配乐，只把第 5、6 小节的鼓点改得更密。

1. **听变化**　新鼓点合拍吗？切入和切出时听起来自然吗？
2. **听保留**　吉他和贝斯有没有跟着变，第 4、7 小节还跟原来一样吗？
3. **试撤销**　放弃新版后，原片段和时间轴能否完整恢复？

这道例题用来说明我的验收思路。

</details>

---

<img align="right" width="12%" src="./assets/palette.svg" alt="八张展开的色卡">

### [产品 PRD 推演](https://github.com/tuanzaai/product-prd) · Agent 工作流

**八种颜色选了三种，导出几种？**<br>
在这个示例里，分享完整配色要八种，交给设计师的可能只要选中的三种。我让工具先问清用途，再追问一种颜色都没选时该怎么办。等用户做了选择，再把规则写进验收条件。

[看同一个问题的三种推演方式](https://github.com/tuanzaai/product-prd#从竞品观察到导出规则)

## 文章与工具

- [标题更具体了，为什么反而没那么想点？](https://github.com/tuanzaai/ai-headline-guide/blob/main/ITERATIONS.md)　拿一篇 AI 短片教程的改稿，看看标题里少了哪一层好奇。
- [九章报告写到第六章失败，能只重跑这一章吗？](https://github.com/tuanzaai/hydrogen-feasibility-report-docs/blob/main/ITERATIONS.md#第六章失败之后)　一次真实的生成失败和恢复过程。
- [Product Scout](https://github.com/tuanzaai/product-scout)　找同类产品，也留意那些刚冒头的开源项目。
- [browser-pilot](https://github.com/tuanzaai/browser-pilot)　动手操作浏览器之前，先问清目标和交付格式。
- [如何写好标题](https://github.com/tuanzaai/ai-headline-guide)　逐条对照正文，检查标题答应读者的事有没有做到。

---

**招聘与合作**　欢迎交流 AI 产品经理岗位，尤其是创作工具、模型评测和 Agent 应用。也欢迎带着具体项目来聊。可以[在这里公开留言](https://github.com/tuanzaai/tuanzaai/issues/new)，附上岗位或项目链接。请勿填写私人联系方式。
