# 如何批量下载（How to download）

本仓库约 **1 GB**、250 个文件（论文 PDF、Supporting Information、补充视频与数据表格）。
下面几种方式**都不需要 GitHub 账号，也不需要登录**。

## 先看清要下什么

| 目录 | 内容 | 体积 |
| --- | --- | --- |
| `Photomemristor Papers - PDFs/` | 63 篇论文的纯 PDF，按三个方向分好 | 约 300 MB |
| `Photomemristor Papers - Full/` | 论文 + SI + 补充视频/数据，每篇一个文件夹 | 约 1.1 GB |
| `Photomemristor Papers - Full/1 - Системы зрения` | 视觉系统，80 个文件 | 约 400 MB |
| `Photomemristor Papers - Full/2 - Нейроморфные вычислители` | 神经形态计算，48 个文件 | 约 290 MB |
| `Photomemristor Papers - Full/3 - Прочие направления` | 其他方向，51 个文件 | 约 420 MB |
| 根目录 | 综述 PDF、汇总表格（`.xlsx`） | 约 20 MB |

只想要论文正文 → 用第 2 种方式（约 300 MB）；想要补充材料和视频 → 只能整仓拉取（第 1 或第 3 种）。

## 1. git clone（推荐：可续传、可增量更新）

```bash
git clone https://github.com/YeMu-star/photomemristors.git
cd photomemristors
```

只要最新版、不带历史：

```bash
git clone --depth 1 https://github.com/YeMu-star/photomemristors.git
```

以后作者更新了，只需 `git pull`，不会重新下载 1 GB。

## 2. 只要论文 PDF：稀疏检出（约 300 MB）

需要 git 2.25 以上：

```bash
git clone --filter=blob:none --no-checkout https://github.com/YeMu-star/photomemristors.git
cd photomemristors
git sparse-checkout init --cone
git sparse-checkout set "Photomemristor Papers - PDFs"
git checkout main
```

只想要某个方向，把 `set` 换成对应路径即可，例如：

```bash
git sparse-checkout set "Photomemristor Papers - Full/1 - Системы зрения"
```

## 3. 不装 git：直接下压缩包

网页方式：仓库页 → 绿色 **Code** 按钮 → **Download ZIP**。

直链（复制到浏览器或下载器即可）：

```
https://github.com/YeMu-star/photomemristors/archive/refs/heads/main.zip
https://github.com/YeMu-star/photomemristors/archive/refs/heads/main.tar.gz
```

命令行：

```bash
# curl
curl -L -o photomemristors.zip https://github.com/YeMu-star/photomemristors/archive/refs/heads/main.zip
```

```powershell
# Windows PowerShell
Invoke-WebRequest "https://github.com/YeMu-star/photomemristors/archive/refs/heads/main.zip" -OutFile photomemristors.zip
```

ZIP 里是原样文件，没有 `.git`，以后无法增量更新，断了要整包重下。

## 4. 只想要某一个子文件夹

用 [download-directory.github.io](https://download-directory.github.io/)，粘贴子目录链接，例如：

```
https://github.com/YeMu-star/photomemristors/tree/main/Photomemristor%20Papers%20-%20PDFs
```

## 5. 网络不稳时的续传技巧

`git clone` 本身不支持断点续传，但可以拆成先建仓库、再重复 fetch，已下载的对象会保留：

```bash
git init photomemristors && cd photomemristors
git remote add origin https://github.com/YeMu-star/photomemristors.git
git fetch --depth 1 origin main   # 中断了就再跑一次，会接着补
git checkout main
```

国内直连 github.com 可能较慢，可以把上述命令里的地址换成你的代理/镜像地址（镜像内容无法保证与官方一致，请自行甄别）。

## 常见问题

- **ZIP 和 clone 有什么区别？** clone 保留 git 历史、能 `git pull` 增量更新；ZIP 只是一次性快照。
- **磁盘要留多少？** ZIP 约 1 GB，解压后约 1.5 GB，建议预留 3 GB。
- **单文件多大？** 最大约 50 MB，不需要安装 Git LFS。
- **版权**：论文与补充材料的版权归原作者和出版方所有，本仓库仅供个人科研学习使用，请勿二次公开分发。
