# 礼序控台移动端版

这是一个适合直接上传到 GitHub 的静态网页仓库模板，已经按 **GitHub Pages** 方式整理好。

## 仓库包含内容

- `index.html`：主程序入口（已把你的单文件程序整理为站点首页）
- `.github/workflows/deploy-pages.yml`：自动部署到 GitHub Pages
- `.nojekyll`：避免 GitHub Pages 用 Jekyll 改写静态文件
- `docs/上传到GitHub步骤.md`：上传与发布步骤
- `docs/二次修改说明.md`：后续自己改内容时的说明
- `scripts/preview.sh` / `scripts/preview.bat`：本地快速预览

## 建议仓库名

- `mobile-console`
- `wedding-host-mobile-console`
- `liyuxu-mobile-console`

## 本地预览

### macOS / Linux

```bash
bash scripts/preview.sh
```

### Windows

```bat
scripts\preview.bat
```

然后打开浏览器访问：

```text
http://localhost:8080
```

## 上传到 GitHub

按 `docs/上传到GitHub步骤.md` 操作即可。

## 发布方式

仓库已经带好 GitHub Pages 工作流：

- 推送到 `main` 分支后自动触发部署
- 部署完成后会生成 GitHub Pages 链接

## 许可

默认使用 MIT License。
