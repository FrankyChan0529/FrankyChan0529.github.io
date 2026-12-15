# 陈凡琦 Franky Chan — 学术个人主页

香港中文大学（深圳）数据科学学院 DSBDT 专业本科生的个人主页，纯静态站点，无构建依赖，托管于 GitHub Pages。

- 仓库：<https://github.com/FrankyChan0529/FrankyChan0529.github.io>
- 在线地址：<https://frankychan0529.github.io/>

## 页面结构

- 顶部信息：姓名、身份（本科生）、所属院系、邮箱与 GitHub 链接、照片占位
- 个人简介：简介、教育背景、研究兴趣（大语言模型架构、可写记忆、AI Agent、Harness、多模态表示）
- 研究方向（均由展示项目对应整理）：
  - 大语言模型架构与可写记忆 → LLM Arch Research
  - AI Agent 与 Harness → LLM Canvas
  - 多模态表示学习 → Music Recommendation Based on ViT
- 项目：展示三项最新成果（与 git 提交无关）
  - **LLM Arch Research** — 最新论文定性结论：槽位记忆准确率可由写入端碰撞/溢出统计预测，768 槽盲测 4/4 通过，价值在确定性寻址与可审计写入统计
  - **LLM Canvas** — 产品功能：画布与 DAG 执行、五厂商网关与 10 个 MCP 工具、三档沙箱与审批门禁、Windows 桌面启动器
  - **Music Recommendation Based on ViT** — 实验提升：验证集 top-1 从 46.5% 提升至 79.7%（+33.2pp），top-3 最高 94.1%
- 联系方式：邮箱、GitHub

以下板块当前暂无内容，已在 `index.html` 中用 HTML 注释隐藏，后续补充时解除注释即可恢复：

- 论文发表 `#publications`
- 教学与招生 `#teaching`
- 荣誉与服务 `#awardsTitle`
- 外部链接（Google Scholar / ORCID / CV）
- 办公室与地址

## 更新与发布

修改后在项目目录执行：

```bash
git add -A
git commit -m "..."
git push
```

推送后 GitHub Pages 会自动重新构建。

## 待补充占位

| 关键词 | 说明 |
| --- | --- |
| `avatar.jpg` | 把照片放到同目录，并将 `figure.portrait` 内的 `.portrait-placeholder` 替换为 `<img src="avatar.jpg" alt="陈凡琦的照片">` |
| 论文 / 教学 / 荣誉 | 解除对应 HTML 注释并替换示例内容 |
| 外部链接 `#` | Google Scholar、ORCID、CV 等 |

## 文件说明

- `index.html` — 页面结构
- `styles.css` — 学术风格样式（衬线标题、细线分隔、紫金点缀）
- `script.js` — 导航吸顶阴影与当前章节高亮
- `.nojekyll` — 跳过 Jekyll 构建

## 本地预览

直接双击打开 `index.html`，或在目录下运行 `python -m http.server` 后访问 `http://localhost:8000`。
