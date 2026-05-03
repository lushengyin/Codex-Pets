# Codex Pets

这里收集可以在 Codex Desktop 里使用的自定义宠物。

## 噜噜 Lulu

![噜噜状态预览](assets/lulu-contact-sheet.png)

`噜噜` 是一只圆滚滚的黄色小河马伙伴：橙色大脸、橙色短裤，头顶戴着一顶小橙子帽。它已经被打包成 Codex 兼容的自定义宠物，目录在 `pets/lulu/`。

## 安装方式

把 `pets/lulu` 复制到本机 Codex 宠物目录：

```bash
mkdir -p ~/.codex/pets
cp -R pets/lulu ~/.codex/pets/
```

然后重启 Codex Desktop，在自定义宠物列表里选择 `噜噜`。

你也可以下载 `packages/lulu.zip`，解压到 `~/.codex/pets/`。最终目录应该长这样：

```text
~/.codex/pets/lulu/
├── pet.json
└── spritesheet.webp
```

## 仓库结构

```text
pets/lulu/
├── pet.json
└── spritesheet.webp

assets/
└── lulu-contact-sheet.png

packages/
└── lulu.zip
```

## 状态说明

噜噜使用 Codex 标准宠物雪碧图规格：8 列 x 9 行，每格 `192x208`。

| 行号 | 状态名 | 帧数 | 噜噜的动作 |
| --- | --- | ---: | --- |
| 0 | `idle` | 6 | 默认待机，轻微呼吸和眨眼。 |
| 1 | `running-right` | 8 | 向右跑。 |
| 2 | `running-left` | 8 | 向左跑。 |
| 3 | `waving` | 4 | 举起小手打招呼。 |
| 4 | `jumping` | 5 | 开心地小跳一下。 |
| 5 | `failed` | 8 | 失败或出错时的委屈哭哭表情。 |
| 6 | `waiting` | 6 | 等待中，带一点小幅度姿态变化。 |
| 7 | `running` | 6 | 托腮思考：眼睛向上看，小波浪嘴，手托在下巴下方。 |
| 8 | `review` | 6 | 同样是托腮思考，用于审阅或分析类状态。 |

说明：目前某些 Codex Desktop 版本会在模型思考时触发 `running`，而不是 `review`。所以噜噜把 `running` 和 `review` 都做成了托腮思考动作，确保思考时能显示正确表情。

## 文件规格

| 项目 | 值 |
| --- | --- |
| 图片格式 | WebP |
| 图像模式 | RGBA |
| 雪碧图尺寸 | `1536x1872` |
| 网格 | `8 x 9` |
| 单格尺寸 | `192x208` |
| 背景 | 透明 |
| 清单文件 | `pet.json` |
| 动画文件 | `spritesheet.webp` |

噜噜已通过 hatch-pet 流程校验：`0 errors / 0 warnings`。

## Credits

噜噜由用户提供的角色参考图转制成 Codex 数字宠物风格，并补齐了多状态动画。
