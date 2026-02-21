# GitHub PR 提交完整方案

## 一、准备工作
 
### 1.1 Fork 与克隆仓库

```bash
# 1. 在GitHub上Fork目标仓库到自己的账号下

# 2. 克隆自己的Fork到本地
git clone https://github.com/你的用户名/仓库名.git
cd 仓库名

# 3. 添加上游仓库（原始仓库）作为远程源
git remote add upstream https://github.com/原始作者/仓库名.git

# 4. 验证远程仓库配置
git remote -v
# 应该显示 origin（你的Fork）和 upstream（原始仓库）
```

### 1.2 保持同步（关键步骤）

```bash
# 在开始工作前，确保本地main分支是最新的
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

## 二、创建功能分支

### 2.1 分支命名规范

| 类型    | 命名格式            | 示例                                 |
| ----- | --------------- | ---------------------------------- |
| 新功能   | `feature/功能描述`  | `feature/user-authentication`      |
| Bug修复 | `fix/问题描述`      | `fix/login-timeout-issue`          |
| 文档更新  | `docs/文档内容`     | `docs/api-reference-update`        |
| 性能优化  | `perf/优化内容`     | `perf/database-query-optimization` |
| 重构    | `refactor/重构内容` | `refactor/simplify-auth-logic`     |

### 2.2 创建并切换分支

```bash
# 基于最新的main分支创建功能分支
git checkout -b feature/your-feature-name

# 开始编码工作...
```
## 三、开发过程中的Git操作
### 3.1 提交规范（Conventional Commits）
```plain

<type>(<scope>): <subject>

<body>

<footer>
```
**常用Type**：
* feat: 新功能
* fix: Bug修复
* docs: 文档更新## # ## 
* style: 代码格式调整（不影响功能）
* refactor: 代码重构
* perf: 性能优化
* test: 测试相关
* chore: 构建/工具相关

**示例**：

```bash
git commit -m "feat(auth): add OAuth2 login support

- Implement Google OAuth2 authentication
- Add user session management
- Update environment variables template

Closes #123"
```
### 3.2 保持提交历史整洁
```bash
# 如果main分支有更新，rebase你的分支
git fetch upstream
git rebase upstream/main

# 如果有冲突，解决后继续
git rebase --continue

# 强制推送到你的Fork（因为是rebase）
git push origin feature/your-feature-name --force-with-lease
```
## 四、推送与创建PR
### 4.1 推送到远程
```bash
# 首次推送
git push -u origin feature/your-feature-name

# 后续推送
git push
```
### 4.2 在GitHub上创建PR
**步骤**：
1. 访问你的Fork仓库页面
2. 点击 "Compare & pull request" 按钮
3. 选择正确的base仓库和分支（通常是原仓库的main分支）
4. 填写PR信息

## 五、PR 描述模板
### 5.1 标准PR模板（Markdown格式）

## 描述
&lt;!-- 清晰描述这个PR做了什么 --&gt;
简要说明这个PR的目的和主要改动。

## 关联Issue
&lt;!-- 使用关键词自动关闭相关Issue --&gt;
- Fixes #123
- Closes #456
- Relates to #789

## 变更类型
&lt;!-- 在相关选项前打勾 --&gt;
- [ ] 🐛 Bug修复 (非破坏性变更，修复一个问题)
- [ ] ✨ 新功能 (非破坏性变更，添加功能)
- [ ] 💥 破坏性变更 (会导致现有功能无法工作的修复或功能)
- [ ] 📚 文档更新
- [ ] 🎨 代码重构
- [ ] ⚡ 性能优化
- [ ] ✅ 测试添加或修正

## 测试
&lt;!-- 描述如何测试这些变更 --&gt;
- [ ] 本地测试通过
- [ ] 添加了单元测试
- [ ] 添加了集成测试
- [ ] 手动测试步骤：
  1. ...
  2. ...

## 截图（如适用）
&lt;!-- UI变更需要提供截图 --&gt;
![描述](图片链接)

## 检查清单
- [ ] 代码遵循项目的编码规范
- [ ] 所有测试通过
- [ ] 文档已更新（如需要）
- [ ] 提交信息符合规范
- [ ] 分支已rebase到最新的main分支

## 其他信息
&lt;!-- 任何需要reviewer知道的额外信息 --&gt;

## 六、PR 最佳实践
### 6.1 PR大小控制
* 理想大小：200-400行代码变更
* 最大限制：不超过1000行
* 拆分原则：一个PR只解决一个问题

### 6.2 代码审查准备

```bash
# 自我审查清单
# 1. 代码是否可读？
# 2. 是否有不必要的注释或调试代码？
# 3. 测试是否充分？
# 4. 文档是否同步更新？