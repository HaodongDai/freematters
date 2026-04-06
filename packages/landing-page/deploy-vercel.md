# Deploy doc-app to Vercel

Monorepo `packages/doc-app/`（Vite React SPA）通过 Vercel GitHub Integration 部署。

Fork 仓库：`HaodongDai/freematters`

---

## 1. 代码配置

### 1.1 修改 Vite base path

**文件**: `packages/doc-app/vite.config.ts`

```ts
export default defineConfig({
  base: "/",  // 部署到域名根路径（原来是 "/apps/doc_app_mock/"）
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@": resolve(__dirname, "src"),
    },
  },
});
```

### 1.2 创建 `vercel.json`（仓库根目录）

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "buildCommand": "npm run build -w packages/doc-app",
  "outputDirectory": "packages/doc-app/dist",
  "installCommand": "npm ci",
  "framework": "vite",
  "ignoreCommand": "git diff HEAD^ HEAD --quiet -- packages/doc-app/",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

| 字段 | 说明 |
|------|------|
| `buildCommand` | 只构建 doc-app workspace |
| `outputDirectory` | Vite 默认输出到 `dist/` |
| `installCommand` | 安装整个 monorepo 依赖（workspace 互相依赖） |
| `framework` | 告诉 Vercel 使用 Vite 优化 |
| `ignoreCommand` | 仅 `packages/doc-app/` 有变更时才触发构建 |
| `rewrites` | SPA 路由回退 — 所有路径都指向 `index.html` |

### 1.3 创建 `.vercelignore`（仓库根目录）

```
packages/freeflow/
packages/codoc/
packages/bridge/
.github/
.superpowers/
```

排除无关文件，加速 Vercel 文件上传。

### 1.4 更新根 `package.json` build script

```diff
- "build": "npm run build -w packages/freeflow && npm run build -w packages/codoc",
+ "build": "npm run build -w packages/freeflow && npm run build -w packages/codoc && npm run build -w packages/doc-app",
```

确保 CI 也验证 doc-app 构建。

### 1.5 禁用 Fork 中不可用的 CI jobs

**文件**: `.github/workflows/ci.yml`

删除 `claude` 和 `integration` 两个 job（它们依赖 `CLAUDE_CODE_OAUTH_TOKEN`，fork 仓库没有这个 secret）。保留 `lint` 和 `test` job。

---

## 2. Vercel Dashboard 设置

### 2.1 Import 仓库

1. 登录 [vercel.com](https://vercel.com) → **Add New → Project**
2. 选择 GitHub，Import **`HaodongDai/freematters`**
3. **Root Directory**: 保留为 `/`（仓库根目录，**不要**设为 `packages/doc-app`）
4. **Framework Preset**: Vite
5. Build Settings 留空 — Vercel 自动读取根目录 `vercel.json`
6. 点击 **Deploy**

### 2.2 配置 Git Integration

进入 Project → **Settings → Git**:

- **Production Branch**: `main`
- **Automatic Deployments**: 开启
- PR preview deployments: 按需开启

### 2.3 配置自定义域名（域名下来后）

进入 Project → **Settings → Domains**:

1. 输入域名（例如 `app.yourdomain.com`）
2. 按 Vercel 提示配置 DNS：
   - **子域名**: CNAME → `cname.vercel-dns.com`
   - **根域名**: A 记录 → `76.76.21.21`
3. Vercel 自动配置 SSL

> 域名还没下来时，直接用 Vercel 分配的 `*.vercel.app` 域名访问。

---

## 3. 验证

### 本地构建测试

```bash
npm run build -w packages/doc-app
npx serve packages/doc-app/dist
# 访问 http://localhost:3000 确认页面正常
```

### 部署验证

1. Push 代码到 `main` 分支
2. 在 Vercel Dashboard 查看构建日志
3. 访问 Vercel 分配的 `.vercel.app` 域名
4. SPA 路由：导航到子路由后刷新浏览器，确认不会 404

### ignoreCommand 验证

修改非 doc-app 文件并 push，确认 Vercel **不会**触发新部署。

---

## 4. 文件清单

| 文件 | 操作 | 说明 |
|------|------|------|
| `packages/doc-app/vite.config.ts` | 修改 | `base: "/"` |
| `vercel.json` (root) | 新建 | Monorepo 部署配置 + SPA rewrites |
| `.vercelignore` (root) | 新建 | 排除无关包 |
| `package.json` (root) | 修改 | build script 加入 doc-app |
| `.github/workflows/ci.yml` | 修改 | 删除 `claude` 和 `integration` jobs |

---

## 5. 注意事项

### demos/ 不受影响

`packages/doc-app/demos/` 有自己独立的 Vercel 项目（通过 CLI 部署），与根目录的 GitHub Integration 是两个不同的 Vercel 项目，互不干扰。

### ignoreCommand 首次部署

首次部署时没有 `HEAD^`，`git diff` 会报错。Vercel 在这种情况下默认执行构建，无需担心。

### 构建失败排查

```bash
# 本地先跑一遍 TypeScript 检查
cd packages/doc-app && npx tsc -b
```
