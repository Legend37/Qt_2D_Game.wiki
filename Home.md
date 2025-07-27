Welcome to the Qt_2D_Game wiki!
# Qt_2D_Game文档
![image-20250725220853134](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/screenshot.png)

---

## 一、模块之间逻辑关系

本项目主要模块包括：**场景管理（Scene/BattleScene）**、**角色系统（Hero/Character）**、**物品系统（武器/装备/药品）**、**地图地形（Map/Battlefield/Platform）**、**生命值与伤害系统**、**输入控制系统**。各模块之间通过事件驱动和对象交互实现完整的游戏逻辑：

- **场景管理**：负责地图加载、物品生成、角色管理、胜负判定。
- **角色系统**：每个角色拥有独立的生命值、装备、武器、移动与攻击逻辑。
- **物品系统**：包括武器、装备、药品，支持掉落、拾取、装备、消耗等行为。
- **地图地形**：支持多种材质和不同高度的平台，影响角色移动与物理效果。
- **生命值与伤害系统**：角色受到攻击时根据武器类型和装备判定伤害，更新生命值。
- **输入控制系统**：支持两套键位映射，分别控制两个角色的移动、跳跃、下蹲、拾取、攻击等操作。

## 二、程序运行流程

1. **初始化场景**：加载地图、平台、地形材质，生成角色与初始物品。
2. **玩家操作**：通过键盘控制角色移动、跳跃、下蹲、拾取物品、攻击等。
3. **物品掉落**：武器和装备随机从空中生成，按重力加速度自然下落。
4. **角色交互**：角色可拾取地面物品，装备后立即生效；攻击时根据武器类型和装备判定伤害。
5. **生命值变化**：角色受到伤害时减少生命值，装备可减免部分伤害。
6. **胜负判定**：任一角色生命值低于零时，游戏结束，判定另一方胜利。
7. **界面显示**：实时显示角色生命值、装备耐久度、物品状态等。

## 三、完成的需求点情况

### 需求点1：基本移动和生命值（20%）

|   角色   | 左   | 右   | 跳跃 | 下蹲 | 拾取 | 开火   |
| :------: | ---- | ---- | ---- | ---- | ---- | ------ |
| Player 1 | A    | D    | W    | S    | F    | G      |
| Player 2 | J    | L    | I    | K    | 分号 | 单引号 |


- 下蹲时可射击但不能移动/跳跃，需持续按住。
- 实现重力加速度，角色和物品自然下坠。
- 支持双人同屏对战，独立键位映射。

### 需求点2：多种地形（15%）

- 地图含不同高度的平台![rock](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Maps/Battlefield/rock.png)，可以在平台上跳跃、移 动。
- 草地![grass](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Maps/Battlefield/grass.png)可以在其中**蹲下隐身**，冰块<img src="https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Maps/Battlefield/Ice_block.png" alt="Ice_block" style="zoom:67%;" />会有**100%移速加成**。

### 需求点3：生命值系统（10%）

- 每个玩家有独立生命值，界面显示。
- 伤害判定与胜负逻辑，血量为0提示胜利，OK后自动退出。

### 需求点4：物品掉落（5%）

- 初始仅拳头攻击，武器装备随机空中掉落。
- 玩家同一时刻仅能拥有一种武器。

### 需求点5：武器系统（20%）

- [x] 拳头<img src="https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Armors/OldShirt/BotW_Old_Shirt_Icon.png" alt="BotW_Old_Shirt_Icon" style="zoom:33%;" />：近战武器，朝角色面向方向进行攻击，造成5伤害。需要拳头位置在对方身上，无武器装备时使用拳头进行攻击。判定规则是手在对方的人物模型内。

- [x] 小刀<img src="https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Weapon/knife.png" alt="knife" style="zoom:150%;" />：近战武器，朝角色面向方向进行攻击，造成20伤害。可以被锁子甲减免50%。

