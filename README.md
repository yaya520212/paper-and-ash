# 纸上余烬 · Paper & Ash

> 划亮火柴，烧穿上一封信，在灰烬与火舌中露出下一段文字 —— WebGL + Canvas 实时燃烧信纸交互。

**🔗 在线体验 / Live Demo**: https://yaya520212.github.io/paper-and-ash/

![Paper and Ash Preview](preview/cover.png)

## 玩法与亮点

- **点击即燃**：在纸面任意位置点击或轻触即可点火；按住拖动可同时划出多个火头，相遇时融合成不规则焦洞。
- **四色火焰循环**：四封英文短信依次以紫、蓝、绿、暖红四种火色烧穿呈现，右上角可随时重置。
- **WebGL + Canvas 混合渲染**：纸纤维纹理、火柴与飘散灰屑由 Canvas 绘制，火焰与焦边由 WebGL 实时合成（不支持 WebGL 时自动降级为 Canvas）。
- **制作笔记**：详见 [`docs/making-of.md`](docs/making-of.md)。
