# 狸猫机 app 开发说明（给 AI 看的 · 接口第 3 版 · 狸猫机 1.28.0 起）

你要帮我（一位写角色卡的作者）给「狸猫机」写一个 app。这份说明就是你需要的全部信息：先读完，再照它写。

## 1. 狸猫机是什么

- SillyTavern（酒馆）里的一部悬浮小手机，本身是一个「酒馆助手」（JS-Slash-Runner）脚本。玩家在角色卡的故事里谈恋爱、过日子，这部手机就是玩家在故事里的那部手机：和卡里的人发消息、刷动态；手机里发生的事，写正文的 AI 也知道。
- 桌面上有自带的 app（微信、微博、外卖、塔罗……）。作者可以另写一个酒馆助手脚本，给手机加自己的 app，叫「卡里的 app」。你要写的就是这样一个脚本。
- 你写的整段代码会被原样粘进酒馆助手的一个新脚本。脚本跑在酒馆页面里一个看不见的 iframe 里（以模块方式运行，严格模式）；手机在酒馆页面上，也就是你脚本里的 `window.parent`。

## 2. 交出来的是什么

- 一整段 JavaScript，能直接粘进脚本。不是 HTML 文件，不要 `<script>` 标签。
- 写成 ES5 最稳：`var`、`function`、字符串拼接。不用 import / export、不用打包工具、不引外部库。
- 只有一个文件，整段包在 `(function () { ... })();` 里，变量都放在里面。
- 看不见的字（零宽空格、回车这些）在正则和字符串里写成转义：`/\u200b/g`、`'\r'`。直接放进去的看不见的字，作者复制粘贴时常常被吃掉，剩下的 `//g` 会被当成注释，整段代码就跑不起来了。
- 不发网络请求（fetch、XMLHttpRequest、外部脚本、外部字体都不要）。需要 AI 就用 `phone.ai.ask`，要画图用 `phone.image.draw`。图片可以用 https 地址或 data URL。
- 界面上的字、给 AI 的要求，都用作者跟你说话的语言写。
- 代码控制在 600 行以内。

## 3. 登记：让 app 出现在手机桌面上

脚本最后一行这样登记（先装手机还是先装你的脚本都行，手机醒来会把排着的都收下）：

```js
(window.parent.TanukiPhoneApps = window.parent.TanukiPhoneApps || []).push(app);
```

- 脚本关掉、换卡时，app 自己会从桌面上消失；再打开又回来。改了代码保存（脚本重载）= 换成新的那一份。
- 手机版本太老（没有这个接口）时什么都不会发生，也不报错。要判断就看 `window.parent.TanukiPhone`：有它就是 1.16.0 以后的手机在跑，`TanukiPhone.api` 是接口版本（现在是 2）。
- 第 2 版（1.23.0）加的几样，见第 6 节开头。玩家的手机可能还是第 1 版：用它们之前先看 `phone.api >= 2`，不够就把那个按钮藏起来，或者换成第 1 版能做的。
- 第 3 版（1.28.0）加了 `phone.toy`（真玩具）。用之前先看 `phone.api >= 3`。

## 4. app 的定义

```js
var app = {
  id: 'jinriqian',        // 必填。小写英文字母开头，只用小写字母、数字、- 和 _，2 到 20 个字。定了别改（存的东西按它存）
  name: '今日签',         // 必填。桌面上的名字，最多 12 个字
  icon: '🎋',             // 一个 emoji 或一两个字；或者内联 SVG 字符串（'<svg viewBox="0 0 60 60">…</svg>'，画满整个方块，手机裁成圆角）；
                          // 或者图片地址 / data URL。不写就用名字的第一个字
  color: '#C8553D',       // 可选。图标底色（emoji、字那种图标用得上），写成 #RRGGBB
  note: '一句话说这个 app 干什么',      // 可选，最多 60 字。设置里显示；手机替你找 AI 时也会告诉 AI
  init: function (phone) {},             // 可选。登记成功后调一次：挂事件、加样式放这里
  open: function (screen, phone) {},     // 必填。玩家点开 app 时调：在 screen.el 里画界面
  badge: function () { return 0; },     // 可选。桌面图标右上角的数字（0 = 不显示）
  onClose: function () {}                // 可选。玩家离开这个 app 时调
};
```

- 这些 id 是手机自己在用的，换一个：chat weibo xhs ins forum swipe food news paw games skins toy tarot skit peek boudoir read live luxury settings ball desk home wallet phone tanuki system app apps wechat whatsapp line icons wizard xapp。
- 每次打开都会重新调 `open`：要记住的东西放在你自己的变量或者 `phone.data` 里。手机合上再打开不算重新打开，页面原样留着。

## 5. screen：这一页

- `screen.el`：你的页面（一个 div），往里放 HTML、挂事件。它在一个隔开的 Shadow DOM 里：你的样式不会漏到酒馆，酒馆的样式也进不来。找自己的元素用 `screen.el.querySelector(...)`（你脚本里的 `document` 是你自己那个 iframe，找不到它们）。
- `screen.setTitle('标题')`：改顶栏的标题。
- `screen.setChrome({ headerBg, headerColor, bodyBg })`：手机的顶栏和页面外框换成你 app 的配色。`headerBg` 顶栏背景，`headerColor` 标题和返回键的颜色，`bodyBg` 页面外框的背景。背景可以是颜色或渐变；每项最多 200 字，带 `url(` 的不收。没给的那项用手机皮肤的，`setChrome(null)` 全部还原。app 里翻页一直保留，离开 app 自动恢复。至少用上一项时返回 `true`。1.24.0 起才有，老版本的狸猫机没有这个方法，调之前先看 `if (screen.setChrome)`。
- `screen.setChrome({ header: false })`：把手机那一行顶栏（‹ 和标题）藏起来，你的 app 从状态栏下面就开始画（可以和上面几项一起给）。**藏了就要自己做退出键**：给一个按钮加上 `data-tp="back"`，比如 `<button data-tp="back">‹</button>`，手机替你接：子页面点了回上一页，第一页点了退出 app 回桌面。每一页都要有这个键，放在你自己那排顶栏的**最左边**。右上角别放按钮，手机关掉的 × 就在它正上方，挨着容易点错；最底下中间那条横杠是手机回桌面用的，那里也别放东西。
- `screen.push('标题', function (sub) { ... })`：打开一页子页面，`sub` 和 `screen` 一样用；玩家点左上角 ‹ 回上一页。也返回 `sub`。
- `screen.back()`：回上一页（已经在第一页就回桌面）。`screen.close()`：回桌面。
- `screen.isOpen()`：这一页还开着吗。等 AI、等存档这种晚一点才回来的，先看一眼再改界面。

