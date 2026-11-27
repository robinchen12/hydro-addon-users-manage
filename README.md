# 用户管理增强

> users_manage 0.0.1 · HydroOJ 插件

用户管理（增强版）：列表带实名状态筛选，顶部一排快捷链接（修改用户名 / 重置密码 / 添加实名认证 / 批量实名认证），每行还有 🔑重置密码、实名认证入口；头像下拉菜单里有「用户管理」入口。已二次开发：去掉 `geoip` 依赖声明（否则永远 pending、路由全不注册）、实名相关路由改名避免与 `realname` 插件重名

## 演示视频

> [观看中文配音介绍视频](https://github.com/robinchen12/hydro-addon-users-manage/releases/tag/video)（1280×720，约 1 分钟）

## 功能

- 列表带实名状态筛选，顶部一排快捷链接（修改用户名 / 重置密码 / 添加实名认证 / 批量实名认证），每行还有 🔑重置密码、实名认证入口
- 头像下拉菜单里有「用户管理」入口
- 已二次开发：去掉 `geoip` 依赖声明（否则永远 pending、路由全不注册）、实名相关路由改名避免与 `realname` 插件重名

## 路由

`/users`、`/users/resetpwd`、`/users/realname_set`、`/users/realname_import`、`/users/unamechange`、`/user/:uid/edit`

## 安装

```bash
# 1. 放进 Hydro 的 addons 目录
git clone https://github.com/robinchen12/hydro-addon-users-manage.git /root/.hydro/addons/users_manage

# 2. 登记到 /root/.hydro/addon.json 的 addons 数组
#    形如 "/root/.hydro/addons/users_manage"

# 3. 重启
pm2 restart hydrooj
```

## 配置

安装后在「控制面板 → 系统设置」中搜索 `users_manage` 对应的配置项。部分插件需要先安装同站点的其他插件（如宠物/课程依赖硬币系统），请按「功能」一节说明准备。

## 兼容

- HydroOJ 5.x Community
- Node.js 18+

## License

MIT，详见 [LICENSE](./LICENSE)

## 致谢

本项目基于 HydroOJ 社区插件 二次开发，原作品版权归原作者所有。
