# 大模型榜单 · LLM Leaderboard（中文）

一页看懂主流大模型的**能力**和**性价比**：按 Artificial Analysis 智能指数排能力，按单任务成本找出“花同样的钱谁更强”的帕累托前沿。

**在线查看：https://ace2025001.github.io/model-ranking/**

## 功能

- **能力榜**：每个模型按最高档得分排序，逐档列出分数、单任务成本和首个答案延迟，最强档高亮。
- **性价比榜**：把每个模型的每一档当成一个“配置”，自动算出哪些配置在前沿上、哪些被支配，并给出“每多 1 分的边际成本”和更优替代。
- **厂商筛选**：一键只看 Anthropic、OpenAI、Google 或其他厂商；单看一家时会给出该厂各档的选用建议。
- **自选模型**：取消勾选你用不了的模型，前沿和支配关系只在剩下的模型里重算，选择保存在本机浏览器。
- **手机和深色模式**：窄屏自动切换为卡片布局，跟随系统深色模式。
- **新模型动态**：记录近期发布的新模型和是否已被收录。

## 数据来源与口径

完整说明见 **[排名依据](排名依据.md)**：数据来源、收录规则、指标含义、性价比算法，以及每期如何更新。简要来说：

- 分数：[Artificial Analysis](https://artificialanalysis.ai/)（AA）智能指数，目前为 v5.1.1 版，与 v5.0 及更早版本不可直接比较。
- 成本：AA 实测的按量计费 API 单任务成本（美元）；耗时为单任务耗时和首个答案延迟。
- 各档位数据取自 AA 的模型总榜和 Anthropic / OpenAI / Google 服务商页。AA 未测的写“未测”，没有的数据写“—”，不做编造或修正。
- 数据版权归 Artificial Analysis 及各原始来源所有，本项目只做整理和展示。重要决策前请以原始页面的最新数字为准。

## 性价比怎么算

如果存在另一个配置分数不低于它、成本也不高于它（且至少一项严格更好），它就被“支配”，没有理由选它；没被支配的配置构成“前沿”。前沿上相邻两个配置之间，成本增量 ÷ 分数增量就是“每多 1 分的边际成本”，数值突然变大的地方就是拐点。

这套比较只适用于较难的任务；简单任务上各模型分数趋同，单价和速度更重要。

## 更新频率

跟随 AA 数据变化不定期更新，每期的变化写在页面顶部“本期变化”里。

## 本地打开

整个页面是一个自包含的 `index.html`，没有后端，也不需要构建：下载后直接用浏览器打开即可。数据都在文件内的 `const M=[...]` 数组里。

## 参与贡献

欢迎提 Issue 指出数据错误或建议新功能，也欢迎直接提 Pull Request。更新数据的步骤、数据格式和规则见 [排名依据](排名依据.md) 的“每期更新”一节。

## 许可证

代码以 [MIT 许可证](LICENSE) 发布。榜单中的分数、成本等数据来自 Artificial Analysis 及页面列出的原始来源，版权归原方所有，不在 MIT 许可范围内。

---

**English:** A Chinese-language, single-file leaderboard of major LLMs, ranking capability by the Artificial Analysis Intelligence Index and finding the cost–performance Pareto frontier from per-task cost. Live at https://ace2025001.github.io/model-ranking/. Code is MIT-licensed; all benchmark data belongs to Artificial Analysis and the cited sources.
