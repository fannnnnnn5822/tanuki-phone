# 📱 狸猫机 Tanuki Phone

任何卡都能用的小手机。一个酒馆助手脚本：玩家装成全局脚本，每张卡都有手机；作者把它放进自己卡的角色脚本、配好、写进卡里，玩家导入卡就有那部手机，什么都不用另外装。

> 中文在前，[English below](#english).

## 玩家怎么装、怎么用

1. 下载 **`狸猫机-在线版.json`**（推荐：脚本库里只放一小段加载器，每次打开酒馆自动拉最新版，作者更新了你什么都不用做）。
2. 酒馆助手 → 脚本库 →「全局脚本」→ 导入它，**再把它的开关打开**（酒馆助手导入的脚本默认是关着的）。装一次，每张卡都有手机。
3. 右下角会有一颗小手机悬浮球，输入栏上方多一个「📱手机」按钮。第一次打开手机有一张「怎么用」，以后在 设置 →「怎么用」里还能看，旁边还有「常见问题」。平板、电脑上嫌手机小，设置 →「手机大小」可以放到 150%。

- 某张卡不想要手机：设置 →「这张卡关掉手机」（只管这一张卡）。
- 打开一张自带狸猫机的卡：还是只有一部手机。版本新的那份在跑，一样新就用卡里那份；离开这张卡，你全局那份自己回来。输入栏上方会有两个「📱手机」按钮（全局一个、卡里一个），按哪个都一样。
- 不联网也想用：`狸猫机-离线版.json` 整个手机嵌在脚本里（表情包图片还是要联网），更新要重新导入。

## 它能干什么

- **聊天**：微信、WhatsApp 或 LINE 三种样子，私聊、群聊、表情包（自己贴链接加的能一次导入一串、多选一起删）、红包、语音、照片（可以从手机里选图发过去，能看图的模型真的看得到）、撤回、多选删除（长按一条消息，勾上几条一起删，正文里写过的那几句也跟着擦掉）、「↻ 重新回」；回车先攒着，攒几条点 ➤ 一起发。
- **语音和通话**：私聊 ＋ 里能打语音电话、视频电话（接不接看角色，接了你一句我一句地聊，挂断后记一份通话纪要）。剧情需要时角色也会主动打给你：手机整屏响铃，接起来那边先开口；挂断或没接，会发消息来追问（设置 →「来电」可以关掉）。在 设置 →「语音」里填好语音服务（Fish Audio、ElevenLabs、OpenAI 兼容、Gemini、MiniMax 或自己的本地服务），角色发的语音条点一下就能听到，电话里说的话也会念出来；不填也照样能用，语音条显示文字，电话照样打。
- **通讯录是数据，不是代码**：没配过的卡打开是空通讯录，可以「从这张卡里找人」（读卡的介绍和世界书，消耗 1 次回复，勾好存进通讯录）或者自己「加个联系人」。剧情里有人给你发消息，手机也收得到，临时加上的人可以存进通讯录；没有头像的陌生人会配一张默认头像。同一张卡开了好几个存档也分得开：新存档第一次打开手机会问你带谁进来，之后在 通讯录 →「这个存档里有谁」里改，没带进来的人在原来的存档里照旧。
- **资料页**：点聊天顶上的头像，换头像（相册 / 卡的封面 / 链接）、改名字关系、换气泡。「开局时」选「还没加好友」，这个人每个新聊天都要先发好友申请，通过了才能聊；剧情里对方也可以来加你。写卡时照样先配好头像和人设。
- **双语聊天**：在资料页给每个人选发消息用的语言（英语、日语、韩语、德语、俄语、西班牙语、粤语），发来的消息自带中文译文，点气泡里的「翻译」展开，也可以设成一直显示。没选语言时收到外语消息，点「翻译」现翻，用掉 1 次回复。
- **人物小卡**：第一次和一个人聊天时，手机用酒馆现在接的 AI 把卡里关于这个人的设定读一遍、记成这个聊天里的小卡；剧情数值走到下一个阶段时自动重读。
- **正文联动**：聊完以 ```` ```chat ```` 围栏写入正文（默认折叠成一行，点开是气泡），另外悄悄告诉正文最近几条；正文里发来的消息写入手机；正文里照手机格式一行一条写着的消息（`[消息|…]` 这种，作者写在开场白里的也算）手机也读得进来，正文里原样不动。你在酒馆里编辑了那一楼，手机里从那一楼来的几句会跟着改。手机读正文时会读最近几楼原文（最新一楼单独标出来：此刻正在发生什么、人在不在一处），再往前读每楼的摘要、记忆表格和酒馆总结。手机里各个 app 互相知道最近发生了什么（点了外卖、打了电话、谁刚发了帖），不会私聊里说在医院、一刷微博又在海边。
- **更多 app**（新手机默认全部都有，设置里可以点灭）：微博 / 小红书 / Instagram / 论坛（点别人的头像进主页，能私聊，也能翻最近发的；顶上「搜一搜」让这一批都聊一件事）、超话（粉丝待的地方：被粉的是卡的主角、你自己或通讯录里的人，大家嗑糖、产粮、发疯）、翻糖（交友，可配照片）、外卖、同城（天气、节日、这几天能去的地方和本地新闻，挑一件「让这件事发生」带进下一轮正文）、狸猫魔爪（转一下大转盘，往下一轮正文里丢一件小事：甜的、出洋相的、使坏的、酸的、冷不丁的、过节的、变戏法的；一次给三个让正文自己挑；不花回复）、小剧场（社区作者写的番外提示：可以「在手机里演」，手机自己写给你看，不进正文，演好的都留着、想删就删，还能存成图片（几种样子、可以给自己的名字打码）；也可以放进酒馆输入框，自己看过再发；能许个愿让手机演一出，也能把自己写的、在别处看到的提示存进「我的剧目」一直玩；现在有特蕾莎的「阿P的魔丸小剧场」201 个、诶嘿的「诶嘿小剧场」277 个，每组用作者自己的头像和配色）、塔罗（78 张牌面，抽一张，牌会扣着最近的剧情说话，最后给一个古怪的小动作）、时光胶囊（写一封信封进胶囊，剧情时间走到那天才打得开；可以请角色在信纸背面也写几句，到那天两半一起展开；也可以约好「等某件事」再开，剧情里那件事一发生它就破封；剧情跳过好几年，信会泛黄落灰；角色偶尔会偷偷埋一颗给你，闹翻了也可能追回去烧掉）、养猫（和角色一起养一只三花小猫：它坐在桌面上，聊天时蹲在输入框边，你打字它也打字；饿了你们俩都能喂，你好几天没来会有人替你喂；喂满 7 天开口说话，满 30 天每天叼一件小东西给你；不另外消耗回复）、查岗（翻一翻角色的手机：聊天、浏览记录、购物车、备忘录、相册，还有藏起来的私密记录；放下手机时有可能被发现，被发现了正文和私聊里对方都会知道；不想要可以在里面关掉，关掉就不写进正文）、情趣衣橱（成套的情趣内衣、猫耳猫尾、玩具；穿上以后正文知道；图取自「镜前私语」）、阅读（过了版权期的书：小说、散文、诗、童话、笑话，还有成人向的几本；下载到本地，断网也能读；也能导入自己的 TXT、EPUB、HTML，AO3 下载的 EPUB / HTML 可以直接导，文件只存在你这台设备上；点一句话可以划线、分享给角色，或者问 AI，每问一次消耗 1 次回复）、小游戏（五子棋可以选「只下棋」：对手不说话，不消耗回复）、小商城（聊天气泡皮肤）、TOY·LINK（遥控装置；电脑或手机上开着 Intiface Central，还能带动你自己的真玩具：跳蛋、震动棒、会震或会套弄的飞机杯都行，强度有上限，顶上「立刻停」随时能停）、小狸Live（几位围观的角色坐在故事外面看你玩，手机本来就要找 AI 时顺便吐槽两句，不另外消耗回复；第一次点开先选谁来看，在里面跟他们说话每句消耗 1 次回复）、相册（在正文里选中一段字，旁边浮出「📷 拍下来」：AI 先把这一段写成画面，再交给你自己填的画图服务（NovelAI，或者支持 NovelAI 格式的公益站；也能填 OpenAI 格式 / Gemini；本地跑着 ComfyUI 的，填个地址、读一下模型就能用，酒馆「图像生成」里配好了 ComfyUI 的也能直接借来用）画成照片放进相册；画风可以存好几串，每一串有一张样图，别处看到的画风串直接贴进来就能用；点开一张能看到「那天」发生了什么、改成自己的话，也能回到那一楼；正文一个字不动；点了才画，一次一张）、钱包。桌面图标长按可以拖着换位置。
- **论坛的板块**：顶上一排板块，点哪个看哪个，这时候点 ↻ 只刷那一个。「征友」里看对眼了点「私聊楼主」，聊起来就是帖子里写的那个人。「＋ 加板块」可以自己开，写一句这里聊什么，大家就照着发；作者写进卡里会带给玩家。
- **一次回好几条**：论坛、微博、小红书、Instagram、超话的帖子下面，写一条按回车先攒着，也能换一楼接着回，最后点「发送」一起发，只用 1 次回复。点谁的头像进私聊，对方都记得是哪条帖子、自己回过什么。
- **狸猫峡谷**：五个人开黑的小游戏，弹弓加推塔。按住自己往下拽、松手飞出去撞狐狸、撞塔，也能把队友抓起来甩。队友是通讯录里的人，人不够有四只峡谷里的狸猫来凑；每个人照自己的性子玩，会护着你，也会抢人头、去钓鱼、反手把你甩出去，各有各的大招和开局时的小算盘。一局两分钟左右，打的时候不花回复：开局前 1 次，打完想看大家在群里怎么说再 1 次（下一局的主意一起写好，接着打不用再问）。打完可以插入正文，之后和他们聊天，他们记得这一局。
- **图标**：桌面可以换一整套图标包（「黑白猫」「黑白蜡笔小狗」「橄榄绿短信」，都是张伟画的，在小商城里买；黑白猫里小狸Live、阅读、相册、超话这四张是我们照着他的画风补的），也能给单个 app 换一张自己的图（相册里选或者贴链接）；作者可以把它们写进卡里，这张卡上玩家不用买。
- **手机外壳**：小商城里还能给整部手机换壳（默认是核桃木，另有「蜡笔小狗」「橄榄绿短信」「蓝裙绒草」「蒋默_好大鱼」「像素水獭」和「圣诞珐琅徽章铺」——「橄榄绿短信」壳不变、屏幕换成橄榄绿单色液晶）。平板、电脑上看得最清楚；手机屏幕上狸猫机是铺满的，壳只剩一窄圈。
- **美化套装**：小商城「套装」页签里，一位画师的一整套（图标、聊天气泡、正文气泡、外壳，「橄榄绿短信」还带一张液晶屏壁纸）点一下全换上，没买的几样一起买比单买便宜；换上以后每一样还能单独换。壁纸也能在 设置 →「背景图」里单独选。
- **剧情时间**：手机的时钟和日期跟着剧情走。
- **怎么用 / 常见问题**：第一次打开手机有一张「怎么用」，设置里随时能再看。
- **作者向导**：设置最上面「给这张卡配手机 · 作者向导」，一步一步配好再写进卡里。
- **手机专用 API**（可选）：手机聊天可以走另一套便宜的接口，不占正文的额度。AI 不肯写的时候，手机会用你现在的预设再问一次；还是不肯，就把它的原话弹出来给你看（「AI 拒绝记录」在设置最下面）。
- **大号和小号**：聊天底下「我 → 新建小号」，一部手机上几个网名：每个号自己加好友，有自己的聊天、群聊和朋友圈，微博、小红书、Instagram、论坛、超话也各是一份，对方只当你是陌生网友。建过小号以后桌面上多一个「账号」，点一个号，整个手机一起换过去。剧情里写明发给哪个网名，消息就进哪个号。小号聊的也会写进正文，只出现网名；不想写，在那个号的名片上关掉「聊天也写进正文」。钱包、外卖、同城、猫是整部手机共用的。
- **备注和「这个号是谁的」**：资料页能给人写备注（只有你看得到）；剧情里的人也可能换个网名来找你（设置「有人开小号来找你」，默认不会；打开以后看各人的性格，爱得重的、嘴硬的、爱捉弄人的才会来），认出来了就在那个号的资料页写上是谁，猜错了能撤回。
- **朋友圈**：点头像进那个人自己的朋友圈，能翻最近发的；自己和别人的都能删；背景可以自己选图，拖动、放大到合适的位置。
- **等 AI 多久**（设置）：AI 一直不回时，等多少秒算没回，自己填（20～3600 秒，默认 5 分钟）。
- **刷新手机**（桌面图标）：点一下不用进页面，微博、小红书、Instagram、论坛、超话、同城一起换新，只用 1 次回复；刷好的图标上挂新条数，打开就消。
- **夜间模式**（设置）：关 / 开 / 跟着系统，整台手机换成暖色深底，聊天背景压暗。
- **手机里的人发不发表情包**（设置）：选「不发」，角色只打字；你自己照样能发。
- **手机用的预设和世界书**（设置）：手机可以跟着酒馆现在用的预设，也可以单独给手机挑一套；「手机提示词」里能勾聊天口味、写一段自己的要求、挂好几本世界书，所有卡通用；角色专用的书可以设成「只这张卡」，换卡就不带。整段带上不截断，太长只提醒一句。

## 作者：给卡配手机

只有一条路：把狸猫机放进你这张卡的角色脚本，配好，写进卡里，导出卡。

**先放进卡里**：打开你的卡 → 酒馆助手 → 脚本库 →「角色脚本」→ 导入 `狸猫机-在线版.json`，再把它的开关打开。（你自己全局也装着的话没关系，同一时间只会有一部手机。）

然后照这 7 步配（设置 →「给这张卡配手机 · 作者向导」里也是这几步，每一步旁边写着现在做到哪了，可以跳着做）：

1. **通讯录**：「从这张卡里找人」或者自己加。
2. **头像和关系**：给主要的人换头像、填关系。
3. **群**（可以跳过）：建群、选成员。
4. **装什么**：要哪些 app、微信、WhatsApp 还是 LINE、开不开钱包；每个 app 下面可以写一两句它在这张卡里是什么样（比如「这张卡的论坛是军校内部的匿名墙」），手机写这个 app 时会照着来。
5. **好看**：主色、背景图、气泡、图标。
6. **试聊一下**：给主角发一条，看回得像不像；点主角的头像能看手机读出来的人物小卡（小卡是每个玩家在自己的聊天里重新读的，不写进卡）。
7. **起名字，写进卡里**：「手机叫什么」，然后点「写进卡里」。

最后导出这张卡。玩家导入这张卡就有手机，打开就是你配的样子，什么都不用另外装。

**在开场白里写手机消息**：开场白里有人给 {{user}} 发消息，照下面的格式一条一行写在消息到达的地方。正文里会画成气泡，玩家打开这一页时手机也会把它们收进对应的聊天里（正文里的字原样不动）。

```
[消息|左|沈锡元|21:30]：到家了吗
[语音|左|沈锡元|0:12|短|21:31]：你怎么还不回我
[转账|左|沈锡元|21:32|奶茶钱]：￥20
[图片|左|沈锡元|21:33]：路灯下蹲着一只橘猫
[表情|左|沈锡元|摸摸头]
[消息|右|{{user}}|21:34]：刚到家
```

- 发信人用通讯录里的名字原样写。
- {{user}} 自己发的：第二格写「右」，发信人写 `{{user}}`。
- 通讯录里没有的人，在这个人第一条消息上面加一行：`[新联系人|陈惟]：隔壁班的转学生，说话很冲`
- 群里的消息夹在两行中间。群要先在作者向导第 3 步「群」里建好，群名一字不差：

```
[群聊|高三（2）班]
[群消息|左|林溪|21:35]：明天交作业！
[群消息|左|陆飞|21:35]：？？？
[/群聊]
```

- 时间写剧情里的时间，往后走，不早于前面的消息。
- 表情包那一行不写时间。
- 卡里已经有自己一套 `[消息|…]` 写法和美化正则的，照你自己的写；手机一样读得进来，气泡交给你的正则画。

**想给卡做自己的 app**（宫斗卡的敬事房、修仙卡的传音玉简、每天摇一支的今日签……）：看 [docs/自己做app.md](docs/自己做app.md)——复制一份说明给外面的 AI，它写好的脚本放进卡的角色脚本，手机桌面上就有了，导出卡时跟着走。

## 什么跟着卡走

**跟卡走**：狸猫机本身（在卡的角色脚本里）；点「写进卡里」时写进角色卡变量的这一套——手机的名字、装了哪些 app（连同每个 app 下面写的那一两句）、微信 / WhatsApp / LINE、主色、背景图、钱包开关和开局金额、通讯录和群、围观的角色（小狸Live 里选的那几位）、翻糖的两个选择、气泡和图标（作者放进卡里的皮肤、图标包这张卡上不用买；单独换的图标也一起写进去）、每个人用什么声音（只有音色，不带语音密钥）、桌面图标的默认排列。相册里选的头像和背景图会嵌进卡里。

**不跟卡走**：手机专用 API 和密钥、语音设置和密钥、画图设置和密钥、提示词开关、表情包会发 / 不发、悬浮球显示、手机大小、夜间模式、折叠默认、读多少正文（都在玩家自己的浏览器里）；买到的气泡皮肤、图标包和自己排的桌面（玩家自己的，每张卡都在）；聊天记录、通话记录、钱包余额、各 app 的内容、人物小卡、小狸Live 里的话、相册（跟着每一个聊天存；照片本身存成酒馆的文件）；玩家在这张卡上自己改的设置（存在玩家自己的酒馆里）。

## 隐私

手机全部在你自己的浏览器和酒馆里跑，聊天记录、设置、人物小卡都存在你的酒馆里，问 AI 走你自己的酒馆连接（或者你填的手机专用 API）。手机会访问的外部地址只有这几个：

- **在线版**拉脚本：jsDelivr（三个域名轮着试），先问一下现在该用哪个版本（作者自己的版本指针，只读；拿不到就问 GitHub API）。离线版没有这一步。
- **表情包图片**：catbox.moe，挂了从 jsDelivr 拿备份；另有 12 张在本仓库 `stickers/`。
- **公开仓库里的图**：塔罗牌面、狸猫魔爪的转盘、陌生人的默认头像、图标包，用到的时候才从 jsDelivr 拿（和脚本同一个版本）。
- **语音**：只有你在 设置 →「语音」里填了语音服务，点语音条、打电话时才会把要念的那句话发给你填的那一家（Fish Audio / ElevenLabs / OpenAI 兼容 / Gemini / MiniMax / 你自己的本地服务）。密钥只存在你的浏览器里。
- **翻糖的照片**：只有你在翻糖里选了「用图库」才会拉照片索引和图片（作者的公开图库）。
- 你或作者贴进去的头像 / 背景图链接，从那个地址加载。
- **给作者报错**（设置 →「给作者报错」）：只有你自己点了「直接发给作者」才会发一次，发到作者的报错表（Supabase，只能写进去、谁也读不到别人的），只给作者看。发的是你在那一页写的「发生了什么」、愿意留的联系方式，和你勾上的几项：版本和浏览器、预设名和 AI 名、开着的 app 和开关、最近一次「检查一下能不能用」的结果、最近的 AI 拒绝记录（AI 的原话，可能带剧情里的字，可以关）、手机最近的运行记录（人名抹掉）；这张卡的名字要你自己勾。永远不发 API 地址、密钥、聊天记录、正文、人物小卡、通讯录。不想发也可以点「复制报错内容」自己贴。

除了上面你自己点的那一下，不收集、不上传任何东西；聊天内容永远不上传。

## 需要

- SillyTavern + **酒馆助手（JS-Slash-Runner）4.8.3 或更新**（按 4.11.3 的文档写的）。

## 致谢

- 💬 聊天以 ```` ```chat ```` 围栏写入正文、渲染成气泡，聊天里的日期与时间分割线 —— 方案来自 UWU 老师
- 😀 88 张表情包 —— 《霖州往事》作者好大鱼老师授权提供，感谢好大鱼老师
- 🎙 语音引擎 —— 移植自常夜灯老师的《镜译》与 Yoren 老师的《通用通讯终端 V4》，感谢两位老师授权
- 📞 语音 / 视频通话 —— 移植自好大鱼老师的《霖州》，好大鱼老师授权，感谢好大鱼老师
- 🎭 小剧场 —— 特蕾莎老师的「阿P的魔丸小剧场」和诶嘿老师的「诶嘿小剧场」，感谢两位老师
- 👥 大号小号、备注、NPC 小号、朋友圈的新玩法 —— Between 老师设计并捐出，感谢 Between 老师
- 🐱 「黑白猫」图标包 —— 张伟画的
- 📟 「橄榄绿短信」一整套（图标、聊天气泡、正文气泡、液晶屏外壳和壁纸）—— 张伟画的
- 🌾 「蓝裙绒草」一整套（聊天气泡、正文气泡、手机外框）—— jackkang 画的
- 🐈 「蒋默_好大鱼」一整套（两款聊天气泡、正文气泡、手机外框）—— jackkang 画的
- 🎄 「圣诞珐琅徽章铺」一整套（30 枚图标、聊天气泡、正文气泡、手机外壳和壁纸）—— jackkang 画的
- 🎨 相册的「水晶梦幻」「柔光暖调」两套画风 —— wzqyyy 分享，样图也出自这位老师
- 📚 阅读里的书 —— 都是过了版权期的作品，文本大多来自维基文库；每本书的出处和为什么算公版，写在仓库的 books/来源.md
- 🎛 TOY·LINK 遥控装置 —— 来自我们的好朋友 jackkang 的 TOY·LINK（遥控装置模拟器），狸猫机里是照 v2.0.0 放进手机的版本。想装到别的卡上：https://discord.com/channels/1134557553011998840/1558769823352102943
- 🎁 LINK —— 来自我们的好朋友 jackkang 的 LINK·OS，点开就是他做的整台小手机
- 🔍 信息流里点头像进主页、顶上的搜一搜 —— 点子来自 cy0150

## 授权

可读可学，用了要署名，详见 [LICENSE](LICENSE)。代码原样公开、没有压缩混淆。作者把狸猫机放进自己的卡里一起发布是本来的用法，卡里注明「手机：狸猫机 Tanuki Phone（fannnnnnn）」即可。

---

## English

**Tanuki Phone** is a floating in-story phone for SillyTavern, packaged as one Tavern Helper (JS-Slash-Runner) script. Install it once as a global script and every character card gets a phone; card authors can also configure the phone (contacts, group chats, apps, colours, name) and write that configuration into their card.

**Players**: Tavern Helper → Script library → *global scripts* → import `狸猫机-在线版.json` (the online version always loads the latest release; `狸猫机-离线版.json` has everything embedded) and switch it on (imported scripts start disabled). Every card now has a phone; hide it on one card with 「这张卡关掉手机」. If a card ships its own copy, only one phone runs (newer version wins; on a tie the card's copy), and either 「📱手机」 button works.

**Features**: WeChat-, WhatsApp- or LINE-style private and group chats with stickers, red packets and voice notes (read aloud if you configure a TTS service) and voice / video calls; contacts as data (an empty card can scan its own description and lorebook to suggest contacts); per-contact profile pages; bilingual chat (choose English, Japanese, Korean, German, Russian, Spanish or Cantonese per contact, and each message carries a Chinese translation you can unfold); per-chat persona notes read once by the main model; chats written back into the story as a folded ```` ```chat ```` block; incoming messages from the story, including message lines written in the phone's format inside the story text (opening greetings too); default avatars for strangers; optional apps (feeds, dating app, food delivery, mini games, bubble-skin shop, wallet, a reader with public-domain books (tap a sentence to underline it, share it into a private chat, or ask the AI about it), a photo album (select a passage in the story, tap 「📷 拍下来」, and it is drawn through your own image service — NovelAI or a NovelAI-compatible endpoint, OpenAI-style or Gemini — into the album, with a note about that day and a jump back to the floor), and 「小狸Live」: a few off-stage commentators who chime in when the phone calls the AI anyway); story-synced clock; rearrangeable home screen; icon packs (the first one, 「黑白猫」, drawn by 张伟, sold in the in-phone shop) and per-app custom icons; an author setup guide; optional separate API for phone traffic; when the model refuses, the phone asks once more through the player's own preset, and a final refusal is shown to the player instead of failing silently.

**Authors**: import `狸猫机-在线版.json` into your card's *character scripts* and switch it on, then follow the 7 steps (also in Settings → author guide): contacts → avatars and relations → groups (optional) → which apps → looks → test chat → name the phone and write it into the card. Export the card; players get the phone with it and need nothing else.

**Privacy**: everything runs in the player's own browser and tavern. The only outside requests are the online loader's script fetch (jsDelivr) and version pointer (read-only; GitHub API as fallback), sticker images (catbox.moe, jsDelivr backup), pictures from this repository when they are used (tarot art, the prize wheel, default avatars, icon packs; jsDelivr), image links pasted by the author or player, the TTS service the player configured (only when a voice note is played or during a call), and — only if the player enables photos in the dating app — the photo index and pictures.

**Requires**: SillyTavern with Tavern Helper (JS-Slash-Runner) 4.8.3 or newer.

**Credits**: the ```` ```chat ```` story-fence approach and the chat date/time divider rule — UWU; the 88 stickers are provided with permission by 好大鱼, author of *霖州往事* (not covered by this licence). The voice engine is ported from 常夜灯's 《镜译》 (MirrorTranslate) and Yoren's 《通用通讯终端 V4》, and voice / video calls from 好大鱼's 《霖州》, all with their permission. The TOY·LINK app is by our friend and co-author jackkang (v2.0.0 adapted for the phone).

**Licence**: free to read and learn from; credit "fannnnnnn" and link this repository when you publish something that uses it; no wholesale re-uploads or reskins. Embedding the phone in your own card is the intended use. The code is published as-is, not minified or obfuscated. See [LICENSE](LICENSE).
