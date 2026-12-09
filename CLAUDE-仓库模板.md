# <仓库名> 仓库约定

> 部署位置：各代码仓库根目录（`code/frontend/`、`code/defect/`、`code/train/` 各一份），改名并填充为 `CLAUDE.md`。
> 污染控制：在各仓库执行 `echo "CLAUDE.md" >> .git/info/exclude`，本地忽略，同事不可见，不碰 .gitignore。

## 职责

<一句话说明这个仓库管什么>

## 技术栈

<框架与版本、JDK 版本、前端框架版本等>

## 分层约定

<Java：Controller → Service → Mapper/DAO 的包结构约定；前端：views / api / store / components 的目录约定>

## 构建与运行

```bash
<编译命令>
<启动命令（本地）>
```

## 测试

```bash
<单测命令>      <测试目录约定>
```

## 数据库 / 中间件依赖

<连接的库、MQ、缓存；本地开发怎么起>

## 接口文档

<swagger / apifox 地址等>

## 本仓库禁止事项

<仓库特有的坑，随任务总结阶段累积>
