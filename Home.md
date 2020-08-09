Welcome to the calender_app wiki!
# 要件
* カレンダーのように日付や曜日祝日を表示する機能
* 日付ごとに予定を投稿・編集・削除できる機能
* 他人が投稿した予定を他の人も閲覧できる機能
# 仕様
* 仕様の流れはこちら→[フローチャート](https://github.com/torikujo/calender_app/wiki/%E3%83%95%E3%83%AD%E3%83%BC%E3%83%81%E3%83%A3%E3%83%BC%E3%83%88)
* カレンダー機能+予定登録機能+不特定多数の閲覧機能+タグ登録を用いた予定整理機能を持たせる
* 登録タグごとに予定名を色分けして視覚的に把握しやすいようにする
* 予定名は登録時に省略名も同時に登録することで、カレンダーページでの視覚的見やすさを追求する
# 設計
## front end
※赤色は使用者が入力できる部分
![calender_app設計](https://user-images.githubusercontent.com/63802986/86354796-a3fac300-bca4-11ea-8939-5caea54aef85.png)
![Calender App予定作成](https://user-images.githubusercontent.com/63802986/86538553-9312b180-bf31-11ea-89c1-52a7f57dd9b8.png)
![Calender App予定表](https://user-images.githubusercontent.com/63802986/86539563-8d6c9a00-bf38-11ea-831a-e9490131dae6.png)

## back end
* heroku
## DB
|  name  |  型  |　説明　|
| ---- | ---- | ---- |
|  users_name  |  str  |  ユーザーの名前  |
|  users_id  |  int  |  ユーザーのid番号  |
|  users_pass |  int  |  ユーザーのパスワード（要：桁数制限）  |
|  plans_title  |  str  |  予定名  |
|  plans_omit  |  str  |  予定名の省略名称（要：文字数制限）  |
|  plans_main  |  any  |  予定の詳細（文字数制限200byte＝100文字）  |
|  plans_tag  |  str  |  予定のタグ  |
|  plans_date  |  datetime  |  予定の年月日  |
|  plans_time  |  datetime  |  予定の時間(無記名の場合:0)  |
|  plans_week  |  str  |  予定の曜日  |
|  calendars_date  |  datetime  |  カレンダーの年月日  |
|  calendars_week  |  str  |  カレンダーの曜日  |
|  calendars_month  |  datetime  |  カレンダーの月（ページ切り替え用）  |
|  calendars_time  |  datetime  |  カレンダーの時間  |
|  tags_create  |  str  |  新規タグ名  |
|  tags_color  |  str  |  タグの色  |
