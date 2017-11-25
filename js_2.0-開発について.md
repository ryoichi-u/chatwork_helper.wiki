## 開発について

以下のコマンドを打って実行ファイルを作成してください
```
cd ~/WORKING_DIR
git clone git@github.com:ryoichi-u/chatwork_helper.git
cd chatwork_helper
yarn install
yarn run webpack
cat dist/js/chatworkHelper.js
```

`dist/js/chatworkHelpe.js` をクロームのスニペットにコピーして実行してください
ソースは `src/js` に配置しているので機能などを追加、修正いただけた際にはお知らせいただけると助かります