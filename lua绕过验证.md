## daidai跳过联网

云数据库黑名单问题：在sakuralib.lua注释掉async_http.dispatch()即可

服务器链接验证：daidai vxx.lua中注释--require "lib.sakuralib.sakurakey"和--check_access()
- sakurakey对联网验证的函数做了加密，check_access就是其中的函数之一
- 这些被加密内容和c盘下Sakura目录中的function.dll有关
- 这里的处理方式是将function.dll放到daidaiScript目录，具体修改的地方在flightredux.lua中的getentityinfo函数，此函数的somefile指向function.dll

然后在daidai vxx.lua中添加菜单列表即可，放到自我选项前面

```lua
self_option = menu.list(menu.my_root(), "自我选项", {}) 
online = menu.list(menu.my_root(), "战局选项", {}) 
chat_msg = menu.list(menu.my_root(), "聊天选项", {}) 
vehicle = menu.list(menu.my_root(), "载具选项", {})
weapons = menu.list(menu.my_root(), "武器选项", {})
funfeatures = menu.list(menu.my_root(), "娱乐选项", {})
protection = menu.list(menu.my_root(), "保护选项", {})
module_list = menu.list(menu.my_root(), "模组选项", {}, "")
Task_robbery = menu.list(menu.my_root(), "任务选项", {},"")
tp_world = menu.list(menu.my_root(), "传送选项", {})
worldlist = menu.list(menu.my_root(), "世界选项", {})
cheater_detection = menu.list(menu.my_root(), "作弊者检测", {})
otherlist = menu.list(menu.my_root(), "其他选项", {})
```


## GT启动无需密码

如下被注释部分的for循环就是密码验证，注释验证部分，直接使用require加载模块即可

```lua
--local ms = {"lib.GTSCRIPTS.V","lib.GTSCRIPTS.G","lib.GTSCRIPTS.GTA.list"}
--for _, m in ipairs(ms) do
--	if not package.loaded[m] then
--		package.loaded[m] = require(m)
--	end
--end
--skp()
require "lib.GTSCRIPTS.V"
require "lib.GTSCRIPTS.G"
require "lib.GTSCRIPTS.GTA.list"
loadgt()
```