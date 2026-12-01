# Xy Broadcast Metro

Minecraft 1.21.11 Fabric **服务端**地铁广播模组：是Metro插件的fabric移植版  
此模组使用了Vibe Coding (✿◡‿◡)   
喜欢的点个星标口八

## 功能

- **站台信息屏**：玩家站在停靠区范围内时，以 Title 形式展示「线路·站名 / 开往方向 / 下一站 / 可换乘线路」，按刷新间隔自动更新
- **车内告示牌广播**：矿车行进途中自动检测轨道侧方 1-2 格内的告示牌，将面向轨道一侧的文字以 Title 展示给车内玩家（支持 `&` 色号）<--新增内容，Metro没有滴
- **金锄头选区**：手持金锄头右键方块设置角点，快速框选站台区域（建议在创造模式下且要有op）
- **矿车调度**：右键发车点铁轨自动生成矿车并倒计时发车，到站滑行精准停车、停车计时、终点站强制下车、环线支持、前方受阻自动重试
- **权限管理**： LuckPerms 深度集成（`xy.command.*` 权限节点），未安装 LuckPerms 时自动回退原版 OP 等级
- **服务端文案包**：全部提示文本、Title 样式集中在 `lang.json`，改完 `/xy reload` 即时生效

## 安装与快速上手

详见[安装Wiki](https://github.com/xingyu0414/Metro/wiki/%E5%AE%89%E8%A3%85%E5%92%8C%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B))

## 命令

详见[命令](https://github.com/xingyu0414/Metro/wiki/%E5%85%A8%E9%83%A8%E5%91%BD%E4%BB%A4)

## 权限

模组读取 LuckPerms 权限节点 `xy.command.<子命令>`，例如 `xy.command.stop.create`、`xy.command.line.addstop`。

- **安装 LuckPerms**：按节点授权即可；显式拒绝（设为 false）优先级最高
- **未安装 LuckPerms**：自动回退原版等级——查询类命令所有人可用，管理类命令需要 OP 2（服主/管理员默认满足）

## 配置文件

位于 `config/xy_metro/`，全部为 JSON：

| 文件 | 说明 |
|------|------|
| `lang.json` | 全部提示文案（语言配置） + 站台 Title 样式（`title` 段可调：开关、淡入/停留/淡出时长、刷新间隔、上下屏模板） |
| `stops.json` | 停靠区数据（命令修改后自动落盘，无需手改） |
| `lines.json` | 线路数据（命令修改后自动落盘，无需手改） |

> 从 2.0.2 及更早版本（mod id 为 `xy_broadcast`）升级：请手动将旧目录 `config/xy_broadcast/` 下的数据文件移动到 `config/xy_metro/`，否则站点与线路数据不会被加载。

文案与模板均支持 `&` 色号和 `{占位符}`（如 `{stop_name}`、`{terminal}`、`{next}`）。

## 机制
- **使用**：玩家仅需右键铁轨，下车自动回收
- **环线**：开启环线的线路到末站后继续循环运行

## 从源码构建

```bash
# 需本机安装 Gradle 9.2.1+（仓库已移除 wrapper），首次构建需联网下载 Minecraft 与映射文件
gradle build

# 产物位于 build/libs/xy_metro-2.0.3.jar
```
