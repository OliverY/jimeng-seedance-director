# Jimeng Seedance Director

一个用于将“一句话创意”扩写为可直接用于即梦 Seedance 2.0 的电影级视频提示词的 Codex Skill。

## 功能概览

- 将简短需求扩展为结构化视频方案
- 先做偏好确认（时长、视觉风格等），再出完整内容
- 输出包含：
  - 整体说明
  - 分段提示词
  - 设定与风格细化
  - 完整可复制提示词
- 内置 Seedance 2.0 关键约束检查（入口选择、素材上限、时长、合规等）

## 适用场景

- 你只有一句想法，希望快速得到可执行提示词
- 需要武侠、广告、剧情、MV 等短视频分镜方案
- 需要参考图/视频/音频混合输入，并明确 `@素材` 用途

## 安装

将此目录复制到本地 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R jimeng-seedance-director ~/.codex/skills/
```

或直接同步：

```bash
rsync -a --delete ./jimeng-seedance-director/ ~/.codex/skills/jimeng-seedance-director/
```

安装后重启 Codex 生效。

## 使用方式

示例输入：

```text
帮我做一个10秒武侠对打视频，两个人戴斗笠披风，一个帅哥，一个美女。
```

Skill 会先追问关键偏好（如时长、视觉风格），然后输出可直接粘贴到 Seedance 2.0 的完整提示词。

## 目录结构

```text
jimeng-seedance-director/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── preference-options.md
    ├── prompt-templates.md
    └── seedance2-keypoints.md
```

## 维护建议

- 如 Seedance 平台规则更新，优先更新 `references/seedance2-keypoints.md`
- 如要调整输出风格，更新 `references/prompt-templates.md`
- 如要调整交互提问，更新 `references/preference-options.md`

## License

仅供学习与内部工作流配置参考，使用时请遵守即梦平台与相关内容合规要求。
