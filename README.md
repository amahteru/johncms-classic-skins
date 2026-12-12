# JohnCMS Classic Skins

经典版 JohnCMS（2.x–8.x，`theme/<名字>/style.css` + `images/` 结构）的老皮肤合集，收集自 2010–2013 年的俄语、越南语社区和官方仓库，按来源和可用程度分好类。

> 分类结果是对照 **JohnCMS 3.2.2** 的页面代码检查的：哪些 CSS 类被用到、`logo.gif` 和男女/在线图标是否齐全。换成别的版本，结果可能不同。9.x 起改用 `themes/` 模板机制，这些皮肤都不能用。

**[在线预览](preview/index.html)**：克隆后用浏览器打开 `preview/index.html`，或开启 GitHub Pages 后访问 `/preview/`。预览内容是示例页面，不是真实站点。

## 安装

把皮肤文件夹整个复制到站点的 `theme/` 目录下（例如 `theme/skivior/`），用户在“个人设置 → 界面主题”里就能选到，管理员也可以在后台系统设置里设为默认。

## 分类一览

| 分类 | 目录 | 数量 | 说明 |
|---|---|---|---|
| 原版直接可用 | [`usable/original/`](usable/original/) | 8 | 原版完整，3.2.2 用到的样式和图片都齐全。 |
| 补全样式后可用 | [`usable/patched/`](usable/patched/) | 7 | 原版只缺 .b/.c（后台广告管理页）或红字绿字；用皮肤自己的 .list1/.list2 和官方 3.2.2 的红绿色补上，不引入新颜色。未改动的原版在 missing-styles/。 |
| 缺原版 logo | [`needs-logo/`](needs-logo/) | 10 | 样式齐全，但原版 logo 已失传、本来就没有或来历不明；越南合集里的 logo 被替换成了 GiaiTriTQ 的图，原样保留。 |
| 有小问题 | [`minor-issues/`](minor-issues/) | 1 | 样式齐全，但 logo 文件格式不对。 |
| 缺样式 | [`missing-styles/`](missing-styles/) | 17 | 缺 3.2.2 代码用到的部分样式，原样保留。 |
| 不建议 | [`not-recommended/`](not-recommended/) | 11 | 缺 9 个以上的样式，或者根本不是 JohnCMS 的皮肤。 |
| 重复 | [`duplicates/`](duplicates/) | 8 | 本仓库里已有更原版的版本。 |

## 原版直接可用（`usable/original/`，8 套）

原版完整，3.2.2 用到的样式和图片都齐全。

| 皮肤 | 作者 | 来源 | 缺的样式（3.2.2 中用到的次数） | 其他问题 |
|---|---|---|---|---|
| [blackwap](usable/original/blackwap/) | Mad (wapdiz.ru) | 2010 年越南版 JohnCMS 3.2 整站包（daivietpda.com） | — | — |
| [blurange](usable/original/blurange/) | Mad (wapdiz.ru) | 2010 年越南版 JohnCMS 3.2 整站包（daivietpda.com） | — | — |
| [john3.0](usable/original/john3.0/) | Mad (wapdiz.ru) | 2010 年越南版 JohnCMS 3.2 整站包（daivietpda.com） | — | — |
| [skivior](usable/original/skivior/) | Mad (wapdiz.ru) | 2010 年越南版 JohnCMS 3.2 整站包（daivietpda.com） | — | — |
| [Cuhyc_red](usable/original/Cuhyc_red/) | cuHyc | 越南皮肤合集（Top9xy，2011） | — | 用合集内夹带的原始备份 images.tar.gz 还原 |
| [Vangel](usable/original/Vangel/) | Vangel (youfeat.ru) | 越南皮肤合集（Top9xy，2011） | — | logo 为官方 default 的 logo |
| [default_mod_kip](usable/original/default_mod_kip/) | kip | johncms.com 论坛附件（Wayback Machine 存档） | — | — |
| [prostreet_mod_kip](usable/original/prostreet_mod_kip/) | kip | johncms.com 论坛附件（Wayback Machine 存档） | — | — |

## 补全样式后可用（`usable/patched/`，7 套）

原版只缺 .b/.c（后台广告管理页）或红字绿字；用皮肤自己的 .list1/.list2 和官方 3.2.2 的红绿色补上，不引入新颜色。未改动的原版在 missing-styles/。

