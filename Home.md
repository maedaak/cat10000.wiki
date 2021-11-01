# list.jsとjekyllによる静的な図書館関係本リスト「１万件」チャレンジ

## 概要
GitHub PagesでList.jsとJekyllを使うにあたり、どの程度の規模まで耐えることができるかテストを行った。

## 使用データ
NACSIS-CATの総合目録データベースのCC-BY書誌情報を使用。
そのままだとRDFなため、大学図書館員のための図書館システム開発練習用データ( https://mbc.dl.itc.u-tokyo.ac.jp/data4librarysystem/ )の図書書誌TSVから、先頭１万件を抽出して使っている。

https://mbc.dl.itc.u-tokyo.ac.jp/data4librarysystem/

## TSVファイルをjekyllで処理するにあたり気づいたこと
Windowsのローカル環境のJekyllで試してから、GitHub Pagesに適用した。
その際に、Jekyllでエラーがでたので次の前処理を行っている。
- 半角の" (ダブルクォーテーション）を全角に変更
-- TSVのパースに影響があるように見えた
-- ただしく問題を回避する方法はありそうだが、今回はまず動かすことを優先している。
- 改行コードをLFに変更

## 現状の評価
- 動作自体は問題ない
- レスポンスはクライアント側のマシン性能による

## 拡張の可能性
現在はList.jsの基本的な機能をそのまま使っているだけであるが、次の拡張は考えられる。
- プルダウンメニューにより絞り込み機能の付与（過去にテストしたことあり）
- レコード件数の表示（可能かどうかを含め要確認）

## 参照
### code4lib japan 2021ライトニングトーク
- 発表資料 https://www.slideshare.net/genroku/web-listjs-jekyll-github-pages
- GitHub Pagesで作ったサンプルページ https://maedaak.github.io/listjs_jikyll-test
 