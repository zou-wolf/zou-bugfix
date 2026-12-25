# zou-bugfix

用于定位缺陷根因、评估影响范围、做最小修复并验证回归。技能文件位于 [`zou-bugfix/SKILL.md`](zou-bugfix/SKILL.md)。

## 在另一台电脑安装

把这句话发给 Codex：

> 请使用 `$skill-installer` 从 `https://github.com/zou-wolf/zou-bugfix/tree/main/zou-bugfix` 安装 `zou-bugfix`。

这是私有仓库。新环境需要使用有仓库读取权限的 GitHub 凭据。已有 Git 凭据时，可通过安装器的 `--method git` 方式拉取。

支持 `SKILL.md` 的其他 Agent 可克隆仓库，并把其中的 `zou-bugfix` 文件夹放到该 Agent 的技能目录。

```sh
git clone https://github.com/zou-wolf/zou-bugfix.git
```

## 使用示例

```text
$zou-bugfix 修复保存按钮点击后无响应，保留原有表单校验。
```
