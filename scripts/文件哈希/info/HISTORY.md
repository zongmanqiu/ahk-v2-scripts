# 文件哈希 历史

只增不改：每次发版在最上面加一段 `## <版本>（日期）`。

## 1.2.2（2026-12-27）

**路径输入框浅蓝厚边根治：整块 FRAME 父块露线 → WHITE 白底垫块 + 四条 1px FRAME 线**

- 与「软件卸载 1.0.22」同构（m259 排查）：整块 `BackgroundB7C8E0` 父块 + `Multi` Edit +
  `SetEditRect(EM_SETRECT, top=2)` 在部分主题下会挤出 3~7px 不对称浅蓝厚边；色值本身合规，问题在画法。
- 修法（§10.4 第 2 条合法画法，与列表区同款）：新增 `gPathWhite`（`WHITE` 白底垫块，`HWND_BOTTOM`）
  + 四条 1px `FRAME` 线 `gPathTop/gPathBot/gPathLft/gPathRgt`，替换整块 `FRAME` 父块；`top=2` 居中不动。
- 验收：`test/run.py` 新增 `test_path_underlay`（对 1.2.1 跑红）；
  `python tools/ui_static.py 文件哈希` 与 `python scripts/文件哈希/test/run.py` 均通过。

## 1.2.1（2026-11-15）

- `--selftest` 默认输出改为 `文件哈希\selftest-result.txt`（原先落在脚本旁），
  与「产物进同名文件夹」的准则对齐。

## 1.2.0（2026-11-13）

- **按 开发指南 §10 把 672 大窗换成浅底黑字终稿**。1.1.6 仍是旧深蓝白字
  （列头/状态条 `#3C6EB4`、次按钮 `#E3EAF6`、线 `#A8BCD6`），与封版八色令牌不一致。
- **坐标照 §10.3.3 重算**：客户区 `672×263`、行宽 `640`；输入行
  `456+8+84+8+84=640`（旧 420+8+100+8+104）；信息行 `y48`；列表区整体框
  `x16 y78 w640 h149`，列头带 `x17 y79 w638 h26`、列表 `x17 y105 w638 h121`
  （`149=26+121+2`）；状态条 `y233 h30`、窗高 `263=233+30`。
- **三列列宽 `74+448+116=638`**（列表内宽），列头文字块 `x23 / x97 / x545`
  = 各列起点 + `CELL_PAD 6`，与列表文字起点对齐；旧 `74/442/116` 右侧留 6px 死区。
- **令牌**：`BG F7F9FC` / `SOFT EBF2FB` / `BAND DCE8F7` / `FRAME B7C8E0` /
  `TEXT 202B3A` / `WHITE FFFFFF`；按钮改 `FlatButton()` 两层色块 + 1px 描边、
  不分主次，外块也挂 `Click`；caption 与状态条同为 `#DCE8F7`（DWM
  `0x00F7E8DC`、文字 `0x3A2B20`），白字方案作废。
- **框线**：列头带与列表落进同一个 `FRAME` 外框（K27），不再各带各的边；
  Edit/ListView 保留 `-E0x200`，输入框用 `EM_SETRECT(8,2,448,26)` 垂直居中。
- **文案按 §10.6**：状态条只留事实句与 `·`，去掉「双击行复制，或点「复制全部」」
  这类指令句和「不假成功」这类内部术语；信息行去掉「一趟读」。
- **顺带修一个真实缺陷**：`CopySelected()` 的 `GetNext(0, "Focused")` 是非法
  RowType（只认 `F` / `C` / 空，K9），改为 `GetNext(0, "F")`。
- **行为零改动**：五种算法、拖放、双击/全部复制、黄金向量自测全部照旧。
- **门禁**：解释器 `/validate` rc=0；宿主 `--validate` `{"ok":true,"rc":0}`；
  `--selftest` 11 项 PASS、`fails=0`、rc=0。
- **实机像素**（独立 + 宿主 `--run` 各一张 PNG）：窗口 `688×302`、客户区偏移
  `8,31`；11 个取样点两环境逐点一致 —— 输入框帧 `B7C8E0` / 框内 `FFFFFF`、
  按钮外块 `B7C8E0` / 内块 `EBF2FB`、信息行 `F7F9FC`、列表外框 `B7C8E0`、
  列头带 `DCE8F7`、列表内 `FFFFFF`、状态条三点 `DCE8F7`，**11/11 命中**。

