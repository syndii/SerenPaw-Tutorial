# SerenPaw 宠物零食系统

Django 单 App 中文教学示例，含商品、过敏原和订单功能。

- [下载精简一键启动包](./SerenPaw-%E7%B2%BE%E7%AE%80%E4%B8%80%E9%94%AE%E5%90%AF%E5%8A%A8.zip)
- [下载精简手动启动包](./SerenPaw-%E7%B2%BE%E7%AE%80%E6%89%8B%E5%8A%A8%E5%90%AF%E5%8A%A8.zip)
- [从零到一开发教程](./%E4%BB%8E%E9%9B%B6%E5%88%B0%E4%B8%80%E5%BC%80%E5%8F%91%E6%95%99%E7%A8%8B.md)
- [最新项目汇报](./SerenPaw____latest.pptx)
- [数据关系图](./%E6%95%B0%E6%8D%AE%E5%85%B3%E7%B3%BB%E5%9B%BE.svg)

两个 ZIP 均不含虚拟环境、现成数据库或账号。首次联网安装依赖后，SQLite 在本机创建，初始化导入 20 款示例商品。

**Windows 一键启动：** 先安装 Python 3.13，再双击 `一键启动.bat`。

**Windows 手动启动：** 在解压目录打开 PowerShell，首次依次执行：

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe seed.py
.\.venv\Scripts\python.exe manage.py runserver 127.0.0.1:8002
```

打开 http://127.0.0.1:8002/。之后手动启动只需执行最后一行。
