# 开发笔记

这里放开发笔记的正文和索引。主页只展示标题、项目名和 GitHub 链接，正文都在本目录。

## 命名

- 文件名：`NNN-slug.md`，例如 `001-stm32-first-light.md`、`002-yolo-on-edge.md`。
- `NNN` 是三位编号，从 `001` 开始，按顺序递增；不补空号，也不复用旧编号。
- `slug` 用小写英文和短横线，保持简短、可读。
- 正文第一行用 `# 标题`，和主页上的大标题保持一致。

## 主页追加一条

新笔记**一律插在主页 NOTE 00 上方**，按编号升序排列；NOTE 00 是永久置底占位，不要移动、删除或改编号。

```html
<li class="note">
  <span class="note-index">NOTE 01</span>
  <div class="note-copy">
    <h3>标题</h3>
    <p class="note-sub">项目名 · <a href="https://github.com/你的账号/仓库">GitHub ↗</a></p>
  </div>
</li>
```

新增一条笔记的完整顺序：

1. 在 `notes/` 新建 `NNN-slug.md`。
2. 更新下面的索引表，按编号升序插入一行。
3. 在 `index.html` 的 `#notes` 列表里、NOTE 00 上方插入对应的 `<li>`。
4. 本地检查深色/浅色、手机宽度和无 JS 情况下列表仍可读。

## 索引

| 编号 | 标题 | 项目 |
| --- | --- | --- |
| 002 | 从一次蓝屏到可用工具：Lidless 内屏熄屏开发记录 | [Lidless](https://github.com/Yang-YTY123/screen-off-keep-awake) |
| 001 | 从选模型到裸机自举：ASR Transcriber 开发记录 | [ASR Transcriber](https://github.com/Yang-YTY123/asr-transcriber) |
| 00 | 阿杨咕咕中...（置底占位，不是正文文件） | 下一个项目 |

> NOTE 00 是永久置底占位，不登记为正文文件；新笔记从 001 开始，插在索引上方。
