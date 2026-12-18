# WikiPulse BI

Wikipedia の世界中の編集をリアルタイムで受け取り、言語別・人間/Bot別などで絞り込んで見られるダッシュボードです。

**公開URL：** https://takeru-server.github.io/wikipulse-bi/

## 使い方
- ブラウザで公開URLを開くだけで動きます（インストール不要）。
- 起動すると Wikimedia EventStreams に自動でつながり、「LIVE受信中」になります。
- 8秒以内につながらないとき（社内ネットワークの制限など）は、自動でデモモード（作り物のデータ）に切り替わります。
- グラフのバーやドーナツをクリックすると、その条件で全体が絞り込まれます。

## データの出どころ
- Wikimedia EventStreams `https://stream.wikimedia.org/v2/stream/recentchange`
- 受け取ったデータはブラウザの中だけで集計し、どこにも保存・送信しません（最大3,000件をメモリに保持）。
