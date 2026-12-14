# 学术个人主页（GitHub Pages）

参考香港中文大学（深圳）数据科学学院（SDS）/ 人工智能学院（SAI）教授个人主页风格的纯静态学术主页，无构建依赖，修改 HTML/CSS 后推送即可生效。

## 页面结构

- 顶部信息：姓名、职称、所属单位、邮箱与常用链接、照片占位
- 个人简介：简介段落、教育背景、研究兴趣
- 研究方向：三个研究方向占位（标题 + 说明）
- 论文发表：编号论文列表，作者加粗本人，含 PDF / Code / BibTeX 链接
- 教学：课程列表、招生信息、荣誉与服务
- 联系方式：邮箱、办公室、地址、外部链接

## 部署步骤

1. 在 GitHub 新建仓库，命名为 `你的用户名.github.io`。
2. 将本目录所有文件推送到 `main` 分支：

   ```bash
   git init
   git add .
   git commit -m "init: academic homepage"
   git branch -M main
   git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
   git push -u origin main
   ```

3. 仓库 **Settings → Pages**，Source 选 `Deploy from a branch`，Branch 选 `main` / `(root)`，保存。
4. 访问 `https://你的用户名.github.io`。

## 需要替换的占位内容

| 关键词 | 说明 |
| --- | --- |
| `你的名字` / `Your Name` | 姓名 |
| `助理教授` / `Assistant Professor` | 职称或身份（学生可改为博士研究生等） |
| `数据科学学院` / `School of Data Science` | 所属院系 |
| `yourname@cuhk.edu.cn` | 邮箱 |
| `道远楼 XXXX 室` | 办公室 |
| 教育背景、研究方向、论文列表 | 按真实经历替换（当前为示例占位） |
| 课程列表、招生信息、荣誉与服务 | 按真实情况替换 |
| `yourname` / `#` 链接 | GitHub、Google Scholar、ORCID、CV、论文 PDF 等 |
| `avatar.jpg` | 把照片保存到同目录，并将 `.portrait-placeholder` 替换为 `<img>` |

## 文件说明

- `index.html` — 页面结构
- `styles.css` — 学术风格样式（衬线标题、细线分隔、紫金点缀）
- `script.js` — 导航吸顶阴影与当前章节高亮
- `.nojekyll` — 跳过 Jekyll 构建

## 本地预览

直接双击打开 `index.html`，或在目录下运行 `python -m http.server` 后访问 `http://localhost:8000`。
