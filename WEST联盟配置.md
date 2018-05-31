## 相关文档
[联盟配置与数据结构设计](https://github.com/cqnature/TAFDoc/wiki/Alliance-Design)  
[联盟订单配置与数据结构设计](https://github.com/cqnature/TAFDoc/wiki/AllianceShop-Design)  

## 配置文件
Assets/CloudBundle/LuaSource/alliance.lua  联盟配置  
Assets/Plugins/Editor/ConvertTools/CsvSource/AllianceTrade  联盟订单配置  
Assets/Plugins/Editor/ConvertTools/CsvSource/AllianceShop  联盟商店配置  
Assets/Plugins/Editor/ConvertTools/CsvSource/Shop 商品配置  
Assets/Plugins/Editor/ConvertTools/CsvSource/Cost 花费配置  
Assets/Plugins/Editor/ConvertTools/CsvSource/Reward 获得配置  

## 资源名
resourceHonor 联盟荣誉点的资源名

## 联盟订单reward id命名规则
50abcd一共6位数
* 前2位固定为50（作为划段标识）
* a = 第几周的订单
* b = 第几张订单
* cd = 第几名开始的排名段奖励，例如4-10名的奖励，则cd = 04。
* 参与奖励的cd = 00

## 联盟商店商品
3星武器：weapon10  
4星武器：weapon303  
5星武器：weapon403  
3星装备：armor8  
4星装备：armor9  
5星装备：armor10  