# 留意事項

## この拡張機能の仕様
それぞれのカード詳細ページを直接紐付けているわけではなく、

公式DB→Wikiの場合は
1. ページタイトルを取得し、そこからカード名を抜き出す
2. カード名の半角と全角、機種依存文字等を変換する
3. ↑をエンコードする
4. エンコードした文字列をWikiのURLにぶち込んで個別ページを開く

という、とても原始的な力技で機能を実現しています。  
ほとんどのカードで正しく動作すると思いますが、何せカードは10000種類近くありますから、ジャンプできないカードもあると思われます。
その際は教えてください！

<br>

## 公式データベースの仕様による不都合
Wiki→DBは詳細ページにジャンプするのではなく検索するだけです。  
公式データベースの検索には~~しょーもない欠陥~~少し穴があるため、それについて記載しておきます。

### 検索にヒットしない文字がある
自動的に変換されてしまう文字が存在します。

例：

- 一文字で表したローマ数字（Ⅲ、Ⅶみたいなの）： [カード検索結果「Ⅲ」](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=1&sess=1&keyword=%E2%85%A2&stype=1&ctype=&starfr=&starto=&pscalefr=&pscaleto=&linkmarkerfr=&linkmarkerto=&link_m=2&atkfr=&atkto=&deffr=&defto=&othercon=2)  
「Ⅳ」は「IとV」に置き換わっていることが分かります（[カード検索結果「Ⅳ」](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=1&sess=1&keyword=%E2%85%A3&stype=1&ctype=&starfr=&starto=&pscalefr=&pscaleto=&linkmarkerfr=&linkmarkerto=&atkfr=&atkto=&deffr=&defto=&othercon=2)  ）。ほかの文字も何らかに置き換わっているために検索にヒットしないと思われます。  

- 一部の旧字体。確認済みは「神」。「神」に変換されヒットしないみたいです。  
：[カード検索結果「神」](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=1&sess=1&keyword=%EF%A8%99&stype=1&ctype=&starfr=&starto=&pscalefr=&pscaleto=&linkmarkerfr=&linkmarkerto=&atkfr=&atkto=&deffr=&defto=&othercon=2)


### 完全一致検索ができず、検索結果が多くなることがある

データベースは完全一致検索ができないようなので（できない…よね…？もしできるなら教えて）、短いカード名やカテゴリ名を含むカード名で検索すると、その文字列が含まれる全てのカードがヒットしてしまいます。

例：

「ワイト」で検索するとホワイト～等も全てヒットする。

<br>

## 機種依存文字について
[機種依存文字を含むカード名](https://yugioh-wiki.net/index.php?%B5%A1%BC%EF%B0%CD%C2%B8%CA%B8%BB%FA%A4%F2%B4%DE%A4%E0%A5%AB%A1%BC%A5%C9%CC%BE)については、DBの「正式な表記」とWikiの「文字化け対策表記」を相互に自動変換することで対応しています。  
（変換リストは[こちら](https://raw.githubusercontent.com/uyayimon/YuGiOh-CardDB-Wiki_cardList/refs/heads/main/interconversion_list.json)）

（「カード名にローマ数字を含むカード」は上記の自動的に変換されてしまう事情により、公式データベースでフルネーム検索しても、「いません」。かわいそう。）

また、グレイヴ・アクセント（例：[Nouvellez Auberge 『À Table』 | カード詳細 | 遊戯王ニューロン](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=2&cid=18745)）や、  
アキュート・アクセント（例：[Recette de Spécialité～料理長自慢のレシピ～ | カード詳細 | 遊戯王ニューロン](https://www.db.yugioh-card.com/yugiohdb/card_search.action?ope=2&cid=18750)）  
を含む文字についても、かつてはWikiでは表示できないため変換がしていた（À→Ａ、à→ａなど）。  
これらについては変換表を用意し、今後登場するカードにも対応したつもりですが抜け漏れがあるかもしれません。また更新します。

2026/12/05追記：
2026のサイト一新に伴い、機種依存文字の使用が解放された。  
代替処置をとっていたページについても、新ページへのエイリアス（リダイレクト等）を設定することで直接アクセスできるように対応が始まっている。
