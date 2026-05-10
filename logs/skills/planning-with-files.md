# planning-with-files 技能安装记录

- **安装时间**: 2026-05-10 13:05
- **来源**: https://github.com/OthmanAdi/planning-with-files
- **版本**: 2.37.0
- **安装工具**: `npx skills add OthmanAdi/planning-with-files --skill planning-with-files -g`

## 安装位置

| 位置 | 路径 | 说明 |
|------|------|------|
| 主目录 | `~\.agents\skills\planning-with-files\` | 通用技能源文件 |
| Claude Code | `~\.claude\skills\planning-with-files\` | 符号链接到主目录 |

## 核心文件

| 文件 | 大小 | 用途 |
|------|------|------|
| `SKILL.md` | 14.5 KB | 主技能指令 + hooks 配置 |
| `reference.md` | 8.3 KB | 参考文档 |
| `examples.md` | 4.7 KB | 使用示例 |
| `scripts/` | - | 辅助脚本 (init-session, check-complete, session-catchup) |
| `templates/` | - | 规划模板 |

## 工作原理

- **3 文件模式**: `task_plan.md`（任务计划）、`findings.md`（研究发现）、`progress.md`（进度跟踪）
- **2 操作规则**: 每 2 次浏览操作后保存研究发现
- **安全机制**: 基于 SHA256 校验的计划篡改检测（plan tampering detection）
- **会话恢复**: `session-catchup.py` 脚本支持 `/clear` 后的上下文恢复

## Hooks 行为

| Hook | 触发条件 | 行为 |
|------|----------|------|
| UserPromptSubmit | 每次用户输入前 | 检查计划完整性，显示计划状态 |
| PreToolUse | Write/Edit/Bash/Read/Glob/Grep | 读取当前计划的前 30 行 |
| PostToolUse | Write/Edit | 提示更新 progress.md |
| Stop | 会话结束前 | 运行 check-complete 脚本验证完成状态 |

## 使用方式

- **自动触发**: 当 Claude 检测到需要规划复杂任务时自动加载
- **手动调用**: 输入 `/planning-with-files`
- **/clear 后恢复**: 自动读取现有计划文件恢复上下文
