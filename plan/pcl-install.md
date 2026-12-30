# PCL 安装与测试说明

## 开发阶段安装

构建 Mod 后，找到：

```text
build/libs/mcAIFriend-版本号.jar
```

在 PCL 中打开项目使用的实例目录，将 jar 文件复制到该实例的：

```text
mods/
```

Fabric API 也放在同一个 `mods/` 文件夹中。启动时必须选择与项目配置相同的 Minecraft 和 Fabric Loader 版本。

## 推荐操作顺序

1. 在 PCL 新建一个专用实例。
2. 安装项目指定的 Minecraft 版本。
3. 安装 Fabric Loader。
4. 启动一次并退出。
5. 打开该实例的游戏目录。
6. 创建 `mods` 文件夹，或者使用已经生成的文件夹。
7. 复制 `mcAIFriend` jar 和 Fabric API jar。
8. 用 PCL 启动 Fabric 实例。
9. 创建一个全新的测试世界。
10. 测试角色创建、召唤、控制切换和保存。

## 如何确认安装正确

可以从以下位置判断：

- PCL 的版本列表显示 Fabric 实例
- 游戏主菜单或 Mod 列表显示 `mcAIFriend`
- `logs/latest.log` 中出现 Mod 加载成功信息
- 进入世界后可以打开角色管理界面

## 常见问题

### Mod 没有出现

检查 jar 是否放到了当前启动实例的 `mods` 文件夹。PCL 可以配置独立游戏目录，目录可能不是默认的 `.minecraft`。

### 启动崩溃

优先检查 Minecraft、Fabric Loader、Fabric API 和 JDK 的版本是否匹配。查看 `crash-reports/` 和 `logs/latest.log`。

### 更新 Mod 后数据异常

开发测试时优先使用新的测试世界。正式版本需要实现数据迁移，再更新旧世界。

### 同时装了旧版陪玩 Mod

新旧项目属于不同方案。测试新项目时，建议使用独立 PCL 实例，只放入新 Mod 和它的依赖，避免旧版 jar 产生冲突。
