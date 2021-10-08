Welcome to the wikitsunagi wiki!
## コントローラ、アクションと機能の対応について
- questions: 目標、問題、解答画面
- suggestion: 模範解答

## コンテナの起動方法

```docker-compose up```

## webAPIの使用方法
- スクレイピング : ```questions/scraping?category=〇〇&date=〇〇```
    - categoryを指定しなければ, ['computer', 'engineering', 'academic','culture', 'healthcare', 'hobby', 'sports', 'nature', 'food', 'people']の全てのカテゴリのランキング上位50単語ずつがDBに保存される. 
- DBの日付の取得 : ```questions/show/column/date```
- DBのカテゴリの取得 :  ```questions/show/column/category```
- DBの単語の取得 : ```questions/show/contents?category=〇〇&date=〇〇&num=〇```
