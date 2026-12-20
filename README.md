# 鱼类增养殖学 · 题库工作台

把《鱼类增养殖学期末背诵手册》做成一个打开即用的刷题页面：**48 道背诵题 + 15 道课堂选择题，共 63 题**，答案可折叠、错题自动记、支持随机抽题和打印。

## 怎么用

1. 下载 `题库工作台.html`，双击用浏览器打开（Chrome / Edge / 手机浏览器都行）。
2. 按单元、题型筛选；每题先自己回答，再点「看答案」对照。
3. 点「会了」记为掌握，点「不会」进错题本；筛选「只看错题」集中突破。
4. 点「随机 10 题」做一组限时练习；点「打印本页」导出纸质版（打印时答案自动全部展开）。

进度存在本机浏览器里，换设备不同步。

## 内容来源

- 题目与答案：`鱼类增养殖学期末背诵手册.docx`（927 鱼类增养殖学，按课程课件整理）
- 覆盖：知识单元一 绪论、二 主要养殖鱼类生物学、六 鱼类的人工繁殖（含第四节 孵化）、七 鱼苗鱼种培育、八 鱼类的养殖（天然水域、稻田养鱼）

## 用到的开源 Skill

本仓库的 `SKILL.md` 按 Anthropic 官方 Agent Skills 规范组织（frontmatter `name` + `description`，正文分「何时用 / 输入输出 / 步骤 / 硬性要求 / 常见坑」）。参考的开源仓库：

| 仓库 | Star（2026-12 快照） | 用途 |
| --- | ---: | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 约 353k | 可组合的软件工程 skill，强调写清触发条件与硬性要求 |
| [obra/superpowers](https://github.com/obra/superpowers) | 约 341k | 需求澄清 → 计划 → 实现 → 验证的流程，本 skill 的自检环节取自这里 |
| [anthropics/skills](https://github.com/anthropics/skills) | 约 210k | 官方 skill 结构范本，frontmatter 与分节写法直接对齐 |

Star 数会随时间变化，以上为建仓时的快照。各仓库许可证不同，复用其代码前请自行确认 LICENSE。

## 仓库结构

```
题库工作台.html                          单文件应用，直接打开即用
index.html                              跳转页，方便 GitHub Pages 访问
skills/question-bank-workbench/SKILL.md 可复用的 skill
```