样式：

- 直接在 HTML 里写 `<style>…</style>`，或者用 `phone.css('…')`（存一份，之后每一页都带上，`init` 里调一次就够）。只管你自己这几页。
- 现成的几个样子，直接用：`tp-card`（白底圆角卡片）、`tp-title`（小标题）、`tp-hint`（灰色小字）、`tp-row`（一行横排）、`tp-btns`（一排按钮）、`tp-btn`（按钮）、`tp-btn pri`（主按钮，跟着手机的主色）、`tp-hand`（手写字：手机会自己加载一套手写体，没网时用系统里的行楷 / 楷体；手写体的字看着小，字号往大了写）。输入框、下拉框已经有干净的样子。
- 颜色变量：`--tp-ink`（字）、`--tp-ink2`、`--tp-ink3`（浅一些的字）、`--tp-line`（细线）、`--tp-accent`（手机的主色）、`--tp-accent-soft`（主色的浅底）、`--tp-rose`。用法：`color: var(--tp-ink2)`。
- 页面大约 300 像素宽（窄的手机上更窄），竖着排，宽度别写死。

## 6. phone：手机给你的东西

同步的直接返回；标着「→ Promise」的返回 Promise，失败时 reject 一个 Error：`e.message` 是能直接给玩家看的一句话，`e.code` 是原因（`off`：手机没在跑，或者这个 app 已经不在手机上了；别的写在各条下面）。

第 2 版（狸猫机 1.23.0 起）加的：`vars.get`、`worldbook.list`、`persona`、`chat.receive`、`story.setContext` / `story.context`、`ai.later` 的 `slot`、`image`、`voice`、`'contact'` 事件。第 1 版的手机上它们是 `undefined`，先看 `phone.api >= 2`。

**界面**

- `phone.ui.toast(文字)`：屏幕上弹一行字，两三秒后消失。
- `phone.ui.confirm(问题, 确定按钮的字?)` → Promise<true / false>：手机弹一张确认卡（「好 / 算了」）。
- `phone.ui.pickContact(标题?)` → Promise<联系人 / null>：弹出通讯录让玩家选一个人；点了「算了」是 null。

**只读的信息**

- `phone.user()` → `{ name }`：玩家在故事里的名字。
- `phone.contacts()` → `[{ id, name, relation, avatar }]`：通讯录里的人（`avatar` 是图片地址，可能是空的）。
- `phone.groups()` → `[{ id, name, members: [联系人 id] }]`：群。
- `phone.storyTime()` → `{ time: '21:40', date: '12月4日 星期四', day: '12月4日', fromStory: true }`：手机时钟，跟着故事里的时间走（`fromStory` 为 false 时是现实时间）。认「故事里的同一天」用 `day`。
- `phone.recentStory(n)` → `[{ id, from: 'user' 或 'ai', text }]`：最近 n 楼正文（1 到 8，默认 3），思维链、状态栏这些已经去掉，只剩正文；每楼是全文（怪楼超过 20000 字时留结尾），最新的在最后。老手机（狸猫机 1.40.1 以前）每楼只给开头 1500 字。
- `phone.vars.get(路径?)`：读这个聊天的变量（只读）。路径用点隔开，比如 `'stat_data.林晚.好感度'`；先找最新几楼的楼层变量（MVU 的 `stat_data` 在那里），再找聊天变量；没找到、路径又不是 `stat_data` 开头，会补上 `stat_data.` 再找一次（所以 `'林晚.好感度'` 也行）。找不到是 `undefined`；不写路径是整份（聊天变量和楼层变量合在一起）。拿到的是拷贝，改了不影响故事。手机自己的变量不在里面。旧版 MVU 的值是 `[值, 说明]` 一对，取 `[0]`。
- `phone.worldbook.list(关键词?)` → Promise<`[{ book, uid, name, keys, content, enabled }]`>：读这张卡自己的世界书（主世界书和附加的；玩家别的世界书读不到）。`book` 出自哪一本，`uid` 条目在那一本里的编号（`book` + `uid` 认得出同一条），`name` 条目名，`keys` 关键字，`content` 正文，`enabled` 开没开着：关着的条目也给（只给 app 用的资料可以放在关着的条目里，正文 AI 看不到）。给了关键词就只要条目名或关键字里含它的（不分大小写）。最多 300 条，每条正文最多 20000 字。
  - 关键词不查正文：要找写在条目正文里的记号（比如 `<白桃_id6>`），不给关键词拿全部，自己在 `content` 里找。
- `phone.persona(联系人id 或 'user')` → Promise<文字>：这个人的设定。手机在这个聊天里给 TA 整理过的人物小卡优先，没有就从这张卡的世界书里找（不找 AI、不花回复）；`'user'` 是玩家自己的设定（没写就是 `''`）。最多 20000 字。`e.code`：`contact` 通讯录里没有这个人。

**和故事打交道**

