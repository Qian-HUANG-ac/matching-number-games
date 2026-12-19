# Matching Number Games

**游戏发明者 Ceebis** · **Invented by Ceebis** · 双人规则 1.9 · Two-player rules 1.9

[Play in English](https://qian-huang-ac.github.io/matching-number-games/en.html) · [First game](https://qian-huang-ac.github.io/matching-number-games/en.html#easy) · [Watch the computers](https://qian-huang-ac.github.io/matching-number-games/en.html#watch) · [English guide](#english)

[直接试玩](https://qian-huang-ac.github.io/matching-number-games/) · [新手入口](https://qian-huang-ac.github.io/matching-number-games/#easy) · [观摩电脑对战](https://qian-huang-ac.github.io/matching-number-games/#watch) · [打印规则](https://qian-huang-ac.github.io/matching-number-games/Rules.html) · [打印纸牌](https://qian-huang-ac.github.io/matching-number-games/Cards.html)

对手问你有没有 7，你说没有。现在轮到你了。要不要反过来问它有没有 7？

你可以问自己没有的数，也可以故意少问。回答必须诚实。买到一张牌，要交出一张或两张手牌。两张相同的数字会自动消掉。**谁先清空手牌，谁就赢。**

## 开始一局

在游戏网站直接开玩，或下载并解压本项目，用浏览器打开 [index.html](index.html)。支持离线游玩。每局一位真人对一位电脑，无需账号。游戏程序在本机运行，不上传对局。当前版本没有在线房间。

点牌桌上的「换对手」或「新一局」，选好对手再点「洗牌开始」。默认对手是 Ace。每局重新抽签决定拿牌和提问的先后，手动指定只对一局生效。

| 对手 | 可以试试 |
| --- | --- |
| 入门级 | 熟悉提问、如实回答和买牌。问自己手里已有的数字，看看能不能配掉一对。 |
| 中级 | 记下它问过的数字，观察它交给你的牌，猜猜哪些还在它手里。 |
| 1.8 | 试着隐藏信息。结束后点「看电脑复盘」，看看它猜得准不准。 |
| Ace | 它研究过 1.8 的问牌与付款。结束后看看它如何利用你的回答。 |

## 牌局存档与续局

点「存档」，输入一个名字后点「长期保留」，可以为当前这一刻留一份独立副本。完局后可在获胜画面、总结或复盘里直接存档。导出本局可以把 JSON 存到电脑里。下次点「存档 → 导入文件」，再点「继续」或「回看」。观摩时同样能保存双方、走法和回看位置。

对战与观摩共用最近 30 局自动记录，手动长期保留的存档单独计算。中途离开，下次打开普通入口会接着最近一局尚未结束的人机对战。用 #easy、#watch 入口可直接开始相应模式。空牌桌尚未行动时可手动保留。打开已完局的牌谱可再次查看总结、胜率和逐步复盘。按旧版 1.9 复盘文字重建的完整历史牌谱仅供回看。

浏览器存储与页面地址和浏览器配置有关。无痕模式、清理数据、更换浏览器或本地文件路径都可能导致存档不可见。**珍贵牌局请额外导出文件。** 存档只在本机读取，里面的资料能还原手牌和新局的发牌顺序。请在打完后再分享，只导入可信来源的文件。

## 看电脑如何判断胜负

**人机对战时**，胜率只在赛后点「看本局总结」或「看电脑复盘」时计算。绿实线表示电脑从自己手牌和公开记录估计的胜率。棕虚线表示上帝视角下同一台电脑的胜率。逐步复盘里，点「最大波动」看电脑判断变化最多的一步，点「最大分歧」看两条曲线相距最远的一步。末行显示实际胜负。

**观摩时**，左右两边各有一个菜单，均可选入门级、中级、1.8 或 Ace。默认是 Ace 对战 1.8。改变任一对手会重新发牌。同档较量用甲、乙区分。实时曲线展示左方的上帝视角胜率，回到某一步时只画到那一步。

本方视角只使用自己的手牌、公开信息和已选电脑档位。两方估计之和可以偏离 100%。上帝视角能看到双方手牌和当前摸牌堆顺序，不知道接下来的选择和下次洗牌。两方在这个视角下的胜率相加为 100%。旧文字牌谱无法恢复完整牌序，回看时会注明按余牌张数估计。胜负确定后显示实际结果。1.8 和 Ace 另有手牌推断和候选走法。候选评分只适合在同一次决策内比较。

两个视角分别使用独立的胜率估计模型，不参与出牌。两位玩家仍按原来的信息和打法行动。模型从四档电脑的实战中学习，对真人一方不指定电脑档位。没有使用真人对局校准，读数仅供分析。

分享游戏网址时，可以在末尾加上 `#easy` 直接挑战入门级，或加上 `#watch` 直接看两位电脑对战。

点「暂停」后可以逐步播放，键盘左右方向键也能前后移动。展开「逐步记录」可以跳到指定步骤。点「同牌换座」会用相同的初始牌序交换双方的座位重新打。点「返回对战」继续你原来的牌局。

## 看本局总结

两种模式都可以在终局点「看本局总结」。先看最后怎么赢，再点关键步骤回到当时的牌桌或复盘。曲线可以拖动，也可以用左右方向键逐步查看。观摩总结的三条线都表示**左方获胜**的概率。要从右方的判断看左方有多大机会，取 100% 减去右方自评胜率。人机总结有两条线，都以电脑获胜为准。

为了分开衡量运气与选择，总结里的起手、补牌、行动和应答分析都先隐去牌序。每次补牌都比较实摸分支和所有可能分支的加权平均值。因此，运气贡献可以很大，即使上帝视角曲线在这一摸前后完全没变。正负变化会相互抵消。起手估计还受座次和对手档位影响，行动与应答也包含模型误差，因此这些数字无法给一场胜负划定「几成靠运气」。

双方策略栏统计问牌、补问、停问、单付、双付、宝石使用和配对。若能由公开信息确认一条问牌再买入的必胜走法，总结会写出具体付法。其余候选走法按双方亮牌后的局面试走一步，列出值得复看的差距。只靠看到暗牌才找得到的机会，不能直接判为当时失误。

## 摸一张牌，胜率为什么会变？

观摩时点「牌堆」暂停，查看每种牌还剩几张，以及双方假如现在摸一张，能配对或直接清空手牌的概率。用整副 28 张牌减去双方手牌和回收堆，便能确定摸牌堆的组成。配掉的牌暂时留在回收堆，只有牌堆已空、需要再摸一张时才洗回。

发牌前先一次洗好 28 张。若只剩结束回合可选，且当前牌堆还有牌，上帝视角会提前算入顶牌和自动配对。摸牌前后读数一致。如果还能作出选择，或将要重新洗牌，胜率仍可能明显变化。

例如，余牌是两张 0 和一张 7，顶牌是 7。上帝视角已计入这张 7。另看「补牌运气」时隐去牌序，假设此时摸到 0 估计能赢 60%，摸到 7 能赢 90%，那么平均值是 (60% × 2 + 90%) ÷ 3 = 70%。实际摸到 7，运气贡献为 +20 个百分点。人机赛后复盘里，展开有摸牌的记录，高亮行是实际摸到的那张。

下一张牌的概率可以精确计数。若摸完仍需决策，后续胜率由模型估计。双方的出牌程序都看不到对方的暗牌和未来牌序。

## 立即买回怎么付

假设对方刚用 2 和 5 买走你的 7。紧接着轮到你，仍然可以买回 7。你可以只付 2，也可改付 2 和 8。只把 2 和 5 颠倒顺序交还，依然算原样付款。

只有买回的 7 当场自动配掉，才允许原样付回。例如你刚摸到另一张 7 并留在手里，或者付完之后手里只剩大宝石和买回的 7。手里还有其他牌、打算稍后手动用大宝石时，仍须换付。

每人各行动一次算一轮。第 50 轮结束还没分胜负，手牌少者赢。一样多时，第一轮后问者赢。[完整规则与打印版](Rules.html) · [打印 28 张纸牌](Cards.html)

## Ace 对战 1.8

两位电脑都使用双人规则 1.9。「1.8」是电脑策略的版本号。每副牌交换座位各打一局。两批共 2,600 副，Ace 赢了 2,762 局，输了 2,438 局，合计胜率 53.12%。这是针对 1.8 的对战结果，不能据此推算真人胜率。

[两批试验及打法对比](Scorecard.html) · [主试验数据](data/node.csv) · [浏览器复赛数据](data/chrome.csv) · [汇总](data/summary.json)

CSV 每行对应一副牌。ace_first_win 和 ace_second_win 分别表示 Ace 先问和后问时是否获胜，1 表示胜，0 表示负。两列相加，再对全部牌副求和，除以总局数即为胜率。

## 试玩反馈

欢迎告诉我们你选了哪位对手、第一次卡在哪里、是否想再来一局。如果某一步让你困惑，请附上轮次、上一笔交易、你想采取的行动和实际结果。截图请先遮住个人信息。

## English

Your opponent just asked for a 7. Does that mean they have one? You can ask for a number even if you don't hold it. You can also stop asking. Every answer must be truthful. A wrong answer loses the game immediately.

Buy a card by giving your opponent one or two of yours. Matching numbers automatically leave your hand. **Empty your hand first to win.** If you immediately buy back a card, change at least one payment card or the number of cards you pay, unless the card you buy back pairs automatically. After 50 rounds, the smaller hand wins. A tie goes to the player who asked second in round one.

[Printable rules](https://qian-huang-ac.github.io/matching-number-games/Rules-en.html) · [Print the 28 cards](https://qian-huang-ac.github.io/matching-number-games/Cards-en.html) · [Ace vs. 1.8](https://qian-huang-ac.github.io/matching-number-games/Scorecard-en.html)

### Play, watch and save

Play in a browser or download the project, unzip it and open [en.html](en.html) offline. Try the beginner opponent first. You can also watch any two of the four computers play, pause, step through a turn or swap seats and replay the deal. The game runs locally without an account or a server.

Use the save menu to keep a position or export it as JSON. Both languages accept the same files. Browser storage depends on the site and browser profile. Export games you care about before changing sites, switching between local files or clearing browser data. Wait until a game is over before sharing the file. It can reveal both hands and the draw order.

### Reading the odds

All 28 cards are shuffled before the deal. Draws take the top card. Only when another draw is due and the pile is empty are the discarded pairs shuffled back into play. Neither player sees the order.

In a game against the computer, the chart appears only after the game ends. Both lines estimate the computer's chance of winning. When you watch two computers, the live chart follows the player on the left. The final chart compares both players' estimates with Full view, all from the left player's perspective.

Full view uses both hands, the current draw order and the selected computer levels. It cannot know future choices or the next shuffle. When the only possible action ends the turn and the top card is already fixed, the estimate accounts for that draw immediately. Draw luck and move comparisons hide the order to judge the result against the other cards that could have turned up. Older text transcripts lack the original order and use the remaining card counts throughout.

The estimates were trained on computer matches. They have not been calibrated for human opponents. Both Ace and 1.8 play under rules 1.9. Ace won 2,762 of 5,200 games against 1.8 (53.12%) across two trials with seats reversed for each deal. [Trial data](data/summary.json)

