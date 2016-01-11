* **ローカルでのパス**

  `http://localhost:8080/citytori`

* `POST /api/sessions`
  - 概要: セッションを作成
  - リクエスト:
    - `name`: ユーザ名
  - レスポンス:
    - `status`: ユーザ登録成功：OK、既に同名のユーザ名が存在：Already
    - `userId`: セッションとして使用するユーザID

* `POST /api/rooms`
  - 概要: 新しいルームを作る
  - リクエスト:
    - `userId`: ユーザID
    - `name`: ルーム名
    - `gameMode`: ゲームモード
    - `wordNum`: 目標数
    - `limitTime`: 制限時間
  - レスポンス:
    - `id`: ルーム名

* `POST /api/rooms/{id}/answers`
  - 概要: ルームに対して回答を送信する
  - パラメータ:
    - `id`:ルームID
  - リクエスト:
    - `locationName`: 地名
    - `phonetic`: 地名の読み (ひらがな)
    - `userId`: ユーザID
    - `isPass`: パスフラグ
  - レスポンス:
    - `nextStartWith`: 次に応えるべき単語の頭の文字 (お題)
    - `result`: 回答結果
    - `locationName`:回答した地名
    - `phonetic`:回答した地名の読み(ひらがな)

* `GET /api/rooms/{id}/initialValue`
  - 概要: ゲーム開始時の各種初期値を取得
  - パラメータ:
    - `id`: ルームID
  - レスポンス:
    - `latLon`: ゲームエリアの中心経緯度
    - `theme`: 最初のお題
    - `wordNum`:目標回答数

* `GET /api/rooms/{id}/close`
  - 概要: 対応するルームIDのゲームを終了する
  - パラメータ:
    - `id`:ルームID

* `GET /api/ranks?userId=hoguhogu&roomId=hogehoge&resultTime=fugefuge&rankCount=foofoo&rankSort=nyo&limitTime=hyo`
  - 概要: 対応するゲームモードのランキングを取得
  - パラメータ:
    - `userId`: ユーザID
    - `roomId`: ルームID
    - `resultTime`: 結果タイム
    - `rankCount`: 取得するランキングの個数(int)
    - `rankSort`: 昇順，降順どちらで取得するか
    - `limitTime`: 指定した制限時間のランキングを取得(int)


  - レスポンス:
    - `userName`: ユーザ名
    - `ranking`: name:ユーザ名 , score : スコアの配列