- `phone.chat.stash(联系人id, 文字, { open: true })` → Promise<true>：把一段话攒进和这个人的私聊，**不发出去、不消耗回复**；默认顺手打开那个私聊，玩家补一句再点 ➤ 才发。手机会自己弹提示。文字最多 500 字。
- `phone.chat.receive(联系人id, 文字, { type: 'text' })` → Promise<true>：替通讯录里的这个人**发一条给玩家**：进和 TA 的私聊、记未读，开着那个聊天就当场出来。**不找 AI、不消耗回复、不用玩家点**（定时、事件里都能用）。`type`：`'text'` 文字（最多 500 字）、`'voice'` 语音条（文字是 TA 说的话，最多 120 字）、`'pic'` 照片（文字写照片上拍的是什么，最多 200 字）。之后和别的私聊一样，写正文的 AI 看得到。每个 app 一分钟最多 5 条。
  - 通讯录里没有的人：第一个参数传 `{ name: '名字', who: '一句话：身份、和玩家的关系' }`。手机先按名字找；找不到就把 TA 当成剧情里临时来消息的人（只在这个聊天里），玩家在 TA 的资料页点「存进通讯录」才留下。名字是玩家自己的不收（`contact`）。
  - 话是你的代码写好的，照 TA 的性子写；要 TA 自己想一句，先用 `ai.later` 挂个要求，回来以后再 `receive`。
  - `e.code`：`contact` 通讯录里没有这个人（或者 `name` 是空的、是玩家自己）；`empty` 文字是空的；`fast` 太快；`off` 玩家在设置里把你的 app 关了（定时还在跑的话，收到它就停下）。
- `phone.ai.ask(要求, { story: true, contact: 联系人id })` → Promise<AI 写的字>：请 AI 写一段，**消耗玩家 1 次回复**。手机自己带上背景：玩家是谁、手机时钟、通讯录、最近的正文（`story: false` 就不带正文）；给了 `contact` 再带上这个人的设定和最近的私聊。你只写「要什么、写成什么样」。
  - 第一次用时手机先问玩家：「〈app 名〉想找一次 AI（每次消耗 1 次回复）」，玩家选「允许这一次 / 这个聊天里都允许 / 不允许」。
  - 只在玩家点了你 app 里的按钮之后调（点一下最多找一次），而且 app 要开着；同一时间只有一次。在 `init`、事件、定时器、循环里调都会被拒。
  - 要求最多 20000 字（老手机是 4000 字，超出的会被切掉，要紧的写在前面）；回来的字最多 30000 字，原样给你（AI 偶尔会多写一句或者格式不太对，解析时宽松一点）。
  - `e.code`：`denied` 玩家没允许；`tap` 不是玩家点的；`busy` 上一次还没回来、或者手机正忙；`fast` 太快；`closed` app 没开着；`empty` AI 这次没写出来。
- `phone.ai.later(要求, { contact: 联系人id, slot: '格名' })` → true / false：**顺带写，不消耗回复，也不用玩家点**。挂一条要求；手机下一次本来就要找 AI 的时候（玩家和谁私聊、群聊，刷动态）把它一起带上，AI 写回来的那一段用 `'later'` 事件交给你。什么时候回来说不准（玩家不用手机就一直不来），适合不急的、「过一阵 TA 回头看了一眼」的东西。
  - 每个 app 最多同时挂 3 格：`slot` 是格名（最多 20 个字，不写就是 `''` 那一格），同一格再挂就换掉旧的，第 4 格挂不上（返回 false）。一次只带一条，几格、几个 app 都挂着时轮着带。要求最多 1200 字，写回来的最多 2000 字。给了 `contact`，AI 以这个人的身份、照这个人的性子写。
  - 要求里写清楚要几行、什么格式，回来以后照格式拆（宽松一点）。AI 这次没写就接着挂，等下一次；跟了 6 次还没写就放下。
  - 挂着的不存档：换了聊天、脚本重载以后就没了。在 `init` 和 `'chat'` 事件里，按你自己存在 `phone.data` 里的东西重新挂。
  - `phone.ai.cancelLater(格名?)` 拿下来（不写格名就全拿下来）；`phone.ai.laterPending(格名?)` → 那一格挂着的要求（不写是 `''` 那一格；没有就是 `''`）。

  ```js
  phone.on('later', function (r) {
    // r.text：AI 顺带写回来的；r.ask：当时挂的那条要求；r.slot：哪一格；r.from：是哪一次带上的（比如「和陆明彻私聊」）
    phone.data.set('note', r.text);
  });
  phone.ai.later('{{user}}在冰箱上贴了一张便签：「周六买猫粮」。以你的身份在便签下面手写一句回应，不超过 15 个字，只写那一句。', { contact: c.id });
  ```
- `phone.story.happen(一件事)` → Promise<true>：把一件事挂进**下一轮正文**，写正文的 AI 会把它自然地写进去，**不消耗回复**。每个 app 同一时间挂一件，新的顶掉旧的；那一轮写完就用掉了。手机会自己弹提示。最多 600 字：用第三人称写清楚发生了什么，可以写 `{{user}}`、`{{char}}`。
- `phone.story.cancel()` → Promise：把挂着的那件拿下来。`phone.story.pending()` → 挂着的那件的文字（没有就是 `''`）。
- `phone.story.setContext(文字)` → Promise<true>：给这个 app 挂一段**一直有效的状态**（「{{user}}和陆明彻的共同存款：3200 元」「今天的签：上上签·春风」）。写正文的 AI 每一轮都看得到，到你换掉为止；不消耗回复、不会用掉，刷新以后还在（跟着这个聊天存）。每个 app 一段，再设就换掉，`setContext('')` 拿掉。最多 800 字。`phone.story.context()` → 现在挂着的那段（没有就是 `''`）。
  - 和 `happen` 的分别：`happen` 是「下一轮发生一件事」，写完就用掉；`setContext` 是「现在是这样」，一直在。状态一变就整段更新。

**画图和念出来（第 2 版）**

