# MultiPublish v0.1.65

相对 v0.1.64 的小版本修复。

**安装包**：`MultiPublish-Setup-0.1.65.exe`（Windows x64，约 119 MB）

---

## 修复：账号列表面板无法滚动，下方账号看不到

**问题**：账号管理页左侧列表在账号数量较多时（例如 10 个以上快手/视频号账号），超出一屏的账号被直接裁切，且没有滚动条，完全无法访问下方账号。

**根因**：账号面板外层 `.accounts` 容器设了固定高度并 `overflow:hidden`，但左侧 `.account-side` 与 `.account-list` 均无高度约束、也没有 `overflow-y:auto`，内容超出后直接被裁剪。此外 antd `Sider` 内部有一层 `.ant-layout-sider-children` 包裹，若它不是 flex 容器，列表区的 `flex:1` 也不会生效。

**修复**：
- `.account-side` 改为 flex 纵向布局 + 高度约束（`height:100%` / `min-height:0` / `overflow:hidden`）
- 补齐 `.ant-layout-sider-children` 的 flex 纵向布局，让列表区能正确占满剩余高度
- `.account-list` 设置 `flex:1` + `min-height:0` + `overflow-y:auto`，并加 8px 自定义滚动条与 `scrollbar-gutter:stable`，滚动时内容不跳动

**验证**：用 Chrome 无头浏览器复刻真实 DOM 结构（antd Sider 层级）并注入项目真实 CSS，模拟 18 个账号做修复前/后对照：

| 指标 | 修复前 | 修复后 |
|---|---|---|
| 账号面板高度 | 1659px（撑出视口） | 557px（限制在可视区） |
| 列表 `overflow-y` | `visible` | `auto` |
| 滚动条 | 无 | 有 |
| 列表内容高 / 可视高 | 1575 / 1575（不可滚动） | 1813 / 473（可滚动） |
| 滚到底后第 18 个账号 | 视口外看不到 | 完整可见 |

修复前只能看到 7 个账号，修复后可滚动访问全部 18 个账号，“添加账号”按钮保持固定。

---

完整提交记录见 [v0.1.64...v0.1.65](https://github.com/whut09/MultiPublish/compare/v0.1.64...v0.1.65)。
