## 神之手
只有暴击才触发神之手的闪电。  
```lua
["4"] = { -- 上帝之手
        id = 4,
        name = "godHand",
        isDebuff = true,
        shoot = 3, statShootTarget = "self", effectTarget = "enemy",
        damageRate = 2, -- 跟暴击一起造成几倍伤害
    },
```

## 冰冻
一共3段点击，每段需要点击tapCount次数，冰会掉落一部分，进入下一段。    
```lua
    ["5"] = { -- 冰冻
        id = 5,
        name = "iceWall",
        isDebuff = true,
        shoot = 3, statShootTarget = "self", effectTarget = "self",
        tapCount = 3, duration = 5,  -- 每个阶段要点几下；机器人需要等待几秒自动解除冰冻
    }
```