- [x] 实心球![ball](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Weapon/ball.png)：投掷武器，朝角色面向方向做一个斜抛运动，如果撞击到对方则对对方产生伤害。每个实心球只有一次使用次数，造成30伤害不可以被任何护甲减免。

- [x] 手枪（pistol.h）![pistol](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Weapon/pistol.png)：远程武器。伤害中等，射速中等，子弹速度中等，子弹12发。

- [x] 步枪（submachine.h）![submachine](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Weapon/submachine.png)：远程武器，步枪伤害较小，射击间隔较短，子弹30发。

- [x] 狙击枪（shotgun.h）![shotgun](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Weapon/shotgun.png)：远程武器，狙击枪拥有的子弹数为6发，狙击枪拥有射击间隔且间隔较长。

### 需求点6：掉落装备（10%）

- [x] 绷带![bandage](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Med/bandage.png)：一次回复20血量。
- [x] 医疗箱![medkit](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Med/medkit.png)：一次回复全部血量。
- [x] 肾上腺素![adrenaline](https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Med/adrenaline.png)：一次回复10血量，持续5秒，并且获得50%速度加成。

### 需求点7：用户体验（20%）

- [x] 用户界面友好，移动、攻击、受击、生命值状态等有清晰的显示。攻击角色会震动一下，受击会有红色闪光示意。
- [x] 保持动作的流畅，帧率能稳定在30FPS以上。

### 需求点8：护甲系统（额外5%）

- [x] 轻甲：<img src="https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Armors/FlamebreakerArmor/BotW_Flamebreaker_Armor_Icon.png" alt="BotW_Flamebreaker_Armor_Icon" style="zoom:33%;" />对拳头免疫，小刀可以减免50%伤害。
- [x] 防弹衣：<img src="https://raw.githubusercontent.com/Legend37/Qt_2D_Game/main/assets/Items/Armors/bodyarmor.png" alt="bodyarmor" style="zoom:33%;" />减免30%子弹伤害，有100点耐久显示在HP下方。


## 四、引用代码出处

- **角色移动与输入**：`src/Scenes/BattleScene.cpp`、`src/Items/Characters/Character.cpp`
- **物品掉落与拾取**：`src/Scenes/BattleScene.cpp`、`src/Items/Mountable.cpp`
- **武器与装备系统**：`src/Items/Weapons/Weapon.cpp`、`src/Items/Armors/BodyArmor.cpp`、`src/Items/Armors/FlamebreakerArmor.cpp`
- **地形与平台**：`src/Items/Maps/Battlefield.cpp`、`src/Items/Maps/Platform.cpp`
- **生命值与伤害判定**：`src/Items/Characters/Character.cpp`、`src/Items/Armors/BodyArmor.cpp`
- **界面显示**：`src/Scenes/BattleScene.cpp`

## 五、库

> ## Qt6 库组件
>
> - **Qt::Core** - Qt的核心功能模块
> - **Qt::Gui** - Qt的图形用户界面模块
> - **Qt::Widgets** - Qt的窗口部件模块
>
> ## C++ 标准库
>
> 从代码中可以看到使用了以下C++标准库：
>
> **`<algorithm>`** - 用于std::shuffle等算法
>
> **`<random>`** - 用于随机数生成
>
> **`<QDateTime>`** - Qt的日期时间类
>
> **`<QTimer>`** - Qt的定时器类
>
> **`<QMessageBox>`** - Qt的消息框类
>
> **`<QApplication>`** - Qt的应用程序类
>
> **`<QPainter>`** - Qt的绘图类
>
> **`<QDebug>`** - Qt的调试输出类
>
> **`<QRandomGenerator>`** - Qt的随机数生成器
>
> **`<QGraphicsScene>`** - Qt的图形场景类
>
> **`<QGraphicsItem>`** - Qt的图形项类
>
> **`<QGraphicsColorizeEffect>`** - Qt的图形颜色效果类