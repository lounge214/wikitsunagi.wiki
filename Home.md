Welcome to the wikitsunagi wiki!
## コントローラ、アクションと機能の対応について
- questions: 目標、問題、解答画面
- suggestion: 模範解答

## コンテナの起動方法

```docker-compose up```

## webAPIの使用方法
### 説明
weblio辞書のランキングを参考にしている. 
(リンク : [https://www.weblio.jp/ranking/computer](https://www.weblio.jp/ranking/computer))

日にちごとのデイリーランキングがカテゴリーごとに表示されるので, それらを指定することでデータを取得することができる.
### 使い方
- スクレイピング : ```questions/scraping?category=〇〇&date=〇〇```
    - categoryを指定しなければ, ['computer', 'engineering', 'academic','culture', 'healthcare', 'hobby', 'sports', 'nature', 'food', 'people']の全てのカテゴリのランキング上位50単語ずつがDBに保存される. 
    - 例) ```questions/scraping?category=computer&date=20211009```
- DBのに登録されている日付の取得 : ```questions/show/column/date```
- DBのに登録されているカテゴリの取得 :  ```questions/show/column/category```
- DBの単語の取得 : ```questions/show/contents?category=〇〇&date=〇〇&num=〇```
    - 例) ```questions/show/contents?category=computer&date=20211009&num=5```

### エラーの回避方法
## exit_code1みたいなやつの解決方法
+ /wikitsunagi/tmp/pidsのディレクトの中のserver.pidを消去