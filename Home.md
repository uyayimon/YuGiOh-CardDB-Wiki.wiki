遊戯王DB⇔Wikiについて
===
# 【ブラウザ拡張機能／効果】  
①**公式データベースのカード詳細ページ**を開いている場合、アイコンをクリックして発動できる。  
そのカードの、**遊戯王カードWikiの個別ページ**及びカード名の**Google検索結果**へのリンクを表示する。

②**遊戯王カードWikiの個別ページ**を開いている場合、アイコンをクリックして発動できる。  
そのカードの、**公式データベースのカード名検索結果**及びカード名の**Google検索結果**へのリンクを表示する。

~[ロード・オブ・ザ・レッド](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=2&cid=11894)じゃん~

# インストール
ツールバーにアイコンが追加されます。

![icon-128x128](https://user-images.githubusercontent.com/69983803/123143786-e3ae5200-d495-11eb-8749-3c0e93e8bedf.png)


開いたページのURLに
```
'www.db.yugioh-card.com', 'cid='

'yugioh-wiki.net', '%A1%D4'

'yugioh-wiki.net', '%E3%80%8A'
```
が含まれている場合に有効になります。

# 注意事項
## この拡張機能の仕様
それぞれのカード詳細ページを直接紐付けているわけではなく、

公式DB→Wikiの場合は

1. ページタイトルを取得し、そこからカード名を抜き出す
2. カード名の半角と全角、機種依存文字等を変換する
3. ↑をエンコードする
4. エンコードした文字列をWikiのURLにぶち込んで個別ページを開く

という、とても原始的な力技で機能を実現しています。  
ほとんどのカードで正しく動作すると思いますが、ジャンプできないカードがあると思われます。
その際は教えてください！

## 公式データベースの仕様による不都合
Wiki→DBは詳細ページにジャンプするのではなく検索するだけです。  
公式データベースの検索には~しょーもない欠陥~少し穴があるため、それについて記載しておきます。

### 検索にヒットしない文字がある
公式データベースの検索に用いても、自動的に変換されてしまう文字が存在します。

例：

- 一文字で表したローマ数字（Ⅲ、Ⅶみたいなの）： [カード検索結果「Ⅲ」](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=1&sess=1&keyword=%E2%85%A2&stype=1&ctype=&starfr=&starto=&pscalefr=&pscaleto=&linkmarkerfr=&linkmarkerto=&link_m=2&atkfr=&atkto=&deffr=&defto=&othercon=2)  
「Ⅳ」は「IとV」に置き換わっていることが分かります（[カード検索結果「Ⅳ」](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=1&sess=1&keyword=%E2%85%A3&stype=1&ctype=&starfr=&starto=&pscalefr=&pscaleto=&linkmarkerfr=&linkmarkerto=&atkfr=&atkto=&deffr=&defto=&othercon=2)  ）。ほかの文字も何らかに置き換わっているために検索にヒットしないと思われます。  

- 一部の旧字体。確認済みは「神」。「神」に変換されヒットしないみたいです。  
：[カード検索結果「神」](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=1&sess=1&keyword=%EF%A8%99&stype=1&ctype=&starfr=&starto=&pscalefr=&pscaleto=&linkmarkerfr=&linkmarkerto=&atkfr=&atkto=&deffr=&defto=&othercon=2)

よって、以下のカードたちを公式データベースでフルネーム検索しても、「いません」。かわいそう。

《アルカナフォースⅠ－ＴＨＥ ＭＡＧＩＣＩＡＮ》  
《アルカナフォースⅢ－ＴＨＥ ＥＭＰＲＥＳＳ》  
《アルカナフォースⅣ－ＴＨＥ ＥＭＰＥＲＯＲ》  
《アルカナフォースⅥ－ＴＨＥ ＬＯＶＥＲＳ》  
《アルカナフォースⅦ－ＴＨＥ ＣＨＡＲＩＯＴ》  
《アルカナフォースⅩⅣ－ＴＥＭＰＥＲＡＮＣＥ》  
《アルカナフォースⅩⅧ－ＴＨＥ ＭＯＯＮ》  
《アルカナフォースⅩⅩⅠ－ＴＨＥ ＷＯＲＬＤ》  
《巨大戦艦 ビッグ・コアＭｋ－Ⅱ》  
《巨大戦艦 ビッグ・コアＭｋ－Ⅲ》  
《ギアギアーノ Ｍｋ－Ⅱ》  
《ギアギアーノ Ｍｋ－Ⅲ》  
《真竜騎将ドライアスⅢ世》  
《ＣｉＮｏ.１０００ 夢幻虚光神ヌメロニアス・ヌメロニア》  
《ＣＮｏ.１０００ 夢幻虚神ヌメロニアス》


### 一致検索ができず、検索結果が多くなることがある

データベースは完全一致検索ができないようなので（できない…よね…？もしできるなら教えて）、短いカード名やカテゴリ名を含むカード名で検索すると、その文字列が含まれる全てのカードがヒットしてしまいます。

例：

「ワイト」で検索するとホワイト～等も全てヒットする。

## 機種依存文字について
上記以外の、[機種依存文字を含むカード名](https://yugioh-wiki.net/index.php?%B5%A1%BC%EF%B0%CD%C2%B8%CA%B8%BB%FA%A4%F2%B4%DE%A4%E0%A5%AB%A1%BC%A5%C9%CC%BE)については、DBの「正式な表記」とWikiの「文字化け対策表記」を相互に自動変換することで対応しています。

# クレジット

[encoding.js](https://github.com/polygonplanet/encoding.js)
/
[Polygon Planet](https://github.com/polygonplanet)

(MIT License)

文字エンコードに使用させていただいているJavaScriptライブラリです。神。


# 連絡先
正常にジャンプできなかったカードや動作不良の報告、改善・機能追加要望などなどお待ちしております。

中身のコードは、勉強しながら使えそうと思ったコードをとりあえず反映させていった試験的なものになっており、効率的とは言えない部分もあると思います。いかにも初心者的です。コーディングに関するアドバイスやお叱りなども、もし頂けたら嬉しいです。

- Twitter: [@Yunomi_bg](https://twitter.com/Yunomi_bg)
- Mail: mmjhmk@gmail.com

ソースコード：[uyayimon/YuGiOh-CardDB-Wiki](https://github.com/uyayimon/YuGiOh-CardDB-Wiki)

# ライセンス
拙い出来ですが、この拡張機能はMITライセンスのオープンソースとして公開しますので、改変や配布など自由です。  
自分自身でもアップデートしていく予定ですが、これを叩き台としてより良いものを作って頂くというのも、すごく良い！

