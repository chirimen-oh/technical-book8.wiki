## ドキュメントの作成方法
- md で記載
- gitbook にて、書籍化
- calibre で、pdf, epub 化
  - [参考：gitbookでPDF/epub出力できるようにする(calibre)](http://swiftlife.hatenablog.jp/entry/2016/01/20/134731)
- 各コンテンツ毎に md ファイルを作成する
- ドキュメント素材は、imageフォルダに各コンテンツ毎にフォルダを作成して配置
- 各ページごとに md ファイルを作成する
  - calibre で自動的に改ページを任せると意図しない所で改ページされるので、注意が必要
  - 

## 参考サイト
- [GitBook によるドキュメント作成 qiita](https://qiita.com/mebiusbox2/items/938af4b0d0bf7a4d3e33)
- [GitBook によるドキュメント作成](http://mebiusbox.github.io/contents/gitbook/)
- [Gitbookによるドキュメント作成.pdf](https://github.com/mebiusbox/docs/blob/master/Gitbook%E3%81%AB%E3%82%88%E3%82%8B%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88%E4%BD%9C%E6%88%90.pdf)

## スクリプト
### npm run init
- gitbook 初期化
- SUMMARY.md に記載されている内容を元にmdファイルを生成します
  - 既に作成済みです

### npm run start
- gitbook ローカル起動
- http://localhost:4000  アクセスしてブラウザで確認可能

### npm run build
- gitbook ビルド

### npm run publish
- git pages へ公開

## pdf の作成
- pdfの出力作成シェルを実行してください
```
$ cd technical-book8
$ ./book.sh
```
