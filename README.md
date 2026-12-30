# Minecraft 角色陪玩 Mod

这是一个全新的 Minecraft Mod 项目，目标是在游戏内部创建、管理和控制陪玩角色。

项目与旧版 `mcAIFriend` 的外部进程方案分离。新方案不依赖第二个 Minecraft 窗口，也不把陪玩角色放在独立控制器中。角色、控制权、行为和存档都由游戏内 Mod 管理。

## 当前状态

仓库目前处于规划阶段，尚未开始编写 Mod 源码。

规划文档位于 `plan/`：

- `plan/roadmap.md`：总体开发阶段和验收标准
- `plan/pcl-install.md`：在 PCL 中安装开发版本和测试版本的方法

## 目标体验

玩家进入世界后，可以在游戏内完成以下操作：

1. 打开角色管理界面。
2. 创建一个陪玩角色。
3. 设置名字、外观、性格、初始行为和基础资料。
4. 将角色召唤到当前世界。
5. 在玩家控制和角色自动行动之间切换。
6. 让角色跟随、停留、战斗、采集或执行指定任务。
7. 保存角色数据，并在下次进入世界时恢复。

## 建议技术路线

第一阶段建议使用 Fabric。Fabric 的 Mod 开发结构较轻，适合先验证角色实体、控制权切换和存档系统。

核心模块建议分为：

- `character`：角色数据、创建、删除和持久化
- `entity`：陪玩角色实体及其属性
- `control`：玩家与陪玩角色之间的控制权切换
- `behavior`：跟随、待机、战斗和任务行为
- `screen`：角色创建界面、角色列表和控制界面
- `network`：客户端与服务端的数据同步
- `config`：Minecraft、Fabric Loader、Fabric API 和 Mod 版本配置

AI 对话和复杂决策应放在基础角色系统之后开发。第一版先保证角色能稳定创建、召唤、控制、切换和保存。

## 开发环境

建议准备：

- JDK 21，具体版本跟随目标 Minecraft 版本
- IntelliJ IDEA 或 Visual Studio Code
- Git
- Fabric Loom 项目模板
- PCL，用于安装和启动测试客户端

项目正式初始化时，需要先确定目标 Minecraft 版本，再生成对应的 Fabric 模板。不要混用不同 Minecraft 版本的 Fabric Loader、Fabric API 和 Mod 文件。

## 在 PCL 中安装测试 Mod

完成一次构建后，会生成类似下面的文件：

```text
build/libs/mcAIFriend-版本号.jar
```

在 PCL 中安装时：

1. 使用 PCL 安装与项目完全一致的 Minecraft 版本。
2. 在该版本中安装 Fabric Loader。
3. 启动一次游戏，让 PCL 生成版本目录和 `mods` 文件夹。
4. 关闭游戏。
5. 将 Mod jar 文件复制到该实例的 `mods` 文件夹。
6. 如果项目依赖 Fabric API，也把对应版本的 Fabric API jar 放入同一个 `mods` 文件夹。
7. 通过 PCL 选择 Fabric 版本启动游戏。
8. 在主菜单或日志中确认 Mod 已加载，再进入测试世界。

PCL 中的版本目录位置取决于实例设置。不要直接猜测路径，应在 PCL 的版本设置或实例文件夹中打开目录。常见结构如下：

```text
.minecraft/
└── versions/
    └── 目标实例/
        └── mods/
            ├── mcAIFriend-版本号.jar
            └── fabric-api-版本号.jar
```

如果使用 PCL 的独立游戏目录，Mod 必须放到该实例自己的 `mods` 文件夹，不要放到另一个实例的目录。

## 测试原则

每个阶段都要在干净的新测试世界验证。出现崩溃时，优先检查：

- Minecraft 版本是否一致
- Fabric Loader 版本是否一致
- Fabric API 版本是否匹配
- Java 版本是否正确
- Mod 是否放到了当前 PCL 实例的 `mods` 文件夹
- 客户端和服务端代码是否混用

## Git 工作方式

建议每个阶段单独提交，例如：

```text
chore: initialize fabric project
feat: add character data model
feat: add character creation screen
feat: add controllable companion entity
feat: add character persistence
```

不要把 `.env`、游戏日志、缓存、构建产物和本地 PCL 配置提交到仓库。
