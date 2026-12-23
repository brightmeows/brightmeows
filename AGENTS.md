# AGENTS.md

本仓库是 GitHub profile 仓库：README.md 渲染在 github.com/brightmeows 个人主页，渲染前提是仓库名与用户名一致且仓库保持公开。

## 维护 README.md

README.md 正文为手写，更新目录直接编辑。目录只收录原创且公开的仓库：私有仓库访客不可见，fork 非本人作品。正文用简体中文，章节标题不用 emoji。

目录仓库的技术栈与版本用 shields.io 徽章，统一 twilight 配色（`labelColor=251a3c`、`color=d499fe`）：技术栈用带语言 logo 的静态 badge；有版本的项目在仓库名后挂版本徽章，取 crates.io、GitHub Release 或 GitHub Tag 动态端点，只有 tag 的用 tag 徽章，GitHub Release 发布顺序异常的项目加 `sort=semver`（如 `bms-table-fetch`）。GitHub 侧没有版本而 Codeberg 侧有版本时也要记录；Codeberg 目前只有镜像 tag，shields 的 gitea 徽章取不到，改用 dynamic/json 查其 tags API。

目录按领域分节：BMS 核心库与工具、BMS 数据与社区、Agent 技能与扩展、站点与独立库、环境配置；技能集仓库（`skills/<name>/SKILL.md`）统一归 Agent 技能与扩展，不按题材分散。无版本或版本小于 0.1 的软件项目归入顶层“开发中”一节并按领域分小节；已归档仓库留在“已归档”，有版本同样标记；`dotfiles`、`nvim-config`、`brightmeows.github.io` 这类非软件仓库不按版本规则迁移，留在环境配置或站点与独立库。`pi-meow-extensions` 的 npm 包在“npm 包”小节平铺，每包一枚带包名标签的 npm 版本徽章。

顶部视觉区依次为布丁日历、统计与常用语言并排、成就奖杯，三行同宽，三张卡片同高。统计卡和常用语言卡用 `twilight` 色板（`bg_color=251a3c` 等），奖杯用 `aura` 主题和四枚奖杯；奖杯卡依赖上游 README 列表里的公益镜像 `trophy.ryglcloud.net`，官方主站已停用。

布丁日历由 `.github/workflows/pudding.yml` 维护，每天 03:27 UTC 渲染并保留手动触发，上游固定 commit，主题为 `twilight`，只把 `pudding.gif` 和 `pudding.png` 推到 `pudding` 分支，README 引用该分支的 raw 地址。改主题、上游版本或布局时改工作流后手动触发 `gh workflow run pudding.yml`，并确认运行成功；`pudding` 分支只由工作流写入。公开仓库 60 天无仓库活动时 GitHub 可能停用 schedule，此时执行 `gh workflow enable pudding.yml` 恢复，手动触发也能补图。

更新流程：编辑并提交（Conventional Commits，简体中文正文），推送 main。

完成判据：`curl -sL https://github.com/brightmeows` 返回的 HTML 中出现本次改动的特征串（如新收录的仓库名）；改动顶部卡片、徽章或布丁工作流时，还要确认对应图片与徽章 URL 可访问、主页渲染正常，其中布丁工作流改动还需确认工作流运行成功。
