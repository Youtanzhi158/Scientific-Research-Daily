# Scientific Research Daily

这个仓库用于保存每天的科研工作日记，重点记录读论文、实验想法、问题和后续计划。

## 目录建议

- `Read/`: 每日读论文记录、阅读笔记和阶段性总结。
- `Paper/`: 论文 PDF、BibTeX、截图或和论文直接相关的材料。
- `templates/`: 记录模板。

## 每天推荐流程

1. 从模板创建当天记录，例如：

   ```powershell
   Copy-Item templates\daily-note.md Read\2026-05-27.md
   ```

2. 写完后查看改动：

   ```powershell
   git status
   ```

3. 提交并同步到 GitHub：

   ```powershell
   git add Read Paper README.md templates
   git commit -m "docs: add 2026-05-27 research note"
   git push
   ```

4. 如果换了电脑或远程有更新，先拉取：

   ```powershell
   git pull
   ```

## 记录建议

- 每天一个 Markdown 文件，文件名用 `YYYY-MM-DD.md`。
- 论文记录尽量写清楚：读了什么、解决什么问题、核心方法、实验结论、自己的疑问。
- 不确定的想法也可以记录，之后再回头整理。