| 皮肤 | 作者 | 来源 | 缺的样式（3.2.2 中用到的次数） | 其他问题 |
|---|---|---|---|---|
| [selemet](usable/patched/selemet/) | selemet | JohnCMS 官方仓库（5.1.0） | — | 引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示） |
| [zIp](usable/patched/zIp/) | zIp (KreoDiz.Ru) | JohnCMS 官方仓库（4.1.0） | — | logo 为官方 default 的 logo |
| [BrownWap](usable/patched/BrownWap/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | — | — |
| [gray_by_gaucer](usable/patched/gray_by_gaucer/) | Gaucer | johncms.com 论坛附件（Wayback Machine 存档） | — | 引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示） |
| [GanzhaStyle_by_XaOS](usable/patched/GanzhaStyle_by_XaOS/) | XaOS | johncms.com 论坛附件（Wayback Machine 存档） | — | 引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示）；原发布还附带改过的 head.php/end.php，未收录 |
| [lite-green](usable/patched/lite-green/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | — | 引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示）；logo 为官方 default 的 logo |
| [blek](usable/patched/blek/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | — | — |

## 缺原版 logo（`needs-logo/`，10 套）

样式齐全，但原版 logo 已失传、本来就没有或来历不明；越南合集里的 logo 被替换成了 GiaiTriTQ 的图，原样保留。

| 皮肤 | 作者 | 来源 | 缺的样式（3.2.2 中用到的次数） | 其他问题 |
|---|---|---|---|---|
| [streloy](needs-logo/streloy/) | 不详 | 2010 年越南版 JohnCMS 3.2 整站包（daivietpda.com） | — | 没有 logo.gif；原版就没有 logo |
| [Konnon](needs-logo/Konnon/) | 不详 | 越南皮肤合集（Top9xy，2011） | — | 官方 default 换色 |
| [XanhVIP](needs-logo/XanhVIP/) | 不详 | 越南皮肤合集（Top9xy，2011） | — | 官方 default 换色 |
| [Team](needs-logo/Team/) | 不详 | 越南皮肤合集（Top9xy，2011） | — | 缺图标 `label.png`；官方 default 换色 |
| [Xanh_Cay](needs-logo/Xanh_Cay/) | Savab (savab.org.ru) | 越南皮肤合集（Top9xy，2011） | — | — |
| [light4.0.0](needs-logo/light4.0.0/) | 不详 | 越南皮肤合集（Top9xy，2011） | — | — |
| [trang](needs-logo/trang/) | 很可能是 Mad (wapdiz.ru) | 越南皮肤合集（Top9xy，2011） | — | 没有 logo.gif；失效的图片引用 `images/til.gif` |
| [blue](needs-logo/blue/) | Savab (savab.org.ru) | 越南皮肤合集（Top9xy，2011） | — | 没有 logo.gif；引用外站图片 `http://msinhvien.com/style/header_bg_forum.gif` |
| [facebook](needs-logo/facebook/) | Mackie | 越南皮肤合集（Top9xy，2011） | — | 原作者的原版 CSS 没有 logo，现在的 logo 来历不明，很可能是合集作者加的；头部署名也被改过，原署名为 “FACEBOOK STYLE CSS / Create Design by Mackie” |
| [sang](needs-logo/sang/) | Mad (wapdiz.ru) | 越南皮肤合集（Top9xy，2011） | — | 失效的图片引用 `/img/main.gif`、`/img/maina.gif`；在 blurange 基础上扩展出的越南衍生版，样式多出一倍多，logo 被替换 |

## 有小问题（`minor-issues/`，1 套）

样式齐全，但 logo 文件格式不对。

| 皮肤 | 作者 | 来源 | 缺的样式（3.2.2 中用到的次数） | 其他问题 |
|---|---|---|---|---|
| [Chocolate](minor-issues/Chocolate/) | Z3RO (shapy.us) | NaikSoftware/EofCMS | — | 没有 logo.gif；只有 logo.png，没有 logo.gif；原目录里夹带的 PHP 后门已剔除 |

## 缺样式（`missing-styles/`，17 套）

缺 3.2.2 代码用到的部分样式，原样保留。

| 皮肤 | 作者 | 来源 | 缺的样式（3.2.2 中用到的次数） | 其他问题 |
|---|---|---|---|---|
| [selemet](missing-styles/selemet/) | selemet | JohnCMS 官方仓库（5.1.0） | `.b`(14)、`.c`(12) | 引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示）；未补全的原版，补全版见 usable/patched/ |
| [zIp](missing-styles/zIp/) | zIp (KreoDiz.Ru) | JohnCMS 官方仓库（4.1.0） | `.red`(49)、`.green`(24)、`.b`(14)、`.c`(12) | 未补全的原版，补全版见 usable/patched/。logo 为官方 default 的 logo |
| [BrownWap](missing-styles/BrownWap/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.b`(14)、`.c`(12) | 未补全的原版，补全版见 usable/patched/ |
| [gray_by_gaucer](missing-styles/gray_by_gaucer/) | Gaucer | johncms.com 论坛附件（Wayback Machine 存档） | `.b`(14)、`.c`(12) | 引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示）；未补全的原版，补全版见 usable/patched/ |
| [GanzhaStyle_by_XaOS](missing-styles/GanzhaStyle_by_XaOS/) | XaOS | johncms.com 论坛附件（Wayback Machine 存档） | `.b`(14)、`.c`(12) | 引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示）；未补全的原版，补全版见 usable/patched/。原发布还附带改过的 head.php/end.php，未收录 |
| [lite-green](missing-styles/lite-green/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.b`(14)、`.c`(12) | 引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示）；未补全的原版，补全版见 usable/patched/。logo 为官方 default 的 logo |
| [blek](missing-styles/blek/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.red`(49)、`.green`(24)、`.b`(14)、`.c`(12) | 未补全的原版，补全版见 usable/patched/ |
| [2011](missing-styles/2011/) | Mad (wapdiz.ru) | 越南皮肤合集（Top9xy，2011） | `.maintxt`(1) | 原版压缩包 2011_jc3.zip 已失传，logo 被替换 |
| [lightgreen](missing-styles/lightgreen/) | als | 越南皮肤合集（Top9xy，2011） | `.sub`(20)、`.header`(1) | 没有 logo.gif；2.x 时代的皮肤，官方 2.4.0 有原版 logo |
| [awab_design](missing-styles/awab_design/) | nikeL (awab.us) | johncms.com 论坛附件（Wayback Machine 存档） | `.gmenu`(80)、`.left`(31)、`.news`(1)、`.header`(1)、`.hdr`(1) | 没有 logo.gif；CSS 中声明 All rights reserved |
| [black_grey](missing-styles/black_grey/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.red`(49)、`.green`(24)、`.b`(14)、`.c`(12) | 没有 logo.gif；失效的图片引用 `for_css/razd.png`、`images/bmenu.png`、`images/sub.png` |
| [darker](missing-styles/darker/) | Killerok (mobker.ru) | johncms.com 论坛附件（Wayback Machine 存档） | `.c`(12)、`.clip`(1)、`.hdr`(1) | 没有 logo.gif；原发布附带改过的 head.php/end.php，未收录 |
| [default_spawn](missing-styles/default_spawn/) | Spawn | johncms.com 论坛附件（Wayback Machine 存档） | `.b`(14)、`.c`(12) | 没有 logo.gif；缺图标 `label.png`；失效的图片引用 `/images/head.png`、`images/glav.png`、`images/header_button.png`、`images/header_button_active.png`、`images/menu.png`、`images/tmn.png`；引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示） |
| [diz](missing-styles/diz/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.quote`(3)、`.phpcode`(1) | 没有 logo.gif |
| [dj-zver](missing-styles/dj-zver/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.gray`(65)、`.left`(31)、`.green`(24)、`.phpcode`(1)、`.clip`(1) | 缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png` |
| [orange](missing-styles/orange/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.gray`(65)、`.left`(31)、`.green`(24)、`.phpcode`(1)、`.clip`(1) | 缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png` |
| [summer](missing-styles/summer/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.b`(14)、`.c`(12)、`.clip`(1) | 没有 logo.gif；失效的图片引用 `images/input.gif`；引用了站点根目录的 `images/dot.gif`（3.2.2 没有这张图，只用于 3.2.2 不会出现的 `.bblist`，不影响显示）；原发布附带改过的 head.php/end.php，未收录 |

## 不建议（`not-recommended/`，11 套）

缺 9 个以上的样式，或者根本不是 JohnCMS 的皮肤。

| 皮肤 | 作者 | 来源 | 缺的样式（3.2.2 中用到的次数） | 其他问题 |
|---|---|---|---|---|
| [Cam_xanh](not-recommended/Cam_xanh/) | Mackie | 越南皮肤合集（Top9xy，2011） | `.rmenu`(97)、`.list2`(72)、`.list1`(70)、`.gray`(65)、`.bmenu`(50)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.b`(14)、`.c`(12)、`.func`(6)、`.status`(3)、`.quote`(3)、`.reply`(1)、`.phpcode`(1)、`.news`(1)、`.maintxt`(1)、`.header`(1)、`.footer`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 缺图标 `dl.gif`、`down.png`、`label.png`、`m.png`、`m_new.png`、`np.gif`、`op.gif`、`pt.gif`、`tz.gif`、`up.png`、`w.png`、`w_new.png`；原为 XtGem 站点的 “SOCINET STYLE CSS”，不是 JohnCMS 皮肤 |
| [Den-Xi](not-recommended/Den-Xi/) | 不详 | 越南皮肤合集（Top9xy，2011） | `.phdr`(261)、`.gmenu`(80)、`.list2`(72)、`.gray`(65)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.b`(14)、`.c`(12)、`.func`(6)、`.quote`(3)、`.reply`(1)、`.phpcode`(1)、`.maintxt`(1)、`.header`(1)、`.footer`(1)、`.fmenu`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1) | 缺图标 `dl.gif`、`down.png`、`label.png`、`m.png`、`m_new.png`、`np.gif`、`op.gif`、`pt.gif`、`tz.gif`、`up.png`、`w.png`、`w_new.png`；失效的图片引用 `images/title.gif`、`img/foot.gif`、`img/head.gif`、`img/razdl.gif`；其他建站程序的皮肤 |
| [G-arts](not-recommended/G-arts/) | 不详 | 越南皮肤合集（Top9xy，2011） | `.left`(31)、`.b`(14)、`.c`(12)、`.status`(3)、`.reply`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 没有 logo.gif；缺图标 `dl.gif`、`down.png`、`label.png`、`m.png`、`m_new.png`、`np.gif`、`op.gif`、`pt.gif`、`tz.gif`、`up.png`、`w.png`、`w_new.png`；5.x 风格，缺图标和 logo |
| [vio](not-recommended/vio/) | 不详 | 越南皮肤合集（Top9xy，2011） | `.gmenu`(80)、`.gray`(65)、`.bmenu`(50)、`.left`(31)、`.func`(6)、`.status`(3)、`.quote`(3)、`.reply`(1)、`.phpcode`(1)、`.news`(1)、`.fmenu`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1) | 早期皮肤 |
| [red](not-recommended/red/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.list2`(72)、`.list1`(70)、`.gray`(65)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.b`(14)、`.func`(6)、`.quote`(3)、`.phpcode`(1)、`.news`(1)、`.maintxt`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 没有 logo.gif；缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png`；失效的图片引用 `images/1.gif` |
| [colortheme_lightgreen](not-recommended/colortheme_lightgreen/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.rmenu`(97)、`.gmenu`(80)、`.list2`(72)、`.list1`(70)、`.gray`(65)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.func`(6)、`.quote`(3)、`.tmn`(1)、`.reply`(1)、`.phpcode`(1)、`.news`(1)、`.fmenu`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png`；2.x 时代的 6 色配色包 |
| [colortheme_lightblue](not-recommended/colortheme_lightblue/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.rmenu`(97)、`.gmenu`(80)、`.list2`(72)、`.list1`(70)、`.gray`(65)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.func`(6)、`.quote`(3)、`.tmn`(1)、`.reply`(1)、`.phpcode`(1)、`.news`(1)、`.fmenu`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png`；2.x 时代的 6 色配色包 |
| [colortheme_lightpink](not-recommended/colortheme_lightpink/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.rmenu`(97)、`.gmenu`(80)、`.list2`(72)、`.list1`(70)、`.gray`(65)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.func`(6)、`.quote`(3)、`.tmn`(1)、`.reply`(1)、`.phpcode`(1)、`.news`(1)、`.fmenu`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png`；2.x 时代的 6 色配色包 |
| [colortheme_lightblack](not-recommended/colortheme_lightblack/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.rmenu`(97)、`.gmenu`(80)、`.list2`(72)、`.list1`(70)、`.gray`(65)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.func`(6)、`.quote`(3)、`.tmn`(1)、`.reply`(1)、`.phpcode`(1)、`.news`(1)、`.fmenu`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png`；2.x 时代的 6 色配色包 |
| [colortheme_lightviolet](not-recommended/colortheme_lightviolet/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.rmenu`(97)、`.gmenu`(80)、`.list2`(72)、`.list1`(70)、`.gray`(65)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.func`(6)、`.quote`(3)、`.tmn`(1)、`.reply`(1)、`.phpcode`(1)、`.news`(1)、`.fmenu`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png`；2.x 时代的 6 色配色包 |
| [colortheme_lightred](not-recommended/colortheme_lightred/) | 不详 | johncms.com 论坛附件（Wayback Machine 存档） | `.rmenu`(97)、`.gmenu`(80)、`.list2`(72)、`.list1`(70)、`.gray`(65)、`.red`(49)、`.left`(31)、`.green`(24)、`.sub`(20)、`.func`(6)、`.quote`(3)、`.tmn`(1)、`.reply`(1)、`.phpcode`(1)、`.news`(1)、`.fmenu`(1)、`.clip`(1)、`.alarm`(1)、`.hdr`(1)、`.end`(1) | 缺图标 `down.png`、`label.png`、`m.png`、`m_new.png`、`up.png`、`w.png`、`w_new.png`；2.x 时代的 6 色配色包 |

## 重复（`duplicates/`，8 套）

本仓库里已有更原版的版本。

| 皮肤 | 作者 | 来源 | 缺的样式（3.2.2 中用到的次数） | 其他问题 |
|---|---|---|---|---|
| [blackwap-eofcms](duplicates/blackwap-eofcms/) | Mad (wapdiz.ru) | NaikSoftware/EofCMS | — | 与 usable/original/blackwap 几乎相同；原目录里夹带的 PHP 后门已剔除 |
| [Vang](duplicates/Vang/) | Mad (wapdiz.ru) | 越南皮肤合集（Top9xy，2011） | — | = skivior 被改过（logo 被替换、加宽） |
| [Xanh_mackie](duplicates/Xanh_mackie/) | Mad (wapdiz.ru) | 越南皮肤合集（Top9xy，2011） | — | = john3.0 被改过（logo 被替换、加宽） |
| [toi](duplicates/toi/) | Mad (wapdiz.ru) | 越南皮肤合集（Top9xy，2011） | — | 没有 logo.gif；失效的图片引用 `../../images/bg_2.gif`；= blackwap 被改过 |
| [Cuhyc_red-vn](duplicates/Cuhyc_red-vn/) | cuHyc | 越南皮肤合集（Top9xy，2011） | — | = Cuhyc_red 被改过（logo、图标被替换，加宽） |
| [default-vn](duplicates/default-vn/) | JohnCMS | 越南皮肤合集（Top9xy，2011） | `.b`(14)、`.c`(12) | = 官方 default 的改动版 |
| [oz-vn](duplicates/oz-vn/) | petrychuk.com | 越南皮肤合集（Top9xy，2011） | `.b`(14)、`.c`(12) | = 官方 oz，署名被改为合集作者 |
| [nvitulev_theme](duplicates/nvitulev_theme/) | petrychuk.com | johncms.com 论坛附件（Wayback Machine 存档） | — | = 官方 oz（CSS 完全相同） |

## 来源说明

- **2010 年越南版 JohnCMS 3.2 整站包**（daivietpda.com）：其中保留了 Mad（wapdiz.ru）四套皮肤 blackwap、blurange、john3.0、skivior 的原版和原版 logo。wapdiz.ru 上的原始下载早已失效。
- **越南皮肤合集**（Top9xy / mvn.cu.cc，2011）：22 套皮肤，但合集作者把其中 15 套的 `logo.gif` 换成了自己的 GiaiTriTQ 图片，改了部分署名，并加宽了页面。能找到原版的都已放进 `usable/original/`，被改过的副本放在 `duplicates/`。
- **johncms.com 论坛附件**：johncms.com 论坛 2010–2013 年的皮肤附件，取自 Wayback Machine 存档。
- **JohnCMS 官方仓库**：[johncms/johncms](https://github.com/johncms/johncms) 各版本标签。
- **NaikSoftware/EofCMS**：一个基于 JohnCMS 的项目。

## 安全说明

- 只收录了 CSS 和图片，所有图片都核对过文件头，确认是真的图片，里面没有藏 PHP 代码。
- 原始压缩包里的 PHP 文件一律没有收录。其中 EofCMS 的 blackwap 和 Chocolate 目录里各夹带了一个 PHP 后门（webshell），务必不要从原始来源整包使用。
- `needs-logo/blue` 的页头背景图引用了外站图片，启用后每次访问都会向该网站发请求。

## 版权

所有皮肤的版权归各自作者所有，CSS 中的作者署名均原样保留。本仓库只做收集和整理，不授予任何许可。作者如不希望收录，请提 issue，会尽快删除。