## 1.1.6（2026-11-12）

- **输入框文字真正垂直居中（推翻 1.1.5 的结论）**：1.1.5 把「墨迹偏差 1.5px」判为
  「目检已居中」，用户实机指出仍明显贴顶。重做像素对照探针后确认：单行 Edit 墨迹中心
  比框中心**高 1.5px**，而同行 `+0x200` 的 Text 按钮白字中心**低 1.5px**，两者差
  **3px** 才是肉眼看到的错位；1.1.5 拿「字体 ascent/descent 度量差」当借口属误判。
- **技术澄清（覆盖 1.1.5 的两条错判）**：`EM_SETRECT(0xB3)` 对**单行** Edit 无效属实，
  但对 `ES_MULTILINE` **线性生效** —— 探针 top=0/2/4/6/8 实测文字中心依次
  -1.5/+0.5/+2.5/+4.5/+6.5px（每 +2 下移 2px）。1.1.5 说「多行会冒滚动微调箭头、
  `-Wrap` 丢横向滚动、判不可用」也错：AHK 加 `Multi` 时会自动附带
  `WS_VSCROLL|ES_WANTRETURN|ES_AUTOVSCROLL`（`script_gui.cpp:3152-3155`），只要显式写
  `-VScroll -WantReturn` 就干净，`-Wrap` 反而加回 `ES_AUTOHSCROLL` 保住长路径横向滚动。
- **改法**：输入框 Edit 选项改 `Multi -VScroll -WantReturn -Wrap`，新增 `SetEditRect()`
  发 `EM_SETRECT(8, 2, 410, 26)`；`top=2` 把墨迹中心推到框中心 +0.5px，
  与同排按钮文字同基线；`left/right` 顺带取代 `EM_SETMARGINS` 管左右内边距。
- **副作用实证**：样式位 `0x500100C4` → ES_MULTILINE=1、WS_VSCROLL=0、
  ES_WANTRETURN=0、ES_AUTOHSCROLL=1、ES_AUTOVSCROLL=1；`EM_GETRECT` 回读
  `8,2,410,26`；发 VK_RETURN 后值不变（LEN=15、无换行）；长路径 112 字符单行不换行、
  无滚动条箭头。输入框只写不读（`LoadFile` 用参数 `path`，从不回读 `.Value`），
  故多行化零功能风险。
- **实机像素**（独立 + 宿主 `--run` 各一张）：Edit 墨迹 y51..63 中心 57.0、
  按钮白字中心 56.5、框中心 56.5；上留白 8 / 下留白 7。列头蓝块与列表细线仍同为
  x24..663，caption/status 仍同为 #3C6EB4。

## 1.1.5（2026-11-12）

- **输入框文字垂直居中**：1.1.4 的 `Edit x16 y12 w420 h28` 文字墨迹实测 y48..60，
  相对框（y43..71）上留白 5 / 下留白 11，明显偏上 3px。本版把 Edit 内缩成
  `x17 y13 w418 h26`（底块同尺寸 `x16 y12 w420 h28`，四周各露 1px 细线），
  墨迹 y49..61、上 6 / 下 9，偏差收到 **1.5px**，目检已居中。
  **技术澄清（避免误诊留档）**：写探针同时试过 `EM_SETRECT(0xB3)` 的 `top` 与
  `ES_MULTILINE`：前者对**单行 Edit 无效**（`top` 从 6 改到 8，文字像素位置纹丝不动，
  与 Win32 文档「single-line edit controls do not process this message」一致），
  后者虽能控 `top` 但会多出滚动微调箭头、且 `-Wrap` 会丢横向滚动，判不可用。
  因此删掉临时加的 `SetEditRect()`，左右内边距回归语义正确的
  `EM_SETMARGINS(0xD3, 3, MAKELONG(8,6))`。单行 Edit 的行盒由系统垂直居中，
  剩余 1.5px 属字体 ascent/descent 的墨迹度量差，不是布局偏移。
