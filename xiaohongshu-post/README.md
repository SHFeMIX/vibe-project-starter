# 小红书图文素材清单

## 发布顺序

1. `assets/xhs-01-cover.png`  
   封面：别让项目长歪

2. `assets/xhs-02-pain.png`  
   痛点：项目能跑，但越改越乱

3. `assets/xhs-03-no-tech-bg.png`  
   卖点一：不需要技术背景

4. `assets/xhs-04-brainstorm-first.png`  
   卖点二：先聊需求，再选技术栈

5. `assets/xhs-05-ai-friendly.png`  
   卖点三：选择 AI 友好，而不是硬搬最佳实践

## 文件说明

- `.png` 文件：可直接上传小红书，尺寸均为 1200×1600。
- `.svg` 文件：源文件，可继续改字、改颜色、改布局。
- `preview.html`：在浏览器中预览整套图。
- `final-post.md`：可直接复制发布的正文、标题、置顶评论和标签。
- `svg2png.swift`：本地 SVG 转 PNG 脚本。修改 SVG 后可运行：

```bash
for f in xiaohongshu-post/assets/*.svg; do
  swift xiaohongshu-post/svg2png.swift "$f" "${f%.svg}.png"
done
```
