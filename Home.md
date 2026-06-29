# 国内版バイオハッカソン BH26.6

<!-- この Wiki に画像をドラッグ&ドロップすると自動で下記のようにリンクされる -->
<img width="560" height="240" alt="bh26 6-logo" src="https://github.com/user-attachments/assets/70f2812f-09ae-4d10-bd98-f38340a484e5" />

## 開催概要

2026年6月29日から7月3日にかけて、大分県にて国内のライフサイエンスデータベースの構築者と利用者向けの技術勉強会として、第17回 国内版バイオハッカソン BH26.6 を開催いたします。

* 主催：[大学共同利用機関法人 情報・システム研究機構 国立遺伝学研究所 バイオデータ研究拠点 ライフサイエンス統合データベース部門](https://dbcls.rois.ac.jp/) (DBCLS)
* 日時：2026年6月29日(月)〜7月3日(金)
* 会場：[城島高原ホテル](https://www.kijimakogen-hotel.jp/) 風雅の間（〒874-8666 大分県別府市城島高原１２３）
  * [アクセス方法](https://www.kijimakogen.jp/access/)
    * 大分空港 -> 別府
      * [バスB,K系統](https://www.oita-airport.jp/access/bus.html)（[時刻表](https://www.oitakotsu.co.jp/bus/airport/disp.php?rosen=01&shubetu=2&period=20260601_20260630)）1,600円（IC可）約50分
        * 注意：K系統-大分行きの別府駅最寄りは"別府北浜"停留所です
    * 別府駅西口 -> 城島高原パーク前
      * [バス36系統 由布院線](https://kamenoibus.com/scheduled_tt/)（時刻表 [平日](https://kamenoibus.com/scheduled_tt/pdf/202603/36d.pdf), [土日祝](https://kamenoibus.com/scheduled_tt/pdf/202603/36e.pdf)）650円（IC可）約30分
      * 最寄りの城島高原パーク前バス停からホテルまで、徒歩10分かかります。バス停からホテル（0977-22-1163）に連絡すると、送迎車を利用できます
    * 6月29日(月)は、別府駅9:00発会場行きの送迎バスを手配しています
      * 集合場所は[別府駅西口側、歯科前付近](https://maps.app.goo.gl/7yTdBB3khohu7wAh8)です
      * 8:45配車、9:00出発になります。名簿確認などはいたしませんので、時間厳守でお願いします
  * 荷物の郵送について、ホテル公式の郵便番号（〒874-8666）が配送業者のシステムにない場合は下記をお試しください
    * 〒874-0802 大分県別府市城島１２３ 城島高原ホテル
    * 〒874-0000 大分県別府市東山１２３ 城島高原ホテル

## 開催趣旨

[DBCLS](http://dbcls.rois.ac.jp/)が推進するナショナルライフサイエンスデータベースプロジェクト（NLDP）では、広範な生命医科学データの一体的な登録・集積・提供・標準化を行うデータ基盤を構築し、ライフサイエンスの発展に貢献する日本の中核拠点を整備することを目的としています。

国内外で数多くの貴重なデータベースが開発されていますが、AI時代を迎えこれまで以上に多様なデータを一体的に扱うための基盤整備が求められています。このためには、各データベースを提供している研究者や技術者が一堂に会し、意見交換を行いながら共同で研究開発する場を設けることが不可欠です。これにより、各データベースが必要とする機能を洗い出し、データ間の連携を促進するための技術開発を実現できます。

このような背景のもとDBCLSでは、ライフサイエンスのデータベース統合についての技術開発を支援・最新技術の情報共有・実務者間での交流を促進するため、これまで15回の[国際版 BioHackathon](http://biohackathon.org/) と16回の国内版バイオハッカソン [BH10.10](https://wiki.lifesciencedb.jp/mw/BH10.10), [BH11.11](https://wiki.lifesciencedb.jp/mw/BH11.11.1.html), [BH12.12](https://wiki.lifesciencedb.jp/mw/BH12.12.1.html), [BH13.13](https://wiki.lifesciencedb.jp/mw/BH13.13), [BH14.14](https://wiki.lifesciencedb.jp/mw/BH14.14.1.html), [BH15.15](https://wiki.lifesciencedb.jp/mw/BH15.15), [BH16.12](https://wiki.lifesciencedb.jp/mw/BH16.12), [BH17.11](https://wiki.lifesciencedb.jp/mw/BH17.11), [BH18.7](https://wiki.lifesciencedb.jp/mw/BH18.7), [BH19.7](https://wiki.lifesciencedb.jp/mw/BH19.7), [BH20.9](https://wiki.lifesciencedb.jp/mw/BH20.9), [BH21.8](https://wiki.lifesciencedb.jp/mw/BH21.8), [BH22.9](https://wiki.lifesciencedb.jp/mw/BH22.9), [BH23.9](https://github.com/dbcls/bh23.9/wiki), [BH24.6](https://github.com/dbcls/bh24.6/wiki), [BH25.7](https://github.com/dbcls/bh25.7/wiki)を開催してまいりました。

バイオインフォマティクスにおけるデータベースの利活用は、その目的や手法ともに多岐にわたります。そのため、本ハッカソンのテーマは、DBCLSやNBDCの統合化推進プログラム（DICP）で進められている「知識グラフによるデータベース統合」や「データベースの開発・運用」に限定されません。国内の生命情報学分野の研究者間でディスカッションやソフトウェア開発を促進できる、幅広い課題を対象としています。

さらに、次期NLDPにおいては「ナショナルセンター」の必要性が議論されています。このため、今年の国内版バイオハッカソンは、文科省のNLDPとJST NBDCのDICPをはじめとする国内のデータベース関係者で、日本のデータベース事業の現状の課題や将来設計も議論したいと考えています。国内のデータベース関連機関の連携を一層深めることで、分野横断的なデータ基盤の強化と、持続的な協働体制の構築を推進する環境を整備したいと思います。これからのライフサイエンスを支える技術開発に興味のある方々に自由にご参加いただき、民間企業との産学連携によるソフトウェア開発や、技術開発のインキュベーション（育成）も含めた、活発な議論と開発を進めて頂く場となればと期待しています。

## 参加申し込み

ハッカソンの参加費は無料ですが、会場準備の都合上、下記のページから参加登録をお願いいたします。

<!-- adminでフォームを昨年度分からコピペ改訂し、responsesからシートを作成、Extensions/Apps Scriptをコピペして改訂 -->
<!-- 必要に応じて、"金額"シートを追加作成 -->
<!-- Apps Scriptの左アイコンメニューからTriggersを選択、create a new triggerでmailConfirmationがHeadでFrom spreadsheetのOn form submitかつNotify me immediatelyに設定して保存 -->

* BH26.6 参加登録フォーム → https://forms.gle/Nms1t6ZfAqfSkdV49
  * 参加登録開始： 5/13 (水)
  * 参加登録締切： 6/7 (日)
  * お申込み確認通知のメールが届かない場合は、下記のオーガナイザー宛に連絡下さい。

宿泊料金（1泊2食税込/入湯税250円別）
* 6/28(日)〜7/2(木)
  * シングル 12,000円、14,000円、15,000円（部屋数に限りがあるので、希望者多数の場合は調整させていただきます）
  * 相部屋（2-3名）　12,000円

宿泊費は現地精算となります。
<!--
（シングル利用を希望の方は、参加登録締切後、利用の可否と振込額についてお知らせしますので、その後こちらが指定する期限までにお振込をお願いいたします）


* 振込先
  * 金融機関：ゆうちょ銀行（金融機関番号：9900）
  * 他機関からの振込用
    * 店名：〇五八（ゼロゴハチ）（店番：058）
    * 口座番号：7083237（普通）
  * ゆうちょ銀行からの振込用
    * 記号：10540
    * 番号：70832371
    * 口座名：BioHackathon運営団体 (バイオハッカソンウンエイダンタイ）
  * 振込期間：4/**(*) ～ 6/1(月)
  * 大変恐縮ではありますが、振込手数料は各自ご負担ください。-->

注意事項：
* ハッカソンは開催趣旨から、原則的に全日程のご参加をお願いしております。
* 航空券や現地までの交通手段などは各自で手配してください。
* ソフトウェア開発用機材の貸出はありませんので、各自無線LANが利用可能なノートPCなどをご持参ください。

<!-- https://www.google.com/a/cpanel/biohackathon.org/Dashboard から Directory/Groups に行って作成 -->
お問い合わせ：
* 質問事項等ありましたら、オーガナイザー bh26.6@biohackathon.org 宛にご相談下さい。

## プログラム

ブリーフィングやラップアップなどを中心に、いくつかのセッションは Zoom 中継予定です。

* 6/28 (日) 
  * 希望者は前泊可能です

* 6/29 (月) ハッカソン
  * 9:00-9:30 チャーターバス(別府駅ー＞会場ホテル）
  * 9:30-10:00 受付 （会場内@風雅の間）
  * 10:00-12:00 ブリーフィングと自己紹介 <!-- [https://bit.ly/bh25-7-intro](https://bit.ly/bh25-7-intro) -->
  * 12:00-13:00 交流タイム
  * 13:00-14:00 昼食
  * 14:00-16:00 今後のデータベース事業について（次期NLDP） 
  * 16:00-19:00 ハッカソン
  * 19:00-21:00 夕食
  * 21:00- ハッカソン / ディスカッション
* 6/30 (火) - 7/2 (木) ハッカソン
  * 7:00-9:00 朝食
  * 9:00-13:00 ハッカソン
  * 13:00-14:00 昼食
  * 14:00-19:00 ハッカソン
  * 19:00-20:30 夕食
  * 20:30- ハッカソン / ディスカッション
* 7/3 (金) ラップアップ
  * 7:00-9:00 朝食 
  * 〜9:00 チェックアウト
  * 9:00-12:00 ラップアップ
    * Zoom
  * 12:30 送迎バス

## 主なテーマ

会期中に検討するテーマです。自由に追記・編集して頂ければと思います。

* [自己紹介ページ](https://docs.google.com/presentation/d/1LCIvZFh640yK4G63uH0VEny5RAITcP1LaO9hwzvyBoc/edit?usp=sharing)
* [課題出しページ](https://docs.google.com/presentation/d/1GbGp9I-ZJYuXKIZVxXXdyB6CqcYCYcByZW3i-gABpqg/edit?usp=sharing)
* [成果報告ページ](https://docs.google.com/presentation/d/18WNY3sY9Ht0D4SnXuB7CSvuK6eGQ2cAuyO6eDb0ycJw/edit?usp=sharing)

## その他

### Slackのご案内

Togothon の Slack の #bh26-6 チャンネルで参加者間の情報共有を行っています。ぜひご登録ください。

* https://join.slack.com/t/togothon/shared_invite/zt-1pkd0g1zr-YBPuArf8pLwNLhRvvcBl0A (2023/3/22更新、無期限）

### メーリングリストのご案内

開催に関するご案内や参加者間での議論を行っています。ぜひご登録下さい。

* http://groups.google.com/group/biohackathon-jp

### 国際版 BioHackathon のご案内

毎年１回、海外のデータベース・バイオインフォマティクスの研究者・開発者を迎えて国際版の BioHackathon を開催しています。(2020, 2021, 2022年度は新型コロナ感染症のため休催）

* http://www.biohackathon.org/ (今年度の[BH26](https://2026.biohackathon.org/)は9月開催予定です）

また、国際版の BioHackathon 等に関するご案内や議論は下記のメーリングリストで行っております。こちらもぜひご登録ください。

* http://groups.google.com/group/biohackathon

### Togothon のご案内

バイオハッカソンの他に、生命情報科学におけるデータベースや知識グラフ技術の利用を促進するため、毎月 Togothon という勉強会を開催しています。ぜひご参加下さい。

* これまでとこれからの [Togothon](https://github.com/dbcls/Togothon/wiki)

### オーガナイザー

* DBCLS: 五斗, 片山, 川島, 箕輪, 守屋, 山本, 千葉, 細田, 池田, 高月, 佐久間
  * 問い合わせ先: bh26.6@biohackathon.org


