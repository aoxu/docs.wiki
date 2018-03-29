## 文案修改与生成方法
文案po文件路径 `Assets/Plugins/Editor/Translation/POT` 
po文件，在Mac下请用Poedit([点击此处访问官网下载](https://poedit.net/))打开编辑    

## 牛仔NPC说话文案
### 引导文案
配置路径 `Assets/Plugins/Editor/ConvertTools/CsvSource/foreman.csv`  
[点这里打开示例配置](https://docs.google.com/spreadsheets/d/1Ue9dmZ-IS-H8J9bcAcoJPN-Fe4IeCG87MqTk065l3h4/edit?usp=sharing)  
红字部分为配置项。guideLayer1Words1表示第1个矿层说的第1句话，下面为文案key，所有牛仔用相同的key即可。  
### 个性化问候语
跟上面引导文案在同一个地方配置。示例配置中的蓝字部分为配置项。

## 牛仔技能文案
配置路径 `Assets/Plugins/Editor/ConvertTools/CsvSource/Ability/ability.csv`
查询被动技能产出的矿石种类，流程如下：
1. 参数列的数字表示生产线id。
2. 打开生产线配置 `Assets/Plugins/Editor/ConvertTools/CsvSource/ProductLine/productLine.csv`。根据生产线id找到对应的行，然后第2列就是矿石种类，第3列为每个周期的产出数量，第4列为每个周期的时长。
3. 打开物品配置 `Assets/Plugins/Editor/ConvertTools/CsvSource/Object` 通过第1列可以找到矿石种类对应的行，然后第4列为矿石名字的文案key，就能知道被动技能产出的是哪种矿石。

## 牛仔/武器/装备/道具命名
在 `Assets/Resources/Images`下可以找到各种类型的图标文件夹，进去就能看到按id命名的图标。
例如ArmorIcon就是装备图标。  
牛仔的id如下：  
```
1 猫头鹰
2 猫
3 狗
4 羊驼
5 蛇
6 老鹰
7 兔子
8 粉红猫
9 鳄鱼
10 猪仔
11 鸡
12 鸭
13 牛
```

## 矿石文案配置
`1 flintstone / 1h for 6h`  
写成  
`1<img src='ui://CommonUI/Ore1' width='100' height='100'/>/ 1h for 6h`  

## 邮件文案
在 `Assets/CloudBundle/Lua`路径下，修改mailContent.json  
邮件Id 1-FB点赞奖励 2-赛季结束奖励 3-感谢名单邮件奖励 101-VIP每日邮件奖励 1001-删除奖励邮件。