- `phone.image.draw({ tags, people, size, note })` → Promise<`{ id, src }`>：用玩家在「相册」里设好的画图接口画一张，**花玩家一次画图额度**，画好也放进相册。
  - `tags`：画面，写**英文** danbooru 风格标签，逗号隔开（`'1girl, holding umbrella, rainy street, night'`）；玩家选的画风、反向词手机自己加。`people`：画里有谁，`[联系人id 或 'user']`，手机按相册里存着的长相补上。`size`：`'竖'`（默认）/ `'横'` / `'方'`。`note`：一句中文，记在相册那张照片下面（最多 200 字）。
  - 和 `ai.ask` 一样：只在玩家点了你 app 里的按钮之后调（点一下最多画一张），app 要开着；第一次用时手机先问玩家「〈app 名〉想画一张图」。要画十几秒到一分钟，手机自己弹「在画」「画好了」。
  - `src` 能直接放进 `<img src>`；把 `id` 存进 `phone.data`，以后用 `phone.image.get(id)` → Promise<src> 拿（只认这个 app 自己画的；玩家在相册里删掉了是 `''`）。
  - `e.code`：`nocfg` 玩家还没设画图（`e.message` 告诉玩家去哪儿设）；`tags` 画面里没有英文标签；`busy` 上一张还在画；`denied` `tap` `closed` 同 `ai.ask`；`fail` 没画成。
- `phone.voice.speak(文字, { contact: 联系人id })` → Promise<true>：用玩家配好的语音念一段，**用玩家语音服务的额度**；给了 `contact` 就是这个人的声音。念完（或者被停下）才 resolve。最多 300 字，括号里的动作描写不念。
  - 和画图一样：玩家点了按钮之后、app 开着；第一次手机先问「〈app 名〉想用你的语音念一段」。玩家离开这个 app 就停。`phone.voice.stop()` → true / false：停下这个 app 正在念的。
  - `e.code`：`nocfg` 玩家没配语音；`muted` 玩家设了这个人不出声；`contact` 通讯录里没有这个人；`empty` 文字是空的；`denied` `tap` `closed`；`fail` 没念出来。
- 这两样的按钮上写清楚用的是什么，比如「画一张（用一次画图额度）」「念给我听（用语音额度）」。
- `phone.toy`（第 3 版，狸猫机 1.28.0 起）：让**玩家自己**连在 TOY·LINK 上的真玩具动起来（玩家用 Intiface Central 连的蓝牙玩具：跳蛋、震动棒、会震或会套弄的飞机杯…）。玩家没连，什么都不会动。
  - `phone.toy.state()` → `{ on, toys: [{ name, can }], paused, playing }`：`on` 是玩家连着、至少有一台能动；`can` 里是 `'vibrate'` 震、`'rotate'` 转、`'stroke'` 套弄；`paused` 是玩家按着「立刻停」；`playing` 是现在有 app 在放。
  - `phone.toy.play([{ level: 0..1, ms }, …])` → Promise<true | false>：一段一段按顺序放。`level` 是强度（0 停、1 最强），`ms` 是这一段多久（100 到 60000）。最多 20 段，加起来最多 1 分钟。放完 resolve `true`；被打断（玩家按「立刻停」、断开、换聊天、`stop()`、另一次 `play` 顶掉）resolve `false`。实际强度不会超过玩家自己设的上限；套弄的玩具按强度决定套多深、多快。
  - 第一次用时手机先问玩家「〈app 名〉想让你的玩具动起来」，这时 app 要开着（不用玩家刚点过）。玩家选了「这个聊天里都允许」以后，app 不开着也能放，比如在 `phone.on('floor', …)` 里照正文发生的事让玩具动一下。
  - `phone.toy.stop()` → Promise：停下这个 app 正在放的。
  - `e.code`：`off` 玩家没连真玩具（`e.message` 告诉玩家去哪儿连），或者在设置里把你的 app 关了；`paused` 玩家按着立刻停；`closed` 第一次要问玩家、但 app 没开着；`denied` 玩家不允许；`bad` `long` 参数不对。
  - 玩具只认玩家本人，做成「TA 拿着遥控器」「剧情里发生了什么，玩家手上的玩具跟着动」都行。强度从低往高走，一次放几秒到几十秒就够；不用循环和定时器一遍遍 `play`。页面上放一个明显的「停」按钮（调 `phone.toy.stop()`）；`state().on` 是 false 时，玩具相关的按钮藏起来，或者写「先在 TOY·LINK 里连上真玩具」。

  ```js
  btn.onclick = function () {
    phone.image.draw({ tags: '1girl, holding umbrella, rainy street, night, city lights', people: [c.id], note: '雨夜里等你下班' })
      .then(function (r) { phone.data.set('pic', r.id); img.src = r.src; })
      .catch(function (e) { phone.ui.toast(e.message); });
  };
  ```

**存东西**

- `phone.data.get(键)`、`phone.data.set(键, 值)` → Promise<true>、`phone.data.all()`：跟着**这个聊天**存（换一个聊天是另一份；玩家点「清空本聊天的手机记录」会清掉）。值要能变成 JSON；存 `null` 就是删掉；每个 app 每个聊天最多约 64KB。
- `phone.local.get(键)`、`phone.local.set(键, 值)` → true / false：存在**这台设备的浏览器里**（每个聊天、每张卡都是同一份），最多约 200KB。

**事件**

- `phone.on(事件, 函数)`、`phone.off(事件, 函数)`：`'floor'` 正文来了新的一楼（`{ id }`）；`'swipe'` 玩家翻了页（`{ id }`）；`'chat'` 换了聊天；`'open'` 玩家打开了这个 app；`'close'` 玩家离开了这个 app；`'later'` 顺带写的回来了（`{ text, ask, from, slot }`，见 `ai.later`）；`'contact'` 通讯录里多了一个人（`{ id, name }`：玩家加的、故事里新来的都算，换聊天时原来就有的不算）。在 `init` 里挂。
- 事件里做不花钱的事：更新自己的存档、角标、`setContext`，要紧的时候 `chat.receive`。找 AI、画图、念出来留给玩家去点。

**其它**

- `phone.css(样式)`：见上面「样式」。
- `phone.refreshBadge()`：马上重算一次桌面图标上的数字（会调你的 `badge()`）。
- `phone.close()`：回桌面。
- `phone.id`：你的 app id；`phone.api`：接口版本（3；老手机是 1 或 2）。
- 你的代码出错时，手机在你的页面里显示「这个 app 出错了」和错误信息，别的地方照常能用；浏览器控制台里能看到详细的报错。

## 7. 规矩

