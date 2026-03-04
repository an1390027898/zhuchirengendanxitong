# 上传到 GitHub 步骤

## 1. 新建仓库

在 GitHub 新建一个空仓库，建议不要勾选自动生成 README（因为这里已经带好了）。

## 2. 上传全部文件

把本目录里的所有文件上传到仓库根目录。

## 3. 确认默认分支

确保默认分支是：

```text
main
```

## 4. 等待自动部署

仓库已经带有 GitHub Pages 工作流，推送后会自动在 Actions 里运行。

## 5. 打开 Pages

在仓库：

- `Settings`
- `Pages`

把发布方式设为：

```text
GitHub Actions
```

## 6. 打开你的网站

部署完成后，GitHub 会生成一个 Pages 地址，通常类似：

```text
https://你的用户名.github.io/你的仓库名/
```