- **表头与列表框等宽**：1.1.4 的边框底块是**外扩** 1px（`x15 y104 w642 h123`），
  而列头是 `x16 w640` —— 像素实测列头蓝块 x24..663、列表细线却在 x23/x664，
  正是用户说的「列表框框线宽了一点点」。本版把底块统一为 `x16 w640`
  （输入框行 `x16 w420`），`ListView` 内缩成 `x17 w638 h122`（底块 h123 露底边 1px），
  输入框 `Edit` 内缩成 `x17 y13 w418 h26`。**实测两者边界同为 x24..663，严格等宽**；
  输入框与两个按钮也同为 y12 h28。
- **列内文字对齐**：列头三块文字 `x20/94/542` → `x22/98/539`，宽 74/438/110。
  宿主内像素对照（列头白字起点 31/107/548 vs 列表文字 30/106/547）误差 ≤1px；
  列头色块整块 `x16 w640` 不变。独立运行因 comctl32 v6 主题给首列多约 4px padding，
  第一列会略偏左，属系统控件绘制差异，非脚本坐标。
- **验证**：独立 + 宿主 `--run` 双截图逐像素复核，caption/status 同为 `#3C6EB4`；
  四份 `/validate` + 宿主 `--validate {"ok":true,"rc":0}`、`--selftest` fails=0、
  点击探针双触发、生成器三门禁全绿。宿主零改动。

## 1.1.4（2026-11-12）

- **输入框与列表扁平化**（用户：「UI 可以扁平化，例如列表、文件名输入框」）：此前按钮/
  列头/状态条已是纯色块，唯独 `Edit` 与 `ListView` 还带系统的 3D 凹陷边框，在宿主
  （无 comctl32 v6 manifest）的经典样式下尤其突兀。源码定位：AHK 默认给
  `GUI_CONTROL_LISTBOX/LISTVIEW/TREEVIEW/EDIT` 加 `WS_EX_CLIENTEDGE`
  （`script_gui.cpp:2938/2950/2960/2964`），而 `exstyle = opt.exstyle_add & ~opt.exstyle_remove`
  （`:3093`）意味着控件选项 **`-E0x200` 能干净抵消它**，无需 `SetWindowLongW` 改样式位
  （1.1.1 的 GWL_ID 事故就是手改样式位改错了槽）。
- 去边框后完全无线会「糊」在浅灰底上，故各垫一块外扩 1px 的 `BackgroundA8BCD6`
  纯色块当细边框：输入框 `x15 y11 w422 h30` 垫底、`Edit x16 y12 w420 h28` 覆盖；
  列表 `x15 y104 w642 h123` 垫底、`ListView x16 y104 w640 h122` 覆盖，
  顶部直接接蓝色列头不画横线。得到四边 1px 扁平细线 + 白底，五列结果行无网格线。
  初版线色 `C9D5E6` 与 `F7F9FC` 背景对比太弱，实机截图目检后加深为 `A8BCD6`。
- 输入框加 `EM_SETMARGINS(0xD3, 3, MAKELONG(8,6))` 给文字左 8 / 右 6 内边距
  （`DllCall("user32\SendMessageW")` 同线程发给子控件，不经 AHK 窗口 MsgMonitor）。
- **验证**：独立与宿主 `--run` 双截图逐像素采样：输入框左边框(x23,y55)、顶边(x100,y42)、
  列表左/右/底边(x23/x664,y180 / x300,y257) 恒为 `#A8BCD6`，输入框内边距处为纯白，
  caption 与 status 仍同为 `#3C6EB4`；四份 `/validate` + 宿主 `--validate` 全绿、
  `--selftest` fails=0、点击探针双触发、生成器三门禁全绿。宿主零改动。

## 1.1.3（2026-11-12）

- **删掉自绘蓝色标题带与其中那行算法说明**（用户：「标题栏下面那一行说明文字根本不需要」）：
  窗口标题已有脚本名、列表已列出五个算法，蓝底那行是纯重复；连同两个占位 `Text`
  及配套的 `s10 Bold/Norm` 字体切换一并移除。内容整体上移 34px
  （输入框 y46→12、信息 82→48、列头 112→78、列表 138→104、状态条 272→238），
  窗口 `h302→h268`，行距 12/8/6/12 与 640 行宽保持不变，顶部留白 12px。
