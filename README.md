# SerenPaw 中文开发教程

用 Python 3.13、Django、SQLite 和 Bootstrap，从零实现手工宠物零食预订系统。
面向初学者，使用普通函数、手写 HTML 表单和简短中文注释。
https://civic-legs-movement-broader.trycloudflare.com/

## 开始阅读

- **[在线阅读完整教程](./从零到一开发教程.md)**
- [下载配套源码包](./SerenPaw单App源码.zip?raw=true)
- [下载纯文本教程](./从零到一开发教程.txt?raw=true)
- [查看数据关系图](./数据关系图.svg)

## 项目内容

- 注册、登录和退出；电邮仅作为账号框的显示标签。
- 宠物档案、过敏原匹配与下单确认；宠物档案和我的订单菜单仅登录后显示。
- 猫狗商品分类、分页和预订。
- 常用地址、订单查询和数据库条件扣库存，避免同时购买超卖。
- 本地模拟付款，待制作的线上未付款订单满15分钟后关闭，库存只回补一次。
- 页面访问时检查过期，倒计时归零自动刷新，无需额外定时服务。
- Django 商家后台。

## 运行项目

先安装 Python 3.13，下载并解压源码包，进入“参考源码”文件夹。
双击 **一键启动.bat**，首次启动需要联网，脚本会创建环境、安装依赖并启动服务。

也可以按教程手动执行：

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m pip install -r requirements.txt
py start.py
```

浏览器打开 http://127.0.0.1:8002/ 。

本仓库提供在线教程和配套源码下载，网页服务需要在本地运行。