1. 找 AI 很贵：每次消耗玩家 1 次回复。只在玩家点了写着「（消耗 1 次回复）」的按钮时找；回来的东西存进 `phone.data`，同一件事只找一次。能在本地做的（抽签、掷骰、计数、排版）都在本地做。不急的、想让 TA 自己冒出来的，用 `ai.later` 顺带写（不消耗回复）。画图、念出来也花玩家的额度：按钮上写着「（用一次画图额度）」「（用语音额度）」，画好的存下 `id`，同一张只画一次。
2. 要影响故事，用 `story.happen`（下一轮正文写到一件事）、`story.setContext`（一直有效的状态，每一轮都带）、`chat.stash`（攒进私聊，玩家自己发）或者 `chat.receive`（TA 发来一条）；这几样都不消耗回复。
3. 界面都写在 `screen.el` 里；提示和确认用 `phone.ui`（不用 `alert` / `confirm` / `prompt`）。
4. id、class 的名字随便起（Shadow DOM 隔开了）；手机自己界面上的 class 别拿来用，以后可能会变。
5. 字少、按钮大、手指好点；给玩家看的字放进 HTML 之前先转义（`&` `<` `>` `"`）。
6. 写完自己查一遍：最后那行登记在；没有存档时 `open` 也不会出错；找 AI 的按钮上写着「消耗 1 次回复」，画图、念出来的按钮上写着用的额度；用了第 2 版的东西先看过 `phone.api >= 2`，用了 `phone.toy` 先看过 `phone.api >= 3`、页面上有「停」；没有轮询的定时器；`worldbook.list` 只在 `init` 和换聊天时读；`setContext` 的字短；异步回来以后先看 `screen.isOpen()`。
7. 接口不够用的时候，可以请狸猫机开放新接口。作者要的东西这份说明里没有（比如直接改正文、替玩家直接发消息、联网），就照这份说明里有的接口来做：手机自己的元素、变量、内部函数会随更新变，绕过接口去碰它们，手机一更新 app 就坏，还可能弄乱玩家的存档。先用现有的接口把能做的部分做好，做不到的那一块直接告诉作者，再替作者写一段「接口需求」：这个 app 想做什么、缺的是哪一样（想要的名字、给它什么、拿回什么）、为什么现有的几样不够。作者把这段发给狸猫机的作者，请狸猫机开放新接口：发在 https://github.com/fannnnnnn5822/tanuki-phone/issues ，或者在手机里点 设置 →「给作者报错」。

**省着用：正文的长度、玩家的额度、手机的速度**

正文的长度（token）
- `story.setContext` 的字每一轮正文都会带上，挂着就一直花。写成几行状态（谁、到了哪一步、现在开着什么），一般 200 字以内；800 字是上限，不是目标。状态真的变了才更新，用不上了就传 `''` 清掉。
- `story.happen` 写清楚一件事就够，100 到 300 字。
- `ai.later` 的要求写短（300 字以内），也写明要回来的东西多短（几行、每行多少字）。
- `ai.ask` 只要 app 用得上的那部分：说清楚要几条、每条多长、什么格式。要好几样东西时一次要齐（比如一次要 5 条帖子），不分 5 次找。

玩家的次数和额度
- `ai.ask` 每次花玩家 1 次回复，`image.draw` 花一次画图额度，`voice.speak` 花语音额度。这三样只在玩家点了写着代价的按钮时调，点一下最多一次。
- 回来的东西存进 `phone.data`，下次打开直接用。失败了让玩家自己再点，代码里不自动重试、不循环调用。
- 能在本地算的（计数、阶段、抽签、排版）都在本地算。
- `chat.receive` 留给要紧的时候，一次交互让 TA 来一两条就够。

手机的速度
- `worldbook.list()` 每次都把整本世界书读一遍：在 `init` 和 `'chat'` 事件里读一次，存在自己的变量里，之后用这一份；画界面、每来一楼都用存下的，不重读。
- `vars.get` 在 `'floor'` 事件里读一次，画界面时用存下来的值。
- `phone.data.set` 每次都会写进聊天存档：要改好几样时合成一个对象存一次，不在循环里一条条存；存的东西保持小（几 KB），越攒越多的列表只留最近几十条。图片只存 `image.draw` 给的 id，用的时候 `image.get(id)`。
- 等手机的事件（`floor` `swipe` `chat` `later` `contact`）来更新，不用 `setInterval` 轮询；动画用的定时器在 `onClose` 里停掉。
- 界面整段拼好 HTML 一次放进去，点击挂在外层、用 `data-` 属性分辨是哪个按钮；上百条的列表分页。

## 8. 例子一：你好（最小的 app）

<!-- 例子开始：examples/hello.js -->
```js
// 你好：最小的狸猫机 app（例子）。一页，一个按钮，点了手机弹一句话。
(function () {
  function esc(s) {
    return String(s).replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; });
  }
  var app = {
    id: 'hello',
    name: '你好',
    icon: '👋',
    color: '#F3C7CD',
    note: '最小的例子：点一下按钮，手机弹一句话',
    open: function (screen, phone) {
      screen.el.innerHTML =
        '<div class="tp-card">' +
          '<div class="tp-title">你好，' + esc(phone.user().name) + '</div>' +
          '<p class="tp-hint">这是一个最小的狸猫机 app。</p>' +
          '<div class="tp-btns"><button class="tp-btn pri" data-act="hi">打个招呼</button></div>' +
        '</div>';
      screen.el.querySelector('[data-act="hi"]').addEventListener('click', function () {
        phone.ui.toast('你好呀！');
      });
    }
  };
  (window.parent.TanukiPhoneApps = window.parent.TanukiPhoneApps || []).push(app);
})();
```
<!-- 例子结束 -->

## 9. 例子二：今日签（会碰到故事）

摇签在本地、不消耗回复；「请 AI 解签」找一次 AI；「发给 TA」攒进私聊；「让它应验」挂进下一轮正文；每个聊天记得故事里今天摇到的那一支；今天还没摇时图标上亮个 1。