- **标题栏与状态栏同色**：新增 `PaintCaption()`，照同仓 `文件时间修改` 的写法在 `Show()` 后
  `DwmSetWindowAttribute(hwnd, 35/36/34, COLORREF)` 把系统标题栏、标题文字、边框染成
  `#3C6EB4`（COLORREF `0xB46E3C`、文字 `0xFFFFFF`），与列头、底部状态条同色。
  独立运行与宿主 `--run` 两张真实窗口截图逐像素采样：caption(y=4/20) 与 status(y=270/290)
  恒为 `#3C6EB4`，标题文字白色可读。该属性 Win10 不支持，`DllCall` 静默失败降级为系统
  默认标题栏，不影响任何功能；宿主零改动。
- **门禁**：四份 `/validate`（真源/出货件/两份驱动副本）+ 宿主 `--validate {"ok":true,"rc":0}`；
  `--selftest` fails=0；点击驱动探针 `PICK CLICK`/`COPYALL CLICK` 均触发；
  生成器 `--check`/`--audit`/`--selftest` 全绿。

## 1.1.2（2026-11-12）

- **修复「选择文件」按钮点了没反应（1.1.1 引入的回归）**：1.1.1 的「按钮去 3D」`FlatBtn()`
  把 `GetWindowLongW(hwnd, -12)` 当样式槽写 —— **-12 是 GWL_ID，GWL_STYLE 是 -16**。
  探针实测控件 ID 由 4/5 变成 0x8004(32772)（`0x8000` 正是想加的 BS_FLAT 位），
  而 GWL_STYLE 前后恒为 0x50012000 未变。AHK 的 `WM_COMMAND` 用 `LOWORD(wParam)` 当控件 ID
  派发（`script_gui.cpp:8451-8503`），32772 > `ID_USER_FIRST`(11003) 被当菜单 ID 直接 return
  ⇒ 两个按钮的 Click 永不触发；拖放走 GUI 级 `WM_DROPFILES` 不经控件 ID，故照常可用。
  1.1.1 的「实机验证」用的是不带 FlatBtn 的自包含探针，验证的是 FileSelect 能否弹窗、
  不是脚本按钮能否触发；`--selftest` 不触达 `BuildGui`，CLI 门禁对此失明。
