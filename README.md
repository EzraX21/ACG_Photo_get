# 🌸 ACG Photo Get

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-GPL--3.0-green.svg)](LICENSE)
[![CI](https://github.com/EzraX21/ACG_Photo_get/actions/workflows/build_linux.yml/badge.svg)](https://github.com/EzraX21/ACG_Photo_get/actions)

面向二次元爱好者的图片下载工具。并发抓取 **NekosAPI** 与 **Lolicon API** 的图片，
支持分辨率过滤、R18 开关，桌面端用 **Flet** 图形界面，也提供命令行入口，
适合在服务器上配合 Cron 定时更新图库。

## ✨ 功能

- 🚀 **并发下载**：`ThreadPoolExecutor` 多线程抓取。
- 🖼️ **分辨率过滤**：默认过滤低于 `1920×1080` 的图片，可关。
- 🔄 **多 API**：NekosAPI / Lolicon API 可切换。
- 🛡️ **内容控制**：R18 开关，默认只下 Safe 内容。
- ⚙️ **可配置**：命令行参数或外部 JSON 配置文件。
- 📱 **Android**：支持打包 APK，图片会写进公共相册目录并主动通知媒体库扫描。

## 📦 安装

需要 Python 3.10+（Android GUI 目前不支持 3.14）。

```bash
git clone https://github.com/EzraX21/ACG_Photo_get.git
cd ACG_Photo_get

# 推荐用 uv
uv sync

# 或者用 pip 装进虚拟环境
python -m venv .venv && . .venv/bin/activate
pip install -e .
```

依赖：`flet`、`flet-permission-handler`、`requests`（Android 上额外需要 `pyjnius`）。
都在 `pyproject.toml` 里声明，不需要 `requirements.txt`。

## 🚀 使用

### 图形界面（推荐）

```bash
uv run gui.py
```

界面上可以设下载数量、并发数、标签、R18、分辨率过滤，点「开始下载」。

### 命令行

```bash
uv run main.py                 # 默认配置
uv run main.py -t 50           # 下载 50 张
uv run main.py -r              # 开启 R18
uv run main.py --api lolicon   # 换用 Lolicon API
uv run main.py -c config.json  # 用 JSON 配置文件
```

### 定时任务

```cron
0 3 * * * cd /path/to/ACG_Photo_get && uv run main.py -t 100 >> /var/log/acg_photo_get.log 2>&1
```

## ⚙️ 配置

- 默认保存路径是用户主目录下的 `~/ACG_Photo_get`；目录不可写时会回退到临时目录。
- 遇到 API 限流（429）会自动指数退避重试。
- 配置文件（`-c`）是 JSON，字段与 `main.py` 里的 `CONFIG` 对应。

## 🧪 开发

```bash
uv sync
uv run pytest -q            # 测试（pytest 风格）
ruff check .                # 静态检查
ruff format --check .       # 格式校验
```

也可以装 pre-commit 钩子，提交前自动跑：

```bash
pre-commit install
```

### 打包

仓库里有三套构建工作流（`.github/workflows/`）：

| 平台 | 工作流 | 产物 |
| --- | --- | --- |
| Android | `build_android.yml` | APK |
| Linux | `build_linux.yml` | 可执行文件 / 安装包 |
| Windows | `build_windows.yml` | exe |

本地打包用 `uv run flet build <platform>`，需要对应的 SDK 和依赖（见工作流）。

## 已知限制

- Android GUI 暂不支持 Python 3.14。
- 桌面端 GUI 依赖 Flet 的原生窗口，在无图形环境（纯 SSH）下请用命令行入口。
- 两个 API 的可用性取决于上游，接口变更可能需要跟进。

## 许可证

**GNU GPL v3**，详见 [LICENSE](LICENSE)。