<!-- 例子开始：examples/jinriqian.js -->
```js
// 今日签：每天在手机上摇一支签（狸猫机 app 例子）。
// 摇签在手机里自己抽，不消耗回复；「请 AI 解签」消耗 1 次回复；「发给 TA」攒进和 TA 的私聊（玩家点 ➤ 才发）；
// 「让它应验」：下一轮正文会写到它，不消耗回复。每个聊天记得故事里的今天摇到了哪一支。
(function () {
  // 签：[等级, 名字, 签诗, 一句白话]
  var LOTS = [
    ['上上签', '春风', '一夜东风吹客窗，门前桃李各成行', '等了很久的那件事，已经在路上了。'],
    ['上上签', '归雁', '雁字回时月满楼，故人书信到心头', '有人在想你，今天会有消息。'],
    ['上上签', '明灯', '夜行千里不须愁，前头自有一盏灯', '放心往前走，有人替你留着灯。'],
    ['上上签', '花开', '枝头含笑等春来，一朝风暖满园开', '你准备了很久的，到时候了。'],
    ['上签', '晴窗', '雨过山前天放晴，推窗一望万峰青', '烦心事今天会散开一些。'],
    ['上签', '同舟', '两人共渡一江水，风浪虽多不湿衣', '身边那个人，比你以为的更靠得住。'],
    ['上签', '新茶', '新茶一盏煮清泉，坐看云起不知年', '慢一点，好事会自己找上门。'],
    ['上签', '青鸟', '青鸟衔书过小桥，一声轻唤胜春潮', '主动说一句，会有回音。'],
    ['上签', '灯花', '昨夜灯花报喜来，今朝门外鹊声催', '留意今天的小巧合。'],
    ['上签', '长街', '长街十里尽灯红，偶遇旧人笑语中', '出门走走，会碰到想见的人。'],
    ['上签', '种豆', '春种一粒豆生芽，秋来满架挂云霞', '现在做的小事，以后会开花。'],
    ['上签', '渡口', '渡口船来正好时，不迟不早恰相逢', '时机刚好，别再犹豫。'],
    ['中签', '半月', '半轮明月半轮云，半是欢喜半是嗔', '有甜也有一点别扭，说开就好。'],
    ['中签', '落子', '棋到中盘莫急收，一招闲子转乾坤', '先别急着下结论。'],
    ['中签', '隔帘', '隔帘听雨不知声，心事千重说与谁', '心里那句话，找个人说出来。'],
    ['中签', '回廊', '回廊九曲路三叉，左右徘徊看落花', '有个选择要做，听听自己的第一反应。'],
    ['中签', '小舟', '小舟一叶泊寒汀，不进不退待潮生', '等一等，潮水会来的。'],
    ['中签', '旧信', '翻出旧信墨犹香，当时一笑已茫茫', '想起一个人，可以问候一声。'],
    ['中签', '晚风', '晚风吹散一天云，归鸟声中又黄昏', '今天就到这儿，对自己好一点。'],
    ['中签', '雾桥', '雾里看桥桥不见，脚下一步一分明', '看不清远处没关系，先走好眼前这一步。'],
    ['下签', '逆水', '逆水行舟力渐微，不如泊岸待风回', '今天别硬碰硬，退半步更好。'],
    ['下签', '残灯', '一盏残灯照夜长，风吹帘动影彷徨', '有点累了，歇一歇再说。'],
    ['下签', '迷途', '山深林密路难寻，回首来时是旧林', '绕回原点也不坏，换个方向试试。'],
    ['下签', '冷雨', '冷雨敲窗夜未央，炉边一碗热汤香', '再难的一天，也有一碗热汤等着你。']
  ];
  var ICON = '<svg viewBox="0 0 60 60"><defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#F7C873"/><stop offset="1" stop-color="#D9822B"/></linearGradient></defs>' +
    '<rect width="60" height="60" fill="url(#g)"/><g stroke="#7A3B12" stroke-width="2.4" stroke-linecap="round"><path d="M24 12l3 18"/><path d="M31 9v21"/><path d="M38 13l-3 17"/></g>' +
    '<rect x="19" y="27" width="22" height="22" rx="4" fill="#B5462E"/><rect x="19" y="27" width="22" height="5" rx="2" fill="#8E3220"/>' +
    '<text x="30" y="44" text-anchor="middle" font-size="10" fill="#FBE3B8" font-family="serif">签</text></svg>';
  var CSS =
    '.jq-top{text-align:center;padding:22px 8px 4px}' +
    '.jq-tube{display:inline-block;font-size:64px;line-height:1;transform-origin:50% 90%}' +
    '.jq-tube.shake{animation:jq-shake .6s ease-in-out}' +
    '@keyframes jq-shake{0%,100%{transform:rotate(0)}20%{transform:rotate(-14deg)}40%{transform:rotate(12deg)}60%{transform:rotate(-8deg)}80%{transform:rotate(6deg)}}' +
    '.jq-day{margin:12px 0 4px;font-size:12px;color:var(--tp-ink2)}' +
    '.jq-card{margin:6px auto 12px;max-width:270px;padding:18px 16px 16px;border-radius:16px;text-align:center;background:linear-gradient(180deg,#fff8ec,#fbe9d4);border:1px solid #edd3b1;box-shadow:0 6px 18px rgba(150,100,40,.14)}' +
    '.jq-lv{display:inline-block;padding:2px 12px;border-radius:999px;background:#b8432f;color:#fff;font-size:12px;letter-spacing:.2em}' +
    '.jq-card.mid .jq-lv{background:#9a7a3a}.jq-card.low .jq-lv{background:#6f6a78}' +
    '.jq-name{margin:10px 0 6px;font-size:22px;font-weight:600;letter-spacing:.1em;color:#5a3a22}' +
    '.jq-poem{font-size:14px;line-height:1.9;color:#4a3626}' +
    '.jq-say{margin-top:10px;padding-top:10px;border-top:1px dashed #e2c7a4;font-size:12.5px;color:#7a5a3a}' +
    '.jq-ai p{margin:0;font-size:13px;line-height:1.7}' +
    '.jq-pend{display:flex;align-items:center;gap:8px;margin:4px 0 8px;padding:8px 10px;border-radius:10px;background:var(--tp-accent-soft);font-size:12px}' +
    '.jq-pend span{flex:1;min-width:0}' +
    '.jq-pend button{flex:none;border:0;background:#fff;border-radius:999px;padding:3px 10px;font-size:12px;cursor:pointer}' +
    '@media (prefers-reduced-motion:reduce){.jq-tube.shake{animation:none}}';

  var P = null;   // init 时拿到的 phone，badge() 要用
  function esc(s) {
    return String(s).replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; });
  }
  function today() { return P.storyTime().day; }
  // 这个聊天里、故事里今天摇到的那一支：{ day, i, ai }；今天还没摇就是 null
  function drawn() { var t = P.data.get('today'); return t && t.day === today() ? t : null; }
  function lotText(L, t) { return '🎋 今日签 · ' + L[0] + '「' + L[1] + '」\n' + L[2] + (t.ai ? '\n解：' + t.ai : ''); }

  function render(screen) {
    var el = screen.el, t = drawn();
    if (!t) {
      el.innerHTML =
        '<div class="jq-top"><div class="jq-tube" id="tube">🎋</div>' +
        '<div class="jq-day">' + esc(P.storyTime().date) + '</div>' +
        '<p class="tp-hint">每天摇一支，看看今天的签。摇签不消耗回复。</p></div>' +
        '<div class="tp-btns"><button class="tp-btn pri" data-a="draw">摇一支</button></div>';
    } else {
      var L = LOTS[t.i] || LOTS[0], pend = P.story.pending();
      var lv = L[0] === '中签' ? ' mid' : L[0] === '下签' ? ' low' : '';
      el.innerHTML =
        '<div class="jq-card' + lv + '"><div class="jq-lv">' + esc(L[0]) + '</div><div class="jq-name">「' + esc(L[1]) + '」</div>' +
        '<div class="jq-poem">' + esc(L[2]) + '</div><div class="jq-say">' + esc(L[3]) + '</div></div>' +
        (t.ai ? '<div class="tp-card jq-ai"><div class="tp-title">解签</div><p>' + esc(t.ai) + '</p></div>' : '') +
        '<div class="tp-btns">' +
          (t.ai ? '' : '<button class="tp-btn pri" data-a="ask">请 AI 解签（消耗 1 次回复）</button>') +
          '<button class="tp-btn" data-a="send">发给 TA</button>' +
          '<button class="tp-btn" data-a="happen">' + (pend ? '换成这支应验' : '让它应验') + '</button>' +
        '</div>' +
        (pend ? '<div class="jq-pend"><span>下一轮正文会写到它</span><button data-a="cancel">算了</button></div>'
              : '<p class="tp-hint">「让它应验」：下一轮正文里，这支签会悄悄应验一点，不消耗回复。</p>') +
        '<p class="tp-hint">' + esc(t.day) + ' 摇到的；故事里到了明天，再来摇新的。</p>';
    }
    el.onclick = function (ev) {
      var b = ev.target.closest('[data-a]'); if (!b || b.disabled) return;
      var a = b.getAttribute('data-a'), cur = drawn();
      if (a === 'draw') {
        var tube = el.querySelector('#tube'); if (tube) tube.className = 'jq-tube shake';
        b.disabled = true;
        setTimeout(function () {
          P.data.set('today', { day: today(), i: Math.floor(Math.random() * LOTS.length), ai: '' }).then(function () {
            P.refreshBadge();
            if (screen.isOpen()) render(screen);
          });
        }, 600);
      } else if (a === 'ask' && cur) {
        var L = LOTS[cur.i] || LOTS[0];
        b.disabled = true; b.textContent = '在解…';
        P.ai.ask('{{user}}今天在「今日签」里摇到一支签：' + L[0] + '「' + L[1] + '」，签诗是「' + L[2] + '」。\n' +
          '请像一位说话温和的解签人那样，把这支签和{{user}}最近在故事里的事连起来解一解：三四句，一百字以内；话说七分，留一点让{{user}}自己想；' +
          '最后一句给一个今天就能做到的小建议。只写解签的话，不加标题。').then(function (txt) {
          cur.ai = txt.replace(/\s+/g, ' ').slice(0, 300);
          return P.data.set('today', cur);
        }).catch(function (e) {
          P.ui.toast(e.message);
        }).then(function () { if (screen.isOpen()) render(screen); });
      } else if (a === 'send' && cur) {
        P.ui.pickContact('把这支签发给谁？').then(function (c) {
          if (c) P.chat.stash(c.id, lotText(LOTS[cur.i] || LOTS[0], cur));
        });
      } else if (a === 'happen' && cur) {
        var L2 = LOTS[cur.i] || LOTS[0];
        P.story.happen('{{user}}今天在手机上摇到一支签，' + L2[0] + '「' + L2[1] + '」：' + L2[2] + '。' +
          '这支签说的事，在这一轮里悄悄应验一点：一个巧合、一句话、一个小插曲都行。').then(function () {
          if (screen.isOpen()) render(screen);
        }).catch(function (e) { P.ui.toast(e.message); });
      } else if (a === 'cancel') {
        P.story.cancel().then(function () { if (screen.isOpen()) render(screen); });
      }
    };
  }

  var app = {
    id: 'jinriqian',
    name: '今日签',
    icon: ICON,
    note: '每天摇一支签，可以请 AI 解签、发给 TA、让它在正文里应验',
    init: function (phone) {
      P = phone;
      phone.css(CSS);
      phone.on('floor', function () { phone.refreshBadge(); });   // 故事里可能到了第二天
      phone.on('chat', function () { phone.refreshBadge(); });
    },
    open: function (screen, phone) { P = phone; render(screen); },
    badge: function () { return P && !drawn() ? 1 : 0; }      // 今天还没摇：图标上亮个 1
  };
  (window.parent.TanukiPhoneApps = window.parent.TanukiPhoneApps || []).push(app);
})();
```
<!-- 例子结束 -->

