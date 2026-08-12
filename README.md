# Codex Skills

共享的 Codex skills 集合，来源于 WSL 的 `/home/zyh/.codex/skills`。

## 安装

```bash
git clone https://github.com/Fubuki233/codex-team-skills.git
cp -a codex-team-skills/skills/* ~/.codex/skills/
```

重启 Codex 后即可使用。每个 skill 的使用说明位于对应目录的 `SKILL.md`。

## 范围与来源

- 本仓库包含 12 个非系统 skills。
- Codex 内置的 `.system` skills 未纳入公开仓库。
- 部分目录包含独立的许可证或上游说明；使用和再分发时请遵守对应文件。
- 未附带许可证的目录不授予额外的再许可权。

## 更新

```bash
cd codex-team-skills
git pull
cp -a skills/* ~/.codex/skills/
```
