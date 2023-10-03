# tags

目前全部可用的类型：[OKP.Core.Interface.TorrentContent.ContentTypes](https://github.com/AmusementClub/OKP/blob/master/OKP.Core/Interface/TorrentContent.cs#L72)

标签大致可以分为一类标签、二类标签，这些标签在[默认的分类映射规则](https://github.com/AmusementClub/OKP/tree/master/OKP.Core/config/tags)中会参与决策。  
一类标签为 `Anime`、`Music`、`Comic`、`Novel`、`Action`、`Picture`、`Software`、`Others`，一般必须指定一个一类标签，若未指定则会以默认分类进行发布。目前 `Others` 等效于未指定一类标签，多个二类标签会优先使用排在首位的二类标签。下面是对标签和默认映射规则的介绍。

注：
- tags 列中的 `Default` 为未指定此类标签时依据上一类标签所映射的默认分类，站点列下为 `Default` 时则使用 Default 的值
- 表格横轴使用的是[支持站点中列出的配置名称](https://github.com/AmusementClub/OKP#%E6%94%AF%E6%8C%81%E7%AB%99%E7%82%B9)，最末列的 comment 是对 tag 范围的解释
- acgnx_asia 分类与 dmhy 大体相同，acgnx_global 分类与 nyaa 大体相同，故均省略不表
- nyaa 的分类格式为 *一级分类 - 二级分类*
- 使用多个标签时，应使用逗号分隔各标签（与标签属于几类和顺序无关），如 `Anime, Collection` 对应的是下方 `Anime` 中 tag 列值为 `Collection` 的情况
- `Collection` 可以用 `Batch` 替代，二者具有相同的意义

## Default / Others

tag     | nyaa                | acgrip | dmhy | bangumi | comment
------- | ------------------- | ------ | ---- | ------- | -------
Default | Anime – Non-English | 动画   | 動畫 | 动画    | 默认或其他

## Anime

tag         | nyaa                | acgrip | dmhy     | bangumi | comment
----------- | ------------------- | ------ | -------- | ------- | -------
Default     | Anime – Non-English | 动画   | 動畫     | 动画    | 动画默认
MV          | Anime – AMV         | 动画   | 動畫     | 动画    | 音乐 MV
TV          | Anime – Non-English | 动画   | 動畫     | 动画    | 非剧场版
Movie       | Anime – Non-English | 动画   | 動畫     | 剧场版  | 剧场版
Collection  | Anime – Non-English | 合集   | 季度全集 | 合集    | 合集（多为非剧场版）
Raw         | Anime – Raw         | 动画   | 動畫     | 动画    | 无字幕或仅有原音字幕
English     | Anime – English     | 动画   | 動畫     | 动画    | 英文字幕

## Music

tag         | nyaa                | acgrip | dmhy     | bangumi | comment
----------- | ------------------- | ------ | -------- | ------- | -------
Default     | Audio – Lossless    | 音乐   | 音樂     | 音乐    | 音乐默认
Lossless    | Audio – Lossless    | 音乐   | 音樂     | 音乐    | 无损
Lossy       | Audio – Lossy       | 音乐   | 音樂     | 音乐    | 有损
ACG         | Default             | 音乐   | 動漫音樂 | 音乐    | ACG 相关
Doujin      | Default             | 音乐   | 同人音樂 | 音乐    | 同人相关
Pop         | Default             | 音乐   | 流行音樂 | 音乐    | 流行音乐

## Comic

tag         | nyaa                     | acgrip | dmhy     | bangumi | comment
----------- | ------------------------ | ------ | -------- | ------- | -------
Default     | Literature – Non-English | 其它   | 漫畫     | 漫画    | 漫画默认
HongKong    | Literature – Non-English | 其它   | 港台原版 | 漫画    | 港译中文
Taiwan      | Literature – Non-English | 其它   | 港台原版 | 漫画    | 台译中文
Japanese    | Literature – Raw         | 其它   | 日文原版 | 漫画    | 日文
English     | Literature – English     | 其它   | 漫畫     | 漫画    | 英文

- Default：acgnx_asia 下对应出版品

## Novel

小说，与 `Comic` 映射分类相同

## Action

tag         | nyaa                      | acgrip  | dmhy     | bangumi | comment
----------- | ------------------------- | ------- | -------- | ------- | -------
Default     | Live Action – Non-English | 日剧    | 日劇     | 日剧    | 真人剧影节目默认
Idol        | Live Action – Idol/PV     | 其它    | 其他     | 其他    | 偶像相关、Live 等
TV          | Live Action – Non-English | 日剧    | 日劇     | 日剧    | 非剧场版
Movie       | Live Action – Non-English | 日剧    | 日劇     | 日剧    | 剧场版
Tokusatsu   | Live Action – Non-English | 日剧    | 特攝     | 日剧    | 特摄
Show        | Live Action – Non-English | 综艺    | 其他     | 其他    | 节目
Raw         | Live Action – Raw         | RAW     | RAW      | Default | 无字幕或仅有原音字幕
English     | Live Action – English     | Default | Default  | Default | 英文字幕

## Picture

tag         | nyaa                | acgrip  | dmhy     | bangumi | comment
----------- | ------------------- | ------- | -------- | ------- | -------
Default     | Pictures – Graphics | 其它    | 其他     | 其他    | 图片默认
Graphics    | Pictures – Graphics | 其它    | 其他     | 其他    | 非照片
Photo       | Pictures – Photos   | 其它    | 其他     | 其他    | 照片

## Software

tag         | nyaa             | acgrip  | dmhy     | bangumi | comment
----------- | ---------------- | ------- | -------- | ------- | -------
Default     | Software – Games | 其它    | 遊戲     | 游戏    | 软件默认
App         | Software – Apps  | 其它    | 其他     | 其他    | 应用程序
Game        | Software – Games | 其它    | 遊戲     | 游戏    | 游戏