## 10. 另一种：外挂信息流（狸猫机 1.26.0 起）

作者要的如果是「又一个刷帖子的地方」（星际卡的星网、修仙卡的宗门论坛、校园卡的表白墙），就不用写整个 app，登记一个**外挂信息流**就够了。刷新、发帖、评论、点赞、转发、插进正文、找 AI 写帖子，用的都是手机自带的那一套。你只写两样：这是个什么地方，它长什么样。

```js
(function () {
  var feed = {
    id: 'xingwang',
    app: {
      name: '星网',
      color: 'linear-gradient(145deg,#8EC5FF,#3A6FD8)',
      acc: '#3A6FD8', link: '#2A5BB8',
      postWord: '帖子', cmWord: '评论', detail: '帖子详情', say: '说点什么…',
      fields: ['版', '题', '文', '图', '签'],
      boards: ['广场', '同城', '求助'],
      img: 'some',
      n: 6,
      anon: '星民',
      likes: [[10, 3000], [2, 500]],
      scene: '星际联邦的公开广场：……',
      post: '标题 8～30 字；正文 20～150 字，口语……',
      comment: '评论短、接梗、互相抬杠……',
      who: '大多是联邦公民，用代号发言',
      crowd: '机修工、星舰兵、殖民地学生、八卦号……',
      ph: { ti: '标题', tx: '想说什么…', img: '配图拍了什么' },
      empty: '点右上角 ↻ 刷新，看看大家在聊什么。'
    },
    icon: '<svg viewBox="0 0 60 60">…</svg>',
    by: '作者名'
  };
  (window.parent.TanukiPhoneFeeds = window.parent.TanukiPhoneFeeds || []).push(feed);
})();
```

