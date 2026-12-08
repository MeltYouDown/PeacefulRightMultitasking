# PeacefulRightMultitasking · Flask Hello World

> 基于 Flask + Poetry 的最小 Web 服务，作为 Replit「Python 3」模板的起点。

## 简介

一个只有 7 行的 Flask 应用：根路由 `/` 返回 `Hello, World!`，监听 `0.0.0.0:8080`
（端口是 Replit 的约定，容器外就能访问）。依赖用 Poetry 管理，`poetry.lock` 已锁定了
Flask 2.0.1 及其全部传递依赖（Werkzeug、Jinja2、click、itsdangerous、MarkupSafe）。

```python
from flask import Flask
app = Flask('app')

@app.route('/')
def hello_world():
  return 'Hello, World!'

app.run(host='0.0.0.0', port=8080)
```

## 如何运行

### 方式一：Poetry（推荐，与 `poetry.lock` 完全一致）

```bash
poetry install          # 按 poetry.lock 装依赖（会自动创建虚拟环境）
poetry run python main.py
```

Windows 上用 `py -3 -m pip install poetry` 安装 Poetry，其余命令相同。

### 方式二：只用 pip / venv

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install "flask==2.0.1"
python main.py
```

### 访问

打开 <http://localhost:8080/>，应看到 `Hello, World!`。

快速自测（不含浏览器）：

```bash
curl http://localhost:8080/
# Hello, World!
```

## 项目结构

```text
PeacefulRightMultitasking/
├── main.py         # Flask 应用（全部代码）
├── pyproject.toml  # Poetry 项目元数据：python ^3.8、Flask ^2.0.1
└── poetry.lock     # 依赖锁定文件（7 个包，请勿手改）
```

## 说明

- `app.run(...)` 顶格写在模块级，直接 `python main.py` 即可跑；
  若用 `flask run` 启动，建议改成 `if __name__ == '__main__':` 包裹，避免被 gunicorn 等工具 import 时重复启动
- 内置开发服务器（Werkzeug）**不要用于生产**，部署时用 gunicorn / uWSGI 之类的 WSGI 服务器
- 端口 `8080` 是为 Replit 写的；本地端口被占用时改这个数字即可
- `pyproject.toml` 里的作者与描述已从模板占位符 `Your Name <you@example.com>` 改为本仓库作者

## 相关链接

- GitHub 仓库：<https://github.com/MeltYouDown/PeacefulRightMultitasking>

## 许可证

本项目使用 [MIT 许可证](./LICENSE)。