- **纠正 1.1.1 两处误诊**：`SetThemeAppProperties` 实际在 `uxtheme.dll`（探针：user32 导出=0），
  写 `user32\` 必然抛异常被 catch 吞掉，独立 exe 亦如此，并非「宿主 2.0.25 内核不认」；
  参数 `0x7` 只是「允许主题」、默认已允许。`GuiCtrl.Color := ...` 不是合法属性，赋值静默接受
  但零效果（宣称的蓝/灰文字从未生效）。连同 `FlatBtn` 一并删除。
- **界面重排（用户报「丑、元素没垂直居中」）**：照同仓 `文件时间修改` 的跨主题版式——
  客户区定宽 672，内容行 x16 w640（420+8+100+8+104 恰好铺满）；蓝色标题带与状态条 x0 w672
  铺满、状态文字留 12px 内边距；按钮改 `Text + Background + cFFFFFF + h28 +0x200 Center`
  纯色块，所有文字控件固定高度 + `SS_CENTERIMAGE` 垂直居中；自绘三列列头 +
  `ListView -Hdr BackgroundFFFFFF c202B3A`，列表高 180→122 贴合五行；
  `Show("w672 h302 Center")` 窗口居中。宿主缺 comctl32 v6 manifest 的系统控件经典绘制
  由自绘色块规避，**宿主零改动**。
- **顺带修**：`GetNext(0, "Selected")` 的 RowType 只认 F/C/空（`Gui.ListView.cpp:79-101`），
  改为 `GetNext(0)` 默认选中态；拖入多个文件时状态提示由覆盖改为追加，不再吃掉完成/失败结论。
- **门禁**：`/validate` + 宿主 `--validate {"ok":true,"rc":0}`；`--selftest` 11 项全 PASS rc=0；
  点击驱动探针（逐字复用 `BuildGui`）两按钮 Click 均触发；独立解释器与宿主内各截一张真实窗口
  像素（`.temp/hash_ui_112_final_standalone.png` / `.temp/hash_ui_112_final_host.png`），
  空态与五行填充态无裁切/重叠/灰补丁。
- 版本按 PATCH 计：行为修复 + 外观，无新功能、无入口变更。

## 1.1.1（2026-11-12）

- **修复「选择文件」按钮无效**：`FileSelect(&sel, , 标题)` 三参形式把标题绑到了「起始目录」
  参数，目录不存在 → 静默返回 false、按钮看似失效。改为四参形式 `(&sel, Options, RootDir, Prompt)`
  把标题放到最后。根因经探针（probeC）实证：三参→瞬时 false；四参→弹窗正常阻塞。
- **界面美化**：调用 `SetThemeAppProperties` 让控件吃系统主题；ListView 改 `FlatList`；
  按钮去掉 3D 位改 `BS_FLAT` 平面风格；信息行用强调蓝、状态行用灰。纯 Win32 经典灰是控件
  默认风格所致（探针实测进程 `IsThemeActive=1`，主题本就在，只是默认创建不吃）。版式定宽 640 沿用。
- 版本按 PATCH 计：行为修复 + 外观，无新功能、无入口变更。
- **交付前 MCP 实机抓到兼容性缺陷并修**：宿主内核（v2.0.25）对 `SetThemeAppProperties`
  的 DllCall 抛运行时异常（"Call to nonexistent function"，可捕获），裸写在宿主直接致命崩窗；
  改为 `try/catch` 包裹静默降级（进程主题本就生效，此调用为锦上添花）。
  教训实证：`--validate` 只解析、`--selftest` 不触达 BuildGui，CLI 门禁全绿也没挡住，
  是 MCP 宿主实机跑出来的。同脚本内 `user32\GetWindowLongW` 等调用不受影响。

## 1.1.0（2026-11-12）

- 新增 **SHA384**（CALG 0x800D）：同一趟读取第五个句柄，算法列表变为 MD5/SHA1/SHA256/SHA384/SHA512；
  黄金向量与 certutil 实测同值（`cb00753f…34c825a7`，96 字符）。自测断言同步扩为五组黄金 + 长度表
  32/40/64/96/128。
- **CRC32 评估后不做**（留档理由）：探针实测 `CALG_CRC32` 在 PROV_RSA_AES/PROV_RSA_FULL 下
  `CryptCreateHash` 均报 `NTE_BAD_ALGID`（0x80090008）——CryptoAPI 已不支持；纯 AHK 查表实现
  ~10 MB/s 会拖垮"一趟读"卖点，判不达"小而美"准入。信息行算法数改为动态计数。

## 1.0.1（2026-11-12）

- 修复首版窗口版式（用户实机截图指出）：① ListView 漏了 `-Multi`，多出的序号列把三列挤歪；
  ② 列宽合计与控件行宽不匹配，状态列右侧出现死区、整窗过宽；③ 信息行与按钮行相对定位
  （`ys x+30`）叠错，「未选择文件」不可见、右缘出现空框。
- 新版式定宽 640：编辑框 416 + 两按钮各 100 加和成行，信息行/列表/状态行同宽对齐；
  列宽 74/446/118 恰好铺满。行为零变化，仅布局修复（PATCH）。

## 1.0.0（2026-11-12）

- 首次发布：窗口型脚本，一趟文件读取并行喂 MD5/SHA1/SHA256/SHA512 四个 CryptoAPI 句柄
  （Advapi32 纯 DllCall，`PROV_RSA_AES` 上下文）；「选择文件」按钮 + 拖放入窗两种选件，
  双击行复制、`复制全部` 一次带走；计算中状态栏进度回报。
- 失败隔离与不假成功：单算法建柄/喂数/取值失败只污染该行（状态列如实标错误码），其余照常出结果；
  文件打不开整趟拒算明说；句柄在 `finally` 里必拆必放。
- `--selftest [输出路径]` 无 GUI 分支 7 组断言：certutil 实测黄金向量×4、重复计算确定性、
  单算法趟与四柄同趟一致、不存在文件抛错拒算、非法算法位如实不可用、坏柄不污染好柄、四值长度校验。
  红臂验证经篡改黄金常量的副本实跑：恰在对应行报 FAIL、rc=1。
- 形态：不注册托盘菜单、不设热键、零写入；独立运行直接弹窗，关窗即退。