**几个字段**
- `id`：2～12 位小写字母或数字，字母开头。不能和手机自带的重名，比如 weibo、xhs、ins、forum、fan、moments。
- `app.name`：桌面上的名字，必填。其余都可以不写，不写就用默认的。
- `app.color`：图标的底色。`acc`、`link`：这个 app 里的强调色和链接色。
- `app.fields`：帖子有哪几样。版＝版块，题＝标题，文＝正文，图＝配图，签＝标签。
- `app.img`：配图怎么给。`'always'` 每条都有，`'some'` 有的有，`''` 不要。
- `app.n`：刷一次写几条。
- `app.anon`：路人网名的前缀。
- `app.likes`：赞数范围，`[熟人的, 路人的]`，每个都是 `[最少, 最多]`。
- `scene`、`post`、`comment`、`who`、`crowd`：原样给 AI 看。写清楚这是什么地方、帖子怎么写、评论什么口气、谁在这里发帖、路人有哪些人。写得越像真的，刷出来越像。
- `ph`：发帖页三个框的提示字。`empty`：还没刷过时那一句。
- `icon`：桌面图标，SVG，60×60。SVG 里的 id 写成 `@xxx`，手机会换成不重复的。
- `by`：作者名。

**想要自己的版式（可选）**：再给 `list`、`view`、`css` 三个函数。
- `list(pid, posts, h)`：返回列表页的 HTML。
- `view(pid, p, h)`：返回详情页的 HTML。
- `css(P)`：返回样式数组，每条样式前面加 `P`。
- 不给版式，就用一张通用卡片：头像、名字、标题、正文、配图、标签、转发、评论、点赞。

一条帖子 `p` 里有：
- `id`
- `au`：发帖人
- `me`：是不是玩家自己发的
- `ti`、`tx`、`img`、`tags`、`bd`：标题、正文、配图描述、标签、版块
- `lk`：赞数
- `liked`：玩家点过赞没有

`h` 是手机给的工具：
- `h.esc(字)`：转义。拼 HTML 时，帖子里的字都要过它。
- `h.fdHead(p, '', pid)`：头像、名字、时间那一行。头像能点进 TA 的主页。
- `h.fdAv(名字, p.me, class, pid)`：只要头像。
- `h.fdRich(pid, 字)`：正文，带 #话题 和 @人 的颜色。
- `h.fdPicImg(pid, p, class, 是不是详情页)`：配图。
- `h.fdTags(pid, p)`：标签。
- `h.fdLikeBtn(p)`：点赞键。
- `h.faButton(pid, p)`：插进正文的键。
- `h.fdCmList(pid, p)`：详情页的评论区。
- `h.fdCmN(p)`：评论数。
- `h.fdNum(数)`：1.2万这种写法。
- `h.fdWhen(p)`：几点几分、昨天这种时间。
- `h.fdOneLine(字, 字数)`：截成一行。
- `h.fdHash(字)`：按字算一个固定的数，拿来定颜色、时长这些。
- `h.FD_IC`：手机的线条小图标，有 `share`、`cm`、`heart`、`pic`、`search` 等。

**版式要守的几件事**
- 列表里一条帖子的最外层加 `data-fd="open" data-id="帖子id"`，点了进详情。
- 转发键写 `<span data-fd="share" data-id="帖子id">…</span>`，详情页里点评论数要聚焦输入框就加 `data-fd="focus"`。手机自己会接这些点击，你不用写事件。
- 版式函数里出了错，手机会退回通用卡片，不会整个 app 打不开。

**放在哪**
- 放进卡的角色脚本：只有这张卡有这个信息流，跟着卡走。
- 装成全局脚本：每张卡都有。
- 脚本关掉，桌面上的图标也就没了。玩家刷过的帖子还存在聊天里，再打开脚本时都还在。

## 11. 现在请你写

先用一两句话复述你理解的 app（它在故事里碰到谁、碰到什么，哪些按钮会消耗回复、画图或语音额度），再给出完整代码，最后告诉作者怎么放进酒馆（有现在的接口做不到的部分，照第 7 节最后一条，在最后附上「接口需求」）：酒馆助手 → 脚本库 → 角色脚本 →「+ 脚本」→ 名字随便起，代码粘进「脚本内容」→ 确认 → 打开这个脚本的开关 → 打开手机看桌面。

我要做的 app：……
