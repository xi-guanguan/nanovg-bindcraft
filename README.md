# NanoVG BindCraft - AI 辅助矢量绘图自学课程

基于 UrhoX 引擎 NanoVG 绑定的矢量绘图技能训练课程。

## 课程体系

通过 8 个风格大关（L1-L8）+ 图形基础（LG1-LG6），系统训练 NanoVG 矢量绘图能力。

每个课题采用**迭代式自学**：实现 → 截图评分（8维度）→ 修改 → 重新评分，直到 >= 4.50/5 达标。

## 仓库结构

```
nanovg-bindcraft/
├── docs/
│   └── bindcraft.md                    # 课程主文档（大纲+技巧库索引+评分标准+学习日志）
│
├── techniques/                         # 技法手册（6篇）
│   ├── nanovg-技法-01-总览与方法论.md
│   ├── nanovg-技法-02-参数阈值速查.md
│   ├── nanovg-技法-03-UI组件渲染管线.md
│   ├── nanovg-技法-04-游戏风格渲染管线.md
│   ├── nanovg-技法-05-2.5D渲染工具库.md
│   └── nanovg-技法-06-踩坑速查表.md
│
├── lessons/                            # 课题代码（毕业版）
│   ├── L3-01/casual-menu.lua           #   休闲游戏主界面
│   ├── L3-02/rpg-panel.lua             #   卡通RPG对话框+背包
│   ├── L3-03/rhythm-hud.lua            #   极简音游HUD
│   ├── L4-02/spellbook.lua             #   魔法书/技能树面板
│   ├── LG1-01/flat-game-icons.lua      #   魔法药水瓶图标
│   ├── LG2-01/chibi-characters.lua     #   猫头鹰守护者角色
│   └── LG3-01/four-seasons-trees.lua   #   魔法森林夜景
│
├── lib/                                # 毕业函数库（评分>=4.50准入）
│   ├── textures.lua                    #   hash/纤维/狐斑/皮革颗粒/划痕
│   └── README.md                       #   准入规则
│
├── CONTRIBUTING.md                     # Push规范
└── README.md                           # 本文件
```

## 已完成课题

| 课题 | 内容 | 分数 | 轮次 | 代码 |
|------|------|------|------|------|
| L1-01 | 商业级圆角按钮 | 4.50 | 7轮 | 待补 |
| L2-01 | 卡片组件（阴影层级） | 4.50 | 7轮 | 待补 |
| L2-02 | 商业级输入框组件 | 4.51 | 7轮 | 待补 |
| L3-01 | 休闲游戏主界面（糖果色） | 4.51 | 6轮 | [casual-menu.lua](lessons/L3-01/casual-menu.lua) |
| L3-02 | 卡通 RPG 对话框+背包 | 4.50 | 21轮 | [rpg-panel.lua](lessons/L3-02/rpg-panel.lua) |
| L3-03 | 极简音游 HUD | 4.51 | 4轮 | [rhythm-hud.lua](lessons/L3-03/rhythm-hud.lua) |
| LG1-01 | 魔法药水瓶（图标） | 4.51 | 7轮 | [flat-game-icons.lua](lessons/LG1-01/flat-game-icons.lua) |
| LG2-01 | 猫头鹰守护者（角色） | 4.51 | - | [chibi-characters.lua](lessons/LG2-01/chibi-characters.lua) |
| LG3-01 | 魔法森林夜景（场景） | 4.50 | - | [four-seasons-trees.lua](lessons/LG3-01/four-seasons-trees.lua) |
| L4-01 | 中世纪 RPG 背包（拟物） | 4.52 | 4轮 | 待补 |
| L4-02 | 魔法书/技能树面板 | 4.50 | 10轮 | [spellbook.lua](lessons/L4-02/spellbook.lua) |

**统计**: 11 课题毕业，7 课题已归档代码，4 课题待补代码

## 核心方法论

- **截图验证法**: AI 无法看到渲染结果，必须依赖用户截图做真实评分
- **8 维评分**: 构图布局 / 配色对比 / 光影深度 / 质感材质 / 图标符号 / 排版文字 / 动效生命力 / 装饰细节
- **达标线**: 8 维均分 >= 4.50/5
- **毕业函数库**: 达标课题提炼可复用函数到 `lib/`，参数带 `[课题编号]` 阈值批注
