# 贪吃蛇 · kaula-game-snake

纯 **Kaula** 编写的终端 TUI 贪吃蛇，作为 [`kaulac arcade`](https://github.com/kaula-universe/Kaula_language_compiler/blob/master/docs/tools/arcade.md)
游戏包分发：编译超过 10 秒时，可以在等待期间玩一局，编译在后台继续。

```
  SNAKE   score=30  best=120   WASD/hjkl  move  Q quit
  +------------------------+
  |                        |
  |          ooo@          |
  |             *          |
  |                        |
  +------------------------+
```

## 安装

```bash
# 复用 pkglib 包管理（Gitee/GitHub 并发测速，选最快源）
kaulac arcade install snake

# 或直接安装本仓库
kaulac pkg add https://github.com/kaula-universe/kaula-game-snake.git --name kaula-game-snake
```

## 游玩

```bash
# 编译等待期：超过 10s 按 g 开玩
kaulac --arcade main.kl

# 到阈值直接开始
kaulac --arcade-game snake main.kl

# 立即开玩
kaulac arcade play snake
```

操作：`WASD` / `hjkl` 移动，`Q` 退出，死亡后 `R` 重开。
吃 `*` 得 10 分并变长，撞墙或撞到自己结束；速度随分数提升。

## 实现（现代 Kaula 语法，v1.1.0）

- `class SnakeGame` 封装蛇身数组、方向、状态、分数与渲染；
- `interface Scorer` 统一 `score()/bestScore()`，存档统计走接口多态；
- `enum Dir/Phase` + `match`（含 class 方法内 `match self.dir` 与 match 表达式求位移）；
- lambda：捕获 `KAULA_ARCADE_STOP` 路径、方法内随机源；
- 字符串方法链：`raw.trim().to_upper()` 生成标题；
- `range(start, end, step)` 递减遍历蛇身。

## 存档与统计

- 进度：`~/.kaula/arcade/saves/snake.save`（最高分，纯文本数字）
- 统计：退出前写入 `KAULA_ARCADE_STATS`，包含 `score` / `best` / `status`
- 编译结束或收到 `KAULA_ARCADE_STOP` 时自动存档退出

## 构建

```bash
kaulac snake.kl          # 需要 kaulac >= 1.1.0
./snake                  # 直接运行（建议用 kaulac arcade play 获得 raw 模式）
```

游戏包标识见 `kaula-game.json`（`kind = "kaula-game"`）。许可证：Apache-2.0。
