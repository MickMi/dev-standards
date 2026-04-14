# Python 开发规范

## 环境

- Python 3.10+
- 虚拟环境隔离：`python -m venv .venv`
- 依赖声明：`requirements.txt` 或 `pyproject.toml`

## 代码风格

- 遵循 PEP 8
- 格式化工具：black（行宽 88）
- import 排序：isort
- 类型标注：所有公开函数必须有类型标注

```python
# ✅ 好
def get_user(user_id: str) -> dict | None:
    ...

# ❌ 不好
def get_user(user_id):
    ...
```

## 项目结构

```
project/
├── pyproject.toml
├── requirements.txt
├── CLAUDE.md
├── src/
│   └── module_name/
│       ├── __init__.py
│       └── ...
├── tests/
└── scripts/            # 独立脚本
```

脚本类项目（如飞书 API 脚本）可以扁平化，直接放在项目根目录。

## 错误处理

- 使用具体异常类型，不用裸 `except:`
- 自定义异常继承对应的内置异常
- 日志用 `logging` 模块，不用 print

## 常用模式

- 配置管理：`dataclass` + 环境变量
- HTTP 请求：`httpx`（异步）或 `requests`（同步）
- 路径处理：`pathlib.Path`，不用字符串拼接
