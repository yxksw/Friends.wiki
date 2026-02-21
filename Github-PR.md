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