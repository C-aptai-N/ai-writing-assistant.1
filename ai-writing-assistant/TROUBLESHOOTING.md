# Vercel 部署问题排查指南

## 问题：构建失败 - 命令"vite build"退出，返回值为127

这个错误通常是因为 Vercel 无法找到或执行 Vite 命令。

## 解决方案

### 方案 1：更新 vercel.json（已完成）

我已经将 `vercel.json` 中的 `framework` 设置为 `null`，让 Vercel 自动检测。

### 方案 2：在 Vercel 中重新配置

1. **访问你的 Vercel 项目**
   - 打开 [vercel.com](https://vercel.com)
   - 进入你的项目

2. **进入项目设置**
   - 点击项目名称
   - 点击 **"Settings"** 标签

3. **修改构建设置**
   - 找到 **"Build & Development Settings"**
   - 修改以下设置：
     - **Build Command**: `npm run build`
     - **Output Directory**: `dist`
     - **Install Command**: `npm install`
   - 点击 **"Save"**

4. **重新部署**
   - 点击 **"Deployments"** 标签
   - 找到失败的部署
   - 点击右侧的 **"..."** 菜单
   - 选择 **"Redeploy"**

### 方案 3：检查 package.json

确保 `package.json` 中的脚本正确：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  }
}
```

如果构建仍然失败，尝试简化构建命令：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

### 方案 4：添加 .npmrc 文件

创建 `.npmrc` 文件以确保 npm 安装正确：

```
legacy-peer-deps=true
```

### 方案 5：使用 Vercel CLI 本地测试

如果你有 npm 环境，可以本地测试：

```bash
# 安装 Vercel CLI
npm install -g vercel

# 登录
vercel login

# 本地构建测试
npm install
npm run build

# 如果构建成功，再部署到 Vercel
vercel --prod
```

## 常见错误代码

- **127**: 命令未找到（通常是 Vite 没有正确安装）
- **1**: 构建过程中出现错误
- **2**: TypeScript 编译错误

## 查看详细错误日志

在 Vercel 中查看详细的构建日志：

1. 进入你的 Vercel 项目
2. 点击 **"Deployments"** 标签
3. 点击失败的部署
4. 滚动到 **"Build Logs"** 部分
5. 查看具体的错误信息

## 如果问题仍然存在

请提供以下信息：

1. **完整的错误日志** - 从 Vercel 的 Build Logs 中复制
2. **Vercel 项目设置截图** - Build & Development Settings 部分
3. **package.json 内容** - 确认依赖版本

## 快速修复步骤

1. ✅ 更新 vercel.json（已完成）
2. ⏭️ 在 Vercel 中重新配置构建设置
3. ⏭️ 重新部署项目
4. ⏭️ 查看构建日志确认成功

## 预期结果

成功部署后，你应该看到：

- ✅ 绿色的对勾标记
- ✅ "Build successful" 消息
- ✅ 可访问的网站 URL
- ✅ 所有页面正常加载

## 联系支持

如果以上方案都无法解决问题：

- Vercel 文档：[vercel.com/docs](https://vercel.com/docs)
- Vercel 社区：[github.com/vercel/vercel/discussions](https://github.com/vercel/vercel/discussions)
- Vercel 支持：[vercel.com/support](https://vercel.com/support)
