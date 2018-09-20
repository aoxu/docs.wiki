## 文案修改与生成流程
![](https://ws1.sinaimg.cn/large/70dcc3a2gy1fvfu3tzx4pj20fe06ewfe.jpg)  
文案po文件路径 `Assets/Editor/Translation/POT/`   
流程如下：  
1. 拉最新代码后，打开Unity，参照上面截图，点击`菜单Tools - 文案国际化 - POT`，记住这个菜单位置，后面会多次用到。  
2. 点 `生成本地化POT文件`（图中红字1），  
3. 点 `给PO文件加注释`（图中红字2），这一步比较慢可能要等2、3分钟，期间Unity会无响应，是正常的，等一会就好。  
4. 这2步都执行了，再打开po文件修改文案。po文件，请用Poedit软件打开编辑([点击此处访问官网免费下载](https://poedit.net/))    
5. 修改好了Cmd+S保存po文件。  
6. 还是在POT菜单里，点 `把PO文件转JSON`（图中红字3），最后这一步执行了，文案才会在游戏里生效。  
7. 提交所有文件。  

## 文案协作流程
1. 版本的所有新增、修改文案，我们约定了由开发来定文案key是什么，策划不定key。开发定好key之后，会在共享的Google表格里写入文案key，并且标红，在文案群里周知策划。  
文案的Google表格跟版本一一对应，随着版本建新的（共享，可编辑），在文案群里周知所有所有开发。  
同时旧版本表格会改为只读共享，不可修改。  
新版本表格的网址与旧版本表格不同，新版本表格里会把之前所有的旧文案key，全部取消标红（变为默认的黑字），方便区分。  
2. 策划要写文案的时候，对照文案群里的说明，复制Google表格里具体的文案key，打开po文件用Cmd+F打开查找功能，粘贴对应的key，找到对应文案然后修改。  
3. PoEdit的查找功能默认是查找全文（在key、翻译、注释里都找）并且忽略大小写，也可以点开查找的选项，只在key里查找或者只在翻译里查找。  

## 牛仔/武器/装备/道具名字
在 `Assets/Resources/Images`下可以找到各种类型的图标文件夹，进去就能看到按id命名的图标。
例如ArmorIcon就是装备图标。  
牛仔名字的key固定是按id组成的，例如`cowboy1name`  

## 牛仔NPC说话文案
### 引导文案
配置路径 `Assets/CloudBundle/LuaSource/human.lua`  
红字部分为配置项。guideLayer1Words1表示第1个矿层说的第1句话，下面为文案key，所有牛仔用相同的key即可。  
### 个性化问候语
每个牛仔早中晚打招呼的文案key是（cowboy后面跟的是牛仔id）
```
cowboy1morningwords1  
cowboy1noonwords1  
cowboy1nightwords1  
```

## 牛仔矿层技能文案
配置路径 `Assets/Plugins/Editor/ConvertTools/CsvSource/Ability/ability.csv`
查询被动技能产出的矿石种类，流程如下：
1. 参数列的数字表示生产线id。
2. 打开生产线配置 `Assets/Plugins/Editor/ConvertTools/CsvSource/ProductLine/productLine.csv`。根据生产线id找到对应的行，然后第2列就是矿石种类，第3列为每个周期的产出数量，第4列为每个周期的时长。
3. 打开物品配置 `Assets/Plugins/Editor/ConvertTools/CsvSource/Object` 通过第1列可以找到矿石种类对应的行，然后第4列为矿石名字的文案key，就能知道被动技能产出的是哪种矿石。

## 牛仔战斗技能文案
牛仔战斗技能名字固定key是用牛仔id组成的，例如`heroSkillName1`  
牛仔战斗技能描述固定key也是用牛仔id组成，例如`heroSkillContent1`  

在`heroSkill.lua`中有战斗技能等级的文案key配置，比如  
最常见的增加伤害的key是`heroSkillIdLevelDamage`  
增加时间的key是`heroSkillIdLevelTime`  
增加（治疗）血量的key是`heroSkillIdLevelHP`  

## 矿石文案配置
`1 flintstone / 1h for 6h`  
写成  
`1<img src='ui://CommonUI/Ore1' width='100' height='100'/>/ 1h for 6h`  

## 邮件文案
在 `Assets/CloudBundle/Lua`路径下，修改mailContent.json  
邮件Id 1-FB点赞奖励 2-赛季结束奖励 3-感谢名单邮件奖励 101-VIP每日邮件奖励 1001-删除奖励邮件。  
103 小月卡立即获得奖励邮件文案id  
101 小月卡每日奖励邮件文案id  
104 大月卡立即获得奖励邮件文案id  
105 大月卡每日奖励邮件文案id  