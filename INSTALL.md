# Installation

将整个目录克隆或复制到支持 Agent Skills 的宿主技能目录：

```bash
git clone https://github.com/<YOUR_ACCOUNT>/patent-prior-art-search.git \
  <HOST_SKILLS_DIR>/patent-prior-art-search
```

确保最终结构包含：

```text
<HOST_SKILLS_DIR>/patent-prior-art-search/SKILL.md
```

然后按宿主要求刷新、重启或重新扫描 Skills。

完整查新需要联网访问专利数据库或 Web Search。

可选验证：

```bash
skills-ref validate ./patent-prior-art-search
```
